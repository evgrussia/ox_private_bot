---
title: "Исследование технологий — Платёжные решения и Telegram Bot API"
created_by: "Research Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Исследование технологий: Платёжные решения и Telegram Bot API

## 1. TRON Blockchain Monitoring (USDT TRC20)

### 1.1 Обзор

USDT на TRON (TRC20) — наиболее популярный стейблкоин для переводов. Низкие комиссии ($1-2), высокая скорость (3-5 секунд на блок), широкое adoption.

**USDT TRC20 Contract Address:**
```
TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t
```

### 1.2 API для мониторинга

#### TronGrid API (рекомендуется)

TronGrid — официальный API-провайдер от TRON Foundation. Бесплатный tier достаточен для ~1000 транзакций/месяц.

**Base URL:** `https://api.trongrid.io`

**Ключевые endpoints:**

```
# Получить TRC20 транзакции аккаунта
GET /v1/accounts/{address}/transactions/trc20

# Параметры:
#   only_confirmed=true  — только подтверждённые
#   only_to=true         — только входящие
#   contract_address=TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t  — фильтр по USDT
#   min_timestamp={unix_ms}  — с определённого времени
#   limit=200            — количество записей (макс 200)
#   order_by=block_timestamp,desc

# Получить информацию о транзакции
GET /v1/transactions/{txid}

# Получить текущий блок
GET /wallet/getnowblock
```

**Rate Limits (бесплатный план):**
- 15 запросов/секунду
- 50,000 запросов/день
- Достаточно для polling каждые 10-30 секунд

**Аутентификация:**
```
Header: TRON-PRO-API-KEY: <your-api-key>
```

Регистрация ключа: https://www.trongrid.io/dashboard

#### Альтернативные API

| Провайдер | URL | Особенности |
|-----------|-----|-------------|
| TronGrid | api.trongrid.io | Официальный, бесплатный tier |
| TronStack | tronstack.io | Платный, выше rate limits |
| GetBlock | getblock.io | Мульти-блокчейн, платный |
| Ankr | rpc.ankr.com/tron | RPC-ноды |

### 1.3 Python-библиотеки

#### tronpy (рекомендуется)

```bash
pip install tronpy
```

```python
from tronpy import Tron
from tronpy.providers import HTTPProvider

# Подключение к mainnet
client = Tron(HTTPProvider("https://api.trongrid.io", api_key="YOUR_KEY"))

# USDT contract
USDT_CONTRACT = "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t"

# Получить баланс USDT
contract = client.get_contract(USDT_CONTRACT)
balance = contract.functions.balanceOf("TARGET_ADDRESS")
# balance в Sun (6 decimals): balance / 1_000_000 = USDT
```

#### Прямые HTTP-запросы (httpx/aiohttp)

```python
import httpx

TRONGRID_API = "https://api.trongrid.io"
USDT_CONTRACT = "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t"
WALLET_ADDRESS = "TARGET_WALLET_ADDRESS"

async def get_usdt_transfers(wallet: str, since_timestamp: int = 0):
    """Получить входящие USDT TRC20 переводы."""
    async with httpx.AsyncClient() as client:
        response = await client.get(
            f"{TRONGRID_API}/v1/accounts/{wallet}/transactions/trc20",
            params={
                "only_confirmed": "true",
                "only_to": "true",
                "contract_address": USDT_CONTRACT,
                "min_timestamp": since_timestamp,
                "limit": 200,
                "order_by": "block_timestamp,desc",
            },
            headers={"TRON-PRO-API-KEY": "YOUR_KEY"},
        )
        data = response.json()
        return data.get("data", [])
```

### 1.4 Подход к мониторингу платежей

#### Архитектура: Polling + Unique Amount

```
Пользователь                    Бот                         TRON Monitor
    |                            |                               |
    |--- Выбирает тариф ------→ |                               |
    |                            |--- Генерирует уникальную --→  |
    |                            |    сумму ($650.37)            |
    |←-- Адрес кошелька --------|                               |
    |    + точная сумма          |                               |
    |                            |                               |
    |--- Переводит USDT -----→  |                               |
    |                            |                               |
    |                            |←-- Polling каждые 15с --------|
    |                            |    Новая TX? Сумма совпала?   |
    |                            |    Confirmations >= 20?       |
    |                            |                               |
    |←-- Подтверждение ----------|                               |
```

