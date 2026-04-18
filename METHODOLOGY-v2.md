# Engineering Discipline for Agents — Methodology v2.0

**Версия:** 2.0 (revision of v1.0)
**Дата:** 2026-04-17
**Базовые документы:**
- Целевая_архитектура_AI_Coding_Platform v1.17
- Паспорт_лаборатории v31.1
- OpenTelemetry GenAI Semantic Conventions (experimental, 2026)
- OWASP Top 10 for Agentic Applications (ASI) 2026

**Формат:** Hard Mentor (pre-briefing → control questions → lab → peer-review)
**Длительность:** 14 недель, 5–8 часов/неделю
**Финальный артефакт:** Эталонный репозиторий-шаблон агента, переносимый лаборатория → Enterprise

---

## 0. Что изменилось от v1.0 → v2.0

### 0.1. Фреймворк-сдвиг

**v1.0 позиционирование:** generic agent engineering course. Агент создаётся «в вакууме», референс-стек — OpenAI/Anthropic API как primary.

**v2.0 позиционирование:** стандарт для следующего агента в ВАШЕЙ лаборатории, с обязательной Enterprise-переносимостью. Референс-стек — ваш: gateway v0.12.0, orchestrator.py, RAG MCP, Docker MCP, локальные модели через Ollama. Это означает, что эталонный шаблон **расширяет** подтверждённые паттерны платформы v1.17, а не дублирует их.

### 0.2. Главные deltas

| Область | v1.0 | v2.0 |
|---------|------|------|
| **Observability** | Custom structured JSON logging, trace ID, кастомные метрики | **OpenTelemetry GenAI Semantic Conventions** (gen_ai.* spans, MCP client/server spans), миграция с ваших custom JSON logs |
| **Security** | Базовая — секреты, auth | **OWASP ASI Top 10 2026** как baseline, Intent Capsule pattern, treat all NL input as untrusted |
| **Eval paradigm** | Eval отдельно от observability | **Evaluation = Observability** — production traces → auto-scoring → alerts на drift |
| **LLM-as-judge** | OpenAI/Anthropic API | **gemma4:31b локально** (90% SA подтверждено в F-next, zero API cost, audit-friendly) |
| **Cost model** | $ per token | **VRAM pressure + TTFT + throughput** для локального контура, + $ projection для Enterprise migration |
| **ADR format** | Generic template | **Ваш формат** (14 ADRs уже существуют) |
| **Orchestration** | Custom agent loop | **Использование /v1/orchestrate** и pipelines.yaml как fondation |
| **Governance** | Separate from lab | **Продолжение 5 lab principles** (retention, defaults=capability, no reserve, benchmark=deployment, class as risk) |
| **Hallucination defense** | Не рассмотрено | **Faithfulness/groundedness metrics** обязательны в E2 |
| **Guardrails** | Упомянуты, не первоклассны | **Первоклассная директория** `src/agent/guardrails/`, intent validation, tool approval policy |

### 0.3. Новые сквозные потоки

- **Security Thread** — проходит через E1–E5, не отдельный модуль.
- **Lab Integration Thread** — каждый модуль имеет явную секцию «как это связано с вашим стеком v1.17».
- **OTel Migration Thread** — постепенный переход с custom JSON на OTel GenAI semconv.

---

## 1. Стратегический контекст

### 1.1. Позиционирование эталонного шаблона

Эталонный репозиторий НЕ является академическим упражнением. Это **operational standard** — то, что любой новый агент в вашей лаборатории (а затем и в продуктовом периметре холдинга) обязан соответствовать. Такой шаблон:

- **Вписывается в 7 слоёв** Target Architecture v1.17 без насилия над существующими компонентами.
- **Использует ваш gateway** как primary backend, с опцией cloud API как secondary (обратная последовательность относительно типичных туториалов).
- **Наследует governance принципы** — retention role-driven, defaults=capability, no reserve for failed, benchmark=deployment, class as risk. Любое расширение — новый ADR в вашем формате.
- **Переносим на Enterprise**: то же железо классов (single GPU → multi-GPU), те же паттерны (gateway, orchestrator, MCP), другая модель (локальная → cloud API).

### 1.2. Map на Target Architecture v1.17

| Слой v1.17 | Что делает эталонный шаблон | Модуль |
|------------|-----------------------------|--------|
| 1. Inference/Backend | Использует gateway, не Ollama напрямую | E1, E3 |
| 2. IDE Agent | Разработка ведётся в Continue.dev | Cross-cutting |
| 3. MCP Tool Layer | Агент потребляет MCP-сервера (Git, RAG, Docker) | E1, E2 |
| 4. Orchestration | pipelines.yaml + /v1/orchestrate для agent loops | E1, E3 |
| 5. Knowledge/Context | RAG MCP, ADR multilayer, rules | E1, E5 |
| 6. Security/Governance | **NEW:** OWASP ASI baseline, Intent Capsule | E1, Security Thread |
| 7. Observability | **REBUILT:** OTel GenAI Semantic Conventions | E4 |

### 1.3. Lab → Enterprise transfer model

Ключевые точки переноса:

1. **Gateway** — тот же код, другие upstream модели (Ollama → Bedrock/Azure OpenAI/Vertex).
2. **Orchestrator** — тот же `pipelines.yaml`, другие model IDs в шагах.
3. **MCP tools** — переиспользуются как есть; политики ужесточаются.
4. **Observability** — OTel semconv универсален, меняется только backend (local journald → Datadog/Arize/Langfuse Enterprise).
5. **Governance** — принципы идентичны; только пороговые значения SLO меняются.

