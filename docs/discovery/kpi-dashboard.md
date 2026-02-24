---
title: "KPI Dashboard — OX Private Bot"
created_by: "Analytics Agent"
created_at: "2026-02-24"
version: "1.0"
---

# KPI Dashboard — OX Private Bot

## Обзор

Дашборд реализуется в Admin Panel (React 18) и отображает ключевые метрики продукта. Данные берутся из PostgreSQL через Django DRF API endpoints.

### Структура дашборда

| Раздел | Назначение | Обновление |
|--------|-----------|------------|
| Overview | Ключевые карточки, здоровье | Real-time (WebSocket / polling 30с) |
| Funnel | Воронка конверсии | Каждые 5 минут |
| Revenue | Финансовая аналитика | Каждые 5 минут |
| Applications | Статистика заявок | Каждые 5 минут |
| Subscriptions | Управление подписками | Каждые 5 минут |
| Alerts | Уведомления и пороги | Real-time |

---

## 1. Overview (Главный экран)

### 1.1 Ключевые карточки (KPI Cards)

Четыре основные карточки в верхней части дашборда.

#### Card 1: Active Members

```yaml
Название: "Активные участники"
Значение: COUNT(users WHERE status IN ('active', 'lifetime'))
Подзначение: "+{new_this_month} за этот месяц"
Trend: Сравнение с предыдущим месяцем (стрелка вверх/вниз + %)
Цвет:
  - Зелёный: рост >5%
  - Серый: -5% ... +5%
  - Красный: падение >5%
```

#### Card 2: MRR

```yaml
Название: "MRR"
Значение: SUM(subscription_price_usd / subscription_months) для active
Подзначение: "Net: +${net_mrr_change} ({net_mrr_change_pct}%)"
Trend: Сравнение с предыдущим месяцем
Формат: "$XX,XXX"
Цвет:
  - Зелёный: net MRR growth >0
  - Красный: net MRR growth <0
```

#### Card 3: Pending Applications

```yaml
Название: "Ожидают рассмотрения"
Значение: COUNT(applications WHERE status = 'pending')
Подзначение: "Oldest: {hours}ч назад"
Цвет:
  - Зелёный: 0-10 pending
  - Жёлтый: 11-30 pending
  - Красный: >30 pending ИЛИ oldest >12ч
```

#### Card 4: Today's Revenue

```yaml
Название: "Доход сегодня"
Значение: SUM(payment_amount_usd WHERE confirmed_at = today)
Подзначение: "{count} платежей"
Trend: Сравнение с тем же днём недели на прошлой неделе
Формат: "$X,XXX"
```

### 1.2 Mini-Charts (под карточками)

#### Chart A: Members Trend (7 дней)

```yaml
Тип: Sparkline / Area chart
Данные: Active Members за последние 7 дней (daily)
Ось X: Дни
Ось Y: Количество
```

#### Chart B: Revenue Trend (30 дней)

```yaml
Тип: Bar chart (mini)
Данные: Daily revenue за последние 30 дней
Ось X: Дни
Ось Y: USD
```

#### Chart C: Conversion Rate Trend (30 дней)

```yaml
Тип: Line chart (mini)
Данные: Weekly end-to-end conversion rate
Ось X: Недели
Ось Y: %
```

### 1.3 Recent Activity Feed

```yaml
Тип: Лента последних событий (10-15 записей)
Обновление: Real-time
Показывать:
  - "Новая заявка от @username" (application_submitted)
  - "Заявка @username одобрена" (application_approved)
  - "Оплата $1,000 от @username (TRC20)" (payment_confirmed)
  - "@username вступил в клуб" (invite_link_used)
  - "Подписка @username истекла" (subscription_expired)
  - "@username продлил подписку (12m)" (subscription_renewed)
```

---

## 2. Funnel (Воронка конверсии)

### 2.1 Визуализация воронки

