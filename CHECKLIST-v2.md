# Чеклист v2.0 — что должно быть в любом агентном проекте

## Repository & Code

- [ ] Структура v2.0 (+ `src/agent/guardrails/` + `src/agent/telemetry/`)
- [ ] Gateway как primary LLM backend (не Ollama напрямую, не cloud)
- [ ] Intent Capsule в system prompt
- [ ] Промпты — отдельные Jinja2-файлы
- [ ] Конфигурация YAML + Pydantic, fail-fast
- [ ] Секреты через env vars, `.env.example` актуален
- [ ] Makefile: help, lint, format, type-check, test-*, eval, red-team, build, scan, run

## Security (NEW в v2.0)

- [ ] Guardrails baseline (input san + intent val + output filter)
- [ ] OWASP ASI Top 10 mapping в THREAT_MODEL.md
- [ ] Adversarial suite ≥10 кейсов, 0% regression tolerance
- [ ] Tool allowlist в `guardrails.yaml`
- [ ] Approval flow для destructive actions
- [ ] Bandit + gitleaks + SBOM в CI

## Testing

- [ ] Unit ≥80% coverage (включая guardrails/)
- [ ] Integration с mock gateway + mock MCP
- [ ] LLM checks: faithfulness + groundedness (не только структура)
- [ ] LLM-judge = gemma4:31b локально (audit-friendly)
- [ ] Fixture recordings через gateway
- [ ] EVAL_BASELINE.md (quality + adversarial)

## CI/CD

- [ ] 8-stage pipeline: lint → unit → guardrails-unit → integration → adversarial → llm-eval → security-scan → build
- [ ] Hard-fail matrix (adversarial 0%, llm-eval 5%)
- [ ] CI использует gateway /v1/orchestrate для pipeline-шагов
- [ ] cost_projection.py работает (local → Bedrock/Azure/OpenAI/Vertex)
- [ ] SBOM generation

## Observability (OTel-native)

- [ ] OpenTelemetry GenAI Semantic Conventions (gen_ai.* spans)
- [ ] MCP instrumentation (CLIENT+SERVER spans для каждого MCP call)
- [ ] Cost observability как 4-й пиллар
- [ ] Reliability loop: prod traces → auto-score → baseline update
- [ ] Budget alerts 50/80/100%
- [ ] Health check + graceful degradation

## Operations

- [ ] RUNBOOK.md ≥5 incidents с колонкой IoC (Indicator of Compromise)
- [ ] SLI/SLO по 4 классам (latency/availability/quality/cost)
- [ ] ADR-015, ADR-016, ADR-017 в формате лаборатории
- [ ] LAB_INTEGRATION.md покрывает все 7 слоёв v1.17
- [ ] Cold start ≤30 минут

## Governance

- [ ] Соответствие Retention role-driven
- [ ] Соответствие Defaults=capability
- [ ] Соответствие No reserve for failed
- [ ] Соответствие Benchmark=deployment contract
- [ ] Соответствие Architecture class as risk