**Уникальная сумма (Unique Amount Approach):**
- К базовой цене ($650) добавляется случайная дробная часть ($0.01-$0.99)
- Это уникально идентифицирует платёж без memo/comment
- Пример: $650.37, $650.82, $1000.14
- Пользователь переводит ТОЧНУЮ сумму
- Мониторинг сверяет amount + wallet address

**Альтернатива — Unique Wallet per Payment:**
- Генерировать уникальный кошелёк для каждого платежа
- Плюс: 100% надёжность идентификации
- Минус: управление множеством кошельков, сбор средств

#### Confirmation Thresholds

| Сумма | Рекомендуемые подтверждения | Время ожидания |
|-------|-----------------------------|----------------|
| < $100 | 1 (уже confirmed) | ~3-5 сек |
| $100 - $1000 | 20 | ~1 мин |
| > $1000 | 20-40 | ~1-2 мин |

**Для OX Private Bot ($650-1500):** рекомендуется 20 подтверждений (~1 мин).

TronGrid возвращает транзакции с `only_confirmed=true` только после 20 подтверждений на mainnet (стандарт сети TRON).

### 1.5 Комиссии TRON

| Операция | Комиссия |
|----------|----------|
| USDT TRC20 перевод (с energy) | 0 TRX (~$0) |
| USDT TRC20 перевод (без energy) | ~13 TRX (~$1.5-3.0) |
| Заморозка TRX для energy | Требуется ~32,000 TRX |

**Комиссию платит отправитель.** Получатель не несёт расходов.

### 1.6 Best Practices

1. **Polling interval:** 10-15 секунд — оптимальный баланс между отзывчивостью и rate limits
2. **Timeout платежа:** 60 минут. Если оплата не поступила — пометить как expired
3. **Idempotency:** Хранить `transaction_id` (txid) в БД для предотвращения дублирования
4. **Double-spend protection:** Проверять `only_confirmed=true`, не принимать unconfirmed TX
5. **Amount tolerance:** Допуск +-$0.001 при сравнении сумм (из-за precision)
6. **Fallback:** Если TronGrid недоступен — использовать альтернативный провайдер (GetBlock, Ankr)
7. **Alerting:** Уведомлять админа при: ошибке мониторинга, подозрительной TX, timeout

---

## 2. TON Blockchain Monitoring (USDT Jetton)

### 2.1 Обзор

USDT на TON (Jetton стандарт) — быстрорастущий сегмент после нативной интеграции Tether в TON. Крайне низкие комиссии (~$0.01), мгновенные подтверждения (~5 сек).

**USDT Jetton Master Contract Address (TON Mainnet):**
```
EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs
```

### 2.2 API для мониторинга

#### TON API (tonapi.io) — рекомендуется

**Base URL:** `https://tonapi.io/v2`

**Ключевые endpoints:**

```
# Получить jetton-переводы на аккаунт
GET /v2/accounts/{account_id}/jettons/{jetton_id}/history
#   Параметры: limit, before_lt, start_date, end_date

# Получить все jetton-переводы аккаунта
GET /v2/accounts/{account_id}/events

# Получить информацию о транзакции
GET /v2/events/{event_id}

# Получить баланс jetton
GET /v2/accounts/{account_id}/jettons/{jetton_id}

# WebSocket подписка (Streaming API) — для real-time мониторинга
# SSE: GET /v2/sse/accounts/transactions?accounts={account_id}
```

**Rate Limits:**
- Бесплатный: 1 запрос/сек
- Платный (tonapi.io/pricing): от $29/мес — 10 RPS
- Для нашего масштаба (~1000/мес) бесплатного достаточно при polling; для SSE нужен платный

**Аутентификация:**
```
Header: Authorization: Bearer <your-api-key>
```

Регистрация: https://tonconsole.com

#### TON Center (toncenter.com)

**Base URL:** `https://toncenter.com/api/v3`

```
# Получить jetton-переводы
GET /api/v3/jetton/transfers
#   Параметры: owner_address, jetton_master, direction=in, limit, offset

# Получить транзакции аккаунта
GET /api/v3/transactions
#   Параметры: account, limit, offset
```