```yaml
Тип: Horizontal funnel chart (stepped bar chart)
Период: Фильтр (7 дней / 30 дней / 90 дней / всё время)
```

**Шаги воронки:**

| Шаг | Label | Значение | Conversion | Drop-off |
|-----|-------|----------|------------|----------|
| 1 | Bot Started | COUNT(bot_started) | 100% | — |
| 2 | Application Started | COUNT(application_started) | step2/step1 | 1-conv |
| 3 | Application Submitted | COUNT(application_submitted) | step3/step2 | 1-conv |
| 4 | Application Approved | COUNT(application_approved) | step4/step3* | 1-conv |
| 5 | Plan Selected | COUNT(payment_plan_selected) | step5/step4 | 1-conv |
| 6 | Method Selected | COUNT(payment_method_selected) | step6/step5 | 1-conv |
| 7 | Payment Initiated | COUNT(payment_initiated) | step7/step6 | 1-conv |
| 8 | Payment Confirmed | COUNT(payment_confirmed) | step8/step7 | 1-conv |
| 9 | Invite Generated | COUNT(invite_link_generated) | step9/step8 | 1-conv |
| 10 | Invite Used | COUNT(invite_link_used) | step10/step9 | 1-conv |

*Примечание: step4/step3 = approved / (approved + rejected), не от submitted (т.к. часть ещё pending)

**Отображение:**
- Каждый шаг: бар с абсолютным числом + % от предыдущего шага
- Цвет конверсии: зелёный >target, жёлтый -10% от target, красный <-10% от target
- Возможность кликнуть на шаг для drill-down

### 2.2 Conversion Over Time

```yaml
Тип: Multi-line chart
Линии: Conversion rate каждого шага за время
Ось X: Дни / недели
Ось Y: Процент конверсии
Фильтр: Выбор шагов для отображения
```

### 2.3 Funnel by Source

```yaml
Тип: Stacked bar chart или таблица
Данные: Воронка конверсии в разрезе utm_source
Цель: Определить наиболее эффективный канал привлечения
Колонки:
  | Source | Bot Starts | App Submitted | Approved | Paid | Conv. % |
```

### 2.4 Drop-off Analysis

```yaml
Тип: Таблица с подсказками
Данные: Для каждого шага — количество ушедших и возможные причины
Показывать:
  - Шаг с максимальным drop-off (выделение)
  - Средний drop-off по шагам
  - Тренд drop-off за 30 дней
```

---

## 3. Revenue (Финансовая аналитика)

### 3.1 Revenue Overview

```yaml
Карточки:
  - Total Revenue (all time): SUM(all confirmed payments)
  - MRR: текущий
  - ARR (projected): MRR x 12
  - ARPU (monthly): MRR / active_members
  - LTV (estimated): ARPU x avg_lifetime_months
```

### 3.2 Revenue by Period

```yaml
Тип: Bar chart
Ось X: Месяцы (или недели/дни — по фильтру)
Ось Y: USD
Bars: Stacked по тарифам (3m / 6m / 12m), разные цвета
Линия: Cumulative revenue (secondary axis)
Фильтр: Период (30д / 90д / 1 год / всё время)
```

### 3.3 Revenue by Plan

```yaml
Тип: Donut / Pie chart + таблица
Данные:
  | Plan | Payments | Revenue | % Revenue | Avg Revenue/User |
  |------|----------|---------|-----------|-----------------|
  | 3m   | 45       | $29,250 | 42%       | $650            |
  | 6m   | 30       | $30,000 | 43%       | $1,000          |
  | 12m  | 7        | $10,500 | 15%       | $1,500          |
```

### 3.4 Revenue by Payment Method

```yaml
Тип: Donut / Pie chart + таблица
Данные:
  | Method | Payments | Revenue | % Revenue | Success Rate |
  |--------|----------|---------|-----------|-------------|
  | TRC20  | 40       | $35,000 | 50%       | 87%         |
  | TON    | 25       | $22,000 | 32%       | 85%         |
  | SBP    | 17       | $12,750 | 18%       | 92%         |
```

