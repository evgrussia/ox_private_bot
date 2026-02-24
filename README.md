# OX Private Bot

Telegram-бот и веб-платформа для управления подпиской и доступом в закрытый клуб.

Автоматизированная воронка: **анкетирование → модерация → оплата → выдача доступа**.

## Ключевые возможности

- **Настраиваемая анкета** — конструктор вопросов через веб-панель
- **Ручная модерация** — одобрение/отклонение заявок администраторами (SLA 24ч)
- **Криптоплатежи USDT** — собственный мониторинг блокчейнов TRON (TRC20) и TON
- **СБП через YooKassa** — фиатные платежи для российской аудитории
- **Инвайт-ссылки** — одноразовые, TTL 24ч, автогенерация для канала и чата
- **Управление подписками** — 3 тарифа ($650 / $1,000 / $1,500), авто-уведомления, продление, Lifetime-статус
- **Веб-панель администратора** — дашборд, аналитика воронки (13 событий), финансы, экспорт CSV/Excel
- **9 состояний пользователя** — `new → applied → approved → rejected → paid → active → expired → lifetime → banned`

## Tech Stack

| Компонент | Технология |
|-----------|------------|
| Telegram Bot | Python + aiogram 3.x |
| Backend API | Django 5 + DRF |
| Frontend (Admin Panel + Webapp) | React 18 + Vite |
| База данных | PostgreSQL |
| Криптоплатежи | TRON API (TRC20), TON API |
| Фиатные платежи | YooKassa (СБП) |
| Инфраструктура | Docker, Nginx |

## Целевая аудитория

| Персона | Описание |
|---------|----------|
| **Администратор** (Алексей) | Владелец закрытого клуба, 28-45 лет. Модерирует заявки, следит за метриками |
| **Претендент** (Мария) | Потенциальный участник, ~1000/мес. Подаёт заявку, оплачивает, получает доступ |
| **Участник** (Дмитрий) | Действующий подписчик. Продлевает подписку, получает инвайт-ссылки |

## Масштаб

~1000 заявок/месяц. Конверсия воронки (заявка → оплата) ≥ 30%. Время от оплаты до доступа < 5 мин (крипто), < 1 мин (СБП).

---

## Структура проекта

```
ox_private_bot/
├── context/                        # Состояние проекта
│   ├── project-brief.yaml          # Описание проекта
│   ├── checkpoints/                # Чекпоинты фаз
│   ├── summaries/                  # Резюме фаз
│   └── archive/                    # Архив документов
├── docs/                           # Документация продукта
│   ├── discovery/                  # Фаза Discovery (9 документов)
│   ├── design/                     # Фаза Design (11 документов)
│   └── figma-make-prompts.md       # Промпты для Figma Make (30 экранов)
└── .claude/                        # Мультиагентная система
    ├── CLAUDE.md                   # Точка входа
    ├── agents/                     # 19 специализированных агентов
    ├── commands/                   # 6 команд системы
    ├── skills/                     # 12 навыков
    └── rules/                      # 5 правил системы
```

---

## Документация

### Фаза Discovery (Исследование)

Завершена 24.02.2026. Агенты: Product, Research, Analytics.

| Документ | Описание |
|----------|----------|
| [Vision Document](docs/discovery/vision.md) | Описание проблемы, ценностное предложение, 3 персоны, KPI, 9 ключевых модулей, 7 конкурентных преимуществ |
| [PRD](docs/discovery/prd.md) | 19 функциональных требований (P0: 10, P1: 5, P2: 4), NFR, 10 рисков, таймлайн |
| [User Stories](docs/discovery/user-stories.md) | 22 User Stories (P0: 10, P1: 7, P2: 5) с Given-When-Then acceptance criteria |
| [Roadmap](docs/discovery/roadmap.md) | 3 Milestone: MVP (6-8 нед), V1.0 (4-6 нед), V1.x (по запросу) |
| [Competitive Analysis](docs/discovery/competitive-analysis.md) | 5 прямых конкурентов (InviteMember, Tribute, Paywall Bot, Group Help Bot, кастом), 3 косвенных |
| [Technology Research](docs/discovery/technology-research.md) | TRON мониторинг (TronGrid API, polling 10-15с), TON (tonapi.io SSE, ~5с), YooKassa СБП (0.4-0.7%) |
| [Metrics Framework](docs/discovery/metrics-framework.md) | NSM: MRR $15K target, AARRR фреймворк, primary/secondary метрики |
| [Tracking Plan](docs/discovery/tracking-plan.md) | 22 события, 14 user properties, визуализация воронки (1000→169 = 16.9% e2e) |
| [KPI Dashboard](docs/discovery/kpi-dashboard.md) | 5 экранов дашборда, 16 API endpoint, 10 правил алертов, React component tree |

### Фаза Design (Дизайн)

Завершена 24.02.2026. Агенты: UX, UI, Content.

#### UX Design

| Документ | Описание |
|----------|----------|
| [User Flows](docs/design/user-flows.md) | 10 Mermaid-диаграмм: полная воронка, анкета, крипто-оплата, СБП, инвайты, продление, модерация, навигация, блокчейн-мониторинг, lifecycle подписки |
| [Information Architecture](docs/design/information-architecture.md) | FSM бота (16 состояний), карта Admin Panel (15 страниц), sidebar навигация, система лейблов |
| [Wireframes](docs/design/wireframes.md) | 8 ASCII wireframes Admin Panel (Dashboard, Applications, Users, Funnel, Revenue, Settings) + 7 Telegram Bot mockups |
| [Interaction Patterns](docs/design/interaction-patterns.md) | 6 Bot patterns + 7 Admin patterns + 5 общих + micro-interactions |

