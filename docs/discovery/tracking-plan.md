---
title: "Tracking Plan — OX Private Bot"
created_by: "Analytics Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Tracking Plan — OX Private Bot

## Соглашения

### Naming Convention
- Формат: `object_action` (snake_case)
- Примеры: `bot_started`, `application_submitted`, `payment_confirmed`
- Категории: acquisition, application, payment, subscription, admin, system

### Timestamps
- Формат: UTC, ISO 8601 (`2026-02-24T15:30:00Z`)
- Все временные поля в `datetime` — всегда UTC

### Идентификаторы
- `user_id` — Telegram User ID (int), обязателен для всех пользовательских событий
- `session_id` — UUID, группировка событий одной сессии (опционально)
- `request_id` — UUID, для трейсинга в логах (опционально)

### Хранение
- Таблица `analytics_event` в PostgreSQL
- `properties` — JSONField для event-specific данных
- Retention: 365 дней в основной таблице, затем агрегация

---

## User Properties

Атрибуты пользователя, обновляемые при каждом событии (если изменились).

| Property | Type | Description | Example | Когда обновляется |
|----------|------|-------------|---------|-------------------|
| user_id | int | Telegram User ID | 123456789 | При создании пользователя |
| username | string | Telegram username (без @) | "ivan_petrov" | При каждом взаимодействии |
| first_name | string | Имя в Telegram | "Иван" | При каждом взаимодействии |
| status | string | Текущий статус пользователя | "active" | При смене статуса |
| subscription_plan | string \| null | Текущий тариф ("3m", "6m", "12m") | "6m" | При оплате / продлении |
| subscription_expires_at | datetime \| null | Дата истечения подписки | "2026-08-24T00:00:00Z" | При оплате / продлении |
| payment_method | string \| null | Последний метод оплаты | "trc20" | При оплате |
| total_paid_usd | float | Общая сумма всех оплат (USD) | 1650.00 | При каждой оплате |
| payments_count | int | Количество успешных оплат | 2 | При каждой оплате |
| joined_at | datetime | Дата первого /start | "2026-02-24T10:00:00Z" | При создании |
| source | string \| null | Источник привлечения (из deep link) | "instagram_ad_feb" | При первом /start |
| is_lifetime | boolean | Имеет lifetime статус | false | При назначении lifetime |
| is_banned | boolean | Забанен | false | При бане |

**Enum для `status`:**
```
new | applied | approved | rejected | paid | active | expired | lifetime | banned
```

---

## Events

### Acquisition (Привлечение)

#### bot_started
**Trigger:** Пользователь нажал /start в боте (первый или повторный)
**Категория:** acquisition

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| username | string | no | Telegram username | "ivan_petrov" |
| first_name | string | no | Имя в Telegram | "Иван" |
| is_first_start | boolean | yes | Первый запуск бота | true |
| deep_link | string | no | Payload из deep link (/start {payload}) | "instagram_ad_feb" |
| utm_source | string | no | Источник (парсится из deep_link) | "instagram" |
| utm_medium | string | no | Канал (парсится из deep_link) | "ad" |
| utm_campaign | string | no | Кампания (парсится из deep_link) | "feb_2026" |
| language_code | string | no | Язык пользователя из Telegram | "ru" |
| referrer_user_id | int | no | ID пригласившего (для будущей реферальной системы) | 987654321 |

**Примечание:** deep_link парсится по формату `{source}_{medium}_{campaign}` или произвольный код. UTM-поля извлекаются автоматически, если deep_link соответствует формату.

---

### Application (Анкетирование)

#### application_started
**Trigger:** Пользователь начал заполнять анкету (нажал кнопку "Заполнить анкету" или аналог)
**Категория:** application

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| application_id | int | yes | ID заявки | 42 |
| questions_count | int | yes | Кол-во вопросов в анкете | 5 |
| time_since_bot_start_sec | int | no | Секунд от bot_started до начала анкеты | 120 |

#### application_submitted
**Trigger:** Пользователь отправил заполненную анкету
**Категория:** application

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| application_id | int | yes | ID заявки | 42 |
| questions_answered | int | yes | Кол-во отвеченных вопросов | 5 |
| duration_sec | int | yes | Время заполнения (секунды) | 340 |
| time_since_bot_start_sec | int | no | Секунд от bot_started | 460 |