### 3.5 MRR Waterfall

```yaml
Тип: Waterfall chart (ежемесячный)
Компоненты:
  - MRR (начало месяца) [серый]
  + New MRR (новые подписчики) [зелёный]
  + Expansion MRR (upgrade тарифа) [тёмно-зелёный]
  - Contraction MRR (downgrade тарифа) [оранжевый]
  - Churned MRR (не продлили) [красный]
  = MRR (конец месяца) [серый]
```

### 3.6 Payment Failures

```yaml
Тип: Таблица + trend line
Данные:
  | Method | Initiated | Confirmed | Failed | Failure Rate | Top Reason |
  |--------|-----------|-----------|--------|-------------|------------|
  | TRC20  | 46        | 40        | 6      | 13%         | timeout    |
  | TON    | 29        | 25        | 4      | 14%         | timeout    |
  | SBP    | 18        | 17        | 1      | 6%          | cancelled  |

Breakdown по failure_reason:
  - timeout: XX%
  - insufficient_amount: XX%
  - cancelled: XX%
  - network_error: XX%
  - yookassa_error: XX%
```

---

## 4. Applications (Заявки)

### 4.1 Application Stats Cards

```yaml
Card 1: "Всего заявок (месяц)"
  Значение: COUNT(application_submitted) за текущий месяц
  Trend: vs предыдущий месяц

Card 2: "Pending"
  Значение: COUNT(status = 'pending')
  Цвет: зелёный <10, жёлтый 10-30, красный >30

Card 3: "Approval Rate"
  Значение: approved / (approved + rejected) за 30 дней
  Target: 50-70%, зелёный если в диапазоне

Card 4: "Avg. Review Time"
  Значение: AVG(reviewed_at - submitted_at) за 30 дней
  Формат: "Xч Yм"
  Цвет: зелёный <6ч, жёлтый 6-12ч, красный >12ч
```

### 4.2 Applications Over Time

```yaml
Тип: Stacked area chart
Ось X: Дни
Стеки:
  - Submitted (голубой)
  - Approved (зелёный)
  - Rejected (красный)
  - Pending (жёлтый)
```

### 4.3 Review Time Distribution

```yaml
Тип: Histogram
Ось X: Время рассмотрения (бакеты: 0-1ч, 1-3ч, 3-6ч, 6-12ч, 12-24ч, >24ч)
Ось Y: Количество заявок
Вертикальная линия: SLA = 24ч
Вторая линия: Median review time
```

### 4.4 Application Queue (таблица)

```yaml
Тип: Sortable table (только pending)
Колонки:
  | # | Username | Submitted | Waiting | Questions Answered | Actions |
  |---|----------|-----------|---------|-------------------|---------|
  | 1 | @user1   | 2ч назад  | 2ч      | 5/5               | [View] [Approve] [Reject] |
  | 2 | @user2   | 5ч назад  | 5ч      | 4/5               | [View] [Approve] [Reject] |

Сортировка: По умолчанию — oldest first
Выделение: Красным если waiting > 12ч
```

---

## 5. Subscriptions (Подписки)

### 5.1 Subscription Stats Cards

```yaml
Card 1: "Active Subscriptions"
  Значение: COUNT(status = 'active')
  Подзначение: "+{new} / -{churned} за месяц"

Card 2: "Expiring Soon (7 дней)"
  Значение: COUNT(expires_at BETWEEN now AND now+7d)
  Цвет: жёлтый если >10

Card 3: "Renewal Rate (90д)"
  Значение: renewed / expired за 90 дней
  Target: >50%
  Цвет: зелёный >50%, жёлтый 30-50%, красный <30%

Card 4: "Lifetime Members"
  Значение: COUNT(status = 'lifetime')
  Подзначение: "{pct}% от active"
```

### 5.2 Subscription Distribution by Plan