#### UI Design

| Документ | Описание |
|----------|----------|
| [Design Foundations](docs/design/design-foundations.md) | Цвета (brand `#0F1629` + gold `#D4A853`, 9 state-цветов), типографика Inter, spacing 4px, shadows, grid 12 колонок, breakpoints |
| [Design Tokens](docs/design/design-tokens.md) | ~170 CSS Custom Properties + полный Tailwind config + кастомный badge plugin |
| [Component Library](docs/design/component-library.md) | 25+ компонентов с TypeScript Props, states, variants, a11y: Button (6 вариантов), Input, Select, Table, Badge, Cards, Sidebar, Modal, Toast и др. |
| [Responsive Guidelines](docs/design/responsive-guidelines.md) | 5 breakpoints (640-1536px), адаптация sidebar, WCAG 2.1 AA, Telegram formatting |

#### Content Design

| Документ | Описание |
|----------|----------|
| [Voice & Tone](docs/design/voice-and-tone.md) | Brand personality: цифровой консьерж. 12 тональных вариаций. Обращение на «вы» (маленькая буква) |
| [Content Guidelines](docs/design/content-guidelines.md) | 5 принципов, стайл-гайд, глоссарий (20 терминов), гайд по эмодзи, запрещённые паттерны |
| [UX Copy Patterns](docs/design/ux-copy-patterns.md) | 100+ готовых текстов: 34 сообщения бота (вся воронка), 8 empty states, 7 модалок, 17 тостов, 8 уведомлений в админ-канал с HTML-разметкой и переменными |

### Figma Make Промпты

| Документ | Описание |
|----------|----------|
| [Figma Make Prompts](docs/figma-make-prompts.md) | 30 промптов для генерации дизайна: дизайн-система, лендинг (5 секций), авторизация, webapp участника (5 экранов), admin panel (11 экранов), Telegram mockups, future-фичи (4 экрана), мобильная адаптация |

---

## Состояние проекта

### Чекпоинты

| Чекпоинт | Фаза | Статус | Дата |
|----------|------|--------|------|
| [CP-000](context/checkpoints/CP-000-intake-2026-02-24.yaml) | Intake | Completed | 2026-02-24 |
| [CP-002](context/checkpoints/CP-002-design-2026-02-24.yaml) | Design | Completed | 2026-02-24 |

### Принятые решения

| ID | Решение | Обоснование |
|----|---------|-------------|
| DEC-001 | aiogram 3.x + Django 5 + DRF + React 18 + Vite + PostgreSQL + Docker | Современный стек, Python-экосистема для бота и бекенда |
| DEC-002 | Проект строится с нуля (без Starter Template) | STARTER-TEMPLATE.md отсутствует |
| DEC-003 | Премиальная палитра: тёмно-синий `#0F1629` + золотой `#D4A853` | Соответствует сегменту $650-$1500 и позиционированию закрытого клуба |
| DEC-004 | Inter (sans) + JetBrains Mono (mono), Tailwind CSS + CSS Custom Properties | Современные шрифты, utility-first подход |
| DEC-005 | Обращение на «вы» (маленькая буква), тон — цифровой консьерж | Уважительно без официоза, премиум-сегмент |
| DEC-006 | 16 FSM states для бота, sidebar navigation для Admin Panel | Покрывает все user states; sidebar — стандарт admin-панелей |

### Текущая фаза

**Design завершён.** Следующие шаги:

1. Architecture — System Design, ADRs, Tech Stack
2. Data — Domain Model, ER-диаграммы, API Contracts
3. Security — Threat Model, Requirements

---

## Мультиагентная система

Проект управляется мультиагентной системой Claude Code с 19 специализированными агентами.

### Агенты

| Фаза | Агенты |
|------|--------|
| Координация | Orchestrator |
| Discovery | Product, Research, Analytics, Business-Analyst |
| Design | UX, UI, Content |
| Architecture | Architect, Data, Security |
| Development | Dev, AI-Agents, Coder |
| Quality | QA, Review |
| Operations | DevOps, SRE |
| Marketing | Marketing |

### Команды

```
/start-project <идея>    — инициализация нового проекта
/status                  — текущее состояние проекта
/route <agent> <task>    — выполнить задачу как конкретный агент
/checkpoint              — создать чекпоинт
/summary                 — сжатое резюме
/deploy-vps              — деплой на VPS через SSH
```

---

## Roadmap

### MVP (6-8 недель)
- Core Bot Flow: /start → анкета → модерация → выбор тарифа
- Платежи: USDT TRC20/TON мониторинг + YooKassa СБП
- Доступ: генерация одноразовых инвайт-ссылок
- Базовая Admin Panel: авторизация, дашборд, заявки, пользователи

### V1.0 (4-6 недель после MVP)
- Воронка конверсии (13 событий) + финансовая аналитика
- Настраиваемая анкета через веб-панель
- Авто-уведомления об истечении + продление подписки
- Lifetime/бан + экспорт CSV/Excel + расширенные фильтры

### V1.x (по запросу)
- Банковские карты (Visa/Mastercard, Apple Pay, Google Pay)
- Реферальная система
- Автоматический Lifetime по правилам + A/B тесты воронки
- Мультиязычность, мультиклуб (SaaS), CRM-интеграция

---

*OX Private Bot | 2026*