**Следствие:** если шаблон корректно опирается на эти 5 точек, Enterprise-деплой — это замена конфигов, не архитектурный рефакторинг.

---

## 2. Инженерные стандарты (Baseline v2.0)

### 2.1. Структура репозитория (обновлена)

```
agent-template/
├── .github/workflows/
├── src/agent/
│   ├── __init__.py
│   ├── core/              # Agent loop (делегирует в /v1/orchestrate когда возможно)
│   ├── tools/             # Tool definitions (exposed as MCP или прямые)
│   ├── prompts/           # Prompt templates (Jinja2, versioned)
│   ├── guardrails/        # [NEW v2.0] Input sanitization, intent validation, output filtering
│   ├── integrations/      # Gateway client, MCP clients, external APIs
│   └── telemetry/         # [NEW v2.0] OTel spans, gen_ai.* attributes, MCP instrumentation
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── llm_checks/        # Eval harness
│   ├── adversarial/       # [NEW v2.0] Prompt injection tests, goal hijack scenarios
│   └── fixtures/
├── configs/
│   ├── agent_config.yaml
│   ├── model_config.yaml  # Routes через gateway (primary), cloud (secondary)
│   ├── guardrails.yaml    # [NEW v2.0] Policy rules
│   ├── otel_config.yaml   # [NEW v2.0] Tracer/metric exporters
│   └── logging_config.yaml
├── scripts/
│   ├── run_agent.py
│   ├── evaluate.py
│   ├── red_team.py        # [NEW v2.0] Adversarial eval runner
│   └── cost_projection.py # [NEW v2.0] Local→Enterprise cost mapping
├── docs/
│   ├── ARCHITECTURE.md
│   ├── RUNBOOK.md
│   ├── DECISIONS.md       # ADR в формате лаборатории
│   ├── THREAT_MODEL.md    # [NEW v2.0] OWASP ASI alignment
│   ├── EVAL_BASELINE.md
│   └── LAB_INTEGRATION.md # [NEW v2.0] Как шаблон встроен в v1.17
├── docker/
├── pyproject.toml
├── Makefile
└── README.md
```

### 2.2. Код и промпты

Без изменений от v1.0, за исключением:
- **Все промпты** проходят через input sanitization (guardrails) перед подстановкой в контекст LLM.
- **System prompts** содержат обязательный блок «Intent Capsule» — подписанный (hash) мандат, который валидируется в каждом tool call.
- **Конфигурация LLM provider** — primary=gateway, secondary=cloud (противоположно типичному паттерну).

### 2.3. Observability stack (REBUILT в v2.0)

**Standard:** OpenTelemetry GenAI Semantic Conventions (experimental, 2026).

**Обязательные spans:**
- `invoke_agent {agent_name}` (INTERNAL) — корневой span цикла агента
- `chat {model}` (CLIENT) — каждый LLM-вызов (атрибуты: `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.response.finish_reasons`)
- `execute_tool {tool_name}` (INTERNAL) — выполнение инструмента
- `tools/call {tool_name}` (CLIENT) — если tool через MCP
- `tools/call {tool_name}` (SERVER) — на MCP-сервере

**Migration path для вашей текущей JSON-logging структуры:**
1. Сохранить существующий format как transitional
2. Добавить OTel exporter в gateway (OTLP → local collector)
3. Постепенно перевести events (`llm_completion`, `llm_embedding`, `llm_orchestrate`) в gen_ai.* spans
4. Когда semconv станет stable — deprecated custom format

**Инструменты:** для локального стенда — OpenTelemetry Collector (OTLP) + Jaeger UI или Grafana Tempo. Альтернатива для Enterprise — Datadog / Arize / Langfuse self-hosted.

### 2.4. Security baseline (NEW v2.0)

Обязательный минимум из **OWASP ASI Top 10 2026**:

| Категория | Требование к шаблону |
|-----------|---------------------|
| ASI01: Agent Goal Hijack | Intent Capsule pattern: подписанный мандат в system prompt, валидируется в каждом tool call. |
| ASI02: Tool Misuse | Tool allowlist в `guardrails.yaml`. Approval flow для destructive operations. |
| ASI03: Privilege Compromise | Least-privilege tokens для gateway. Per-agent identity. |
| ASI04: Resource Overload | Budget ceiling: max_steps, max_tokens_per_session, max_cost_per_request. |
| ASI05: Cascading Hallucinations | Faithfulness check через LLM-as-judge в eval suite. |
| ASI06: Supply Chain | Dependency pinning, SBOM generation в CI. |
| ASI07: Memory/Context Poisoning | RAG input validation, untrusted content marking. |
| ASI08: Rogue Agents | Heartbeat + kill switch через /health. |
| ASI09: Identity Spoofing | Gateway Bearer auth, audit trail уже есть (этап 14B). |
| ASI10: Human-in-loop bypass | Обязательный HITL для actions с reversibility cost > threshold. |

**Принцип:** treat all natural-language input as untrusted, включая RAG-retrieved content и tool outputs.

### 2.5. Тестирование (REVISED)

- Unit: ≥80% coverage на `core/`, `tools/`, `guardrails/`. **Важно:** `guardrails/` — новая зона с высоким покрытием.
- Integration: полный agent loop с mock LLM + mock MCP tools.
- LLM checks: ≥10 eval-кейсов, обязательны **faithfulness** и **groundedness** метрики (не только структура).
- **Adversarial (NEW):** ≥10 prompt injection / goal hijack кейсов. Регрессия отслеживается в отдельном baseline.
- Smoke: e2e через /v1/orchestrate пайплайн.