```yaml
Тип: Donut chart + legend
Данные:
  | Plan | Active | % | MRR Contribution |
  |------|--------|---|-----------------|
  | 3m   | 35     | 50% | $7,583         |
  | 6m   | 25     | 36% | $4,167         |
  | 12m  | 10     | 14% | $1,250         |
```

### 5.3 Subscription Timeline

```yaml
Тип: Gantt-like timeline или stacked bar
Ось X: Месяцы (будущее)
Показать: Сколько подписок истекает каждый месяц
Цель: Прогнозирование churn и revenue
```

### 5.4 Expiring Subscriptions (таблица)

```yaml
Тип: Sortable table
Фильтр: "Истекают в ближайшие 30 дней"
Колонки:
  | # | Username | Plan | Expires | Days Left | Notified | Total Paid | Actions |
  |---|----------|------|---------|-----------|----------|-----------|---------|
  | 1 | @user1   | 6m   | 2026-03-01 | 5     | 2/3      | $2,000    | [Notify] [Extend] |
  | 2 | @user2   | 3m   | 2026-03-05 | 9     | 1/3      | $650      | [Notify] [Extend] |

Сортировка: По дате истечения (ближайшие первыми)
Выделение: Красным если days_left < 3
```

### 5.5 Retention Cohort Table

```yaml
Тип: Cohort heatmap table
Строки: Месяц первой оплаты (когорта)
Колонки: Месяц N после первой оплаты (0, 3, 6, 9, 12...)
Значение: % пользователей когорты с активной подпиской
Цвет: Heatmap (зелёный → красный)

Пример:
| Когорта   | M0   | M3   | M6   | M9   | M12  |
|-----------|------|------|------|------|------|
| Jan 2026  | 100% | 62%  | 48%  | —    | —    |
| Feb 2026  | 100% | 58%  | —    | —    | —    |
| Mar 2026  | 100% | —    | —    | —    | —    |
```

---

## 6. Alerts (Уведомления и пороги)

### 6.1 Alert Rules

| # | Alert | Условие | Severity | Канал | Cooldown |
|---|-------|---------|----------|-------|----------|
| 1 | Pending Queue Overflow | pending_applications > 30 | high | Telegram + Dashboard | 1ч |
| 2 | Review SLA Breach | oldest_pending > 24ч | critical | Telegram + Dashboard | 30мин |
| 3 | Payment Failure Spike | failure_rate > 20% за 1ч | critical | Telegram + Dashboard | 15мин |
| 4 | MRR Drop | MRR снизился >10% month-over-month | high | Telegram + Dashboard | 24ч |
| 5 | Churn Spike | churn_rate > 20% за месяц | high | Telegram + Dashboard | 24ч |
| 6 | No Payments (24ч) | 0 payment_confirmed за 24ч (в раб. дни) | medium | Telegram | 24ч |
| 7 | Blockchain Monitor Down | system_health_check = "down" для blockchain | critical | Telegram + Dashboard | 5мин |
| 8 | Bot Unresponsive | system_health_check = "down" для bot | critical | Telegram + Dashboard | 5мин |
| 9 | Conversion Drop | end-to-end conversion < 8% за 7 дней | medium | Dashboard | 24ч |
| 10 | Expiring Batch | >10 подписок истекают в ближайшие 3 дня | medium | Telegram | 12ч |

### 6.2 Threshold Configuration

```yaml
# Настраиваемые пороги (через Admin Panel → Settings)

thresholds:
  pending_applications:
    warning: 15
    critical: 30

  review_time_hours:
    warning: 12
    critical: 24

  payment_failure_rate:
    warning: 15%
    critical: 20%

  mrr_drop_percent:
    warning: 5%
    critical: 10%

  monthly_churn_rate:
    warning: 15%
    critical: 20%

  conversion_rate_min:
    warning: 10%
    critical: 8%

  expiring_soon_days: 7
  expiring_batch_size: 10
```

### 6.3 Alert Dashboard Widget