#### application_reviewed
**Trigger:** Админ рассмотрел заявку (одобрил или отклонил)
**Категория:** application

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID заявителя | 123456789 |
| application_id | int | yes | ID заявки | 42 |
| admin_user_id | int | yes | Telegram User ID админа | 111222333 |
| decision | string | yes | Решение: "approved" или "rejected" | "approved" |
| review_duration_sec | int | yes | Время от submitted до reviewed (секунды) | 14400 |
| rejection_reason | string | no | Причина отклонения (если rejected) | "Неполные ответы" |

#### application_approved
**Trigger:** Заявка одобрена (subset of application_reviewed с decision=approved)
**Категория:** application

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| application_id | int | yes | ID заявки | 42 |
| admin_user_id | int | yes | ID админа, одобрившего | 111222333 |
| review_duration_sec | int | yes | Время рассмотрения (секунды) | 14400 |

#### application_rejected
**Trigger:** Заявка отклонена (subset of application_reviewed с decision=rejected)
**Категория:** application

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| application_id | int | yes | ID заявки | 42 |
| admin_user_id | int | yes | ID админа, отклонившего | 111222333 |
| rejection_reason | string | no | Причина отклонения | "Не соответствует критериям" |
| review_duration_sec | int | yes | Время рассмотрения (секунды) | 7200 |

---

### Payment (Оплата)

#### payment_plan_selected
**Trigger:** Пользователь выбрал тариф подписки
**Категория:** payment

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| plan | string | yes | Выбранный тариф: "3m", "6m", "12m" | "6m" |
| plan_price_usd | float | yes | Цена тарифа (USD) | 1000.00 |
| plan_months | int | yes | Длительность (месяцы) | 6 |
| is_renewal | boolean | yes | Это продление (true) или первая подписка (false) | false |
| time_since_approved_sec | int | no | Секунд от одобрения заявки | 3600 |

#### payment_method_selected
**Trigger:** Пользователь выбрал метод оплаты
**Категория:** payment

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| plan | string | yes | Выбранный тариф | "6m" |
| payment_method | string | yes | Метод: "trc20", "ton", "sbp" | "trc20" |
| plan_price_usd | float | yes | Цена тарифа (USD) | 1000.00 |
| is_renewal | boolean | yes | Продление | false |

#### payment_initiated
**Trigger:** Платёж инициирован (для crypto: показан адрес кошелька; для SBP: создан платёж в YooKassa)
**Категория:** payment

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| payment_id | int | yes | ID платежа в системе | 78 |
| plan | string | yes | Тариф | "6m" |
| payment_method | string | yes | Метод: "trc20", "ton", "sbp" | "trc20" |
| amount_usd | float | yes | Сумма (USD) | 1000.00 |
| amount_crypto | float | no | Сумма в криптовалюте (если crypto) | 1000.00 |
| amount_rub | float | no | Сумма в рублях (если SBP) | 92000.00 |
| wallet_address | string | no | Адрес кошелька для оплаты (маскированный) | "TRX...abc" |
| is_renewal | boolean | yes | Продление | false |

#### payment_confirmed
**Trigger:** Платёж подтверждён (crypto: транзакция найдена в блокчейне; SBP: callback от YooKassa)
**Категория:** payment

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| payment_id | int | yes | ID платежа | 78 |
| plan | string | yes | Оплаченный тариф | "6m" |
| payment_method | string | yes | Метод оплаты | "trc20" |
| amount_usd | float | yes | Сумма (USD) | 1000.00 |
| tx_hash | string | no | Hash транзакции в блокчейне (маскированный) | "0xabc...def" |
| confirmation_duration_sec | int | yes | Секунды от initiated до confirmed | 300 |
| is_renewal | boolean | yes | Продление | false |
| subscription_starts_at | datetime | yes | Начало подписки | "2026-02-24T15:30:00Z" |
| subscription_expires_at | datetime | yes | Конец подписки | "2026-08-24T15:30:00Z" |

