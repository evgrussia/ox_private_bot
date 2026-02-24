---
title: "OX Private Bot - Design Foundations"
created_by: "UI Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Design Foundations

> Визуальные основы дизайн-системы OX Private Bot Admin Panel

## 1. Дизайн-философия

OX Private Bot обслуживает премиальный закрытый клуб с подписками $650-$1500. Визуальный язык отражает три ключевых качества:

- **Премиальность** -- тёмные тона, золотые акценты, просторная вёрстка
- **Надёжность** -- чёткая типографика, консистентные паттерны, предсказуемое поведение
- **Минимализм** -- только нужная информация, чистые формы, отсутствие визуального шума

---

## 2. Цветовая палитра

### 2.1. Brand Colors

Основная палитра построена на глубоком тёмно-синем (Midnight) с золотым акцентом (Gold), отражая элитарность и эксклюзивность клуба.

| Token | Hex | RGB | Назначение |
|-------|-----|-----|------------|
| `brand-primary` | `#0F1629` | 15, 22, 41 | Основной фон сайдбара, заголовки |
| `brand-primary-light` | `#1A2342` | 26, 35, 66 | Hover на тёмных поверхностях |
| `brand-primary-dark` | `#080D1A` | 8, 13, 26 | Глубокий фон, overlay |
| `brand-secondary` | `#1E293B` | 30, 41, 59 | Вторичные поверхности, карточки |
| `brand-secondary-light` | `#334155` | 51, 65, 85 | Borders на тёмном фоне |
| `brand-accent` | `#D4A853` | 212, 168, 83 | Золотой акцент, CTA, highlight |
| `brand-accent-light` | `#E8C97A` | 232, 201, 122 | Hover акцента |
| `brand-accent-dark` | `#B8922E` | 184, 146, 46 | Pressed акцента |
| `brand-accent-muted` | `rgba(212, 168, 83, 0.15)` | -- | Фон для акцентных элементов |

### 2.2. Semantic Colors

| Token | Hex | Light variant | Назначение |
|-------|-----|---------------|------------|
| `color-success` | `#22C55E` | `#DCFCE7` (bg) | Approved, active, success |
| `color-success-dark` | `#16A34A` | `#BBF7D0` (border) | Hover success |
| `color-warning` | `#F59E0B` | `#FEF3C7` (bg) | Pending, expiring soon |
| `color-warning-dark` | `#D97706` | `#FDE68A` (border) | Hover warning |
| `color-error` | `#EF4444` | `#FEE2E2` (bg) | Rejected, banned, error |
| `color-error-dark` | `#DC2626` | `#FECACA` (border) | Hover error |
| `color-info` | `#3B82F6` | `#DBEAFE` (bg) | Applied, info, links |
| `color-info-dark` | `#2563EB` | `#BFDBFE` (border) | Hover info |

### 2.3. User State Colors

Специализированная палитра для 9 состояний пользователя в системе:

| State | Token | Badge BG | Badge Text | Border |
|-------|-------|----------|------------|--------|
| `new` | `state-new` | `#F1F5F9` | `#475569` | `#CBD5E1` |
| `applied` | `state-applied` | `#DBEAFE` | `#1D4ED8` | `#93C5FD` |
| `approved` | `state-approved` | `#D1FAE5` | `#047857` | `#6EE7B7` |
| `rejected` | `state-rejected` | `#FEE2E2` | `#B91C1C` | `#FCA5A5` |
| `paid` | `state-paid` | `#FEF3C7` | `#92400E` | `#FCD34D` |
| `active` | `state-active` | `#DCFCE7` | `#166534` | `#86EFAC` |
| `expired` | `state-expired` | `#FFEDD5` | `#9A3412` | `#FDBA74` |
| `lifetime` | `state-lifetime` | `#F3E8FF` | `#6B21A8` | `#C4B5FD` |
| `banned` | `state-banned` | `#450A0A` | `#FCA5A5` | `#7F1D1D` |

### 2.4. Neutral Scale

| Token | Hex | Назначение |
|-------|-----|------------|
| `neutral-50` | `#F8FAFC` | Page background (light mode) |
| `neutral-100` | `#F1F5F9` | Card background, table zebra |
| `neutral-200` | `#E2E8F0` | Borders, dividers |
| `neutral-300` | `#CBD5E1` | Disabled elements, placeholders |
| `neutral-400` | `#94A3B8` | Muted text, icons |
| `neutral-500` | `#64748B` | Secondary text |
| `neutral-600` | `#475569` | Body text |
| `neutral-700` | `#334155` | Headings (light mode) |
| `neutral-800` | `#1E293B` | Primary text (light mode) |
| `neutral-900` | `#0F172A` | Darkest text |