```yaml
Тип: Notification panel (правая боковая панель или верхний banner)
Показывать:
  - Активные алерты (отсортированные по severity)
  - Историю алертов за 7 дней
  - Кнопка "Acknowledge" для снятия алерта

Формат записи:
  [CRITICAL] 14:30 — Payment failure rate 23% (threshold: 20%)
  [HIGH] 12:15 — 35 pending applications (threshold: 30)
  [MEDIUM] 09:00 — 12 subscriptions expiring in 3 days

Цвета:
  - CRITICAL: красный фон
  - HIGH: оранжевый фон
  - MEDIUM: жёлтый фон
  - RESOLVED: серый фон (зачёркнутый)
```

### 6.4 Telegram Alert Format

```
Формат уведомления в админ-канал:

🔴 CRITICAL: Payment Failure Spike
━━━━━━━━━━━━━━━━━━━━━━
Failure rate: 23% (за последний час)
Threshold: 20%
Метод: TRC20 — 30%, TON — 18%, SBP — 5%

Последние ошибки:
• @user1 — timeout (TRC20, $1,000)
• @user2 — insufficient_amount (TON, $650)

Время: 2026-02-24 14:30 UTC
━━━━━━━━━━━━━━━━━━━━━━
```

---

## 7. API Endpoints (рекомендация для Dev Agent)

### Dashboard API

| Endpoint | Method | Описание | Обновление |
|----------|--------|----------|------------|
| `/api/v1/analytics/overview/` | GET | KPI cards + mini charts | 30с polling |
| `/api/v1/analytics/funnel/` | GET | Воронка конверсии | 5мин cache |
| `/api/v1/analytics/funnel/?source={source}` | GET | Воронка по источнику | 5мин cache |
| `/api/v1/analytics/revenue/` | GET | Revenue overview | 5мин cache |
| `/api/v1/analytics/revenue/by-period/` | GET | Revenue по периодам | 5мин cache |
| `/api/v1/analytics/revenue/by-plan/` | GET | Revenue по тарифам | 5мин cache |
| `/api/v1/analytics/revenue/by-method/` | GET | Revenue по методам | 5мин cache |
| `/api/v1/analytics/revenue/mrr-waterfall/` | GET | MRR Waterfall | 5мин cache |
| `/api/v1/analytics/applications/` | GET | Application stats | 5мин cache |
| `/api/v1/analytics/applications/queue/` | GET | Pending queue | Real-time |
| `/api/v1/analytics/subscriptions/` | GET | Subscription stats | 5мин cache |
| `/api/v1/analytics/subscriptions/expiring/` | GET | Expiring soon | 5мин cache |
| `/api/v1/analytics/subscriptions/cohorts/` | GET | Retention cohorts | 1ч cache |
| `/api/v1/analytics/alerts/` | GET | Активные алерты | Real-time |
| `/api/v1/analytics/alerts/{id}/acknowledge/` | POST | Подтвердить алерт | — |
| `/api/v1/analytics/export/` | GET | Экспорт CSV/Excel | — |

### Query Parameters (общие)

| Param | Type | Description | Default |
|-------|------|-------------|---------|
| period | string | "7d", "30d", "90d", "1y", "all" | "30d" |
| date_from | date | Начало периода | — |
| date_to | date | Конец периода | — |
| source | string | Фильтр по utm_source | — |
| plan | string | Фильтр по тарифу | — |
| method | string | Фильтр по методу оплаты | — |
| format | string | "json", "csv", "xlsx" | "json" |

---

## 8. Frontend Components (рекомендация для UI/Coder Agent)

### Component Tree

