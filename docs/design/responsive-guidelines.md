---
title: "OX Private Bot - Responsive & Accessibility Guidelines"
created_by: "UI Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Responsive & Accessibility Guidelines

> Правила адаптивной вёрстки, доступности и Telegram Bot форматирования

---

## 1. Breakpoints

| Token | Value | Тип устройства | Columns | Margin |
|-------|-------|----------------|---------|--------|
| `sm` | 640px | Мобильные (portrait) | 4 | 16px |
| `md` | 768px | Планшеты (portrait) | 8 | 24px |
| `lg` | 1024px | Планшеты (landscape) / small desktop | 12 | 32px |
| `xl` | 1280px | Desktop | 12 | 32px |
| `2xl` | 1536px | Large desktop | 12 | 32px |

### Mobile-first подход

CSS пишется от мобильного и расширяется media queries:

```css
/* Base styles (mobile) */
.grid-kpi {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* Tablet */
@media (min-width: 768px) {
  .grid-kpi {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop */
@media (min-width: 1280px) {
  .grid-kpi {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

---

## 2. Layout Adaptations

### 2.1. Sidebar Behavior

| Viewport | Sidebar | Content |
|----------|---------|---------|
| `2xl` (>= 1536px) | Expanded (260px), sticky | Full width - 260px |
| `xl` (>= 1280px) | Expanded (260px), sticky | Full width - 260px |
| `lg` (>= 1024px) | Collapsed (72px), icons only | Full width - 72px |
| `md` (>= 768px) | Hidden, hamburger menu | Full width |
| `sm` (< 768px) | Hidden, hamburger menu | Full width |

#### Mobile Sidebar (md and below)

```
Trigger: Hamburger icon в Header (left side)
Behavior: Slide-in drawer from left
Width: 280px
Overlay: surface-modal-overlay
Z-index: z-modal (50)
Close: overlay click, X button, Escape, swipe left

+------+-----------------------------+
|      |                             |
| SIDE |      OVERLAY (dimmed)       |
| BAR  |                             |
| 280px|                             |
|      |                             |
+------+-----------------------------+
```

### 2.2. Header Adaptation

| Viewport | Left | Right |
|----------|------|-------|
| `xl+` | Breadcrumbs (full) | Search (visible), Bell, User (name + avatar) |
| `lg` | Breadcrumbs (truncated) | Search (icon, expandable), Bell, User (avatar only) |
| `md` | Hamburger + Page title | Search (icon), Bell, User (avatar) |
| `sm` | Hamburger + Page title (truncated) | Bell, User (avatar) |

### 2.3. Page Content

| Viewport | Content padding | Max-width |
|----------|----------------|-----------|
| `2xl` | 32px | 1440px - sidebar |
| `xl` | 32px | 1280px - sidebar |
| `lg` | 24px | 100% - sidebar |
| `md` | 16px | 100% |
| `sm` | 16px | 100% |

---

## 3. Component Responsive Patterns

### 3.1. KPI Cards Grid

```
2xl / xl:  [Card] [Card] [Card] [Card]    ← 4 columns
lg / md:   [Card] [Card]                   ← 2 columns
           [Card] [Card]
sm:        [Card]                           ← 1 column
           [Card]
           [Card]
           [Card]
```

### 3.2. Table Responsive Strategy

Таблицы -- основной компонент Admin Panel. Две стратегии адаптации:

#### Strategy A: Horizontal Scroll (default)

Для таблиц с 5+ колонками (Applications, Users, Payments).

```
Desktop (xl+):
  Все колонки видимы, fixed layout

Tablet (md-lg):
  Основные колонки видимы (name, status, date, actions)
  Второстепенные скрыты (email, source, metadata)
  Horizontal scroll для доступа к скрытым

Mobile (sm):
  Container с overflow-x: auto
  Min-width на таблице: 640px
  Sticky первая колонка (name) + последняя (actions)

+-------+-------------------------------------+-------+
| Name  | ← scrollable columns →              | Acts  |
| (fix) |                                     | (fix) |
+-------+-------------------------------------+-------+

Visual hint: gradient fade на краях скролла
```

#### Strategy B: Card View (alternative)

Для простых таблиц или мобильного просмотра.

```
Desktop: Standard table
Mobile:  Stack of cards