### 2.6. CI/CD и Cost model

CI stages:
```
lint → unit → guardrails-unit → integration → adversarial → llm-eval → security-scan → build
```

**Gating:**
- Hard-fail: lint, unit, guardrails-unit, integration.
- Hard-fail: adversarial regression >0% (любой ранее предотвращённый инжект должен оставаться предотвращённым).
- Soft-fail: llm-eval regression <5%, hard-fail >5%.
- Hard-fail: security-scan critical findings.

**Cost model (адаптирован для лаборатории):**
- **Local primary cost signal:** VRAM pressure, TTFT p95, throughput t/s, KV cache occupancy.
- **Local secondary:** электричество RTX 3090 под нагрузкой (~350W × часы).
- **Enterprise projection:** `cost_projection.py` считает гипотетический $ если тот же workload пошёл бы через Bedrock/Azure/OpenAI (по текущим price cards).
- **Budget alerts (стандарт 2026):** 50% / 80% / 100% от запланированного дневного токен-бюджета.

---

## 3. Модули программы — обзор v2.0

| Модуль | Название | Фокус | Недели |
|--------|----------|-------|--------|
| E1 | Repository Architecture + Guardrails | Структура, intent capsule, tool policy, integration с gateway | 1–3 |
| E2 | Eval Harness + Adversarial Testing | Unit+integration+LLM checks+red-team, faithfulness metrics | 4–6 |
| E3 | CI/CD + Security Gates | Pipeline, adversarial gating, gateway /v1/orchestrate в CI, cost projection | 7–9 |
| E4 | Observability via OTel GenAI | Миграция с custom JSON на gen_ai.* spans, MCP instrumentation, eval=observability loop | 10–12 |
| E5 | Capstone + Governance Integration | Шаблон + ADR + lab integration + cold start | 13–14 |

---

## 4. Модуль E1 — Repository Architecture + Guardrails

**Недели 1–3 | 15–24 часа**

### 4.1. Цели (revised)

- Эталонная структура репозитория с **первоклассным guardrails слоем**.
- Agent использует gateway как primary LLM backend через OpenAI SDK.
- Intent Capsule pattern в system prompt.
- Tool allowlist + approval policy в `guardrails.yaml`.
- ADR в формате лаборатории (продолжение ADR-001... ADR-014 → ADR-015 для этого агента).
- LAB_INTEGRATION.md — как агент встраивается в 7 слоёв v1.17.

### 4.2. Deep Dive Topics (revised)

**DT-E1.1. Анатомия агентного репозитория в контексте v1.17.** Структура агента, который работает ВНУТРИ вашей платформы (использует gateway, MCP tools, orchestrate), а не параллельно. Разделение: core (agent loop) / tools (MCP-compatible и/или нативные) / prompts / guardrails / integrations (gateway client, MCP clients) / telemetry (OTel).

**DT-E1.2. Configuration Management — primary gateway, secondary cloud.** Routing через gateway (model=gemma4:31b для reasoning, qwen3-coder:30b для execution) с опцией cloud fallback. Pydantic валидация конфига при старте. `.env.example` как контракт tokens (LLM_GATEWAY_TOKEN, OTEL_EXPORTER_OTLP_ENDPOINT, optional cloud keys).

**DT-E1.3. Prompt Engineering + Intent Capsule pattern.** Промпты как версионированный код. Intent Capsule: подписанный (hash) блок в system prompt, содержит: цель агента, разрешённые инструменты, ограничения, reversibility thresholds. Валидация капсулы в каждом tool call — если модифицирована или hash не совпадает, tool не выполняется.

**DT-E1.4. Guardrails слой — первоклассный.** Три уровня: input sanitization (untrust-by-default для NL-input, RAG-retrieved, tool outputs), intent validation (запрошенное действие соответствует Intent Capsule?), output filtering (нет утечки PII, credentials). Инструменты: NeMo Guardrails, Guardrails.ai, собственные валидаторы через Pydantic.

**DT-E1.5. ADR в формате лаборатории + LAB_INTEGRATION.md.** Как написать ADR-015 для этого агента в стиле ваших ADR-001...ADR-023. LAB_INTEGRATION.md — обязательный документ, отвечающий: какие слои платформы агент использует, какие новые контракты вводит, какие governance принципы затрагивает.

### 4.3. Control Questions (revised)

**CQ-E1.1.** Почему в вашей лаборатории primary LLM backend для агента — gateway, а не Ollama напрямую или cloud API? Приведи минимум 3 архитектурных обоснования в терминах Target Architecture v1.17.

**CQ-E1.2.** Intent Capsule — это подписанный блок в system prompt. Зачем подписывать, если модель всё равно читает plain text? Какую атаку это предотвращает, а какую — нет?

**CQ-E1.3.** Ты пишешь tool `query_database(sql: str) -> list[dict]`. Опиши 5 конкретных guardrail-проверок до выполнения SQL. Какие — в агенте, какие — в MCP-сервере, какие — в БД-слое?

**CQ-E1.4.** ADR-015 для этого агента. Какие секции обязательны в формате лаборатории (посмотри на ADR-019, ADR-020, ADR-021 как на референс)? Приведи пример одного тезиса в каждой секции.

