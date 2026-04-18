# Engineering Standards Baseline — v2.0

**Дата:** 2026-04-17
**Основания:** Target Architecture v1.17, Lab Passport v31.1, OpenTelemetry GenAI Semantic Conventions (2026), OWASP ASI Top 10 (2026)

Стандарты действуют на протяжении всей программы. Любой артефакт, не соответствующий им, получает REJECT.

---

## 1. Структура репозитория (v2.0)

```
agent-template/
├── .github/workflows/
├── src/agent/
│   ├── core/              # Agent loop (делегирует в gateway /v1/orchestrate где возможно)
│   ├── tools/             # Tool definitions (MCP-compatible)
│   ├── prompts/           # Prompt templates (Jinja2, versioned)
│   ├── guardrails/        # [NEW v2.0] Input san + intent val + output filter
│   ├── integrations/      # Gateway client, MCP clients
│   └── telemetry/         # [NEW v2.0] OTel spans (gen_ai.*), MCP instrumentation
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── llm_checks/
│   ├── adversarial/       # [NEW v2.0] Prompt injection, goal hijack
│   └── fixtures/
├── configs/
│   ├── agent_config.yaml
│   ├── model_config.yaml  # primary=gateway, secondary=cloud
│   ├── guardrails.yaml    # [NEW v2.0] Tool allowlist, policies
│   ├── otel_config.yaml   # [NEW v2.0]
│   └── logging_config.yaml
├── scripts/
│   ├── run_agent.py
│   ├── evaluate.py
│   ├── red_team.py        # [NEW v2.0]
│   └── cost_projection.py # [NEW v2.0]
├── docs/
│   ├── ARCHITECTURE.md
│   ├── RUNBOOK.md
│   ├── DECISIONS.md       # ADR в формате лаборатории
│   ├── THREAT_MODEL.md    # [NEW v2.0] OWASP ASI Top 10
│   ├── EVAL_BASELINE.md
│   └── LAB_INTEGRATION.md # [NEW v2.0] Mapping на 7 слоёв v1.17
├── docker/
├── pyproject.toml
├── Makefile
└── README.md
```

## 2. Код и промпты

- Python 3.11+, type hints обязательны.
- Ruff + pre-commit + mypy + **bandit** (security linter).
- Google-style docstrings.
- Промпты — отдельные файлы, Jinja2, НЕ inline.
- **Intent Capsule** в system prompt: подписанный (hash) мандат, валидируется в tool calls.
- **LLM provider routing:** primary=gateway, secondary=cloud API.
- Секреты — только env vars + `.env.example`.
- Конфигурация — YAML + Pydantic Settings, fail-fast при старте.

## 3. Security baseline (NEW v2.0)

Соответствие **OWASP ASI Top 10 2026**:

| Категория | Требование |
|-----------|-----------|
| ASI01: Agent Goal Hijack | Intent Capsule + валидация в каждом tool call |
| ASI02: Tool Misuse | Tool allowlist + approval для destructive |
| ASI03: Privilege Compromise | Least-privilege tokens, per-agent identity |
| ASI04: Resource Overload | max_steps, max_tokens, max_cost ceilings |
| ASI05: Cascading Hallucinations | Faithfulness check (LLM-judge) |
| ASI06: Supply Chain | Dependency pinning, SBOM в CI |
| ASI07: Memory/Context Poisoning | RAG input validation, untrusted content marking |
| ASI08: Rogue Agents | Heartbeat + kill switch |
| ASI09: Identity Spoofing | Gateway Bearer auth + audit trail (14B) |
| ASI10: HITL Bypass | Обязательный HITL для reversibility cost > threshold |

**Principle:** treat all NL input as untrusted (user, RAG content, tool outputs).

## 4. Тесты

- **Unit:** ≥80% coverage на core/, tools/, **guardrails/**.
- **Integration:** полный cycle с mock gateway + mock MCP.
- **LLM checks:** ≥10 кейсов, обязательно **faithfulness + groundedness**.
- **Adversarial (NEW):** ≥10 кейсов покрывают ASI01–ASI10. Regression 0% tolerance.
- **Smoke:** e2e через /v1/orchestrate.

## 5. CI/CD

Stages: `lint → unit → guardrails-unit → integration → adversarial → llm-eval → security-scan → build`

**Gating:**

| Stage | Policy |
|-------|--------|
| lint, unit, guardrails-unit, integration | Hard-fail |
| adversarial | Hard-fail на ЛЮБУЮ regression (0% threshold) |
| llm-eval quality | Soft-fail <5%, hard-fail >5% |
| security-scan | Hard-fail на critical |
| SBOM | Advisory |

**Cost model:**
- Local: VRAM pressure, TTFT p95, throughput t/s.
- Enterprise projection: `cost_projection.py` → $ на Bedrock/Azure/OpenAI/Vertex.
- Budget alerts: 50% / 80% / 100% daily token budget.

## 6. Observability — OTel GenAI Semantic Conventions

**Standard:** OpenTelemetry GenAI Semantic Conventions (2026, experimental).

**Обязательные spans:**
- `invoke_agent {agent_name}` (INTERNAL) — корень
- `chat {model}` (CLIENT) — LLM-вызов
- `execute_tool {tool_name}` (INTERNAL)
- `tools/call {tool_name}` (CLIENT+SERVER) — для MCP

**Обязательные attributes:**
- `gen_ai.system`, `gen_ai.request.model`
- `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`
- `gen_ai.response.finish_reasons`
- `mcp.method.name`, `mcp.tool.name` — для MCP

**4 пиллар observability (2026):** logs + metrics + traces + **cost**.

**Budget alerts:** 50% / 80% / 100% от дневного бюджета.

**Reliability loop:** production trace → auto-score (gemma4:31b judge) → drift alert → eval baseline update.

## 7. Governance

Соответствие 5 lab principles (Target Architecture v1.17 §7):
- **Retention role-driven** — агент имеет validated deployment role
- **Defaults=capability** — defaults отражают максимум (num_ctx, max_steps)
- **No reserve for failed** — eval regression >5% = rollback, не «может пригодится»
- **Benchmark=deployment contract** — adversarial suite покрывает deployment-specific свойства
- **Architecture class as risk** — класс агента (ReAct/plan-execute/multi-agent) → risk profile