**Rate Limits:**
- Бесплатный: 1 запрос/сек
- С API key: 10 запросов/сек

#### Альтернативные API

| Провайдер | URL | Особенности |
|-----------|-----|-------------|
| TON API (tonapi.io) | tonapi.io | Рекомендуется, SSE streaming |
| TON Center | toncenter.com | Официальный, REST API |
| TON Console | tonconsole.com | Dashboard + API key management |
| GetBlock | getblock.io | RPC-ноды TON |
| Orbs TON Access | ton.access.orbs.network | Бесплатные RPC-ноды |

### 2.3 Python-библиотеки

#### pytoniq (рекомендуется)

```bash
pip install pytoniq
```

```python
from pytoniq import LiteBalancer

# Подключение к mainnet
provider = await LiteBalancer.from_mainnet_config(trust_level=2)
await provider.start_up()

# Получить данные аккаунта
account = await provider.get_account_state("WALLET_ADDRESS")
```

#### tonutils (высокоуровневая)

```bash
pip install tonutils
```

```python
from tonutils.client import ToncenterClient

client = ToncenterClient(api_key="YOUR_KEY", is_testnet=False)
```

#### Прямые HTTP-запросы через tonapi.io

```python
import httpx

TONAPI_BASE = "https://tonapi.io/v2"
USDT_JETTON = "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs"
WALLET_ADDRESS = "TARGET_WALLET_ADDRESS"  # В raw или user-friendly формате

async def get_usdt_jetton_transfers(wallet: str, limit: int = 50):
    """Получить входящие USDT Jetton переводы через TON API."""
    async with httpx.AsyncClient() as client:
        response = await client.get(
            f"{TONAPI_BASE}/accounts/{wallet}/jettons/{USDT_JETTON}/history",
            params={"limit": limit},
            headers={"Authorization": "Bearer YOUR_API_KEY"},
        )
        data = response.json()
        return data.get("events", [])
```

#### SSE (Server-Sent Events) для real-time мониторинга

```python
import httpx_sse

TONAPI_BASE = "https://tonapi.io/v2"

async def stream_transactions(wallet: str):
    """Real-time мониторинг транзакций через SSE."""
    async with httpx.AsyncClient() as client:
        async with httpx_sse.aconnect_sse(
            client,
            "GET",
            f"{TONAPI_BASE}/sse/accounts/transactions",
            params={"accounts": wallet},
            headers={"Authorization": "Bearer YOUR_API_KEY"},
        ) as event_source:
            async for event in event_source.aiter_sse():
                if event.data:
                    tx_data = json.loads(event.data)
                    # Обработать транзакцию
                    await process_ton_transaction(tx_data)
```

### 2.4 Подход к мониторингу платежей

#### Архитектура: SSE Streaming + Comment/Unique Amount

```
Пользователь                    Бот                         TON Monitor
    |                            |                               |
    |--- Выбирает тариф ------→ |                               |
    |                            |--- Генерирует payment_id --→  |
    |                            |    (уникальная сумма ИЛИ      |
    |                            |     comment к переводу)        |
    |←-- Адрес кошелька --------|                               |
    |    + сумма + comment       |                               |
    |                            |                               |
    |--- Переводит USDT -----→  |                               |
    |    (с comment)             |                               |
    |                            |←-- SSE stream event ---------|
    |                            |    TX detected!               |
    |                            |    Comment/amount match?      |
    |                            |                               |
    |←-- Подтверждение ----------|                               |
```

**Идентификация платежа в TON:**

1. **Comment (memo)** — TON поддерживает текстовые комментарии к переводам. Можно генерировать уникальный код (например, `OX-A7B3C9`) и просить пользователя указать его при переводе. Это самый надёжный метод.

2. **Unique Amount** — аналогично TRON подходу. Добавлять уникальные центы к сумме.

3. **TON Connect** — интеграция с кошельком пользователя для автоматической идентификации отправителя (см. раздел 2.5).

**Рекомендация для OX Private Bot:** Comment-based identification как основной метод + Unique Amount как fallback.

#### Confirmation в TON