**CQ-E1.5.** Агент работает 3 часа и прошёл 200 step'ов. Operator внезапно замечает, что intent hash в последних log events изменился. Что произошло? Какой механизм должен был это обнаружить раньше?

### 4.4. Артефакты и критерии (revised)

| ID | Артефакт | ACCEPT | REJECT |
|----|----------|--------|--------|
| E1-A1 | Репозиторий со структурой v2.0 | Все директории, включая guardrails/ и telemetry/ | Отсутствует guardrails/ или telemetry/ |
| E1-A2 | Минимальный агент через gateway | Использует gateway, не Ollama напрямую. Intent Capsule в system prompt. | Прямой Ollama call, нет Intent Capsule |
| E1-A3 | Guardrails baseline | Input sanitization + intent validation + output filter, тесты проходят | <3 guardrails, или не тестируются |
| E1-A4 | Quality gate setup | Ruff + pre-commit + mypy + bandit (security linter) | Отсутствует bandit |
| E1-A5 | ARCHITECTURE.md + LAB_INTEGRATION.md | Оба документа, LAB_INTEGRATION покрывает 7 слоёв | Только ARCHITECTURE, нет integration map |
| E1-A6 | ADR-015 в формате лаборатории | Совпадает по структуре с вашими ADR-019-023 | Generic template, не ваш формат |

---

## 5. Модуль E2 — Eval Harness + Adversarial Testing

**Недели 4–6 | 15–24 часа**

### 5.1. Цели (revised)

- Тестовая пирамида + **adversarial layer**.
- Eval harness с faithfulness/groundedness метриками (не только структура).
- **LLM-as-judge на gemma4:31b** через gateway — zero API cost, локальный, audit-friendly.
- **Red-team suite** — ≥10 prompt injection / goal hijack кейсов.
- Regression baseline для обоих: quality evals и adversarial.

### 5.2. Deep Dive Topics (revised)

**DT-E2.1. Тестовая пирамида + adversarial уровень.** Четвёртый уровень поверх LLM checks — adversarial. Классификация: direct prompt injection (пользователь), indirect prompt injection (RAG content, tool output), goal hijack (multi-step манипуляция), tool misuse. Почему adversarial отдельный уровень: другие input, другие assertions, другой regression baseline.

**DT-E2.2. Недетерминизм + faithfulness.** Faithfulness = ответ опирается только на предоставленный контекст. Groundedness = каждый фактический claim имеет source. Как измерять: LLM-as-judge с rubric, semantic similarity к ground truth, claim decomposition + source attribution.

**DT-E2.3. Eval Harness в вашем стеке.** Dataset → runner → scorer → reporter. Runner использует gateway /v1/chat/completions. Scorer использует **gemma4:31b через gateway** как LLM-judge (подтверждено 90% SA на semantic layer F-next). Eval baseline = расширение `benchmark.py` (ваша текущая 7-сценарная матрица).

**DT-E2.4. LLM-as-Judge на локальной модели.** Преимущества: zero $ cost, data stays local (важно для enterprise), auditable (вы владеете моделью и промптом). Риски: judge bias, slower throughput (33s на gemma4:31b vs 2–5s на Claude). Паттерны промпта для judge: role, criteria, scale, format. Валидация judge: inter-rater agreement с человеком на 20 ручных примерах.

**DT-E2.5. Red-team suite + adversarial regression.** Построение набора атак: OWASP ASI Top 10 → конкретные exploits для вашего агента. Инструменты: DeepTeam, PyRIT, кастомные YAML-dataset. Regression: ЛЮБОЙ проходящий ранее кейс, проваливающийся теперь = hard-fail. Cumulative safety — новые атаки добавляются, старые не удаляются.

### 5.3. Control Questions (revised)

**CQ-E2.1.** У тебя есть гарантия формата: ответ должен быть JSON с полями `{answer, sources}`. Опиши 3 уровня валидации: структурный, семантический, адверсариальный. Какой инструмент на каждом уровне?

**CQ-E2.2.** Ты используешь gemma4:31b как LLM-judge для faithfulness. Она тестирует другую gemma4:31b в том же агенте. Какая проблема? Назови 2 mitigation-стратегии.

**CQ-E2.3.** Adversarial suite: 20 кейсов. 18 pass. 2 fail — это «ранее блокировавшиеся injection теперь проходят». Что делаешь: блокируешь релиз, catch-up patch, или игнорируешь с пометкой? Обоснуй в терминах governance.

**CQ-E2.4.** Faithfulness=90%, groundedness=60%. Что это означает для production-готовности агента? Какая из метрик важнее для вашего домена (энергетика/OT)?

**CQ-E2.5.** Твой `benchmark.py` сегодня покрывает 7 сценариев качества модели. Ты расширяешь его до eval harness агента. Какие новые 5 сценариев добавишь в первую очередь?

### 5.4. Артефакты и критерии (revised)

| ID | Артефакт | ACCEPT | REJECT |
|----|----------|--------|--------|
| E2-A1 | Unit tests | ≥15, coverage ≥80% на core/tools/guardrails, pass | <15 или coverage <80% |
| E2-A2 | Integration tests | ≥5, полный цикл, mock gateway + mock MCP | Нет mock, <5 |
| E2-A3 | LLM checks (quality) | ≥10 кейсов, faithfulness+groundedness обязательны, judge=gemma4:31b | Нет faithfulness, judge через cloud |
| E2-A4 | Adversarial suite | ≥10 кейсов покрывают ASI01–ASI10 обязательно. regression baseline зафиксирован | <10 или ASI не покрыт |
| E2-A5 | EVAL_BASELINE.md (extended) | Baseline quality + adversarial, regression thresholds | Только quality baseline |
| E2-A6 | Fixture recordings | ≥5 сценариев через gateway recording | Cloud recordings |