#### payment_failed
**Trigger:** Платёж не прошёл (timeout, ошибка, недостаточная сумма, отмена)
**Категория:** payment

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| payment_id | int | yes | ID платежа | 78 |
| plan | string | yes | Тариф | "6m" |
| payment_method | string | yes | Метод оплаты | "trc20" |
| amount_usd | float | yes | Ожидаемая сумма (USD) | 1000.00 |
| failure_reason | string | yes | Причина: "timeout", "insufficient_amount", "cancelled", "network_error", "yookassa_error" | "timeout" |
| duration_sec | int | yes | Секунды от initiated до failed | 86400 |
| is_renewal | boolean | yes | Продление | false |

---

### Access (Доступ)

#### invite_link_generated
**Trigger:** Одноразовая инвайт-ссылка сгенерирована после подтверждения оплаты
**Категория:** access

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| invite_id | int | yes | ID инвайт-ссылки в системе | 15 |
| link_type | string | yes | Тип: "channel", "chat", "both" | "both" |
| expires_at | datetime | yes | Срок действия ссылки | "2026-02-25T15:30:00Z" |
| payment_id | int | yes | ID платежа, вызвавшего генерацию | 78 |
| time_since_payment_sec | int | yes | Секунд от payment_confirmed | 5 |

#### invite_link_used
**Trigger:** Пользователь перешёл по инвайт-ссылке и вступил в канал/чат
**Категория:** access

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| invite_id | int | yes | ID инвайт-ссылки | 15 |
| link_type | string | yes | Тип: "channel" или "chat" | "channel" |
| time_since_generated_sec | int | yes | Секунд от генерации ссылки | 120 |
| link_age_hours | float | yes | Возраст ссылки в часах | 0.03 |

---

### Subscription (Подписка)

#### subscription_expiring
**Trigger:** Отправлено уведомление пользователю о скором истечении подписки
**Категория:** subscription

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| subscription_id | int | yes | ID подписки | 34 |
| plan | string | yes | Текущий тариф | "6m" |
| expires_at | datetime | yes | Дата истечения | "2026-08-24T00:00:00Z" |
| days_until_expiry | int | yes | Дней до истечения | 7 |
| notification_number | int | yes | Какое по счёту уведомление (1, 2, 3...) | 1 |
| total_paid_usd | float | yes | Общая сумма оплат пользователя | 1000.00 |

#### subscription_expired
**Trigger:** Подписка истекла, доступ отозван
**Категория:** subscription

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| subscription_id | int | yes | ID подписки | 34 |
| plan | string | yes | Истёкший тариф | "6m" |
| started_at | datetime | yes | Начало подписки | "2026-02-24T00:00:00Z" |
| expired_at | datetime | yes | Дата истечения | "2026-08-24T00:00:00Z" |
| duration_days | int | yes | Фактическая длительность (дни) | 181 |
| total_paid_usd | float | yes | Общая сумма оплат | 1000.00 |
| was_notified | boolean | yes | Было ли отправлено уведомление | true |
| notifications_sent | int | yes | Кол-во отправленных уведомлений | 3 |

#### subscription_renewed
**Trigger:** Пользователь продлил подписку (новый payment_confirmed для expired/expiring)
**Категория:** subscription

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| subscription_id | int | yes | ID новой подписки | 35 |
| previous_subscription_id | int | yes | ID предыдущей подписки | 34 |
| previous_plan | string | yes | Предыдущий тариф | "6m" |
| new_plan | string | yes | Новый тариф | "12m" |
| plan_change | string | yes | "same", "upgrade", "downgrade" | "upgrade" |
| payment_id | int | yes | ID платежа | 95 |
| payment_method | string | yes | Метод оплаты | "ton" |
| amount_usd | float | yes | Сумма | 1500.00 |
| days_gap | int | yes | Дней между истечением и продлением (0=без перерыва) | 0 |
| renewal_number | int | yes | Какое по счёту продление (1, 2, 3...) | 1 |

---

### User Management (Управление пользователями)

#### user_status_changed
**Trigger:** Статус пользователя изменён (любой переход между статусами)
**Категория:** user

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| previous_status | string | yes | Предыдущий статус | "paid" |
| new_status | string | yes | Новый статус | "active" |
| trigger | string | yes | Что вызвало: "payment", "admin", "system", "expiry" | "payment" |
| admin_user_id | int | no | ID админа (если trigger=admin) | 111222333 |
| reason | string | no | Причина изменения | "Оплата подтверждена" |