TON имеет быстрый финализм:
- **Finality time:** ~5-6 секунд (один блок masterchain)
- **Рекомендация:** 1 подтверждение достаточно для сумм до $10,000
- **В tonapi.io:** транзакции в ответе API уже подтверждены

### 2.5 TON Connect

TON Connect — протокол для подключения TON-кошельков к приложениям (аналог WalletConnect).

**Зачем для OX Private Bot:**
- Верификация кошелька пользователя (знаем адрес отправителя)
- Автоматическое создание транзакции с нужными параметрами
- Пользователю не нужно вручную копировать адрес и comment

**Библиотека:**
```bash
pip install pytonconnect
```

```python
from pytonconnect import TonConnect

connector = TonConnect(
    manifest_url="https://your-domain.com/tonconnect-manifest.json"
)

# Генерация ссылки для подключения кошелька
wallets_list = connector.get_wallets()
connect_url = await connector.connect(wallets_list[0])

# После подключения — отправка транзакции
transaction = {
    "valid_until": int(time.time()) + 600,  # 10 минут
    "messages": [
        {
            "address": "RECIPIENT_JETTON_WALLET",
            "amount": "50000000",  # в нанотон для gas
            "payload": "..."  # jetton transfer payload
        }
    ]
}
await connector.send_transaction(transaction)
```

**Ограничение:** TON Connect работает через deep links и QR-коды. В Telegram-боте можно использовать через WebApp (Mini App) или кнопку с deep link.

### 2.6 Комиссии TON

| Операция | Комиссия |
|----------|----------|
| USDT Jetton перевод | ~0.05-0.1 TON (~$0.15-0.50) |
| Обычный TON перевод | ~0.005 TON (~$0.01-0.03) |
| Storage fee (кошелёк) | Минимальная |

**Комиссию платит отправитель.** Одна из самых дешёвых сетей.

### 2.7 Best Practices

1. **SSE vs Polling:** SSE через tonapi.io предпочтительнее polling — мгновенные уведомления, меньше нагрузки
2. **Comment validation:** Регистронезависимое сравнение, trim пробелов, поддержка Unicode
3. **Jetton wallet address:** Для проверки баланса нужен jetton wallet address пользователя (не master contract) — получается через API
4. **Timeout:** 30-60 минут для ожидания платежа
5. **Idempotency:** Хранить `event_id` / `lt` (logical time) для предотвращения дублей
6. **Fallback:** Если tonapi.io недоступен — переключиться на toncenter.com
7. **TON Connect fallback:** Если пользователь не может использовать TON Connect — ручной перевод с comment

---

## 3. YooKassa СБП (Система быстрых платежей)

### 3.1 Обзор

YooKassa (ЮKassa, ex-Яндекс.Касса) — крупнейший платёжный агрегатор в России. СБП — мгновенные платежи между банками через QR-код или deep link.

**Преимущества СБП через YooKassa:**
- Мгновенное зачисление (секунды)
- Низкая комиссия по сравнению с картами
- Не требует ввода карточных данных
- Поддержка большинства банков РФ

### 3.2 API интеграция

**Base URL:** `https://api.yookassa.ru/v3`

**Аутентификация:** HTTP Basic Auth
```
Username: <shop_id>
Password: <secret_key>
```

#### Создание платежа (СБП)

```
POST /v3/payments
Content-Type: application/json
Idempotence-Key: <unique-uuid>
Authorization: Basic <base64(shop_id:secret_key)>
```

```json
{
  "amount": {
    "value": "65000.00",
    "currency": "RUB"
  },
  "payment_method_data": {
    "type": "sbp"
  },
  "confirmation": {
    "type": "redirect",
    "return_url": "https://t.me/YourBot"
  },
  "capture": true,
  "description": "Подписка OX Private Club — 3 месяца",
  "metadata": {
    "user_id": "12345",
    "plan": "3_months",
    "telegram_id": "987654321"
  }
}
```

**Ответ содержит:**
```json
{
  "id": "payment-uuid",
  "status": "pending",
  "confirmation": {
    "type": "redirect",
    "confirmation_url": "https://yoomoney.ru/checkout/payments/v2/..."
  }
}
```