### 2.5. Surface Colors (Admin Panel)

| Token | Hex | Назначение |
|-------|-----|------------|
| `surface-page` | `#F8FAFC` | Фон страницы |
| `surface-card` | `#FFFFFF` | Фон карточек |
| `surface-card-hover` | `#F8FAFC` | Hover карточки |
| `surface-sidebar` | `#0F1629` | Фон сайдбара |
| `surface-sidebar-hover` | `#1A2342` | Hover в сайдбаре |
| `surface-sidebar-active` | `rgba(212, 168, 83, 0.12)` | Активный пункт сайдбара |
| `surface-header` | `#FFFFFF` | Фон хедера |
| `surface-modal-overlay` | `rgba(15, 22, 41, 0.6)` | Overlay модалок |
| `surface-input` | `#FFFFFF` | Фон инпутов |
| `surface-input-disabled` | `#F1F5F9` | Disabled инпуты |

---

## 3. Типографика

### 3.1. Font Families

| Token | Семейство | Назначение |
|-------|-----------|------------|
| `font-sans` | `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` | UI текст, заголовки, body |
| `font-mono` | `'JetBrains Mono', 'Fira Code', 'SF Mono', Consolas, monospace` | Суммы, ID, хэши, технические данные |

**Почему Inter:** оптимизирован для экранов, отличная читаемость на малых размерах, полный набор OpenType-фич (tabular numbers для таблиц), свободная лицензия.

### 3.2. Type Scale

| Token | Size (rem) | Size (px) | Line Height | Назначение |
|-------|-----------|-----------|-------------|------------|
| `text-xs` | 0.75rem | 12px | 1rem (16px) | Подписи, timestamps, метаданные |
| `text-sm` | 0.875rem | 14px | 1.25rem (20px) | Secondary text, table cells |
| `text-base` | 1rem | 16px | 1.5rem (24px) | Body text, inputs |
| `text-lg` | 1.125rem | 18px | 1.75rem (28px) | Card titles, section headers |
| `text-xl` | 1.25rem | 20px | 1.75rem (28px) | Page sub-headings |
| `text-2xl` | 1.5rem | 24px | 2rem (32px) | Page headings |
| `text-3xl` | 1.875rem | 30px | 2.25rem (36px) | Dashboard KPI numbers |
| `text-4xl` | 2.25rem | 36px | 2.5rem (40px) | Hero metrics, large KPIs |

### 3.3. Font Weights

| Token | Weight | Назначение |
|-------|--------|------------|
| `font-normal` | 400 | Body text, descriptions |
| `font-medium` | 500 | Table headers, labels, nav items |
| `font-semibold` | 600 | Card titles, section headings, buttons |
| `font-bold` | 700 | Page titles, KPI numbers, emphasis |

### 3.4. Line Heights

| Token | Value | Назначение |
|-------|-------|------------|
| `leading-none` | 1 | KPI числа, декоративный текст |
| `leading-tight` | 1.25 | Headings |
| `leading-snug` | 1.375 | Sub-headings |
| `leading-normal` | 1.5 | Body text |
| `leading-relaxed` | 1.625 | Длинные тексты, descriptions |
| `leading-loose` | 2 | Разреженный текст |

### 3.5. Letter Spacing

| Token | Value | Назначение |
|-------|-------|------------|
| `tracking-tighter` | -0.05em | Крупные заголовки |
| `tracking-tight` | -0.025em | Заголовки |
| `tracking-normal` | 0 | Body text |
| `tracking-wide` | 0.025em | Uppercase labels, badges |
| `tracking-wider` | 0.05em | Small caps, overlines |

---

## 4. Spacing System

Базовая единица: **4px**. Все отступы кратны 4px для визуальной консистентности.

| Token | Value | Назначение |
|-------|-------|------------|
| `space-0` | 0px | Сброс |
| `space-0.5` | 2px | Micro spacing (border offsets) |
| `space-1` | 4px | Tight inline spacing |
| `space-1.5` | 6px | Icon-to-text gap |
| `space-2` | 8px | Inline padding, small gaps |
| `space-2.5` | 10px | Small button padding-y |
| `space-3` | 12px | Default gap between related items |
| `space-4` | 16px | Default padding, card internal |
| `space-5` | 20px | Section gap (small) |
| `space-6` | 24px | Card padding, group spacing |
| `space-8` | 32px | Section spacing |
| `space-10` | 40px | Large section gap |
| `space-12` | 48px | Page section spacing |
| `space-16` | 64px | Page top/bottom padding |

