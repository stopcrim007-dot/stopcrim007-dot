[![Aurora · Dev & R&D](assets/aurora_banner.png)](https://t.me/aurora_devbot)

### Hi! 👋 I'm stopcrim007-dot

**[English](#user-content-hi--im-stopcrim007-dot)** · **[Русский](#user-content-привет--я--stopcrim007-dot)**

**Systems & AI Infrastructure Engineer** focused on local LLM inference on non-standard hardware, Linux automation, and resilient self-hosted networking.

I build production-tested tools and runbooks using **AI-assisted engineering**: I design the system architecture, define strict invariants, verify hypotheses on real hardware under load, and orchestrate AI agents (Gemini, Hermes Agent) to ship clean, tested code.

---

#### 🚀 Key Areas & Featured Work

- **Local AI on Legacy AMD Hardware (`gfx906` / Vega 20)** — compiling inference engines from source (`Strata`, `ROCm 6.0.2` via `Distrobox`), writing C++/HIP compatibility patches, and running **Qwen4-35B-A3B** (100% resident in 32 GB HBM2, **63–85 tok/s** decode, 131K context) with native MTP and GPU vision.
- **Resilient Network Infrastructure** — idempotent, one-command deployment scripts for multi-stack self-hosted gateways (`Xray VLESS + REALITY`, `Hysteria 2`, `Cloudflare Tunnel` failover) with zero-lockout firewall automation.
- **High-Efficiency Web Monitoring & Data Acquisition** — async Python (`FastAPI`, `SQLite WAL`, `Playwright`) + `Next.js PWA` services with anti-bot/PoW handling, stream-cut traffic optimization, and direct Web Push delivery.

#### 🛠 Primary Lab & Stack

- **Hardware:** Dual AMD Radeon Pro VII / Instinct MI50 (`gfx906`, 32 GB HBM2), 64 GB RAM
- **OS & Containers:** Ubuntu 26.04 LTS, Debian VPS, Podman, Distrobox (`ROCm 6.0.2`)
- **Inference & Agents:** Strata (custom HIP build), Strata Manager, Hermes Agent / Desktop
- **Backend & Network:** Python (`FastAPI`, `asyncio`, `SQLite`), Bash, Caddy, Xray, Hysteria 2

---

### Привет! 👋 Я — stopcrim007-dot

**Инженер по AI-инфраструктуре и системной автоматизации.** Занимаюсь запуском локальных нейросетей на нестандартном «железе», тонкой настройкой Linux и построением отказоустойчивых self-hosted сервисов.

Все решения здесь созданы в парадигме **AI-assisted engineering**: я проектирую архитектуру, задаю жёсткие инварианты и ограничения, проверяю гипотезы на реальном оборудовании под нагрузкой и управляю разработкой через ИИ-агентов (Gemini, Hermes Agent).

#### 🚀 Основные направления

- **Локальный ИИ на картах AMD (`gfx906` / Vega 20)** — сборка движков инференса из исходников (`Strata`, `ROCm 6.0.2` в `Distrobox`), C++/HIP-патчи совместимости и запуск **Qwen4-35B-A3B** (100% экспертов в 32 ГБ HBM2, **63–85 tok/s**, контекст 131K) с нативным MTP и GPU-зрением.
- **Отказоустойчивая сетевая инфраструктура** — идемпотентные one-command скрипты для развёртывания многоконтурных шлюзов (`Xray VLESS + REALITY`, `Hysteria 2`, резервный канал через `Cloudflare Tunnel`) с безопасной настройкой UFW.
- **Парсинг и системы мгновенного мониторинга** — асинхронные сервисы (`FastAPI`, `SQLite WAL`, `Playwright`, `Next.js PWA`) с обходом антиботов/PoW, экономией прокси-трафика и нативными Web Push уведомлениями.

---

#### 📬 Contacts for R&D & Infrastructure / Контакты для R&D и инфраструктуры

[![Telegram](https://img.shields.io/badge/Telegram-%40aurora_devbot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/aurora_devbot)
[![Email](https://img.shields.io/badge/Email-info%40radarlot.ru-EA4335?style=for-the-badge)](mailto:info@radarlot.ru)

*Open to interesting R&D projects, local LLM deployments, and infrastructure automation. Feel free to star ⭐ a repo or open an Issue!*