`confirmation_url` — ссылка на страницу оплаты СБП (QR-код или redirect в банковское приложение).

#### Проверка статуса платежа

```
GET /v3/payments/{payment_id}
Authorization: Basic <base64(shop_id:secret_key)>
```

#### Возврат платежа

```
POST /v3/refunds
Idempotence-Key: <unique-uuid>

{
  "payment_id": "payment-uuid",
  "amount": {
    "value": "65000.00",
    "currency": "RUB"
  }
}
```

### 3.3 Webhooks

YooKassa уведомляет о статусах платежей через webhooks.

**Настройка:** Личный кабинет YooKassa → Настройки → HTTP-уведомления

**Events:**
| Event | Описание |
|-------|----------|
| `payment.succeeded` | Платёж успешно завершён |
| `payment.waiting_for_capture` | Ожидает подтверждения (если capture=false) |
| `payment.canceled` | Платёж отменён |
| `refund.succeeded` | Возврат выполнен |

**Формат webhook:**
```json
{
  "type": "notification",
  "event": "payment.succeeded",
  "object": {
    "id": "payment-uuid",
    "status": "succeeded",
    "amount": {"value": "65000.00", "currency": "RUB"},
    "payment_method": {
      "type": "sbp",
      "id": "method-uuid"
    },
    "metadata": {
      "user_id": "12345",
      "plan": "3_months",
      "telegram_id": "987654321"
    },
    "created_at": "2026-02-24T12:00:00.000+00:00"
  }
}
```

#### Верификация webhook

```python
import hashlib
import hmac

def verify_yookassa_webhook(body: bytes, signature: str, secret_key: str) -> bool:
    """Верификация подлинности webhook от YooKassa."""
    # YooKassa отправляет IP-based verification
    # Проверять IP отправителя: 185.71.76.0/27, 185.71.77.0/27, 77.75.153.0/25
    # Или использовать webhook secret (если настроен)
    pass
```

**IP-адреса YooKassa для whitelist:**
```
185.71.76.0/27
185.71.77.0/27
77.75.153.0/25
77.75.156.11
77.75.156.35
```

### 3.4 Python SDK

```bash
pip install yookassa
```

```python
from yookassa import Configuration, Payment

Configuration.account_id = "SHOP_ID"
Configuration.secret_key = "SECRET_KEY"

# Создать платёж СБП
payment = Payment.create({
    "amount": {
        "value": "65000.00",
        "currency": "RUB"
    },
    "payment_method_data": {
        "type": "sbp"
    },
    "confirmation": {
        "type": "redirect",
        "return_url": "https://t.me/YourBot"
    },
    "capture": True,
    "description": "Подписка OX Private Club — 3 месяца",
    "metadata": {
        "user_id": "12345",
        "plan": "3_months",
        "telegram_id": "987654321"
    }
}, idempotency_key="unique-uuid-here")

# URL для оплаты
payment_url = payment.confirmation.confirmation_url

# Проверить статус
payment_info = Payment.find_one("payment-uuid")
print(payment_info.status)  # "succeeded" | "pending" | "canceled"
```

### 3.5 Комиссии YooKassa

| Метод оплаты | Комиссия мерчанта | Комиссия пользователя |
|--------------|-------------------|-----------------------|
| СБП | 0.4-0.7% | 0% |
| Банковские карты | 2.8-3.5% | 0% |
| ЮMoney (кошелёк) | 3% | 0% |
| Apple Pay / Google Pay | 2.8-3.5% | 0% |

**СБП — самый дешёвый метод.** При подписке $650 (≈65,000 RUB): комиссия ~260-455 RUB.

**Минимальные суммы:** Нет минимальной суммы для СБП.

**Лимиты:** До 600,000 RUB за один платёж (зависит от банка отправителя).

### 3.6 Best Practices

1. **Idempotence-Key:** ОБЯЗАТЕЛЬНО использовать для каждого запроса создания платежа (UUID v4)
2. **Metadata:** Хранить `telegram_id`, `user_id`, `plan` в metadata для привязки платежа к пользователю
3. **Webhook reliability:** Реализовать idempotent обработку (платёж может прийти дважды)
4. **Polling fallback:** Если webhook не пришёл в течение 5 минут — polling статуса платежа
5. **Return URL:** Использовать `https://t.me/YourBot` для возврата в бота после оплаты
6. **Валюта:** YooKassa работает в RUB. Конвертация USD→RUB на стороне бота (актуальный курс)
7. **Тестовый режим:** Использовать тестовый shop_id для разработки