#### user_banned
**Trigger:** Пользователь забанен админом
**Категория:** user

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID забаненного | 123456789 |
| admin_user_id | int | yes | ID админа | 111222333 |
| ban_reason | string | yes | Причина бана | "Нарушение правил клуба" |
| previous_status | string | yes | Статус до бана | "active" |
| had_active_subscription | boolean | yes | Была ли активная подписка | true |
| subscription_remaining_days | int | no | Оставшихся дней подписки | 45 |

#### lifetime_granted
**Trigger:** Пользователю назначен lifetime-статус
**Категория:** user

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| user_id | int | yes | Telegram User ID | 123456789 |
| granted_by | string | yes | Кем назначено: "admin" или "system" | "admin" |
| admin_user_id | int | no | ID админа (если granted_by=admin) | 111222333 |
| rule_id | string | no | ID правила (если granted_by=system) | "auto_lifetime_3y" |
| previous_status | string | yes | Статус до назначения | "active" |
| total_paid_usd | float | yes | Общая сумма оплат на момент назначения | 4500.00 |
| total_subscription_months | int | yes | Всего месяцев подписки | 36 |

---

### Admin (Административные действия)

#### admin_action
**Trigger:** Админ выполнил действие в Admin Panel или через бота
**Категория:** admin

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| admin_user_id | int | yes | ID админа | 111222333 |
| action_type | string | yes | Тип действия (см. enum ниже) | "approve_application" |
| target_entity | string | yes | Тип сущности: "user", "application", "payment", "subscription", "questionnaire" | "application" |
| target_entity_id | int | yes | ID сущности | 42 |
| target_user_id | int | no | Telegram User ID целевого пользователя | 123456789 |
| details | object | no | Дополнительные детали действия | {"decision": "approved"} |
| source | string | yes | Откуда: "admin_panel", "telegram_bot" | "admin_panel" |

**Enum для `action_type`:**
```
approve_application | reject_application | ban_user | unban_user |
grant_lifetime | revoke_lifetime | manual_payment_confirm |
edit_questionnaire | add_question | remove_question |
export_data | view_analytics | extend_subscription
```

---

### System (Системные события)

#### system_health_check
**Trigger:** Периодическая проверка здоровья системы (каждые 5 мин)
**Категория:** system

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| service | string | yes | Сервис: "bot", "api", "blockchain_monitor", "scheduler" | "bot" |
| status | string | yes | "healthy", "degraded", "down" | "healthy" |
| response_time_ms | int | no | Время ответа (мс) | 150 |
| details | object | no | Дополнительная информация | {"queue_size": 5} |

#### blockchain_monitor_event
**Trigger:** Событие мониторинга блокчейна (проверка транзакций)
**Категория:** system

| Property | Type | Required | Description | Example |
|----------|------|----------|-------------|---------|
| network | string | yes | Сеть: "trc20", "ton" | "trc20" |
| event_type | string | yes | Тип: "tx_found", "tx_confirmed", "scan_completed", "error" | "tx_found" |
| payment_id | int | no | ID связанного платежа | 78 |
| tx_hash | string | no | Hash транзакции (маскированный) | "0xabc...def" |
| block_number | int | no | Номер блока | 12345678 |
| scan_duration_ms | int | no | Время сканирования (мс) | 2500 |
| error_message | string | no | Сообщение об ошибке | null |

---

## Сводная таблица событий

