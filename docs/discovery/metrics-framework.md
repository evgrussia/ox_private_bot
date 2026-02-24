---
title: "Metrics Framework — OX Private Bot"
created_by: "Analytics Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Metrics Framework — OX Private Bot

## 1. North Star Metric

### Monthly Recurring Revenue (MRR)

**Определение:** Общий ежемесячный доход от активных подписок, приведённый к месячному эквиваленту.

**Формула:**

```
MRR = SUM(subscription_price_usd / subscription_months) для всех active subscribers
```

**Разбивка по тарифам:**

| Тариф | Цена | Месячный эквивалент |
|-------|------|---------------------|
| 3 мес | $650 | $216.67/мес |
| 6 мес | $1,000 | $166.67/мес |
| 12 мес | $1,500 | $125.00/мес |

**Target (MVP, первые 6 месяцев):** $15,000 MRR (~ 70-90 активных участников)

**Почему MRR, а не MAU:**
- Продукт монетизируется через подписку, а не через активность
- MRR напрямую отражает бизнес-здоровье
- MRR учитывает и привлечение, и удержание, и ценовую стратегию
- Monthly Active Paid Members — ключевой Input Metric для MRR

### Input Metrics (драйверы North Star)

```
MRR = Active Paid Members x ARPU

Active Paid Members = New Paid - Churned + Renewed
New Paid = Applications x Approval Rate x Conversion Rate
ARPU = f(plan_distribution)
```

| Input Metric | Определение | Target |
|--------------|-------------|--------|
| Active Paid Members | Кол-во пользователей со статусом `active` или `lifetime` | 70-90 |
| New Paid / month | Новые оплатившие за месяц | 15-25 |
| Approval Rate | % одобренных заявок | 50-70% |
| Payment Conversion | % оплативших из одобренных | 60-80% |
| ARPU (monthly equiv.) | Средний доход на пользователя в месяц | $170-200 |
| Churn Rate (monthly) | % не продливших подписку | <15% |

---

## 2. AARRR Framework (адаптированный)

### 2.1 Acquisition (Привлечение)

**Вопрос:** Откуда пользователи приходят в бота?

| Метрика | Формула | Target |
|---------|---------|--------|
| Total Bot Starts / month | COUNT(bot_started) за месяц | 1,000 |
| Starts by Source | GROUP BY utm_source | — |
| Deep Link Conversion | bot_started с deep_link / total starts | >30% |
| Organic Starts | bot_started без deep_link и utm | отслеживать |
| Cost per Start (CPS) | ad_spend / bot_started (для платных каналов) | — |

**Каналы отслеживания:**
- **Deep links** — `https://t.me/ox_private_bot?start={source_code}` (реклама, партнёры, посты)
- **Organic** — прямой поиск в Telegram, передача контакта
- **Referral** — (out of scope MVP, но deep link с prefix `ref_`)

### 2.2 Activation (Активация)

**Вопрос:** Какая доля пользователей проходит ключевые шаги воронки?

| Метрика | Формула | Target |
|---------|---------|--------|
| Application Start Rate | application_started / bot_started | >60% |
| Application Completion Rate | application_submitted / application_started | >80% |
| Application Drop-off Rate | 1 - Application Completion Rate | <20% |
| Avg. Application Duration | AVG(submitted_at - started_at) | <10 мин |
| Full Activation Rate | application_submitted / bot_started | >48% |

**Aha Moment:** Пользователь отправил анкету (application_submitted). Это точка, после которой пользователь вовлечён в процесс и ожидает ответа.

### 2.3 Revenue (Доход)

**Вопрос:** Как эффективно конвертируются одобренные пользователи в платящих?

| Метрика | Формула | Target |
|---------|---------|--------|
| **MRR** | SUM(price/months) для active | $15,000 |
| **New MRR** | MRR от новых подписчиков за месяц | — |
| **Churned MRR** | MRR потерянный от не продливших | — |
| **Net MRR Growth** | New MRR - Churned MRR | >0 |
| Approval-to-Payment Rate | payment_confirmed / application_approved | 60-80% |
| Avg. Time to Payment | AVG(payment_confirmed_at - application_approved_at) | <48ч |
| ARPU (monthly equiv.) | MRR / Active Paid Members | $170-200 |
| LTV | ARPU x Avg. Subscription Lifetime (months) | >$1,000 |
| Revenue by Plan | GROUP BY plan (3/6/12 мес) | — |
| Revenue by Payment Method | GROUP BY method (TRC20/TON/SBP) | — |
| Payment Failure Rate | payment_failed / payment_initiated | <10% |