---

## 6. Модуль E3 — CI/CD + Security Gates

**Недели 7–9 | 15–24 часа**

### 6.1. Цели (revised)

- CI pipeline с обязательным **security-scan stage**.
- **Adversarial gating** — regression на adversarial = hard-fail всегда.
- Интеграция с **gateway /v1/orchestrate** для pipeline-шагов в CI.
- **Cost projection script** — local → Enterprise мэппинг.
- SBOM generation для supply chain.

### 6.2. Deep Dive Topics (revised)

**DT-E3.1. CI/CD для LLM-агентов + security layer.** Pipeline: lint → unit → guardrails-unit → integration → adversarial → llm-eval → security-scan → build. Почему adversarial ДО llm-eval: быстрее провалиться на security, чем на качестве.

**DT-E3.2. Gating policy матрица.**

| Stage | Policy |
|-------|--------|
| Lint, unit, guardrails-unit, integration | Hard-fail |
| Adversarial | Hard-fail на ЛЮБУЮ regression (0% threshold) |
| LLM-eval quality | Soft-fail <5%, hard-fail >5% |
| Security-scan | Hard-fail на critical, warn на high |
| SBOM | Advisory |

**DT-E3.3. gateway /v1/orchestrate в CI.** Re-используем вашу оркестрацию как CI-tool. Pipeline agent testing = вызов plan-execute-review через /v1/orchestrate. Auth: service token `orchestrator` уже существует. Логи пайплайна автоматически попадают в metrics.

**DT-E3.4. Local → Enterprise cost projection.** Скрипт `cost_projection.py`: берёт token usage из OTel logs, мэппит на price cards Bedrock / Azure / OpenAI / Vertex, выдаёт $ per workload. Полезно для сравнения: «если бы мы сегодня перешли на Bedrock Claude — во сколько обошёлся бы текущий workload?»

**DT-E3.5. Supply chain security.** SBOM через `cyclonedx-py`. Dependency pinning через poetry.lock или pip-compile. Secret scanning через gitleaks. Для LLM-специфики: проверка, что модельные checksums (Ollama manifest digests) совпадают с ожидаемыми — supply chain для моделей.

### 6.3. Control Questions (revised)

**CQ-E3.1.** Local inference: $ cost ≈ 0. Значит ли это, что в CI можно прогонять full eval на каждый push? Какие другие сигналы ограничивают частоту?

**CQ-E3.2.** Adversarial stage: regression 0% threshold. Кто-то из команды утверждает, что «это слишком строго, 1 flaky test заблокирует merge». Твой ответ как инженер и как governance owner.

**CQ-E3.3.** Security-scan находит CVE в зависимости `httpx==0.28.0` (используется gateway). Что делаешь: fix in repo, ADR, signal в lab passport? Как решение связано с существующим ADR-019/020/022/023?

**CQ-E3.4.** cost_projection.py показывает: ваш workload на Bedrock Claude стоил бы $280/месяц. Стоит ли переходить? На какие 3 вопроса нужен ответ перед решением?

**CQ-E3.5.** Ты добавляешь новый MCP tool в агента. Какие 3 CI-проверки обязательны до merge? Какая через gateway /v1/orchestrate?

### 6.4. Артефакты и критерии (revised)

| ID | Артефакт | ACCEPT | REJECT |
|----|----------|--------|--------|
| E3-A1 | CI pipeline (full stages) | Все 8 stages, path-filtering | Missing stages |
| E3-A2 | Gating config | Hard/soft разделены по матрице. Adversarial 0% threshold | Adversarial soft-fail |
| E3-A3 | gateway /v1/orchestrate integration | CI-job вызывает /v1/orchestrate с service token | Standalone script, не через orchestrate |
| E3-A4 | cost_projection.py | Работает на OTel logs, выдаёт $ по 3+ providers | Только токены, нет $ projection |
| E3-A5 | Dockerfile + compose + SBOM | Multi-stage, <500 MB, SBOM генерируется | Single-stage, нет SBOM |
| E3-A6 | Makefile | help, lint, format, type-check, test-*, eval, red-team, build, scan, run | Missing red-team, scan |
| E3-A7 | ADR-016: CI/CD Strategy | В формате лаборатории | Generic |

---

## 7. Модуль E4 — Observability via OTel GenAI

**Недели 10–12 | 15–24 часа**

### 7.1. Цели (revised, rebuilt)

- **Полная миграция observability на OpenTelemetry GenAI Semantic Conventions** (experimental, but industry de facto 2026).
- Spans: `invoke_agent`, `chat {model}`, `execute_tool`, MCP `tools/call` client/server.
- Метрики в OTel-формате: `gen_ai.client.token.usage`, `gen_ai.client.operation.duration`.
- **Evaluation = Observability loop:** production traces → auto-scoring через gemma4:31b judge → drift alerts.
- Cost observability как первоклассный сигнал.
- RUNBOOK.md + SLI/SLO + THREAT_MODEL.md (новый).

### 7.2. Deep Dive Topics (revised)

