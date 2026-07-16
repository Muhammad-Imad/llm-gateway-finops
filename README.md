# llm-gateway-finops

![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-monitored-E6522C?logo=prometheus&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A centralized **LLM Gateway** on Kubernetes that fronts multiple LLM providers with routing, rate-limiting, caching, and per-team token/cost tracking — bringing **FinOps discipline to LLM spend**.

```mermaid
flowchart LR
  apps["Applications & Services"]
  gw["LLM Gateway<br/>routing - rate-limit<br/>cache - cost-tracking<br/>guardrails"]
  openai["OpenAI"]
  claude["Anthropic Claude"]
  vllm["Self-hosted vLLM"]
  redis["Redis cache"]
  obs["Prometheus / Grafana"]

  apps --> gw
  gw --> openai
  gw --> claude
  gw --> vllm
  gw --> redis
  gw --> obs
```

## ✨ Features

- **One endpoint, many providers** — apps call stable model aliases; the gateway routes to OpenAI, Anthropic Claude, or a self-hosted vLLM backend.
- **Fallbacks & retries** — automatic failover across providers keeps apps online during a single-provider outage.
- **Response caching** — Redis-backed caching (configurable TTL) cuts latency and token spend on repeated prompts.
- **Per-team budgets & rate limits** — monthly USD budgets plus TPM/RPM limits enforced centrally.
- **Cost & token observability** — Prometheus metrics power Grafana dashboards for spend, tokens, latency, cache hit rate, and per-provider traffic.
- **Secure by default** — non-root containers, read-only root filesystem, dropped capabilities; provider keys are injected only via Kubernetes Secret refs.
- **GitOps-ready** — packaged as a Helm chart with an Argo CD `Application`.

## 🗂️ Repository Structure

```text
llm-gateway-finops/
├── helm/llm-gateway/            # Helm chart
│   ├── Chart.yaml
│   ├── values.yaml              # commented configuration
│   ├── values.schema.json       # values validation
│   └── templates/
│       ├── _helpers.tpl
│       ├── deployment.yaml       # non-root, config mount, Secret env, probes
│       ├── service.yaml
│       ├── configmap.yaml        # gateway config (model_list, fallbacks, cache, budgets)
│       ├── servicemonitor.yaml   # Prometheus scrape of /metrics
│       ├── hpa.yaml
│       ├── ingress.yaml
│       └── NOTES.txt
├── argocd/
│   └── application.yaml          # GitOps deployment of the chart
├── observability/
│   ├── grafana-dashboard.json    # spend, tokens, latency, cache, providers
│   └── prometheus-rules.yaml     # budget & latency alerts
├── config/
│   ├── budgets.yaml              # per-team monthly budgets (placeholders)
│   └── routing-notes.md          # routing & fallback design notes
├── .github/workflows/ci.yml      # helm lint/template, kubeconform, yamllint
├── LICENSE
└── README.md
```

## 🚀 Usage

Prerequisites: a Kubernetes cluster, Helm 3, Redis, and (optionally) the Prometheus Operator.

```bash
# 1. Create the provider-key Secret (never commit keys — use SealedSecrets / ESO)
kubectl create namespace llm-gateway
kubectl -n llm-gateway create secret generic llm-gateway-provider-keys \
  --from-literal=openai-api-key=REPLACE_ME \
  --from-literal=anthropic-api-key=REPLACE_ME \
  --from-literal=vllm-api-key=REPLACE_ME

# 2. Lint & render the chart locally
helm lint helm/llm-gateway
helm template llm-gateway helm/llm-gateway | less

# 3. Install
helm install llm-gateway helm/llm-gateway -n llm-gateway

# 4. Or deploy via GitOps
kubectl apply -f argocd/application.yaml
```

Point applications at the gateway Service (`llm-gateway:4000`) using the OpenAI-compatible API and address models by alias (`gpt-4o`, `claude-sonnet`, `internal-vllm`).

## 💰 FinOps / Cost Governance

LLM spend behaves like cloud spend: it is variable, easy to over-consume, and hard to attribute after the fact. This gateway applies FinOps controls at the point of consumption:

- **Per-team budgets** — each team has a monthly USD budget (`config/budgets.yaml`). Soft limits alert; hard limits block once exhausted.
- **Token & cost dashboards** — spend per team, input/output tokens, and per-provider traffic are visualized in `observability/grafana-dashboard.json`.
- **Caching savings** — Redis response caching removes duplicate provider calls; the dashboard tracks cache hit rate so savings are measurable.
- **Rate limits** — TPM/RPM ceilings per team prevent a single runaway workload from blowing the budget or starving others.
- **Budget alerts** — `observability/prometheus-rules.yaml` fires when a team crosses 90% of budget and again when it exceeds 100%.

## 🧭 Engineering Case Study

**Problem.** As LLM usage spreads across many applications, each team wires its own provider keys, picks its own models, and generates untracked spend. There is no central place to enforce budgets, swap providers, add caching, or answer "who spent what, on which model, this month?"

**Approach.** Introduce a single LLM Gateway that every application calls instead of talking to providers directly — the same pattern FinOps uses for cloud cost, but for LLM tokens:

- Applications address **stable model aliases**, decoupling them from provider model IDs so backends can be swapped without code changes.
- **Routing, fallbacks, and retries** are centralized, improving resilience during provider incidents.
- **Caching** at the gateway turns repeated prompts into cheap cache hits.
- **Budgets, rate limits, and cost attribution** are enforced and measured in one place, per team.
- **Metrics** flow to Prometheus/Grafana so spend and token consumption are observable in real time.

**Outcome.** A governable, observable, provider-agnostic access layer for LLMs: predictable spend, per-team accountability, and the freedom to change providers or models centrally. (This repository is a generic, sanitized reference implementation — no employer or client names, real keys, or private configuration are included.)

## 📄 License

Released under the [MIT License](./LICENSE) — © 2026 Muhammad Imad.