| # | Event Name | Категория | Trigger | Кол-во свойств |
|---|-----------|-----------|---------|---------------|
| 1 | bot_started | acquisition | /start в боте | 10 |
| 2 | application_started | application | Начало анкеты | 4 |
| 3 | application_submitted | application | Отправка анкеты | 5 |
| 4 | application_reviewed | application | Рассмотрение админом | 6 |
| 5 | application_approved | application | Одобрение | 4 |
| 6 | application_rejected | application | Отклонение | 5 |
| 7 | payment_plan_selected | payment | Выбор тарифа | 6 |
| 8 | payment_method_selected | payment | Выбор метода оплаты | 5 |
| 9 | payment_initiated | payment | Инициация платежа | 9 |
| 10 | payment_confirmed | payment | Подтверждение платежа | 11 |
| 11 | payment_failed | payment | Ошибка платежа | 7 |
| 12 | invite_link_generated | access | Генерация инвайта | 6 |
| 13 | invite_link_used | access | Использование инвайта | 5 |
| 14 | subscription_expiring | subscription | Уведомление об истечении | 7 |
| 15 | subscription_expired | subscription | Подписка истекла | 9 |
| 16 | subscription_renewed | subscription | Продление подписки | 11 |
| 17 | user_status_changed | user | Смена статуса | 6 |
| 18 | user_banned | user | Бан пользователя | 6 |
| 19 | lifetime_granted | user | Назначение lifetime | 7 |
| 20 | admin_action | admin | Действие админа | 7 |
| 21 | system_health_check | system | Проверка здоровья | 4 |
| 22 | blockchain_monitor_event | system | Событие блокчейн-монитора | 7 |

**Всего событий:** 22 (13 основных воронки + 9 дополнительных)

---

## Воронка конверсии (последовательность 13 основных событий)

```
bot_started (1000)
  └─ application_started (600)        60%
       └─ application_submitted (480)     80%
            └─ application_reviewed (480)     100% (SLA 24ч)
                 ├─ application_approved (288)    60%
                 │    └─ payment_plan_selected (245)   85%
                 │         └─ payment_method_selected (220)  90%
                 │              └─ payment_initiated (209)      95%
                 │                   ├─ payment_confirmed (178)    85%
                 │                   │    └─ invite_link_generated (178)  100%
                 │                   │         └─ invite_link_used (169)     95%
                 │                   └─ payment_failed (31)          15%
                 └─ application_rejected (192)    40%
```

**End-to-end: 1000 → 169 active = 16.9% conversion**

---

## Реализация (рекомендация для Coder Agent)

### Python SDK (концепт)

```python
# analytics/tracker.py

class EventTracker:
    """Трекер аналитических событий."""

    @staticmethod
    def track(event_name: str, user_id: int, properties: dict = None):
        """
        Записать событие.

        Args:
            event_name: Имя события (snake_case)
            user_id: Telegram User ID
            properties: Словарь свойств события
        """
        from analytics.models import AnalyticsEvent
        AnalyticsEvent.objects.create(
            event_name=event_name,
            user_id=user_id,
            properties=properties or {},
        )

    @classmethod
    def bot_started(cls, user_id: int, **kwargs):
        cls.track('bot_started', user_id, kwargs)

    @classmethod
    def application_submitted(cls, user_id: int, **kwargs):
        cls.track('application_submitted', user_id, kwargs)

    @classmethod
    def payment_confirmed(cls, user_id: int, **kwargs):
        cls.track('payment_confirmed', user_id, kwargs)

    # ... аналогично для всех событий
```

### Пример вызова

```python
# В хендлере бота
EventTracker.bot_started(
    user_id=message.from_user.id,
    username=message.from_user.username,
    first_name=message.from_user.first_name,
    is_first_start=True,
    deep_link="instagram_ad_feb",
    utm_source="instagram",
    utm_medium="ad",
    utm_campaign="feb_2026",
    language_code=message.from_user.language_code,
)
```

---

## Валидация данных

### Обязательные проверки при записи события

| Проверка | Описание |
|----------|----------|
| event_name in ALLOWED_EVENTS | Имя события из допустимого списка |
| user_id > 0 | Валидный Telegram ID |
| required properties present | Все обязательные поля заполнены |
| types match | Типы данных соответствуют спецификации |
| enum values valid | Значения enum из допустимого набора |
| timestamps in UTC | Все datetime в UTC |
| amounts > 0 | Суммы положительные |

### Enum-значения

| Поле | Допустимые значения |
|------|---------------------|
| status | new, applied, approved, rejected, paid, active, expired, lifetime, banned |
| plan | 3m, 6m, 12m |
| payment_method | trc20, ton, sbp |
| decision | approved, rejected |
| failure_reason | timeout, insufficient_amount, cancelled, network_error, yookassa_error |
| trigger | payment, admin, system, expiry |
| granted_by | admin, system |
| link_type | channel, chat, both |
| plan_change | same, upgrade, downgrade |

---

*Документ создан: Analytics Agent | Дата: 2026-02-24*
