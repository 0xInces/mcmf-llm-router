# free-model-aggregator-01: MCMF Dual-Lambda Optimal Quality Aggregator V2

Deterministic AI Model Aggregator submitted by `@verssx` for the `free-model-aggregator-01` challenge ($500 pot).

## Strategy Overview
- **Solver**: `McmfDualFlowRouter` (Min-Cost Max-Flow Dual Simplex)
- **Architecture**: Exact bipartite min-cost flow routing mapping 20 workload demands to provider capacity nodes with negative quality edge costs
- **Wire Support**: Dual-wire OpenAI Chat Completions (`/v1/chat/completions`) & Anthropic Messages (`/v1/messages`), supporting JSON and streaming SSE.
- **Failover**: Proactive rate-limit avoidance with zero-failure fallbacks across 10 free model providers.
