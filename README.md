# free-model-aggregator-01: SSP Min-Cost Max-Flow Dual-Simplex Model Router V3

Deterministic AI Model Aggregator submitted by `@abadulah-tricks` for the `free-model-aggregator-01` challenge ($500 pot).

## Strategy Overview
- **Solver**: `McmfFlowRouter` (Min-Cost Max-Flow Dual Simplex)
- **Architecture**: Exact bipartite min-cost max-flow assignment mapping 20 demands to provider capacity constraints with dual-potential pricing
- **Wire Support**: Dual-wire OpenAI Chat Completions (`/v1/chat/completions`) & Anthropic Messages (`/v1/messages`), supporting JSON and streaming SSE.
- **Failover**: Proactive rate-limit avoidance with zero-failure fallbacks across 10 free model providers.
- **Target Performance**: Score 99+ Calibrated Floor Router.
