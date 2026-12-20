[![Aurora · Dev & R&D](assets/aurora_banner.png)](https://t.me/aurora_devbot)

### Hi! 👋 I'm stopcrim007-dot

**[English](#user-content-hi--im-stopcrim007-dot)** · **[Русский](#user-content-привет--я--stopcrim007-dot)**

**Systems & AI Infrastructure Engineer** focused on local LLM inference on non-standard hardware, Linux automation, and resilient self-hosted networking.

I build production-tested tools and runbooks using **AI-assisted engineering**: I design the system architecture, define strict invariants, verify hypotheses on real hardware under load, and orchestrate AI agents (Gemini, Hermes Agent) to ship clean, tested code.

---

#### 🚀 Key Areas & Featured Work

- **Local AI on Legacy AMD Hardware (`gfx906` / Vega 20)** — compiling inference engines from source (`Strata`, `ROCm 6.0.2` via `Distrobox`), writing C++/HIP compatibility patches, and running **Qwen4-35B-A3B** with native MTP and GPU vision — 100% resident in 32 GB HBM2, **256K context** on UD-Q3_K_XL (wave64 `R=2` C++/HIP patches). Alternative high-speed stack: **Ruby 2.1.3** (`ROCm 7.14` + updated MTP-1207 head) — **137–148 tok/s** decode (UD-Q4_K_XL), up to **315K–635K context** in pure HBM2 and **1M context** with KV-offload to RAM (`G9_KV_HOST=1`).
- **Resilient Network Infrastructure** — idempotent, one-command deployment scripts for multi-stack self-hosted gateways (`Xray VLESS + REALITY`, `Hysteria 2`, `Cloudflare Tunnel` failover) with zero-lockout firewall automation.
- **High-Efficiency Web Monitoring & Data Acquisition** — async Python (`FastAPI`, `SQLite WAL`, `Playwright`) + `Next.js PWA` services with anti-bot/PoW handling, stream-cut traffic optimization, and direct Web Push delivery.
- **Production Telegram Gateways & Live Node Telemetry ([Aurora · Dev & R&D](https://t.me/aurora_devbot))** — single-loop async Python 3.12 (`aiogram 3`, `aiohttp`, `SQLite WAL`, `pydantic v2`) B2B gateway with hardened `systemd` sandboxing (`MemoryMax=160M`), SSH-tunneled GPU station heartbeats (`rocm-smi` / Strata health), and 122 `pytest` + strict `mypy` checks. Open-source template: [aurora-gateway-oss](https://github.com/stopcrim007-dot/aurora-gateway-oss).

#### 🤝 Open-Source Contributions & Upstream Impact

- **[Strata Manager — Official Community Device Guide (PR #279)](https://github.com/hongfaqiu/strata-manager/pull/279):** Authored the reference bilingual runbook ([EN](https://strata-manager.cosfoc.com/docs/community-gfx906.en) / [ZH](https://strata-manager.cosfoc.com/docs/community-gfx906)) for running **Qwen4-35B-A3B** (Native MTP + GPU Vision) on dual **AMD Instinct MI50 (gfx906)** accelerators.
- **Product & Runtime Improvements ([PR #282](https://github.com/hongfaqiu/strata-manager/pull/282), [PR #283](https://github.com/hongfaqiu/strata-manager/pull/283)):** Localized 8 runtime/wrapper edge cases during 150-cycle benchmarking, directly driving upstream UI fixes for Qwen4 drafting controls and low-bit quantization catalog support (`IQ2_S` / `IQ3_XXS`).
- **Technical Writing & Reproducible Benchmarks (Habr):** Published a two-part engineering series on local LLM inference on dual **AMD Instinct MI50 (gfx906)** — [Part 1 (Strata, ROCm 6.0.2, 131K context)](https://habr.com/ru/articles/1118624/) (21K+ views) and [Part 2 (wave64 R=2 tuning, 256K HBM2, Ruby 2.1.3 @ 137–148 tok/s, 1M context)](https://habr.com/ru/articles/1122692/) — backed by open benchmark harnesses and raw logs.
- **Open Reproducible Benchmark Matrix:** published `bench-gfx906-matrix.py` — cold measurements (`cached_tokens == 0`), P50/P95 over 5 runs, `rocm-smi` power profiling — for head-to-head engine comparison (**Strata** vs **Ruby 2.1.3**) on `gfx906`.

#### 🛠 Primary Lab & Stack

- **Hardware:** Dual AMD Radeon Pro VII / Instinct MI50 (`gfx906`, 32 GB HBM2), 64 GB RAM
- **OS & Containers:** Ubuntu 26.04 LTS, Debian VPS, Podman, Distrobox (`ROCm 6.0.2` / `7.14`)
- **Inference & Agents:** Strata (custom HIP build, wave64 `R=2`), Ruby 2.1.3 (`ruby-gfx906`), Strata Manager, Hermes Agent / Desktop
- **Backend & Network:** Python 3.12 (`aiogram 3`, `aiohttp`, `FastAPI`, `SQLite WAL`, `pydantic v2`), `systemd` hardening, Bash, Caddy, Xray, Hysteria 2

---

### Привет! 👋 Я — stopcrim007-dot

**Инженер по AI-инфраструктуре и системной автоматизации.** Занимаюсь запуском локальных нейросетей на нестандартном «железе», тонкой настройкой Linux и построением отказоустойчивых self-hosted сервисов.

Все решения здесь созданы в парадигме **AI-assisted engineering**: я проектирую архитектуру, задаю жёсткие инварианты и ограничения, проверяю гипотезы на реальном оборудовании под нагрузкой и управляю разработкой через ИИ-агентов (Gemini, Hermes Agent).

#### 🚀 Основные направления

- **Локальный ИИ на картах AMD (`gfx906` / Vega 20)** — сборка движков инференса из исходников (`Strata`, `ROCm 6.0.2` в `Distrobox`), C++/HIP-патчи совместимости и запуск **Qwen4-35B-A3B** с нативным MTP и GPU-зрением — 100% экспертов в 32 ГБ HBM2, **контекст 256K** на UD-Q3_K_XL (C++/HIP-патчи wave64 `R=2`). Альтернативный высокоскоростной стек: **Ruby 2.1.3** (`ROCm 7.14` + обновлённая голова MTP-1207) — **137–148 tok/s** decode (UD-Q4_K_XL), до **315K–635K контекста** в чистом HBM2 и **1M контекста** с KV-оффлоадом в RAM (`G9_KV_HOST=1`).
- **Отказоустойчивая сетевая инфраструктура** — идемпотентные one-command скрипты для развёртывания многоконтурных шлюзов (`Xray VLESS + REALITY`, `Hysteria 2`, резервный канал через `Cloudflare Tunnel`) с безопасной настройкой UFW.
- **Парсинг и системы мгновенного мониторинга** — асинхронные сервисы (`FastAPI`, `SQLite WAL`, `Playwright`, `Next.js PWA`) с обходом антиботов/PoW, экономией прокси-трафика и нативными Web Push уведомлениями.
- **Продакшн Telegram-шлюзы и живая телеметрия GPU-ноды ([Aurora · Dev & R&D](https://t.me/aurora_devbot))** — однопроцессный асинхронный B2B-шлюз на Python 3.12 (`aiogram 3`, `aiohttp`, `SQLite WAL`, `pydantic v2`) с жёсткой `systemd`-изоляцией (`MemoryMax=160M`), приёмом heartbeat-телеметрии с GPU-станции через SSH-туннель и покрытием в 122 теста (`pytest` + strict `mypy`). Открытый шаблон: [aurora-gateway-oss](https://github.com/stopcrim007-dot/aurora-gateway-oss).

#### 🤝 Вклад в Open-Source и влияние на продукты

- **[Strata Manager — Официальный гайд сообщества (PR #279)](https://github.com/hongfaqiu/strata-manager/pull/279):** Автор эталонного двуязычного руководства ([EN](https://strata-manager.cosfoc.com/docs/community-gfx906.en) / [ZH](https://strata-manager.cosfoc.com/docs/community-gfx906)) по запуску **Qwen4-35B-A3B** (Native MTP + GPU Vision) на связке из двух ускорителей **AMD Instinct MI50 (gfx906)**.
- **Улучшения кодовой базы ([PR #282](https://github.com/hongfaqiu/strata-manager/pull/282), [PR #283](https://github.com/hongfaqiu/strata-manager/pull/283)):** По итогам бенчмаркинга (150 циклов генерации) локализовал 8 ограничений рантайма и обвязки, что легло в основу обновлений UI для управления спекулятивным декодированием Qwen4 и поддержки низкобитных квантований (`IQ2_S` / `IQ3_XXS`).
- **Технические публикации и воспроизводимые бенчмарки (Хабр):** Автор цикла статей о локальном инференсе LLM на двух **AMD Instinct MI50 (gfx906)** — [Часть 1 (Strata, ROCm 6.0.2, контекст 131K)](https://habr.com/ru/articles/1118624/) (21K+ просмотров) и [Часть 2 (тюнинг wave64 R=2, 256K в HBM2, Ruby 2.1.3 @ 137–148 ток/с, контекст 1M)](https://habr.com/ru/articles/1122692/) — с открытым кодом замеров и сырыми логами.
- **Открытая воспроизводимая матрица бенчмарков:** опубликован `bench-gfx906-matrix.py` — холодные замеры (`cached_tokens == 0`), P50/P95 по 5 прогонам, энергопрофиль `rocm-smi` — для прямого сравнения движков (**Strata** и **Ruby 2.1.3**) на `gfx906`.

---

#### 📬 Contacts for R&D & Infrastructure / Контакты для R&D и инфраструктуры

[![Telegram](https://img.shields.io/badge/Telegram-%40aurora_devbot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/aurora_devbot)
[![Email](https://img.shields.io/badge/Email-info%40radarlot.ru-EA4335?style=for-the-badge)](mailto:info@radarlot.ru)

*Check live telemetry (temperatures, HBM2, tok/s) of my dual-MI50 GPU station or submit an R&D / infrastructure inquiry via [@aurora_devbot](https://t.me/aurora_devbot).*

*Посмотреть живую телеметрию (температуры, HBM2, tok/s) моей GPU-станции на двух MI50 или оставить заявку на R&D и разработку можно через [@aurora_devbot](https://t.me/aurora_devbot).*