---

## 4. Telegram Bot API — Инвайт-ссылки и управление участниками

### 4.1 createChatInviteLink

Создание одноразовой инвайт-ссылки для приватного канала/чата.

```python
# aiogram 3.x
from aiogram import Bot

bot = Bot(token="BOT_TOKEN")

invite_link = await bot.create_chat_invite_link(
    chat_id=PRIVATE_CHANNEL_ID,    # ID приватного канала/чата
    name="OX-User-12345",          # Имя ссылки (для идентификации)
    member_limit=1,                 # Одноразовая ссылка (1 использование)
    expire_date=datetime.now() + timedelta(hours=24),  # Валидна 24 часа
    creates_join_request=False,     # Не требовать approve (пользователь уже одобрен)
)

# invite_link.invite_link = "https://t.me/+abc123..."
```

**Параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `chat_id` | int/str | ID канала/чата (бот должен быть администратором) |
| `name` | str | Имя ссылки (до 32 символов) |
| `expire_date` | datetime | Дата истечения |
| `member_limit` | int | Макс. использований (1-99999). 1 = одноразовая |
| `creates_join_request` | bool | Требовать одобрения вступления |

### 4.2 revokeChatInviteLink

Отзыв ранее созданной ссылки (деактивация).

```python
await bot.revoke_chat_invite_link(
    chat_id=PRIVATE_CHANNEL_ID,
    invite_link="https://t.me/+abc123..."
)
```

**Когда использовать:**
- После использования ссылки (для безопасности)
- При истечении подписки (если ссылка ещё не использована)
- При бане пользователя

### 4.3 banChatMember / unbanChatMember

Управление доступом при истечении подписки.

```python
# Удалить из канала при истечении подписки
await bot.ban_chat_member(
    chat_id=PRIVATE_CHANNEL_ID,
    user_id=USER_TELEGRAM_ID,
    revoke_messages=False,  # Не удалять сообщения пользователя
)

# Разбанить (для возможности повторного вступления при продлении)
await bot.unban_chat_member(
    chat_id=PRIVATE_CHANNEL_ID,
    user_id=USER_TELEGRAM_ID,
    only_if_banned=True,
)
```

**Важно:** После `ban_chat_member` пользователь не может вступить обратно, пока не вызван `unban_chat_member`. Для workflow продления: unban → create new invite link → отправить ссылку.

### 4.4 getChatMember

Проверка статуса участника в канале/чате.

```python
member = await bot.get_chat_member(
    chat_id=PRIVATE_CHANNEL_ID,
    user_id=USER_TELEGRAM_ID,
)

# member.status: "creator" | "administrator" | "member" | "restricted" | "left" | "kicked"
is_active = member.status in ("creator", "administrator", "member")
```

**Использование:**
- Проверка, что пользователь действительно в канале
- Синхронизация статусов (если пользователь ушёл сам)
- Health checks подписок

### 4.5 ChatMemberUpdated (Events)

Отслеживание вступления/выхода участников.

```python
from aiogram import Router, F
from aiogram.types import ChatMemberUpdated

router = Router()

@router.chat_member(F.chat.id == PRIVATE_CHANNEL_ID)
async def on_member_update(event: ChatMemberUpdated):
    """Обработка изменений участников канала."""
    old_status = event.old_chat_member.status
    new_status = event.new_chat_member.status
    user = event.new_chat_member.user

    if old_status in ("left", "kicked") and new_status == "member":
        # Пользователь вступил — активировать подписку
        await activate_subscription(user.id)

    elif old_status == "member" and new_status in ("left", "kicked"):
        # Пользователь ушёл/кикнут — деактивировать
        await deactivate_subscription(user.id)
```

**Важно:** Для получения `chat_member` updates бот должен быть администратором канала/чата.

### 4.6 Inline Keyboards для воронки

