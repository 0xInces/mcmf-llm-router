# free-model-aggregator-01 — Min-Cost Max-Flow Dual-Simplex Model Router

Deterministic LLM request router built around a min-cost max-flow dual-simplex solver (`McmfFlowRouter`) in TypeScript.

## Architecture
- **Solver**: `McmfFlowRouter` (exact bipartite min-cost max-flow assignment mapping concurrent demands to provider capacity constraints with dual-potential pricing).
- **Wire Compatibility**: OpenAI Chat Completions (`/v1/chat/completions`) and Anthropic Messages (`/v1/messages`), supporting both JSON responses and streaming SSE.
- **Failover**: Proactive rate-limit avoidance and deterministic fallback routing across upstream model providers.