### Spacing Guidelines

```
Card padding:          space-6 (24px)
Card gap (between):    space-4 (16px) - space-6 (24px)
Section gap:           space-8 (32px) - space-12 (48px)
Form field gap:        space-4 (16px)
Button padding:        space-2.5 (10px) vertical, space-4 (16px) horizontal
Table cell padding:    space-3 (12px) vertical, space-4 (16px) horizontal
Sidebar item padding:  space-2.5 (10px) vertical, space-4 (16px) horizontal
Header height:         space-16 (64px)
```

---

## 5. Shadows / Elevation

Система теней создаёт глубину и иерархию. Тёплый оттенок для премиальности.

| Token | Value | Назначение |
|-------|-------|------------|
| `shadow-xs` | `0 1px 2px 0 rgba(15, 22, 41, 0.05)` | Subtle lift (inputs, small cards) |
| `shadow-sm` | `0 1px 3px 0 rgba(15, 22, 41, 0.1), 0 1px 2px -1px rgba(15, 22, 41, 0.1)` | Cards, dropdowns |
| `shadow-md` | `0 4px 6px -1px rgba(15, 22, 41, 0.1), 0 2px 4px -2px rgba(15, 22, 41, 0.1)` | Hover карточек, поднятые элементы |
| `shadow-lg` | `0 10px 15px -3px rgba(15, 22, 41, 0.1), 0 4px 6px -4px rgba(15, 22, 41, 0.1)` | Модальные окна, popovers |
| `shadow-xl` | `0 20px 25px -5px rgba(15, 22, 41, 0.1), 0 8px 10px -6px rgba(15, 22, 41, 0.1)` | Dialogs, drawers |

### Elevation Levels

```
Level 0 (flat):     Фон страницы, inline-элементы            shadow: none
Level 1 (raised):   Карточки, inputs, table rows              shadow: shadow-xs / shadow-sm
Level 2 (floating): Dropdown menus, tooltips, popovers        shadow: shadow-md
Level 3 (overlay):  Modal dialogs, sheets                      shadow: shadow-lg
Level 4 (top):      Toast notifications, command palette       shadow: shadow-xl
```

---

## 6. Border Radius

| Token | Value | Назначение |
|-------|-------|------------|
| `radius-none` | 0px | Нет скругления |
| `radius-sm` | 4px | Badges, tags, small elements |
| `radius-md` | 6px | Inputs, buttons (small) |
| `radius-DEFAULT` | 8px | Cards, buttons (default), modals |
| `radius-lg` | 12px | Large cards, containers |
| `radius-xl` | 16px | Feature cards, hero sections |
| `radius-2xl` | 24px | Floating panels, large modals |
| `radius-full` | 9999px | Avatars, pills, toggles |

### Применение

```
Buttons:             radius-DEFAULT (8px)
Inputs:              radius-md (6px)
Cards:               radius-DEFAULT (8px) - radius-lg (12px)
Modals:              radius-lg (12px)
Badges:              radius-full (pill) или radius-sm (4px)
Avatars:             radius-full
Sidebar items:       radius-md (6px)
Tooltips:            radius-md (6px)
```

---

## 7. Grid System

### 7.1. Grid Parameters

| Parameter | Value |
|-----------|-------|
| Columns | 12 |
| Gutter | 24px (space-6) |
| Margin (mobile) | 16px (space-4) |
| Margin (desktop) | 32px (space-8) |

### 7.2. Breakpoints

| Token | Value | Columns | Container Max | Назначение |
|-------|-------|---------|---------------|------------|
| `sm` | 640px | 4 | 640px | Мобильные |
| `md` | 768px | 8 | 768px | Планшеты (portrait) |
| `lg` | 1024px | 12 | 1024px | Планшеты (landscape), sidebar collapse |
| `xl` | 1280px | 12 | 1280px | Desktop |
| `2xl` | 1536px | 12 | 1440px | Large desktop |

### 7.3. Layout Zones

```
+-----------------------------+
| HEADER (h: 64px, fixed)    |
+--------+--------------------+
| SIDEBAR|   CONTENT          |
| w: 260 |   max: 1440 - 260  |
| (fixed)|   = 1180px         |
|        |   padding: 32px    |
|        |                    |
+--------+--------------------+

Sidebar collapsed width: 72px
Content with collapsed sidebar: 1440 - 72 = 1368px
```