```
<DashboardPage>
  <DashboardHeader period={period} onPeriodChange={...} />

  <OverviewSection>
    <KpiCard title="Active Members" ... />
    <KpiCard title="MRR" ... />
    <KpiCard title="Pending Applications" ... />
    <KpiCard title="Today's Revenue" ... />
    <MiniChart type="members-trend" />
    <MiniChart type="revenue-trend" />
    <MiniChart type="conversion-trend" />
    <ActivityFeed events={recentEvents} />
  </OverviewSection>

  <FunnelSection>
    <FunnelChart steps={funnelData} />
    <ConversionOverTime data={conversionTrend} />
    <FunnelBySource data={funnelBySource} />
  </FunnelSection>

  <RevenueSection>
    <RevenueCards overview={revenueOverview} />
    <RevenueByPeriodChart data={revenueByPeriod} />
    <RevenueByPlanChart data={revenueByPlan} />
    <RevenueByMethodChart data={revenueByMethod} />
    <MrrWaterfallChart data={mrrWaterfall} />
    <PaymentFailuresTable data={paymentFailures} />
  </RevenueSection>

  <ApplicationsSection>
    <ApplicationStatsCards stats={appStats} />
    <ApplicationsOverTimeChart data={appOverTime} />
    <ReviewTimeHistogram data={reviewTimes} />
    <ApplicationQueueTable applications={pendingApps} />
  </ApplicationsSection>

  <SubscriptionsSection>
    <SubscriptionStatsCards stats={subStats} />
    <PlanDistributionChart data={planDistribution} />
    <SubscriptionTimeline data={subTimeline} />
    <ExpiringTable subscriptions={expiringSubs} />
    <CohortTable data={cohortData} />
  </SubscriptionsSection>

  <AlertsPanel alerts={activeAlerts} onAcknowledge={...} />
</DashboardPage>
```

### Рекомендуемые библиотеки

| Библиотека | Назначение |
|------------|-----------|
| Recharts или Chart.js | Графики и чарты |
| react-table (TanStack Table) | Таблицы с сортировкой и фильтрацией |
| date-fns | Работа с датами |
| SWR или React Query | Data fetching + caching |

---

## 9. Экспорт данных

### Доступные экспорты

| Экспорт | Данные | Формат |
|---------|--------|--------|
| Users Export | Все пользователи с метаданными | CSV, Excel |
| Applications Export | Заявки за период | CSV, Excel |
| Payments Export | Платежи за период | CSV, Excel |
| Funnel Export | Воронка конверсии | CSV, Excel |
| Revenue Report | Финансовый отчёт за период | CSV, Excel |
| Events Export | Raw events за период | CSV |

### Колонки Users Export

```
user_id, username, first_name, status, joined_at,
subscription_plan, subscription_expires_at,
payment_method, total_paid_usd, payments_count,
is_lifetime, is_banned, source, last_active_at
```

### Колонки Payments Export

```
payment_id, user_id, username, plan, amount_usd,
payment_method, status, initiated_at, confirmed_at,
confirmation_duration_sec, tx_hash, failure_reason
```

---

## 10. Производительность и кэширование

### Стратегия кэширования

| Данные | TTL | Инвалидация |
|--------|-----|-------------|
| Overview KPI cards | 30 секунд | Auto-refresh |
| Funnel data | 5 минут | При новом событии воронки |
| Revenue aggregates | 5 минут | При новом платеже |
| Application stats | 5 минут | При новой заявке/решении |
| Subscription stats | 5 минут | При изменении подписки |
| Cohort table | 1 час | По расписанию |
| Alerts | Real-time | При срабатывании/снятии |

### Pre-aggregation (материализованные данные)

Для снижения нагрузки на PostgreSQL рекомендуется:

```yaml
Ежедневная агрегация (cron 00:05 UTC):
  - daily_funnel_stats: конверсия по шагам за день
  - daily_revenue_stats: доход по тарифам и методам за день
  - daily_application_stats: заявки по статусам за день
  - daily_subscription_stats: подписки по статусам за день

Ежемесячная агрегация (1-е число, 01:00 UTC):
  - monthly_cohort_retention: когортная таблица
  - monthly_mrr_waterfall: компоненты MRR
```

---

*Документ создан: Analytics Agent | Дата: 2026-02-24*