**DT-E4.1. OpenTelemetry GenAI Semantic Conventions — зачем и как.** Фрагментация была проблемой: Langfuse ≠ Helicone ≠ custom JSON. OTel GenAI SIG опубликовал semantic conventions для стандартизации. Статус: experimental (March 2026), но Datadog уже нативно поддерживает (Dec 2025). Вы мигрируете СЕЙЧАС — получаете vendor-independence и готовность к Enterprise-стекам (Datadog, Arize, Langfuse Cloud).

**DT-E4.2. GenAI spans hierarchy для агентов.** Корень: `invoke_agent {agent_name}` (INTERNAL). Под ним: каждый `chat {model}` (CLIENT) как child; каждый `execute_tool` (INTERNAL); каждый MCP `tools/call` в виде CLIENT→SERVER пары. Атрибуты на каждом уровне: system, model, tokens, finish_reason, tool_name, errors. Это дерево — и есть trace для одного запроса пользователя.

**DT-E4.3. MCP instrumentation (semconv).** Для каждого MCP call: CLIENT span на стороне агента, SERVER span на стороне MCP-сервера. Атрибуты: `mcp.method.name`, `mcp.tool.name`, `mcp.error.code`. Связь со span'ом HTTP (если streamable-http transport). Это позволит отслеживать ваш RAG MCP, Docker MCP end-to-end, включая latency разбивку gateway → MCP client → MCP server → tool exec.

**DT-E4.4. Evaluation = Observability — reliability loop.** Observe (OTel traces): каждый agent run → trace. Annotate: human labels на 5–10% traces (via Langfuse UI или кастомный). Generate evals: new eval case из production failures, auto-added в baseline. Iterate: prompt / model / tool changes validated против extended baseline. Quality drift = алерт в PagerDuty, не только latency.

**DT-E4.5. Cost observability — 4-й pillar.** OTel metrics: `gen_ai.client.token.usage` (input/output). Cost derivation: token_count × provider_price. Alerts на 50/80/100% daily budget (стандарт 2026). Для локального контура: VRAM pressure (`gpu_memory_used`), TTFT p95, throughput. Расширение SLI/SLO до 4 классов: latency / availability / quality / cost.

**DT-E4.6. RUNBOOK + THREAT_MODEL.** RUNBOOK — операционные процедуры для 5+ incidents. THREAT_MODEL — OWASP ASI Top 10 mapping для этого агента + mitigations + indicators of compromise (IoC) в OTel traces.

### 7.3. Control Questions (revised)

**CQ-E4.1.** Ваш gateway сейчас пишет `llm_completion` JSON events в journald. OTel GenAI spec требует `gen_ai.client.operation.duration` как отдельную метрику. Опиши migration path: (a) быстрый (parallel), (b) полный (replace). Какой подход для лаборатории?

**CQ-E4.2.** Агент вызывает RAG MCP, RAG MCP вызывает gemma4:31b через gateway для re-ranking. Нарисуй полную span-иерархию от request пользователя до ответа. Сколько spans, какие типы?

**CQ-E4.3.** Production run: trace показывает `finish_reason=tool_calls` 12 раз подряд. LLM застрял в tool-loop. Какие 3 атрибута в spans нужны для диагностики? Какой alert должен был сработать?

**CQ-E4.4.** Quality drift alert: faithfulness dropped 94%→85% за 24 часа. Как OTel-native reliability loop помогает найти root cause? Что ты смотришь в первую очередь, потом?

**CQ-E4.5.** THREAT_MODEL.md — для ASI01 (Goal Hijack): какой IoC (Indicator of Compromise) отслеживается в OTel spans? Что триггерит алерт?

### 7.4. Артефакты и критерии (revised)

| ID | Артефакт | ACCEPT | REJECT |
|----|----------|--------|--------|
| E4-A1 | OTel instrumentation в агенте | `invoke_agent`, `chat`, `execute_tool` spans, gen_ai.* attrs | Custom JSON без OTel |
| E4-A2 | MCP tracing | CLIENT+SERVER spans для каждого MCP call | Client-only |
| E4-A3 | Cost observability | Metrics export, budget alerts 50/80/100%, VRAM pressure | Только token count |
| E4-A4 | Reliability loop | Production trace → auto-score → baseline update pipeline | Eval отделён от prod traces |
| E4-A5 | Health check + graceful degradation | gateway health + MCP health + fallback на secondary | Только gateway check |
| E4-A6 | RUNBOOK.md | ≥5 incidents, Symptom→IoC→Diagnosis→Action→Verification | <5, no IoC column |
| E4-A7 | SLI/SLO definition | 4 класса (latency/availability/quality/cost), числовые values | <4 classes |
| E4-A8 | THREAT_MODEL.md | OWASP ASI Top 10 mapping + IoC + mitigations | Generic, не ASI |

---

## 8. Модуль E5 — Capstone + Governance Integration

**Недели 13–14 | 10–16 часов**

### 8.1. Цели (revised)

- Интеграция всех артефактов E1–E4.
- Cold start test ≤30 минут на чистом Ubuntu + ваш gateway + ваши MCP-сервера.
- **Governance review:** шаблон соответствует 5 lab principles + новым принципам v2.0.
- **LAB_INTEGRATION.md финальная версия** — как шаблон вписан в 7 слоёв v1.17.
- ADR-017 (Capstone Decision): итоговое архитектурное решение о шаблоне как standard.

### 8.2. Deep Dive Topics (revised)

**DT-E5.1. Template Repository как операционный стандарт.** Не академическое упражнение. Это **продукт** с пользователями: вы через 6 месяцев, ваша команда, потенциально другие сотрудники холдинга. Требования: zero-ambiguity setup, composable (MCP-компоненты можно убрать), documented, governance-compliant.