```python
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton

# Выбор тарифа
plan_keyboard = InlineKeyboardMarkup(inline_keyboard=[
    [InlineKeyboardButton(
        text="3 месяца — $650",
        callback_data="plan:3months"
    )],
    [InlineKeyboardButton(
        text="6 месяцев — $1,000",
        callback_data="plan:6months"
    )],
    [InlineKeyboardButton(
        text="12 месяцев — $1,500",
        callback_data="plan:12months"
    )],
])

# Выбор метода оплаты
payment_keyboard = InlineKeyboardMarkup(inline_keyboard=[
    [InlineKeyboardButton(
        text="USDT (TRON TRC20)",
        callback_data="pay:usdt_trc20"
    )],
    [InlineKeyboardButton(
        text="USDT (TON)",
        callback_data="pay:usdt_ton"
    )],
    [InlineKeyboardButton(
        text="СБП (Россия)",
        callback_data="pay:sbp"
    )],
])
```

### 4.7 Best Practices для Telegram Bot API

1. **Бот как администратор:** Бот должен быть администратором канала/чата с правами: invite users, ban users
2. **Одноразовые ссылки:** Всегда `member_limit=1` для безопасности
3. **Expire date:** 24 часа — достаточно для вступления после оплаты
4. **Revoke after use:** Отзывать ссылки после использования или истечения
5. **ChatMemberUpdated:** Подписаться на events для синхронизации состояний
6. **Rate limits:** Telegram Bot API: 30 сообщений/сек в один чат, 20 сообщений/мин в один чат для группы. Для инвайт-ссылок лимитов практически нет при нашем масштабе (~1000/мес)
7. **Error handling:** Обрабатывать `ChatNotFound`, `BotKicked`, `NotEnoughRightsToInvite`

---

## 5. Сравнительная таблица платёжных решений

| Параметр | USDT TRC20 (TRON) | USDT TON (Jetton) | СБП (YooKassa) |
|----------|-------------------|--------------------|-----------------|
| **Комиссия получателя** | 0% | 0% | 0.4-0.7% |
| **Комиссия отправителя** | ~$1-3 (energy) | ~$0.15-0.50 | 0% |
| **Время подтверждения** | ~1 мин (20 блоков) | ~5-6 сек (1 блок) | Мгновенно |
| **API мониторинга** | TronGrid (бесплатный) | TON API (бесплатный/платный) | YooKassa API |
| **Python SDK** | tronpy + httpx | pytoniq + httpx | yookassa SDK |
| **Идентификация платежа** | Unique Amount | Comment / Unique Amount | metadata (автоматически) |
| **Надёжность** | Высокая (TRON стабильна) | Высокая (TON быстро растёт) | Очень высокая (банковская) |
| **Целевая аудитория** | Крипто-пользователи глобально | TON/Telegram крипто-пользователи | Россия |
| **Лимиты на платёж** | Без лимитов | Без лимитов | До 600,000 RUB |
| **KYC для получателя** | Нет | Нет | Да (юрлицо/ИП) |
| **Регуляторные риски** | Средние (крипто) | Средние (крипто) | Низкие (банковская система) |
| **Сложность интеграции** | Средняя | Средняя | Низкая (SDK) |
| **Real-time мониторинг** | Polling (10-15 сек) | SSE streaming (мгновенно) | Webhook (мгновенно) |

### Стоимость комиссий при типичных платежах

| Тариф | USDT TRC20 | USDT TON | СБП (0.5%) |
|-------|------------|----------|------------|
| 3 мес / $650 | ~$0 (получатель) | ~$0 (получатель) | ~$3.25 |
| 6 мес / $1,000 | ~$0 (получатель) | ~$0 (получатель) | ~$5.00 |
| 12 мес / $1,500 | ~$0 (получатель) | ~$0 (получатель) | ~$7.50 |

**Примечание:** Для СБП сумма в RUB по текущему курсу. Комиссия зависит от тарифа YooKassa.

---

## 6. Рекомендации по реализации

### 6.1 Приоритеты реализации платёжных методов