**Распределение по тарифам (целевое):**

| Тариф | Ожидаемая доля | Обоснование |
|-------|---------------|-------------|
| 3 мес ($650) | 40-50% | Самый низкий порог входа |
| 6 мес ($1,000) | 30-35% | Оптимальный баланс цена/срок |
| 12 мес ($1,500) | 15-25% | Самый выгодный на месяц, лояльная аудитория |

### 2.4 Retention (Удержание)

**Вопрос:** Какая доля пользователей продлевает подписку?

| Метрика | Формула | Target |
|---------|---------|--------|
| Renewal Rate | subscription_renewed / subscription_expired | >50% |
| Churn Rate (monthly) | churned_users / active_users на начало месяца | <15% |
| Avg. Subscription Lifetime | AVG(месяцев активной подписки) | >8 мес |
| Renewal by Plan | GROUP BY plan | — |
| Re-activation Rate | повторно оплатившие / expired | >10% |
| Days Before Renewal | AVG(renewed_at - expiring_notification_at) | — |
| Upgrade Rate | перешли на более длинный тариф / renewed | >20% |
| Downgrade Rate | перешли на более короткий тариф / renewed | <15% |

**Когорты для Retention:**
- По месяцу первой оплаты
- По тарифу первой подписки
- По источнику привлечения
- По методу оплаты

### 2.5 Referral (Рекомендации) — Out of Scope MVP

**Метрики на будущее (после реализации реферальной системы):**

| Метрика | Формула | Target (будущий) |
|---------|---------|-----------------|
| Referral Rate | users_who_referred / active_users | >15% |
| Viral Coefficient (K) | invites_sent x conversion_rate | >0.3 |
| Referral Conversion | referred_paid / referred_started | >30% |
| Revenue from Referrals | MRR от referred users / total MRR | >20% |

---

## 3. Primary Metrics (с targets)

### 3.1 Conversion Funnel (Воронка конверсии)

| Шаг | Событие | Формула конверсии | Target |
|-----|---------|-------------------|--------|
| 1 | bot_started | baseline | 1,000/мес |
| 2 | application_started | app_started / bot_started | >60% |
| 3 | application_submitted | app_submitted / app_started | >80% |
| 4 | application_approved | app_approved / app_submitted | 50-70% |
| 5 | payment_plan_selected | plan_selected / app_approved | >85% |
| 6 | payment_method_selected | method_selected / plan_selected | >90% |
| 7 | payment_initiated | pay_initiated / method_selected | >95% |
| 8 | payment_confirmed | pay_confirmed / pay_initiated | >85% |
| 9 | invite_link_generated | link_generated / pay_confirmed | ~100% |
| 10 | invite_link_used | link_used / link_generated | >95% |

**End-to-end конверсия:** bot_started -> active member = **12-25%** (target)

### 3.2 Revenue Metrics

| Метрика | Формула | Target |
|---------|---------|--------|
| MRR | SUM(price/months) для active | $15,000 |
| ARR | MRR x 12 | $180,000 |
| ARPU (monthly) | MRR / active_paid_members | $170-200 |
| LTV | ARPU x avg_lifetime_months | >$1,000 |
| CAC | total_acquisition_cost / new_paid_members | <$50 |
| LTV/CAC Ratio | LTV / CAC | >20x |

### 3.3 Retention Metrics

| Метрика | Формула | Target |
|---------|---------|--------|
| Monthly Churn Rate | churned / active на начало | <15% |
| Renewal Rate | renewed / expiring | >50% |
| Net Revenue Retention | (MRR_end - MRR_new) / MRR_start | >85% |

---

## 4. Secondary Metrics (операционные)

### 4.1 Операционная эффективность

| Метрика | Формула | Target |
|---------|---------|--------|
| Avg. Application Review Time | AVG(reviewed_at - submitted_at) | <12ч |
| Median Application Review Time | MEDIAN(reviewed_at - submitted_at) | <6ч |
| Application Review SLA (24ч) | reviewed_within_24h / total_submitted | >95% |
| Avg. Time Approved-to-Payment | AVG(payment_confirmed_at - approved_at) | <48ч |
| Invite Link Usage Rate | link_used / link_generated | >95% |
| Invite Link Expiry Rate | link_expired / link_generated | <5% |