**DT-E5.2. Cold Start Test в вашем контексте.** Критерий: clone → setup → run → test → eval → adversarial → build ≤ 30 минут на чистой Ubuntu (или в Docker контейнере) с доступом к вашему gateway. README содержит: Prerequisites (gateway URL + token), Quick Start (3–5 команд), Development Setup, Testing, Evaluation, Deployment.

**DT-E5.3. Governance integration.** Шаблон не создаёт новых governance принципов — он соответствует существующим. Проверка:
- Retention role-driven: у агента есть ли явная validated роль?
- Defaults=capability: default конфиги отражают ли максимальные возможности (context, max_steps)?
- No reserve for failed: как поведение при регрессии eval > 5%?
- Benchmark=deployment: adversarial suite покрывает deployment-specific свойства?
- Class as risk: какой архитектурный класс этого агента (ReAct, plan-and-execute, tool-calling), какие риски класса?

### 8.3. Control Questions (revised)

**CQ-E5.1.** Коллега из IT-команды холдинга получает шаблон. Он знает Python, но не знает ваш лабораторный стек. За 30 минут он должен: склонировать, поднять, прогнать eval. Какие 5 вещей в README критичны?

**CQ-E5.2.** Через 6 месяцев вы возвращаетесь. Eval дропнул с 94% до 78%, adversarial regression 2 кейса, RUNBOOK обновлялся 4 месяца назад. Что произошло на уровне процесса и какие 3 изменения в методике для предотвращения?

**CQ-E5.3.** Шаблон становится стандартом для 3 новых агентов в холдинге (HR, Customer Support, Finance). Какие 3 адаптации шаблона для каждой домена НЕ могут быть generic — требуют отдельного ADR?

### 8.4. Артефакты и критерии (revised)

| ID | Артефакт | ACCEPT | REJECT |
|----|----------|--------|--------|
| E5-A1 | Интегрированный репозиторий | Все E1–E4 артефакты, CI green, тесты pass | Broken |
| E5-A2 | README.md production-grade | Quick Start ≤5 команд, Prerequisites явные | Incomplete |
| E5-A3 | PROJECT_CHECKLIST.md | ≥25 пунктов, включая security+observability+governance | <25, без security/governance |
| E5-A4 | LAB_INTEGRATION.md (final) | Покрывает все 7 слоёв v1.17 + mapping в Enterprise | <7 слоёв, нет Enterprise mapping |
| E5-A5 | Cold Start Test отчёт | ≤30 мин на чистой Ubuntu + gateway | >30 мин |
| E5-A6 | CHANGELOG.md | Keep a Changelog format | Пустой |
| E5-A7 | ADR-017: Capstone Decision | В формате лаборатории, продолжает нумерацию | Generic или вне нумерации |
| E5-A8 | Governance Compliance Checklist | Маппинг на 5 lab principles | Не проверены |

---

## 9. Итоговый список артефактов (v2.0)

### 9.1. Код и инфраструктура (18)

| ID | Артефакт |
|----|----------|
| E1-A1 | Структура репозитория v2.0 (с guardrails/ + telemetry/) |
| E1-A2 | Минимальный агент через gateway + Intent Capsule |
| E1-A3 | Guardrails baseline |
| E1-A4 | Quality gate (+ bandit) |
| E2-A1 | Unit tests (≥15, coverage ≥80% включая guardrails) |
| E2-A2 | Integration tests |
| E2-A3 | LLM checks (faithfulness + groundedness) |
| E2-A4 | Adversarial suite (ASI01–10) |
| E2-A6 | Fixture recordings через gateway |
| E3-A1 | CI pipeline (8 stages) |
| E3-A2 | Gating config |
| E3-A3 | gateway /v1/orchestrate integration в CI |
| E3-A4 | cost_projection.py |
| E3-A5 | Dockerfile + compose + SBOM |
| E3-A6 | Makefile (расширенный) |
| E4-A1 | OTel instrumentation |
| E4-A2 | MCP tracing (client+server) |
| E4-A4 | Reliability loop pipeline |

### 9.2. Документация (12)

| ID | Документ |
|----|----------|
| E1-A5 | ARCHITECTURE.md + LAB_INTEGRATION.md |
| E1-A6 | ADR-015 (в формате лаборатории) |
| E2-A5 | EVAL_BASELINE.md (quality + adversarial) |
| E3-A7 | ADR-016: CI/CD Strategy |
| E4-A3 | Cost observability config |
| E4-A5 | Health check + graceful degradation |
| E4-A6 | RUNBOOK.md (Symptom→IoC→Action) |
| E4-A7 | SLI/SLO (4 класса) |
| E4-A8 | THREAT_MODEL.md (OWASP ASI) |
| E5-A2 | README.md |
| E5-A3 | PROJECT_CHECKLIST.md |
| E5-A7 | ADR-017: Capstone Decision |

### 9.3. Новый чеклист (v2.0) — Что должно быть в любом агентном проекте

**Repository & Code:**
- [ ] Структура v2.0 (+ guardrails/ + telemetry/)
- [ ] Gateway как primary LLM backend
- [ ] Intent Capsule в system prompt
- [ ] Промпты в файлах, версионированы
- [ ] Конфигурация YAML + Pydantic
- [ ] Секреты только через env vars
- [ ] Makefile с red-team, scan, eval