+--------------------------------------------+
|  [Avatar]  John Doe           [Badge: Active]
|  @johndoe
|  Joined: 15.01.2026
|  Subscription: 6 months ($1000)
|  [View] [Edit]
+--------------------------------------------+
|  [Avatar]  Jane Smith         [Badge: Expired]
|  @janesmith
|  ...
+--------------------------------------------+

Card:
  Padding: 16px
  Border: 1px solid neutral-200
  Border-radius: radius-DEFAULT
  Margin-bottom: 8px
```

#### Column Priority

Определяет какие колонки скрываются первыми:

| Priority | Visibility | Примеры |
|----------|-----------|---------|
| 1 (essential) | Always visible | Name/User, Status, Actions |
| 2 (important) | Hidden < md | Date, Amount, Plan |
| 3 (secondary) | Hidden < lg | Email, Source, Method |
| 4 (extra) | Hidden < xl | ID, Timestamps, Metadata |

### 3.3. Charts

| Viewport | Behavior |
|----------|----------|
| `xl+` | 2 columns grid, full legend, full axis labels |
| `lg` | 2 columns grid, compact legend |
| `md` | 1 column stack, full width each, legend below |
| `sm` | 1 column, min-height 200px, legend as dropdown/toggle |

#### Chart-specific adaptations

```
Funnel chart:
  xl+: Horizontal bars with labels to the right
  md:  Horizontal bars, labels above
  sm:  Vertical stacked view, each step as a row

Line/Area charts:
  xl+: Full X-axis labels (every point)
  md:  Every 2nd/3rd label
  sm:  First, middle, last labels only

Pie/Donut:
  xl+: Chart + right-side legend
  md:  Chart + bottom legend
  sm:  Chart (75% width) + bottom legend (scrollable)
```

### 3.4. Forms

| Viewport | Layout |
|----------|--------|
| `xl+` | 2 columns for related fields, max-width 720px |
| `lg` | 2 columns, max-width 720px |
| `md` | 1 column, full width |
| `sm` | 1 column, full width, larger touch targets |

```
Desktop (2-column):
+-------------------+  +-------------------+
| First Name        |  | Last Name         |
+-------------------+  +-------------------+
| Email                                     |
+-------------------------------------------+
| Phone             |  | Country           |
+-------------------+  +-------------------+

Mobile (1-column):
+-------------------------------------------+
| First Name                                |
+-------------------------------------------+
| Last Name                                 |
+-------------------------------------------+
| Email                                     |
+-------------------------------------------+
| Phone                                     |
+-------------------------------------------+
| Country                                   |
+-------------------------------------------+
```

### 3.5. Modals

| Viewport | Size |
|----------|------|
| `xl+` | Centered, max-width по variant (400/560/720px) |
| `md` | Centered, max-width 90vw |
| `sm` | Full-screen sheet (slide up from bottom), border-radius only top |

```
Mobile modal (bottom sheet):
+--------------------------------------------+
|                                            |
|  ════════════════════════════════════════  |
|  ▂▂▂▂ (drag handle, 40px, centered)       |
|                                            |
|  Modal Title                       [Close] |
|  ──────────────────────────────────────    |
|                                            |
|  Content                                   |
|                                            |
|  ──────────────────────────────────────    |
|  [Cancel]  [Action]  (full-width on sm)   |
+--------------------------------------------+

Border-radius: radius-xl (16px) top-left, top-right
Max-height: 90vh
Draggable: drag handle to dismiss
```

### 3.6. Pagination

| Viewport | Layout |
|----------|--------|
| `xl+` | Full: "Showing 1-10 of 156" + page size + page numbers |
| `md` | Compact: page size + page numbers |
| `sm` | Minimal: [<] Page 1 of 16 [>] |

### 3.7. DatePicker / DateRangePicker

| Viewport | Layout |
|----------|--------|
| `xl+` | Dropdown calendar, 2 months side-by-side (range) |
| `md` | Dropdown calendar, 1 month |
| `sm` | Full-screen overlay, 1 month, presets as list |

---

## 4. Touch Targets

### Minimum sizes

| Element | Minimum size | Recommended |
|---------|-------------|-------------|
| Buttons | 44px x 44px | 48px height |
| Links (inline) | 44px touch area (padding) | -- |
| Checkbox / Radio | 44px touch area | 44px x 44px |
| Table row (clickable) | 44px height | 52px |
| Nav items | 44px height | 48px |
| Close buttons | 44px x 44px | -- |
| Icon buttons | 44px x 44px | -- |

### Spacing between touch targets

```
Minimum gap between adjacent touch targets: 8px
Recommended gap: 12px-16px