### 4.2 Распределение по тарифам

| Метрика | Формула | Target |
|---------|---------|--------|
| Plan Distribution | COUNT per plan / total_paid | мониторинг |
| Revenue Concentration | revenue per plan / total_revenue | мониторинг |
| Plan Preference by Source | plan chosen GROUP BY source | мониторинг |
| Upgrade Rate при продлении | plan_upgrade / total_renewals | >20% |

### 4.3 Распределение по методам оплаты

| Метрика | Формула | Target |
|---------|---------|--------|
| Payment Method Distribution | COUNT per method / total_payments | мониторинг |
| Failure Rate by Method | failed per method / initiated per method | <10% |
| Avg. Confirmation Time by Method | AVG(confirmed_at - initiated_at) per method | — |
| Revenue by Method | SUM(amount) per method | мониторинг |

### 4.4 Административные метрики

| Метрика | Формула | Target |
|---------|---------|--------|
| Pending Applications | COUNT(status=applied) | <50 |
| Banned Users / month | COUNT(user_banned) per month | мониторинг |
| Lifetime Grants / month | COUNT(lifetime_granted) per month | мониторинг |
| Admin Actions / day | COUNT(admin_action) per day | мониторинг |

---

## 5. Иерархия метрик

```
                        MRR ($15,000)
                       /             \
              Active Paid (70-90)    ARPU ($170-200)
             /          \                    |
       New Paid      Retained          Plan Distribution
      /        \         |
 Approved    Conv.Rate  Renewal Rate
    |           |          |
Applications  Payment   Churn Rate
    |         Success      |
Bot Starts     |       Engagement
    |        Methods
  Sources
```

---

## 6. Инструменты аналитики

### Встроенная аналитика (MVP)

Вся аналитика реализуется внутри проекта (Django + PostgreSQL):

| Компонент | Реализация |
|-----------|------------|
| Event Storage | Таблица `analytics_event` в PostgreSQL |
| Aggregation | Django ORM + raw SQL для сложных запросов |
| Dashboard | React Admin Panel (встроенная) |
| Export | CSV/Excel из Admin Panel |
| Alerts | Real-time уведомления в Telegram админ-канал |

### Структура таблицы событий (концепт)

```python
class AnalyticsEvent:
    id: int                    # PK
    event_name: str            # snake_case event name
    user_id: int               # FK to User (Telegram ID)
    properties: JSONField      # event-specific data
    created_at: datetime       # timestamp UTC
    session_id: str            # optional grouping
```

### Будущее (пост-MVP)

| Инструмент | Назначение | Когда |
|-----------|-----------|-------|
| Amplitude / Mixpanel | Продвинутая воронка, когорты | >500 active members |
| Metabase | BI-дашборды на PostgreSQL | по необходимости |
| Sentry | Error tracking | с MVP (если нужно) |

---

## 7. Бенчмарки и контекст

### Сравнение с рынком закрытых сообществ

| Метрика | Низкий | Средний | Хороший | OX Target |
|---------|--------|---------|---------|-----------|
| Application Completion | 50% | 70% | 85% | >80% |
| Approval Rate | 30% | 50% | 70% | 50-70% |
| Payment Conversion (из approved) | 40% | 60% | 80% | 60-80% |
| Monthly Churn | 20% | 12% | 7% | <15% |
| Renewal Rate | 30% | 50% | 70% | >50% |
| End-to-end Conversion | 5% | 12% | 25% | 12-25% |

### Особенности проекта, влияющие на метрики

1. **Высокий чек ($650-$1,500)** — ожидаемо более низкая конверсия в оплату, но более высокая вовлечённость
2. **Ручная модерация** — bottleneck в скорости воронки, но повышает качество аудитории
3. **Криптоплатежи** — могут иметь более высокий failure rate из-за сложности процесса
4. **Закрытый клуб** — высокий perceived value, позитивно влияет на retention

---

## 8. Ревью метрик (периодичность)

| Период | Что анализировать |
|--------|------------------|
| Ежедневно | Pending applications, новые платежи, алерты |
| Еженедельно | Воронка конверсии, MRR динамика, churn |
| Ежемесячно | Когортный анализ, LTV, план vs факт, пересмотр targets |
| Ежеквартально | Полный ревью метрик, корректировка targets, A/B тесты |

---

*Документ создан: Analytics Agent | Дата: 2026-02-24*
