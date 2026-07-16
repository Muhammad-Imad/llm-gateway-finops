# Routing & Fallback Notes

The gateway config (`helm/llm-gateway/values.yaml` → `gatewayConfig`) defines a
LiteLLM-style `model_list`, router settings, fallbacks and caching. This note
explains the intent behind those choices.

## Model aliases

Callers only ever address stable aliases, never provider model IDs:

| Alias           | Backing provider        | Notes                                  |
| --------------- | ----------------------- | -------------------------------------- |
| `gpt-4o`        | OpenAI                  | General-purpose, highest quality       |
| `claude-sonnet` | Anthropic Claude        | Strong reasoning, long context         |
| `internal-vllm` | Self-hosted vLLM (Llama)| Cheapest per token, keeps data on-prem |

Decoupling aliases from providers lets us swap the backend (or a model version)
without touching a single application.

## Routing strategy

`usage-based-routing-v2` distributes load across healthy deployments while
respecting per-team TPM/RPM limits. Requests that exceed a team's rate limit are
throttled at the gateway rather than at each app.

## Fallbacks

- `gpt-4o` → `claude-sonnet` → `internal-vllm`
- `claude-sonnet` → `gpt-4o`

If a primary provider returns errors or times out, the router retries the next
model in the chain (`num_retries: 2`). This keeps apps online during a single
provider outage.

## Caching

Response caching is backed by Redis with a 1h TTL. Identical prompts (e.g. system
prompts, repeated RAG queries) are served from cache, which cuts both latency and
token spend. Cache hit rate is tracked on the FinOps dashboard.

## Cost governance

Per-team budgets, token accounting and cost attribution live in
[`budgets.yaml`](./budgets.yaml). The gateway emits Prometheus metrics that power
the spend/token dashboards and the budget-exceeded alerts.