Buttons in a row (mobile):
  [   Cancel   ] 12px [   Submit   ]
  ← each ≥ 44px height →
```

---

## 5. Accessibility (a11y)

### 5.1. Color Contrast

Все текстовые элементы должны соответствовать **WCAG 2.1 AA**:

| Combination | Ratio | Status |
|------------|-------|--------|
| `neutral-800` on `surface-page` | 13.1:1 | AA Pass |
| `neutral-600` on `surface-card` | 7.0:1 | AA Pass |
| `neutral-500` on `surface-card` | 4.6:1 | AA Pass (large text) |
| `neutral-400` on `surface-card` | 3.5:1 | Decorative only |
| `brand-accent` on `brand-primary` | 8.7:1 | AA Pass |
| `brand-accent` on `surface-card` | 3.1:1 | Large text / icons only |
| `white` on `brand-accent` | 2.8:1 | Large text only |
| `brand-primary` on `brand-accent` | 8.7:1 | AA Pass |
| Status badge text on badge bg | >= 4.5:1 | AA Pass (all states) |

**Правила:**
- Body text: минимум 4.5:1
- Large text (>= 18px bold или >= 24px): минимум 3:1
- UI components (borders, icons): минимум 3:1
- Decorative elements: без требований

### 5.2. Keyboard Navigation

#### Focus Order

```
1. Skip to content link (visually hidden, shown on focus)
2. Sidebar navigation (top to bottom)
3. Header (search, bell, user menu)
4. Page content (top to bottom, left to right)
5. Footer actions
```

#### Focus Styles

```css
/* Default focus ring */
:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--surface-card),
              0 0 0 4px var(--color-brand-accent);
}

/* Focus on dark backgrounds (sidebar) */
.dark :focus-visible {
  box-shadow: 0 0 0 2px var(--color-brand-primary),
              0 0 0 4px var(--color-brand-accent);
}

/* Never use :focus alone for styling (removes outline for mouse users) */
/* Always use :focus-visible */
```

#### Keyboard Shortcuts

| Action | Keys | Context |
|--------|------|---------|
| Search | `Ctrl+K` / `Cmd+K` | Global |
| Close modal/dropdown | `Escape` | Modal, dropdown open |
| Navigate sidebar | `Arrow Up/Down` | Sidebar focused |
| Submit form | `Enter` | Form focused |
| Tab through items | `Tab` / `Shift+Tab` | Always |
| Toggle checkbox | `Space` | Checkbox focused |
| Activate button/link | `Enter` or `Space` | Element focused |

### 5.3. Screen Reader Support

#### Landmark Roles

```html
<nav aria-label="Main navigation">        <!-- Sidebar -->
<header role="banner">                      <!-- Header -->
<main role="main" id="main-content">        <!-- Content -->
<aside aria-label="Notifications">          <!-- Notification panel -->
```

#### ARIA Patterns

| Component | ARIA Pattern |
|-----------|-------------|
| Sidebar | `navigation` landmark, `aria-current="page"` for active |
| Table | `role="grid"`, `aria-sort` on sortable headers |
| Modal | `role="dialog"`, `aria-modal="true"`, focus trap |
| Tabs | `role="tablist"`, `role="tab"`, `role="tabpanel"` |
| Alert/Toast | `role="alert"` (assertive) or `role="status"` (polite) |
| Dropdown | `role="listbox"`, `aria-expanded`, `aria-activedescendant` |
| Tooltip | `role="tooltip"`, `aria-describedby` |
| Loading | `aria-busy="true"` on container, `role="status"` on spinner |
| Pagination | `nav aria-label="Pagination"` |
| Breadcrumb | `nav aria-label="Breadcrumb"` |
| Badge | `aria-label` with full status text |

#### Live Regions

```html
<!-- Toast notifications -->
<div aria-live="polite" aria-atomic="true" class="sr-only">
  <!-- Screen reader announces new toasts -->
</div>

<!-- Table loading -->
<div aria-live="polite">
  <span class="sr-only">Loading data...</span>
</div>

<!-- Dynamic content updates -->
<div aria-live="polite" aria-relevant="additions text">
  Showing 1-10 of 156 results
</div>
```

### 5.4. Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }

  /* Keep opacity transitions (subtle, non-disorienting) */
  .fade-transition {
    transition-duration: 150ms !important;
    transition-property: opacity !important;
  }
}
```