| Приоритет | Метод | Обоснование |
|-----------|-------|-------------|
| **P0 (MVP)** | USDT TRC20 | Основная аудитория, самый распространённый USDT |
| **P0 (MVP)** | USDT TON | Telegram-нативная аудитория, быстрые подтверждения |
| **P1** | СБП (YooKassa) | RU-аудитория, фиат-альтернатива |

### 6.2 Архитектура платёжного модуля

```
payments/
├── base.py              # Абстрактный PaymentProcessor
├── tron_monitor.py      # TRON TRC20 USDT мониторинг
├── ton_monitor.py       # TON USDT Jetton мониторинг
├── yookassa_handler.py  # YooKassa СБП обработка
├── models.py            # Payment, PaymentMethod, Transaction
├── tasks.py             # Фоновые задачи мониторинга
└── utils.py             # Конвертация валют, генерация сумм
```

**Паттерн: Strategy**
```python
class PaymentProcessor(ABC):
    @abstractmethod
    async def create_payment(self, user, plan) -> PaymentRequest: ...

    @abstractmethod
    async def check_payment(self, payment_id) -> PaymentStatus: ...

    @abstractmethod
    async def start_monitoring(self): ...

class TronUSDTProcessor(PaymentProcessor): ...
class TonUSDTProcessor(PaymentProcessor): ...
class YooKassaSBPProcessor(PaymentProcessor): ...
```

### 6.3 Мониторинг блокчейнов — общая архитектура

```
                    ┌─────────────────────┐
                    │   Payment Service   │
                    │  (Django + Celery)  │
                    └──────┬──────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
     ┌────────▼───┐  ┌────▼────┐  ┌───▼──────┐
     │ TRON       │  │ TON     │  │ YooKassa │
     │ Monitor    │  │ Monitor │  │ Handler  │
     │ (polling)  │  │ (SSE)   │  │ (webhook)│
     └────────────┘  └─────────┘  └──────────┘
           │              │             │
           ▼              ▼             ▼
     ┌─────────────────────────────────────┐
     │         PostgreSQL                  │
     │  payments_payment                   │
     │  payments_transaction               │
     └─────────────────────────────────────┘
```

### 6.4 Рекомендуемые библиотеки

| Назначение | Библиотека | Версия | Примечание |
|------------|-----------|--------|------------|
| TRON API | `httpx` | 0.27+ | Async HTTP клиент для TronGrid |
| TRON SDK | `tronpy` | 0.4+ | Опционально, для сложных операций |
| TON API | `httpx` + `httpx-sse` | 0.27+ | Для TON API + SSE streaming |
| TON SDK | `pytoniq` | 0.1+ | Опционально, для лёгкого клиента |
| TON Connect | `pytonconnect` | 0.3+ | Для аутентификации кошелька |
| YooKassa | `yookassa` | 3.x | Официальный SDK |
| Telegram | `aiogram` | 3.x | Уже в стеке |
| Task Queue | `celery` или `APScheduler` | 5.x / 3.x | Фоновые задачи мониторинга |

### 6.5 Безопасность платёжного модуля

1. **Приватные ключи** — НИКОГДА не хранить в коде. Только ENV vars.
2. **Double-spend protection** — проверять `only_confirmed`, хранить txid в БД.
3. **Amount verification** — строгая проверка суммы с tolerance не более $0.01.
4. **Rate limiting** — ограничивать количество создаваемых платежей (1 активный платёж на пользователя).
5. **Timeout** — автоматически отменять платежи через 60 мин.
6. **Audit logging** — логировать все платёжные события через AuditLogService.
7. **IP whitelist** — для YooKassa webhooks ограничить IP-адреса.
8. **HMAC verification** — если YooKassa предоставляет подпись, верифицировать.
9. **Webhook retry** — обрабатывать повторные webhooks идемпотентно.
10. **Alerting** — уведомлять админа о: неуспешных платежах, ошибках мониторинга, подозрительной активности.

### 6.6 Тестирование

| Платёжный метод | Тестовая среда |
|-----------------|----------------|
| TRON TRC20 | Shasta Testnet (`api.shasta.trongrid.io`) |
| TON Jetton | TON Testnet (`testnet.tonapi.io`) |
| YooKassa | Тестовый магазин (sandbox mode) |

---

*Документ создан: Research Agent | Дата: 2026-02-24*
