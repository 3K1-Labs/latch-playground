# Latch — Agent Orchestration Layer

> Roadmap: **Phase 5** in [PLAN.md](./PLAN.md#phase-5--agent-orchestration-layer)
> Status: planned · Depends on: smart account + session keys / scoped permissions

---

## Goal

With the wallet and Soroban smart account foundation in place, the next layer turns **one shared AI engine into thousands of persistent, isolated personal agents** on Stellar. Each user gets an agent that remembers their preferences, acts on their behalf within on-chain limits, and wakes up on its own when something relevant happens. There is no per-user infrastructure: user **Agent Profiles** are loaded on demand into a shared worker pool.

Building blocks:

| Concern | Approach |
|---|---|
| Persistent background execution | Durable workflow engine (Temporal, or BullMQ for a lighter start) |
| Per-user memory | PostgreSQL + pgvector (long-term), Redis (short-term) |
| Agent ↔ Stellar interface | Schema-validated MCP tools, no raw XDR from the model |
| Signing | Per-agent Ed25519 session keys held in a KMS, never in the app DB |
| Cost control | Two-tier model routing |

---

## 1. Multi-Tenant Agent Runtime

### Agent state & memory isolation

An `agents` table in PostgreSQL, keyed strictly by `user_id` + `smart_account_address`. Every read and write is scoped by that key, so no query path can reach another user's agent.

Each agent carries three layers of state:

| Layer | Store | Contents | Example |
|---|---|---|---|
| **Persona & rules** | Postgres | Preferences, risk limits, plain-English standing instructions | "Keep at least 100 USDC liquid; auto-swap excess to XLM every Monday" |
| **Short-term context** | Redis | Recent messages, pending confirmations, so conversations feel continuous | Last N turns + an open "confirm swap?" prompt |
| **Long-term memory** | pgvector | Summarized facts learned over time, recalled semantically | "User usually sends money to Mom's Stellar address on the 25th" |

### Proactive wake-up engine

An agent should not wait for the user to open the app. The workflow engine schedules per-user wake-up jobs from two kinds of triggers:

- **Time-based:** cron schedules for DCA, recurring transfers, daily portfolio summaries.
- **On-chain events:** Horizon / Soroban RPC event streams (directly or via an indexer such as Mercury or Goldsky) wake the user's agent when, for example, a USDC deposit lands or a price hits their target. The relayer's existing deposit monitoring is a natural event source.

On wake, a worker loads the user's Agent Profile, evaluates the trigger, runs tools, and notifies the user.

### Key isolation via KMS

- Each agent gets a dedicated **Ed25519 session keypair generated inside a KMS** (AWS KMS, Google Cloud KMS, or Turnkey).
- The database stores only the `key_id` reference, never key material.
- The session key is registered on the smart account as a scoped signer, so on-chain policy (spend limits, allowed contracts, expiry) bounds what the agent can do even if the backend is compromised.

---

## 2. Model Routing

Running a frontier reasoning model on every background check would destroy margins. Route by task:

| Tier | Model class | Used for |
|---|---|---|
| **Tier 1: Fast & cheap** (background workers) | Small, low-latency models with reliable tool calling | Evaluating routine triggers ("did USDC balance exceed 100? → call swap tool"), formatting notifications, simple balance queries |
| **Tier 2: Deep reasoning** (interactive chat & planning) | Frontier reasoning models | Parsing multi-step instructions ("split my paycheck 50% savings, 30% XLM, 20% to Sarah"), setting up new session policies, explaining portfolio performance |

Model names are deliberately left generic. Pick concrete models at build time from each provider's current lineup (e.g. Anthropic's Haiku tier for Tier 1 and Sonnet/Opus tier for Tier 2, or equivalents from other providers), and keep the routing behind a config so models can be swapped without code changes. Escalate from Tier 1 to Tier 2 when a Tier 1 run hits ambiguity or a failed simulation it can't resolve.

---

## 3. Stellar Tooling Layer (MCP)

The model never writes raw XDR or ad-hoc Soroban transactions. All Stellar operations are wrapped in strict, schema-validated **MCP tools** (or equivalent tool definitions in the agent framework). Tools are deterministic and testable without a model.

### Read-only discovery

| Tool | Does |
|---|---|
| `get_wallet_balances(account_id)` | XLM, USDC, and custom asset balances via Horizon / Soroban RPC |
| `get_dex_quote(sell_asset, buy_asset, amount)` | Live rates and slippage from Soroswap or Classic DEX path payments |
| `get_active_session_policies(account_id)` | Reads on-chain session policy limits so the agent knows what it may spend before trying |

### Action & execution

| Tool | Does |
|---|---|
| `build_and_simulate_tx(operation_type, params)` | Builds the `invokeHostFunction` XDR and runs `simulateTransaction`. On failure or policy violation, returns the exact error so the model can self-correct or notify the user |
| `sign_and_submit_with_session_key(user_id, simulated_xdr)` | Sends the verified footprint to the KMS signer (the user's delegated session key), wraps it in a sponsored fee-bump via the relayer, and submits |

### Human-in-the-loop escalation

| Tool | Does |
|---|---|
| `request_passkey_approval(action_summary, unsigned_xdr)` | When an action exceeds the session key's limits (e.g. $5,000 against a $100/day agent limit), pushes a notification asking the user to sign once with their device passkey |

---

## 4. MVP Build Order

1. **Tool registry first.** Implement 4–5 deterministic tools (balances, quote, simulate swap, execute session tx) and test them end to end with no model in the loop.
2. **Single-turn chat agent.** Wire the tools and per-user memory into an agent framework (e.g. Vercel AI SDK or LangGraph, or a Go-native equivalent alongside `latch-api`) so users can chat with their agent in-app.
3. **Proactive background jobs.** Add the workflow engine so "do this every Friday" schedules a job that wakes that user's Agent Profile, runs the tools, and sends a push notification when done.

---

## Open Questions

- **Runtime language:** `latch-api` is Go. Run the agent runtime as a Go service, or as a separate TypeScript/Python service talking to `latch-api`?
- **v1 actions:** Which agent actions ship first: Soroswap swaps, P2P USDC transfers, or anchor fiat off-ramps?
- **Temporal vs BullMQ:** Temporal gives durable, replayable workflows; BullMQ is simpler to operate. Decide before step 3.
- **Session key dependency:** On-chain session keys / scoped permissions are not shipped yet (see the `latch-api` session-keys issue). Phase 5 execution tools depend on them; read-only tools and chat do not.