### 5.5. Screen Reader-only Text

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

---

## 6. Telegram Bot Message Formatting

### 6.1. HTML-формат сообщений (aiogram 3.x)

Telegram Bot API поддерживает ограниченный HTML. Все сообщения бота используют единый стиль.

### 6.2. Шаблоны сообщений

#### Welcome Message

```
<b>Добро пожаловать в OX Private Club!</b>

Это закрытое сообщество для предпринимателей и лидеров бизнеса.

Для вступления необходимо:
1. Заполнить анкету
2. Пройти модерацию (до 24ч)
3. Выбрать тариф и оплатить
4. Получить доступ

Нажмите кнопку ниже, чтобы начать.
```

Inline keyboard:
```
[ Заполнить анкету ]
```

#### Questionnaire Question

```
<b>Вопрос {N} из {total}</b>

{question_text}

<i>Отправьте ответ текстовым сообщением</i>
```

Inline keyboard:
```
[ Пропустить ]  [ Отмена ]
```

#### Application Submitted

```
<b>Заявка отправлена!</b>

Ваша заявка принята и будет рассмотрена модератором в течение 24 часов.

Мы уведомим вас о результате в этом чате.
```

#### Application Approved

```
<b>Поздравляем! Ваша заявка одобрена!</b>

Теперь выберите тариф подписки:

<b>3 месяца</b> — $650
<b>6 месяцев</b> — $1 000
<b>12 месяцев</b> — $1 500

Выберите тариф ниже.
```

Inline keyboard:
```
[ 3 мес — $650 ]
[ 6 мес — $1 000 ]
[ 12 мес — $1 500 ]
```

#### Application Rejected

```
<b>Заявка отклонена</b>

К сожалению, ваша заявка не прошла модерацию.

{rejection_reason (если указана)}

Вы можете подать заявку повторно.
```

Inline keyboard:
```
[ Подать заявку заново ]
```

#### Payment Instructions (Crypto)

```
<b>Оплата: {plan_name}</b>

Сумма: <code>{amount} USDT</code>
Сеть: <b>{network}</b> (TRC20 / TON)

Адрес для перевода:
<code>{wallet_address}</code>

<i>Нажмите на адрес, чтобы скопировать</i>

После отправки платежа верификация произойдёт автоматически (обычно 1-5 минут).

Ссылка действительна 60 минут.
```

Inline keyboard:
```
[ Я оплатил ]  [ Отмена ]
```

#### Payment Confirmed

```
<b>Оплата подтверждена!</b>

Тариф: {plan_name}
Сумма: {amount}
Метод: {payment_method}

Ваша подписка активна до: <b>{expiry_date}</b>

Нажмите кнопку ниже, чтобы получить доступ в клуб.
```

Inline keyboard:
```
[ Получить доступ ]
```

#### Subscription Expiring (Notification)

```
<b>Подписка истекает через {days} дн.</b>

Ваша подписка на OX Private Club действует до <b>{expiry_date}</b>.

Продлите подписку, чтобы сохранить доступ.
```

Inline keyboard:
```
[ Продлить подписку ]
```

#### Subscription Expired

```
<b>Подписка истекла</b>

Ваш доступ к OX Private Club приостановлен.

Для возобновления подписки нажмите кнопку ниже.
```

Inline keyboard:
```
[ Возобновить подписку ]
```

### 6.3. Admin Notification Messages

Сообщения в админский Telegram-канал:

#### New Application

```
<b>Новая заявка</b>

Пользователь: {full_name} (@{username})
Telegram ID: <code>{telegram_id}</code>
Дата: {date}

Ответы на анкету:
{question_1}: {answer_1}
{question_2}: {answer_2}
...

Обработайте заявку в админ-панели.
```

#### Payment Received

```
<b>Оплата получена</b>

Пользователь: {full_name} (@{username})
Тариф: {plan_name}
Сумма: <code>{amount}</code>
Метод: {method}
TX Hash: <code>{tx_hash}</code> (если крипто)
Статус: Подтверждено
```

#### Payment Issue

```
<b>Проблема с платежом</b>

Пользователь: {full_name} (@{username})
Сумма: <code>{expected_amount}</code> (ожидалось)
Получено: <code>{received_amount}</code>
Метод: {method}

Требуется ручная проверка!
```

### 6.4. Правила форматирования