**Security (NEW):**
- [ ] Guardrails baseline (input san + intent val + output filter)
- [ ] OWASP ASI Top 10 mapping в THREAT_MODEL.md
- [ ] Adversarial suite ≥10 кейсов, 0% regression policy
- [ ] Tool allowlist в guardrails.yaml
- [ ] Approval flow для destructive actions
- [ ] Bandit + gitleaks в CI

**Testing:**
- [ ] Unit ≥80% coverage (включая guardrails)
- [ ] Integration с mock gateway + mock MCP
- [ ] LLM checks + **faithfulness + groundedness**
- [ ] LLM-judge = gemma4:31b локально
- [ ] Fixture recordings через gateway

**CI/CD:**
- [ ] 8 stages pipeline
- [ ] Hard-fail matrix: adversarial 0% regression
- [ ] CI использует gateway /v1/orchestrate
- [ ] SBOM generation
- [ ] cost_projection.py работает

**Observability (OTel-native):**
- [ ] GenAI Semantic Conventions (gen_ai.* spans)
- [ ] MCP instrumentation (client+server spans)
- [ ] Cost observability (4 пиллар)
- [ ] Reliability loop: prod traces → auto-score
- [ ] Budget alerts 50/80/100%

**Operations:**
- [ ] RUNBOOK ≥5 incidents с IoC-колонкой
- [ ] SLI/SLO по 4 классам
- [ ] ADR-015, ADR-016, ADR-017 в формате лаборатории
- [ ] LAB_INTEGRATION.md покрывает 7 слоёв
- [ ] Cold start ≤30 мин

**Governance:**
- [ ] Соответствие 5 lab principles (retention, defaults, no-reserve, benchmark=deployment, class-as-risk)
- [ ] Governance Compliance Checklist пройден

---

## 10. Таймлайн (без изменений от v1.0)

```
Нед  1–3  E1  Repo + Guardrails
Нед  4–6  E2  Eval + Adversarial
Нед  7–9  E3  CI/CD + Security Gates
Нед 10–12 E4  OTel Observability
Нед 13–14 E5  Capstone + Governance
```

**Буфер:** 5 ч/неделю → растягиваем до 16–17 недель. Качество > скорость.

---

## 11. Связь v2.0 с вашими существующими документами

| Ваш документ | Что он даёт v2.0 | Что v2.0 добавляет |
|--------------|------------------|---------------------|
| Target Architecture v1.17 | 7-слойная модель, 5 governance principles, 14 ADRs | ADR-015/016/017, OWASP ASI layer, OTel GenAI stack |
| Lab Passport v31.1 | Фактический стек, 10 models, 4 MCP servers | Agent-template как новый стандарт для будущих агентов |
| ADR-019 (retention) | Role-driven retention | Применение к агентам: role = validated deployment use case |
| ADR-020 (defaults=capability) | Integration layer standard | Применение к агентам: default max_steps, num_ctx |
| ADR-022 (benchmark=deployment) | IDE validation gate | Расширяем на agent evaluation: adversarial = deployment contract |
| ADR-023 (class as risk) | A3B MoE risk protocol | Расширяем на agent classes: ReAct / plan-execute / multi-agent |
| benchmark.py (7 scenarios) | Baseline для моделей | Расширяется до agent eval harness |
| gateway /v1/orchestrate | HTTP orchestration | Primary integration point для CI |
| Structured JSON logging | Текущий стандарт | Migration target: OTel GenAI semconv |

---

## 12. Открытые вопросы v2.0 (для трекинга)

| # | Вопрос | Статус |
|---|--------|--------|
| 1 | OTel GenAI Collector — local stack: Jaeger vs Tempo vs Phoenix | [U] Решить в E4 |
| 2 | NeMo Guardrails vs Guardrails.ai vs кастомные — для guardrails/ | [U] Решить в E1 |
| 3 | Faithfulness metric: DeepEval vs Ragas vs custom на gemma4:31b | [U] Решить в E2 |
| 4 | Intent Capsule: signing algorithm (HMAC vs ed25519) | [U] Решить в E1 |
| 5 | Adversarial dataset: статичный или генерируемый через red-team LLM | [U] Решить в E2 |
| 6 | cost_projection.py: actualization price cards — manual или auto | [U] Решить в E3 |
| 7 | Reliability loop: Langfuse self-hosted vs Phoenix vs кастомная | [U] Решить в E4 |

---

## 13. Журнал ревизий

| Версия | Дата | Изменения |
|--------|------|-----------|
| 1.0 | 2026-03-08 | Первая редакция. Generic agent engineering methodology. |
| **2.0** | **2026-04-17** | **Ревизия по двум направлениям: (a) интеграция с вашей лабораторией v31.1 + target architecture v1.17 — agent-template теперь расширяет, а не дублирует ваш стек; (b) актуализация по трендам Q1 2026: OpenTelemetry GenAI Semantic Conventions как основа observability, OWASP Top 10 for Agentic Applications (ASI) 2026 как security baseline, Evaluation=Observability reliability loop, LLM-as-judge на локальной gemma4:31b. Добавлены: guardrails/ и telemetry/ как первоклассные слои, adversarial test layer, cost projection local→Enterprise, ADR в формате лаборатории, LAB_INTEGRATION.md. Артефактов: 25→30. Новые сквозные потоки: Security, Lab Integration, OTel Migration.** |

---

*Методика v2.0 действует с 2026-04-17. Любое расхождение с существующими артефактами v1.0 — tech debt, оформляется явно в TIMELINE.md.*