### 7.4. Common Grid Layouts

```
Dashboard KPI cards:        grid-cols-4 (xl), grid-cols-2 (md), grid-cols-1 (sm)
Applications table:         full-width (12 cols)
User detail:                grid-cols-3 (xl) = sidebar (4 cols) + main (8 cols)
Analytics charts:           grid-cols-2 (xl), grid-cols-1 (md)
Settings forms:             max-width 720px, centered
```

---

## 8. Borders

| Token | Value | Назначение |
|-------|-------|------------|
| `border-DEFAULT` | 1px solid `neutral-200` | Стандартный border |
| `border-strong` | 1px solid `neutral-300` | Акцентированный border |
| `border-subtle` | 1px solid `neutral-100` | Тонкий разделитель |
| `border-focus` | 2px solid `brand-accent` | Focus ring |
| `border-error` | 1px solid `color-error` | Error state |

---

## 9. Transitions & Animation

| Token | Value | Назначение |
|-------|-------|------------|
| `duration-75` | 75ms | Micro-interactions (checkbox toggle) |
| `duration-150` | 150ms | Button hover, focus states |
| `duration-200` | 200ms | Default transitions |
| `duration-300` | 300ms | Modal enter, sidebar toggle |
| `duration-500` | 500ms | Page transitions |
| `ease-DEFAULT` | `cubic-bezier(0.4, 0, 0.2, 1)` | General purpose |
| `ease-in` | `cubic-bezier(0.4, 0, 1, 1)` | Exit animations |
| `ease-out` | `cubic-bezier(0, 0, 0.2, 1)` | Enter animations |
| `ease-in-out` | `cubic-bezier(0.4, 0, 0.2, 1)` | Symmetric animations |

### Правила анимации

- **Всегда** анимировать: hover, focus, active states, toggle, expand/collapse
- **Никогда** не анимировать: первую загрузку данных, смену маршрута (кроме page transition)
- `prefers-reduced-motion: reduce` -- убирать все анимации кроме opacity-переходов

---

## 10. Z-Index Scale

| Token | Value | Назначение |
|-------|-------|------------|
| `z-base` | 0 | Основной контент |
| `z-raised` | 10 | Sticky headers, raised cards |
| `z-dropdown` | 20 | Dropdown menus, popovers |
| `z-sticky` | 30 | Sticky sidebar, floating buttons |
| `z-overlay` | 40 | Modal overlay (backdrop) |
| `z-modal` | 50 | Modal dialogs |
| `z-toast` | 60 | Toast notifications |
| `z-tooltip` | 70 | Tooltips (topmost) |

---

## 11. Iconography

### Библиотека

**Lucide Icons** (https://lucide.dev) -- консистентный open-source набор, 24x24 default grid.

### Размеры

| Token | Size | Назначение |
|-------|------|------------|
| `icon-xs` | 14px | Inline с text-xs, badge icons |
| `icon-sm` | 16px | Inline с text-sm, table actions |
| `icon-md` | 20px | Default (buttons, nav items) |
| `icon-lg` | 24px | Section headers, feature icons |
| `icon-xl` | 32px | Empty states, illustrations |
| `icon-2xl` | 48px | Hero icons, onboarding |

### Цвета иконок

- В навигации: `neutral-400` (inactive), `brand-accent` (active)
- В кнопках: наследуют цвет текста кнопки
- Семантические: используют соответствующий semantic color
- Декоративные: `neutral-300`

---

## 12. Telegram Bot Visual Guidelines

Telegram Bot не имеет кастомного UI, но стилистика сообщений должна быть консистентна:

### Форматирование сообщений

```
Emoji-маркеры (одинаковые для типов):
  Заголовок:     нет emoji, **bold**
  Успех:         checkmark
  Ошибка:        cross mark
  Предупреждение: warning sign
  Информация:    info circle
  Деньги:        money bag или dollar
  Время:         clock
  Пользователь:  person silhouette

Структура сообщения:
  **Заголовок**

  Текст описания

  Параметр 1: значение
  Параметр 2: значение

  _Подсказка курсивом_
```

### Inline Keyboard Style

```
Основное действие:       Текст UPPERCASE или Sentence case
Второстепенное действие: Sentence case
Отмена/Назад:           Sentence case, последняя кнопка

Max кнопок в ряду: 2-3
Max рядов: 4-5
```

---

*Документ создан: UI Agent | Дата: 2026-02-24*