| Элемент | Формат | Пример |
|---------|--------|--------|
| Заголовок | `<b>text</b>` | `<b>Заявка одобрена!</b>` |
| Подсказка | `<i>text</i>` | `<i>Нажмите, чтобы скопировать</i>` |
| Код/адрес | `<code>text</code>` | `<code>TRx...abc</code>` |
| Ссылка | `<a href="url">text</a>` | `<a href="...">Открыть панель</a>` |
| Разделитель | Пустая строка | -- |
| Список | Нумерованный или маркеры | `1. Шаг 1` |

### 6.5. Inline Keyboard Guidelines

```yaml
Rules:
  - Max 3 кнопки в ряду (рекомендовано 1-2)
  - Max 5 рядов на сообщение
  - Основное действие: полная ширина, первый ряд
  - Отмена / назад: последний ряд
  - URL-кнопки: добавить emoji ↗ или подобный

Layout patterns:

  Одно действие:
  [ Заполнить анкету ]

  Два действия:
  [ Я оплатил ]  [ Отмена ]

  Выбор тарифа:
  [ 3 мес — $650 ]
  [ 6 мес — $1 000 ]
  [ 12 мес — $1 500 ]

  Навигация:
  [ < Назад ]  [ Далее > ]
```

### 6.6. Длина сообщений

```yaml
Telegram limits:
  - Max message length: 4096 characters
  - Max caption length: 1024 characters
  - Max inline keyboard: 100 buttons total
  - Max callback data: 64 bytes

Recommendations:
  - Держать сообщения короткими (< 500 символов)
  - 1 сообщение = 1 идея/действие
  - Не дублировать информацию
  - Важное -- в начале сообщения
```

---

## 7. Performance Guidelines

### 7.1. Image Optimization

```yaml
Avatars:
  - Lazy load для таблиц (visibility based)
  - Placeholder: initials-based fallback
  - Max size: 100x100px для thumbnails

Charts:
  - Render only when visible (IntersectionObserver)
  - Max data points: 100 per series (downsample if more)
  - SVG для small charts, Canvas для large datasets
```

### 7.2. Table Performance

```yaml
Virtual scrolling:
  - Activate for 100+ rows
  - Row height: fixed (52px) for virtualization
  - Buffer: 10 rows above/below viewport

Pagination:
  - Default page size: 10 (mobile), 20 (desktop)
  - Server-side pagination for 1000+ total rows
```

### 7.3. Font Loading

```css
/* Font loading strategy: swap for fast LCP */
@font-face {
  font-family: 'Inter';
  font-display: swap;
  src: url('/fonts/inter-var.woff2') format('woff2');
}

@font-face {
  font-family: 'JetBrains Mono';
  font-display: swap;
  src: url('/fonts/jetbrains-mono-var.woff2') format('woff2');
}
```

---

## 8. Responsive Testing Checklist

### Для каждой страницы проверить

```yaml
Breakpoints:
  [ ] 375px (iPhone SE / small mobile)
  [ ] 414px (iPhone Plus / large mobile)
  [ ] 768px (iPad portrait)
  [ ] 1024px (iPad landscape / small laptop)
  [ ] 1280px (laptop)
  [ ] 1440px (desktop monitor)
  [ ] 1920px (full HD monitor)

Layout:
  [ ] Sidebar корректно collapse/expand/hide
  [ ] Header адаптируется
  [ ] Content не выходит за пределы viewport
  [ ] Нет горизонтального скролла на странице (кроме таблиц)
  [ ] Модалки корректно отображаются (sheet на мобильных)

Tables:
  [ ] Horizontal scroll работает
  [ ] Sticky колонки видимы
  [ ] Pagination адаптирована

Forms:
  [ ] Все инпуты доступны
  [ ] Клавиатура не перекрывает поля (mobile)
  [ ] Touch targets >= 44px

Typography:
  [ ] Текст читаем на всех размерах
  [ ] Нет обрезания длинных строк без truncation
  [ ] Tabular nums для чисел

Touch:
  [ ] Все interactive элементы >= 44px
  [ ] Gap между touch targets >= 8px
  [ ] Swipe gestures работают (sidebar dismiss, sheet dismiss)

Accessibility:
  [ ] Keyboard navigation полная
  [ ] Focus visible и корректный
  [ ] Screen reader озвучивает контент
  [ ] Color contrast >= 4.5:1 (text), >= 3:1 (UI)
  [ ] Reduced motion работает
```

---

*Документ создан: UI Agent | Дата: 2026-02-24*
