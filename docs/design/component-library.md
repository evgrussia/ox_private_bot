---
title: "OX Private Bot - Component Library"
created_by: "UI Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Component Library

> Полная документация компонентов Admin Panel OX Private Bot

---

## Содержание

1. [Базовые компоненты (Inputs)](#1-базовые-компоненты-inputs)
   - [Button](#11-button)
   - [Input](#12-input)
   - [Select / Dropdown](#13-select--dropdown)
   - [Checkbox](#14-checkbox)
   - [Radio](#15-radio)
   - [Toggle](#16-toggle)
   - [Textarea](#17-textarea)
   - [DatePicker / DateRangePicker](#18-datepicker--daterangepicker)
2. [Компоненты данных (Display)](#2-компоненты-данных-display)
   - [Card](#21-card)
   - [Table](#22-table)
   - [Badge / Status Badge](#23-badge--status-badge)
   - [Avatar](#24-avatar)
   - [Stat / Metric Card](#25-stat--metric-card)
   - [Chart Container](#26-chart-container)
3. [Навигация](#3-навигация)
   - [Sidebar](#31-sidebar)
   - [Header / Topbar](#32-header--topbar)
   - [Tabs](#33-tabs)
   - [Breadcrumb](#34-breadcrumb)
   - [Pagination](#35-pagination)
4. [Обратная связь (Feedback)](#4-обратная-связь-feedback)
   - [Alert / Banner](#41-alert--banner)
   - [Toast / Notification](#42-toast--notification)
   - [Modal / Dialog](#43-modal--dialog)
   - [Tooltip](#44-tooltip)
   - [Empty State](#45-empty-state)
   - [Loading](#46-loading)
5. [Layout](#5-layout)
   - [Page Layout](#51-page-layout)
   - [Container](#52-container)
   - [Grid / Flex Helpers](#53-grid--flex-helpers)
   - [Divider](#54-divider)

---

## 1. Базовые компоненты (Inputs)

### 1.1. Button

Основной интерактивный элемент для действий.

#### Variants

| Variant | Назначение | Фон | Текст | Border |
|---------|-----------|-----|-------|--------|
| `primary` | Основные CTA (Approve, Save, Create) | `brand-accent` | `brand-primary` | -- |
| `secondary` | Вторичные действия (Cancel, Back) | `transparent` | `neutral-700` | `neutral-300` |
| `ghost` | Третичные, inline-действия | `transparent` | `neutral-600` | -- |
| `danger` | Деструктивные (Reject, Ban, Delete) | `error` | `white` | -- |
| `icon-only` | Иконка без текста (toolbar) | `transparent` | `neutral-500` | -- |
| `accent-outline` | Акцентная обводка (premium CTA) | `transparent` | `brand-accent` | `brand-accent` |

#### Sizes

| Size | Height | Padding (h) | Font Size | Icon Size | Radius |
|------|--------|-------------|-----------|-----------|--------|
| `sm` | 32px | 12px | text-sm (14px) | 16px | radius-md |
| `md` | 40px | 16px | text-sm (14px) | 20px | radius-DEFAULT |
| `lg` | 48px | 24px | text-base (16px) | 20px | radius-DEFAULT |

#### States

| State | Изменения |
|-------|----------|
| `default` | Базовые стили варианта |
| `hover` | Primary: `brand-accent-light`; Secondary: `neutral-50` bg; Ghost: `neutral-100` bg; Danger: `error-dark` |
| `active` | Primary: `brand-accent-dark`; scale(0.98); Secondary: `neutral-100` bg |
| `focus` | Focus ring: `0 0 0 2px white, 0 0 0 4px brand-accent` |
| `disabled` | Opacity 0.5, cursor not-allowed, pointer-events none |
| `loading` | Текст скрыт, показан spinner (16px), pointer-events none |

#### Anatomy

```
+------------------------------------------+
|  [Icon]  Button Label  [Trailing Icon]   |
+------------------------------------------+
   ^gap=8    ^font-semibold     ^gap=8

Height: size-dependent
Padding: vertical auto, horizontal size-dependent
Border-radius: radius-DEFAULT (8px) | radius-md (6px) for sm
```

#### Props

```typescript
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'ghost' | 'danger' | 'icon-only' | 'accent-outline';
  size: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
  isLoading?: boolean;
  isDisabled?: boolean;
  fullWidth?: boolean;
  type?: 'button' | 'submit' | 'reset';
  onClick?: () => void;
}
```

#### Usage Guidelines

**Do:**
- Один Primary button на экран/секцию
- Группировать: Primary слева, Secondary справа (или наоборот при RTL)
- Использовать leftIcon для усиления значения (Check + "Approve")
- Минимум 44px touch target на мобильных

**Don't:**
- Два Primary button рядом
- Ghost button для важных действий
- Кнопка без текста (кроме icon-only с tooltip)
- Danger button без подтверждения (confirmation modal)

#### Accessibility

- `role="button"` для не-`<button>` элементов
- `aria-label` для icon-only кнопок
- `aria-disabled="true"` вместо удаления из DOM
- `aria-busy="true"` при loading
- Keyboard: Enter/Space для активации

---

### 1.2. Input

Текстовое поле ввода.

#### Variants

| Variant | Назначение |
|---------|-----------|
| `text` | Обычный текст (имя, email) |
| `number` | Числа (суммы, количество) |
| `password` | Пароль (с toggle visibility) |
| `search` | Поиск (с иконкой лупы и clear) |

#### Sizes

| Size | Height | Font Size | Padding (h) | Icon Size |
|------|--------|-----------|-------------|-----------|
| `sm` | 32px | text-sm | 10px | 16px |
| `md` | 40px | text-sm | 12px | 20px |
| `lg` | 48px | text-base | 16px | 20px |

#### States

| State | Border | Background | Иконка/Label |
|-------|--------|-----------|--------------|
| `default` | `neutral-300` | `surface-input` | -- |
| `hover` | `neutral-400` | `surface-input` | -- |
| `focus` | `brand-accent` + focus ring | `surface-input` | Label поднимается или shrink |
| `filled` | `neutral-300` | `surface-input` | -- |
| `error` | `color-error` | `surface-input` | Error icon + error message ниже |
| `disabled` | `neutral-200` | `surface-input-disabled` | Text `neutral-400` |
| `read-only` | `neutral-200` | `neutral-50` | -- |

#### Anatomy

```
  Label (text-sm, neutral-600, font-medium)
+------------------------------------------+
|  [Left Icon]  Placeholder/Value   [Right]|
+------------------------------------------+
  Helper text (text-xs, neutral-500)
  --- OR ---
  Error message (text-xs, color-error)

Height: size-dependent
Padding: 12px horizontal (md)
Border: 1px solid
Border-radius: radius-md (6px)
```

#### Props

```typescript
interface InputProps {
  type: 'text' | 'number' | 'password' | 'search' | 'email' | 'url';
  size: 'sm' | 'md' | 'lg';
  label?: string;
  placeholder?: string;
  value?: string;
  defaultValue?: string;
  helperText?: string;
  errorMessage?: string;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
  isRequired?: boolean;
  isDisabled?: boolean;
  isReadOnly?: boolean;
  maxLength?: number;
  onChange?: (value: string) => void;
  onBlur?: () => void;
  onFocus?: () => void;
}
```

#### Validation

```
Визуальная обратная связь:
  Error: красная обводка + red error icon + error message text
  Success: зелёная обводка + check icon (опционально, только после submit)

Moment of validation:
  - onBlur: первая валидация после покидания поля
  - onChange: после первой ошибки — реалтайм валидация
```

#### Usage Guidelines

**Do:**
- Всегда использовать label (видимый или aria-label)
- Placeholder как пример формата, не как label
- Показывать character count для полей с maxLength
- Группировать связанные поля

**Don't:**
- Placeholder вместо label
- Validation только при submit
- Скрывать error message при фокусе

#### Accessibility

- `<label>` привязан к input через `htmlFor`/`id`
- `aria-invalid="true"` при ошибке
- `aria-describedby` ссылается на helper/error text
- `aria-required="true"` для обязательных полей
- Password: toggle button с `aria-label="Show password"`/`"Hide password"`

---

### 1.3. Select / Dropdown

Выбор из списка опций.

#### Variants

| Variant | Назначение |
|---------|-----------|
| `single` | Выбор одного значения |
| `multi` | Множественный выбор (с chips) |
| `searchable` | С поиском по опциям |
| `native` | Нативный select (для мобильных) |

#### States

| State | Описание |
|-------|----------|
| `default` | Закрытый, placeholder или выбранное значение |
| `hover` | Border `neutral-400` |
| `open` | Border `brand-accent`, dropdown развёрнут, focus ring |
| `option-hover` | Опция с `neutral-50` фоном |
| `option-selected` | Опция с `brand-accent-muted` фоном, check icon |
| `error` | Border `color-error` |
| `disabled` | Opacity 0.5, не кликабелен |

#### Anatomy

```
  Label (text-sm, neutral-600, font-medium)
+------------------------------------------+
|  Selected Value           [Chevron Down] |
+------------------------------------------+
  |  Search... (если searchable)          |
  +----------------------------------------+
  |  Option 1                [Check icon] |
  |  Option 2                              |
  |  Option 3                              |
  |  --- Divider ---                       |
  |  Option Group Label                    |
  |  Option 4                              |
  +----------------------------------------+

Dropdown: shadow-lg, border neutral-200, radius-DEFAULT
Max height: 240px (scrollable)
Option height: 36px (sm), 40px (md)
```

#### Props

```typescript
interface SelectProps {
  options: Array<{ value: string; label: string; group?: string; disabled?: boolean }>;
  value?: string | string[];
  placeholder?: string;
  label?: string;
  isMulti?: boolean;
  isSearchable?: boolean;
  isClearable?: boolean;
  isDisabled?: boolean;
  errorMessage?: string;
  size: 'sm' | 'md' | 'lg';
  onChange?: (value: string | string[]) => void;
}
```

#### Usage Guidelines

**Do:**
- Использовать для 5+ опций (для 2-4 -- Radio)
- Группировать длинные списки
- Searchable для 10+ опций
- Clear button для опциональных полей

**Don't:**
- Select для boolean (использовать Toggle)
- Более 2 уровней вложенности в группах

#### Accessibility

- `role="listbox"` для dropdown, `role="option"` для опций
- Arrow keys для навигации, Enter для выбора, Escape для закрытия
- `aria-expanded` на trigger
- `aria-activedescendant` для текущей опции
- Type-ahead: печать символов фокусирует соответствующую опцию

---

### 1.4. Checkbox

Бинарный выбор или множественный выбор из группы.

#### States

| State | Visual |
|-------|--------|
| `unchecked` | Пустой квадрат, border `neutral-300` |
| `checked` | Заполненный `brand-accent`, white checkmark |
| `indeterminate` | `brand-accent` фон, white dash (для "select all" в таблице) |
| `hover` | Border `brand-accent-light` |
| `focus` | Focus ring |
| `disabled` | Opacity 0.5 |
| `error` | Border `color-error` |

#### Anatomy

```
+------+
| [ch] |  Label text (text-sm, neutral-700)
+------+  Helper text (text-xs, neutral-500) — optional

Checkbox size: 18px x 18px
Gap (checkbox to label): 8px
Border-radius: radius-sm (4px)
Border: 2px solid
```

#### Props

```typescript
interface CheckboxProps {
  label: string;
  helperText?: string;
  checked?: boolean;
  indeterminate?: boolean;
  isDisabled?: boolean;
  isRequired?: boolean;
  errorMessage?: string;
  onChange?: (checked: boolean) => void;
}
```

#### Accessibility

- Нативный `<input type="checkbox">`
- `aria-checked="mixed"` для indeterminate
- Label кликабелен
- Space для toggle

---

### 1.5. Radio

Выбор одного варианта из группы.

#### States

Аналогично Checkbox, но:
- `selected`: заполненный круг с inner dot (`brand-accent`)
- `unselected`: пустой круг, border `neutral-300`

#### Anatomy

```
  ( )  Option A label
  (*)  Option B label (selected)
  ( )  Option C label

Radio size: 18px x 18px (outer), 8px (inner dot)
Gap: 8px to label
Group gap: 12px between options
Border-radius: radius-full
```

#### Props

```typescript
interface RadioGroupProps {
  name: string;
  options: Array<{ value: string; label: string; helperText?: string; disabled?: boolean }>;
  value?: string;
  orientation?: 'horizontal' | 'vertical';
  isDisabled?: boolean;
  errorMessage?: string;
  onChange?: (value: string) => void;
}
```

#### Accessibility

- `role="radiogroup"` на контейнер
- Arrow keys для навигации внутри группы
- Только один `tabIndex=0` (текущий выбранный)

---

### 1.6. Toggle

Switch для включения/выключения.

#### States

| State | Track | Thumb |
|-------|-------|-------|
| `off` | `neutral-300` | `white`, left position |
| `on` | `brand-accent` | `white`, right position |
| `hover` | Track opacity 0.9 | Shadow |
| `focus` | Focus ring на track | -- |
| `disabled` | Opacity 0.5 | -- |

#### Anatomy

```
  Label text
  +==============+
  | (O)          |  OFF state
  +==============+

  +==============+
  |          (O) |  ON state
  +==============+
  Helper text

Track: 44px x 24px, radius-full
Thumb: 20px x 20px, radius-full
Transition: 200ms ease-out
```

#### Props

```typescript
interface ToggleProps {
  label: string;
  helperText?: string;
  checked?: boolean;
  isDisabled?: boolean;
  size?: 'sm' | 'md';
  onChange?: (checked: boolean) => void;
}
```

#### Accessibility

- `role="switch"`, `aria-checked`
- Space для toggle
- Label кликабелен

---

### 1.7. Textarea

Многострочное текстовое поле.

#### States

Аналогично Input. Дополнительно:
- `resizing`: пользователь перетаскивает нижний правый угол

#### Anatomy

```
  Label (text-sm, neutral-600, font-medium)
+------------------------------------------+
|                                          |
|  Placeholder / Value                     |
|                                          |
|                                   [=]    | ← resize handle
+------------------------------------------+
  Helper text          Character count: 0/500

Min-height: 80px (3 rows)
Default rows: 4
Resize: vertical only
Padding: 12px
```

#### Props

```typescript
interface TextareaProps {
  label?: string;
  placeholder?: string;
  value?: string;
  rows?: number;
  maxLength?: number;
  showCharCount?: boolean;
  isRequired?: boolean;
  isDisabled?: boolean;
  errorMessage?: string;
  helperText?: string;
  resize?: 'none' | 'vertical' | 'auto';
  onChange?: (value: string) => void;
}
```

---

### 1.8. DatePicker / DateRangePicker

Выбор даты или диапазона дат. Используется в аналитике и фильтрах.

#### Variants

| Variant | Назначение |
|---------|-----------|
| `single` | Выбор одной даты |
| `range` | Диапазон (от-до) для аналитики |

#### Presets (для DateRangePicker)

```
Today / Yesterday / Last 7 days / Last 30 days / This month / Last month / Custom range
```

#### Anatomy

```
  Label
+------------------------------------------+
|  [Calendar Icon]  DD.MM.YYYY    [Clear]  |  ← single
+------------------------------------------+

+------------------------------------------+
|  [Cal]  DD.MM.YYYY — DD.MM.YYYY [Clear]  |  ← range
+------------------------------------------+
  |                                        |
  |  ← Jan 2026 →                         |
  |  Mo Tu We Th Fr Sa Su                  |
  |   .  .  1  2  3  4  5                  |
  |   6  7  8  9 10 11 12                  |
  |  13 14 15 16 17 18 19                  |
  |  20 21 22 23 24 25 26                  |
  |  27 28 29 30 31  .  .                  |
  |                                        |
  |  Presets:                               |
  |  [Last 7d] [Last 30d] [This month]    |
  +----------------------------------------+

Calendar dropdown: shadow-lg, radius-DEFAULT
Day cell: 36px x 36px
Selected day: brand-accent bg, white text
Range: brand-accent-muted bg between dates
Today: border brand-accent (dashed)
```

#### Props

```typescript
interface DatePickerProps {
  mode: 'single' | 'range';
  value?: Date | [Date, Date];
  minDate?: Date;
  maxDate?: Date;
  presets?: Array<{ label: string; value: [Date, Date] }>;
  placeholder?: string;
  label?: string;
  isDisabled?: boolean;
  locale?: string; // default: 'ru'
  onChange?: (value: Date | [Date, Date]) => void;
}
```

#### Accessibility

- Keyboard navigation: Arrow keys для дней, Page Up/Down для месяцев
- `role="dialog"` для calendar popup
- `aria-label` на каждой дате
- Escape закрывает popup

---

## 2. Компоненты данных (Display)

### 2.1. Card

Контейнер для группировки связанного контента.

#### Variants

| Variant | Назначение | Особенности |
|---------|-----------|-------------|
| `default` | Универсальная карточка | Стандартный стиль |
| `kpi` | KPI на Dashboard | Число, label, тренд, sparkline |
| `user` | Карточка пользователя | Avatar, name, status badge, meta |
| `application` | Карточка заявки | User info, status, date, actions |
| `interactive` | Кликабельная карточка | Hover effect, cursor pointer |

#### States

| State | Описание |
|-------|----------|
| `default` | `surface-card`, `shadow-sm`, `border neutral-200` |
| `hover` (interactive) | `shadow-md`, translateY(-1px) |
| `selected` | Border `brand-accent`, `brand-accent-muted` bg |
| `loading` | Skeleton pulse |

#### Anatomy (default)

```
+--------------------------------------------+
|  Card Header                    [Actions]  |
|  ----------------------------------------  |
|                                            |
|  Card Body                                 |
|  Content goes here                         |
|                                            |
|  ----------------------------------------  |
|  Card Footer                               |
+--------------------------------------------+

Padding: 24px (space-6)
Border: 1px solid neutral-200
Border-radius: radius-DEFAULT (8px) or radius-lg (12px)
Shadow: shadow-sm
Header/Footer border: 1px solid neutral-100
```

#### Anatomy (KPI Card)

```
+--------------------------------------------+
|  [Icon]  Label text         [Sparkline]    |
|                                            |
|  $12,450                                   |
|  ^^^ text-3xl, font-bold                  |
|                                            |
|  [ArrowUp] +12.5% vs prev period          |
|  ^^^ text-sm, success (или error если -)  |
+--------------------------------------------+

Width: fluid (grid column)
Min-height: 140px
Icon: 40px in neutral-100 circle
Sparkline: ~80px wide, ~40px tall
```

#### Props

```typescript
interface CardProps {
  variant?: 'default' | 'kpi' | 'user' | 'application' | 'interactive';
  header?: React.ReactNode;
  footer?: React.ReactNode;
  children: React.ReactNode;
  isSelected?: boolean;
  isLoading?: boolean;
  onClick?: () => void;
  className?: string;
}

interface KPICardProps {
  label: string;
  value: string | number;
  icon?: React.ReactNode;
  trend?: { value: number; direction: 'up' | 'down'; label?: string };
  sparklineData?: number[];
  isLoading?: boolean;
}
```

---

### 2.2. Table

Основной компонент для отображения данных (заявки, пользователи, платежи).

#### Features

| Feature | Описание |
|---------|----------|
| Sorting | Click on header, tri-state: none -> asc -> desc |
| Filtering | Column filters или global filter |
| Selection | Checkbox в первой колонке, select all (indeterminate) |
| Pagination | Footer с page size selector и навигацией |
| Row actions | Кнопки/dropdown в последней колонке |
| Expandable rows | Chevron для раскрытия деталей |
| Sticky header | Header фиксирован при скролле |
| Empty state | При отсутствии данных |
| Loading | Skeleton rows |

#### Anatomy

```
+--------------------------------------------------------------------------+
|  [Checkbox]  Column A [Sort]  Column B [Sort]  ...  Actions              |
|  ^^^ header: bg neutral-50, text-xs uppercase tracking-wide, font-medium |
+--------------------------------------------------------------------------+
|  [Checkbox]  Cell A           Cell B           ...  [Edit] [...]         |
|  ^^^ row: bg white, border-bottom neutral-200, h-52px                   |
+--------------------------------------------------------------------------+
|  [Checkbox]  Cell A           Cell B           ...  [Edit] [...]         |
|  ^^^ row-hover: bg neutral-50                                           |
+--------------------------------------------------------------------------+
|  [Checkbox]  Cell A           Cell B           ...  [Edit] [...]         |
+--------------------------------------------------------------------------+
|  Showing 1-10 of 156    [10 v]   [<] [1] [2] [3] ... [16] [>]          |
|  ^^^ footer: bg neutral-50, text-sm, padding 12px 16px                  |
+--------------------------------------------------------------------------+

Row height: 52px (default), 44px (compact)
Cell padding: 12px vertical, 16px horizontal
Border: 1px solid neutral-200
Border-radius: radius-DEFAULT (outer table only)
Shadow: shadow-sm
```

#### Column Types

| Type | Rendering |
|------|----------|
| `text` | Обычный текст, truncate с tooltip |
| `number` | Right-aligned, tabular-nums, font-mono |
| `currency` | Right-aligned, font-mono, format: $1,234.56 |
| `date` | Format: DD.MM.YYYY или relative ("2 часа назад") |
| `badge` | Status Badge компонент |
| `user` | Avatar + Name + sub-text |
| `actions` | Icon buttons или dropdown |
| `checkbox` | Checkbox для selection |
| `custom` | Custom render function |

#### Props

```typescript
interface TableProps<T> {
  columns: ColumnDef<T>[];
  data: T[];
  isLoading?: boolean;
  emptyState?: React.ReactNode;
  selectable?: boolean;
  selectedRows?: string[];
  onSelectionChange?: (ids: string[]) => void;
  sortable?: boolean;
  defaultSort?: { column: string; direction: 'asc' | 'desc' };
  onSort?: (column: string, direction: 'asc' | 'desc') => void;
  pagination?: {
    page: number;
    pageSize: number;
    total: number;
    pageSizeOptions?: number[];
    onPageChange: (page: number) => void;
    onPageSizeChange: (size: number) => void;
  };
  stickyHeader?: boolean;
  compact?: boolean;
  onRowClick?: (row: T) => void;
  rowActions?: (row: T) => React.ReactNode;
}
```

#### Usage Guidelines

**Do:**
- Sticky header для длинных таблиц
- Column width: минимум 80px для actions, автоматически для текста
- Zebra striping или hover — но не оба одновременно (мы используем hover)
- Показывать count в footer ("Showing 1-10 of 156")

**Don't:**
- Более 8-9 видимых колонок одновременно
- Вложенные таблицы (использовать expandable rows)
- Скрытие pagination (всегда показывать если >10 строк)

---

### 2.3. Badge / Status Badge

Визуальный индикатор статуса или категории.

#### Variants

| Variant | Назначение |
|---------|-----------|
| `status` | User state badge (9 состояний) |
| `count` | Notification count (числовой) |
| `label` | Generic label/tag |

#### User Status Badges

| Status | Label (RU) | BG | Text | Border | Dot Color |
|--------|-----------|-----|------|--------|-----------|
| `new` | Новый | `#F1F5F9` | `#475569` | `#CBD5E1` | `#94A3B8` |
| `applied` | Подал заявку | `#DBEAFE` | `#1D4ED8` | `#93C5FD` | `#3B82F6` |
| `approved` | Одобрен | `#D1FAE5` | `#047857` | `#6EE7B7` | `#22C55E` |
| `rejected` | Отклонён | `#FEE2E2` | `#B91C1C` | `#FCA5A5` | `#EF4444` |
| `paid` | Оплачен | `#FEF3C7` | `#92400E` | `#FCD34D` | `#F59E0B` |
| `active` | Активен | `#DCFCE7` | `#166534` | `#86EFAC` | `#22C55E` |
| `expired` | Истёк | `#FFEDD5` | `#9A3412` | `#FDBA74` | `#F97316` |
| `lifetime` | Lifetime | `#F3E8FF` | `#6B21A8` | `#C4B5FD` | `#8B5CF6` |
| `banned` | Заблокирован | `#450A0A` | `#FCA5A5` | `#7F1D1D` | `#EF4444` |

#### Sizes

| Size | Height | Padding (h) | Font Size | Dot Size |
|------|--------|-------------|-----------|----------|
| `sm` | 20px | 6px | text-xs (12px) | 6px |
| `md` | 24px | 10px | text-xs (12px) | 8px |
| `lg` | 28px | 12px | text-sm (14px) | 8px |

#### Anatomy

```
+-----------------------------------+
|  [Dot]  Status Label              |
+-----------------------------------+

Dot: circle, size-dependent
Gap: 6px (dot to text)
Border-radius: radius-full (pill)
Border: 1px solid
Font-weight: font-medium
Letter-spacing: tracking-wide
Text-transform: none (sentence case)
```

#### Props

```typescript
interface BadgeProps {
  variant: 'status' | 'count' | 'label';
  status?: 'new' | 'applied' | 'approved' | 'rejected' | 'paid' | 'active' | 'expired' | 'lifetime' | 'banned';
  label?: string;
  count?: number;
  size?: 'sm' | 'md' | 'lg';
  showDot?: boolean;
  removable?: boolean;
  onRemove?: () => void;
}
```

#### Count Badge

```
Для notification bell:
  +-----+
  |  3  |  <- min-width: 18px, height: 18px
  +-----+     bg: color-error, text: white
              font-size: 11px, font-bold
              border-radius: radius-full
              position: absolute, top-right с offset

Если count > 99: "99+"
Если count = 0: скрыт
```

---

### 2.4. Avatar

Изображение пользователя или его инициалы.

#### Variants

| Variant | Описание |
|---------|----------|
| `image` | Фото из Telegram (круг, object-fit cover) |
| `initials` | 1-2 буквы на цветном фоне |
| `fallback` | Иконка user silhouette на neutral фоне |

#### Sizes

| Size | Dimensions | Font Size (initials) | Icon Size |
|------|-----------|---------------------|-----------|
| `xs` | 24px | 10px | 14px |
| `sm` | 32px | 12px | 16px |
| `md` | 40px | 14px | 20px |
| `lg` | 56px | 18px | 24px |
| `xl` | 80px | 24px | 32px |

#### Anatomy

```
  +--------+
  |        |
  |  AB    |  ← initials, centered
  |        |
  +--------+

Border-radius: radius-full
Background (initials): генерируется из хэша имени — один из 8 цветов
Border: 2px solid white (при overlapping в группе)
Online indicator: 10px green dot, bottom-right, border 2px white
```

#### Color generation for initials

```
Palette (8 цветов):
  #3B82F6 (blue)
  #8B5CF6 (violet)
  #EC4899 (pink)
  #EF4444 (red)
  #F59E0B (amber)
  #22C55E (green)
  #06B6D4 (cyan)
  #6366F1 (indigo)

Index = hash(name) % 8
```

#### Props

```typescript
interface AvatarProps {
  src?: string;
  alt?: string;
  name?: string;    // для генерации initials и цвета
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl';
  showOnline?: boolean;
  isOnline?: boolean;
}
```

---

### 2.5. Stat / Metric Card

Карточка KPI метрики для Dashboard.

#### Anatomy (подробно)

```
+------------------------------------------------+
|                                                |
|  [Icon bg circle]  Metric Label    [Sparkline] |
|                                                |
|  $12,450.00                                    |
|  ^^^ text-3xl font-bold neutral-900           |
|      font-mono tabular-nums                    |
|                                                |
|  [TrendUp icon] +12.5%  vs прошлый период     |
|  ^^^ text-sm, success-color   neutral-500      |
|                                                |
+------------------------------------------------+

Размеры:
  Min-width: 240px
  Min-height: 140px
  Padding: 24px

Icon circle:
  Size: 40px x 40px
  Background: brand-accent-muted (или semantic color muted)
  Icon: 20px, brand-accent (или semantic color)
  Border-radius: radius-DEFAULT (8px)

Sparkline:
  Width: ~80px
  Height: ~40px
  Color: brand-accent (или semantic по тренду)
  Fill: brand-accent-muted

Trend indicator:
  Positive: color-success + ArrowUpRight icon
  Negative: color-error + ArrowDownRight icon
  Neutral: neutral-500 + ArrowRight icon
```

#### Props

```typescript
interface StatCardProps {
  label: string;
  value: string | number;
  format?: 'number' | 'currency' | 'percentage';
  currencySymbol?: string;
  icon?: React.ReactNode;
  iconColor?: string;
  trend?: {
    value: number;        // процент изменения
    direction: 'up' | 'down' | 'neutral';
    label?: string;       // "vs прошлый месяц"
  };
  sparklineData?: number[];
  isLoading?: boolean;
  onClick?: () => void;
}
```

---

### 2.6. Chart Container

Обёртка для графиков (Recharts).

#### Variants

| Variant | Назначение |
|---------|-----------|
| `line` | Тренды по времени (revenue, users) |
| `bar` | Сравнение по категориям (тарифы, методы оплаты) |
| `area` | Заполненные тренды |
| `pie` / `donut` | Распределение (доли тарифов) |
| `funnel` | Воронка конверсии (13 этапов) |

#### Anatomy

```
+--------------------------------------------------+
|  Chart Title                    [Period selector] |
|  Subtitle / description          [Export button]  |
|  ------------------------------------------------ |
|                                                   |
|                                                   |
|            [CHART AREA]                           |
|            Recharts component                     |
|                                                   |
|                                                   |
|  ------------------------------------------------ |
|  [Legend item 1]  [Legend item 2]  [Legend item 3] |
+--------------------------------------------------+

Card: surface-card, shadow-sm, radius-lg, padding 24px
Chart area: min-height 300px (configurable)
Legend: bottom, horizontal, text-sm, gap 24px
```

#### Chart Color Palette

```
Primary series:    #D4A853 (brand-accent)
Secondary:         #3B82F6 (info)
Tertiary:          #22C55E (success)
Quaternary:        #8B5CF6 (violet)
Quinary:           #EC4899 (pink)
Senary:            #F59E0B (warning)

Grid lines:        neutral-100
Axis labels:       neutral-500, text-xs
Tooltip:           neutral-900 bg, white text, shadow-lg, radius-md
Crosshair:         neutral-300, dashed
```

#### Funnel Chart (специфично для OX)

```
Ширина: full-width
Этапы воронки (сверху вниз):
  1. bot_start           → Запустил бота
  2. questionnaire_start → Начал анкету
  3. questionnaire_done  → Завершил анкету
  4. application_submit  → Подал заявку
  5. application_approve → Одобрен
  6. tariff_select       → Выбрал тариф
  7. payment_start       → Начал оплату
  8. payment_complete    → Оплатил
  9. invite_generated    → Инвайт сгенерирован
  10. invite_used        → Инвайт использован
  11. channel_joined     → Вступил в канал
  12. subscription_active → Подписка активна

Каждый этап:
  - Название + count + percentage (от предыдущего и от первого)
  - Ширина пропорциональна count
  - Цвет: градиент от brand-accent к brand-accent-dark
  - Drop-off: red text между этапами
```

#### Props

```typescript
interface ChartContainerProps {
  title: string;
  subtitle?: string;
  children: React.ReactNode;        // Recharts component
  height?: number;
  showExport?: boolean;
  onExport?: () => void;
  periodSelector?: React.ReactNode;
  legend?: React.ReactNode;
  isLoading?: boolean;
  emptyState?: React.ReactNode;
}
```

---

## 3. Навигация

### 3.1. Sidebar

Основная навигация Admin Panel.

#### Layout

```
+---------------------------+
|  [OX Logo]  OX Private    |  ← brand zone, h: 64px
|             Bot            |     bg: brand-primary-dark
+---------------------------+
|                           |
|  MAIN                     |  ← section label
|  [icon] Dashboard         |  ← nav item (active)
|  [icon] Applications  [5] |  ← nav item with counter
|  [icon] Users             |
|                           |
|  ANALYTICS                |
|  [icon] Funnel            |
|  [icon] Revenue           |
|                           |
|  SETTINGS                 |
|  [icon] Questionnaire     |
|  [icon] General           |
|                           |
|                           |
|  ─────────────────────    |  ← divider
|  [icon] Collapse sidebar  |  ← collapse toggle
+---------------------------+

Width: 260px (expanded), 72px (collapsed)
Background: surface-sidebar (#0F1629)
```

#### Nav Item States

| State | Background | Text | Icon | Border-left |
|-------|-----------|------|------|-------------|
| `default` | transparent | `neutral-400` | `neutral-400` | -- |
| `hover` | `surface-sidebar-hover` | `neutral-200` | `neutral-200` | -- |
| `active` | `surface-sidebar-active` | `brand-accent` | `brand-accent` | 3px `brand-accent` |
| `disabled` | transparent | `neutral-600` | `neutral-600` | -- |

#### Nav Item Anatomy

```
+------------------------------------------------------+
|  |||  [Icon 20px]  gap(12px)  Label text    [Badge]  |
|  ^^^                          text-sm                 |
|  active                       font-medium             |
|  indicator                                            |
+------------------------------------------------------+

Height: 40px
Padding: 10px 16px
Border-radius: radius-md (6px) — applied to inner area
Active indicator: 3px solid brand-accent, left side

Collapsed mode:
  [Icon 20px] centered
  Tooltip on hover with label
  Badge becomes dot indicator
```

#### Section Labels

```
MAIN
^^^ text-xs, uppercase, tracking-wider, neutral-500
    padding: 0 16px, margin-top: 24px, margin-bottom: 8px

Collapsed: скрыты, horizontal divider вместо них
```

#### Counter Badge (in sidebar)

```
  [5]
  ^^^ min-width: 20px, height: 20px
      bg: color-error (для новых заявок) или neutral-600
      text: white, text-xs, font-bold
      border-radius: radius-full
      padding: 0 6px
```

#### Props

```typescript
interface SidebarProps {
  isCollapsed: boolean;
  onToggleCollapse: () => void;
  activeItem: string;
  onNavigate: (path: string) => void;
  notificationCounts?: Record<string, number>;
}

interface NavItem {
  id: string;
  label: string;
  icon: React.ReactNode;
  path: string;
  section: string;
  badge?: number;
  isDisabled?: boolean;
}
```

---

### 3.2. Header / Topbar

Верхняя панель с breadcrumbs, поиском и user menu.

#### Anatomy

```
+--------------------------------------------------------------------------+
|  [Breadcrumb: Dashboard / Users / John Doe]     [Search]  [Bell]  [User] |
+--------------------------------------------------------------------------+

Height: 64px (header-height)
Background: surface-header
Border-bottom: 1px solid neutral-200
Shadow: shadow-xs
Padding: 0 32px
Position: sticky, top: 0
Z-index: z-sticky (30)

Left zone: Breadcrumbs
Right zone: Search input (expandable), Notification bell, User menu
```

#### Search (in header)

```
Collapsed: Icon button (magnifying glass)
Expanded: Input с search variant, width 320px, auto-focus

Transition: width 300ms ease-out
Escape: collapse search
```

#### Notification Bell

```
[Bell icon]
  [Count badge]  ← if unread > 0, position absolute top-right

Click → Dropdown panel:
  +------------------------------------+
  |  Notifications         [Mark all]  |
  |  --------------------------------  |
  |  [Avatar] New application from...  |
  |  2 минуты назад                    |
  |  --------------------------------  |
  |  [Avatar] Payment received...      |
  |  1 час назад                       |
  |  --------------------------------  |
  |  View all notifications            |
  +------------------------------------+

Width: 360px
Max-height: 400px (scrollable)
Shadow: shadow-lg
```

#### User Menu

```
[Avatar sm] [Name]  [ChevronDown]

Click → Dropdown:
  +-----------------------------+
  |  [Avatar md] Name           |
  |  email@example.com          |
  |  ---------------------------+
  |  [icon] Profile Settings    |
  |  [icon] Help                |
  |  ---------------------------+
  |  [icon] Log Out             |
  +-----------------------------+
```

#### Props

```typescript
interface HeaderProps {
  breadcrumbs: Array<{ label: string; path?: string }>;
  user: {
    name: string;
    email: string;
    avatar?: string;
  };
  notifications?: Array<{
    id: string;
    title: string;
    description: string;
    time: string;
    isRead: boolean;
    avatar?: string;
  }>;
  unreadCount?: number;
  onSearch?: (query: string) => void;
  onLogout?: () => void;
}
```

---

### 3.3. Tabs

Переключение между секциями на одной странице.

#### Variants

| Variant | Описание |
|---------|----------|
| `underline` | Линия под активным табом (default) |
| `pills` | Заполненные tabs с bg |
| `contained` | Tabs в контейнере с bg |

#### States

| State | Underline variant |
|-------|-----------------|
| `default` | Text `neutral-500`, no underline |
| `hover` | Text `neutral-700`, bg `neutral-50` |
| `active` | Text `brand-accent`, 2px underline `brand-accent`, font-semibold |
| `disabled` | Text `neutral-300`, no pointer |

#### Anatomy

```
  [Tab 1]    [Tab 2]    [Tab 3 (active)]    [Tab 4]
  ─────────────────────══════════════════────────────
                        ^^^ 2px brand-accent underline

Tab height: 40px
Tab padding: 0 16px
Gap: 0 (underline) or 4px (pills)
Font: text-sm, font-medium
Border-bottom (container): 1px solid neutral-200
```

#### Props

```typescript
interface TabsProps {
  variant?: 'underline' | 'pills' | 'contained';
  tabs: Array<{
    id: string;
    label: string;
    icon?: React.ReactNode;
    badge?: number;
    disabled?: boolean;
  }>;
  activeTab: string;
  onChange: (tabId: string) => void;
  fullWidth?: boolean;
}
```

---

### 3.4. Breadcrumb

Навигационная цепочка.

#### Anatomy

```
  Dashboard  /  Users  /  John Doe
  ^^^ link       ^^^ link   ^^^ current (text)
  neutral-500    neutral-500  neutral-800
  hover:accent   hover:accent  font-medium

Separator: "/" или ChevronRight icon (16px, neutral-400)
Gap: 8px
Font: text-sm
```

#### Props

```typescript
interface BreadcrumbProps {
  items: Array<{
    label: string;
    path?: string;    // undefined = current page (last item)
    icon?: React.ReactNode;
  }>;
  separator?: 'slash' | 'chevron';
}
```

---

### 3.5. Pagination

Навигация по страницам таблиц.

#### Anatomy

```
  Показано 1-10 из 156      [10 v]   [<] [1] [2] [3] ... [16] [>]
  ^^^ text-sm neutral-500   ^^^ page size select    ^^^ page navigation

Page button:
  Size: 32px x 32px
  Border-radius: radius-md
  Default: bg transparent, text neutral-600
  Hover: bg neutral-100
  Active/Current: bg brand-accent, text brand-primary, font-semibold
  Disabled (</>): opacity 0.5

Ellipsis: "..." text neutral-400

Page size options: [10, 20, 50, 100]
```

#### Props

```typescript
interface PaginationProps {
  page: number;
  pageSize: number;
  total: number;
  pageSizeOptions?: number[];
  showTotal?: boolean;
  showPageSize?: boolean;
  onPageChange: (page: number) => void;
  onPageSizeChange?: (size: number) => void;
}
```

---

## 4. Обратная связь (Feedback)

### 4.1. Alert / Banner

Информационное сообщение на странице.

#### Variants

| Variant | Icon | Border-left | BG | Text |
|---------|------|------------|-----|------|
| `info` | Info circle | `info` | `info-light` | `info-dark` |
| `success` | Check circle | `success` | `success-light` | `success-dark` |
| `warning` | Alert triangle | `warning` | `warning-light` | `warning-dark` |
| `error` | X circle | `error` | `error-light` | `error-dark` |

#### Anatomy

```
+--------------------------------------------------------------+
|  ||||  [Icon]  Title (font-semibold)              [X Close]  |
|  ||||          Description text (font-normal)                |
|  ||||          [Action link] (optional)                      |
+--------------------------------------------------------------+

Border-left: 4px solid semantic color
Padding: 16px (right, top, bottom), 16px (left, after border)
Border-radius: radius-DEFAULT
Gap (icon to text): 12px
```

#### Props

```typescript
interface AlertProps {
  variant: 'info' | 'success' | 'warning' | 'error';
  title?: string;
  description: string;
  action?: { label: string; onClick: () => void };
  isDismissible?: boolean;
  onDismiss?: () => void;
}
```

---

### 4.2. Toast / Notification

Временное уведомление (floating).

#### Variants

Те же что Alert: `info`, `success`, `warning`, `error`.

#### Anatomy

```
  +----------------------------------------------------+
  |  [Icon]  Title                            [X Close] |
  |          Description text                            |
  |          [Action link]                               |
  |  ================================================== |
  |  ^^^ progress bar (auto-dismiss timer)              |
  +----------------------------------------------------+

Position: top-right, offset 24px from edges
Width: 360px
Shadow: shadow-xl
Border-radius: radius-DEFAULT
Z-index: z-toast (60)

Animation:
  Enter: slideInRight 300ms ease-out
  Exit: fadeOut 200ms ease-in

Auto-dismiss: 5000ms (default), с progress bar
Hover: pause timer
Stack: max 3 visible, offset 8px each
```

#### Props

```typescript
interface ToastProps {
  variant: 'info' | 'success' | 'warning' | 'error';
  title: string;
  description?: string;
  action?: { label: string; onClick: () => void };
  duration?: number;    // ms, 0 = persistent
  onClose?: () => void;
}
```

---

### 4.3. Modal / Dialog

Оверлей для подтверждений, форм и информации.

#### Variants

| Variant | Назначение | Размер |
|---------|-----------|--------|
| `confirm` | Подтверждение действия (approve/reject/ban) | sm (400px) |
| `form` | Форма (создание, редактирование) | md (560px) |
| `info` | Просмотр информации | md (560px) |
| `large` | Сложный контент (анкета, детали) | lg (720px) |

#### Anatomy

```
+--------------------------------------------------------------+
|                    OVERLAY (surface-modal-overlay)            |
|  +--------------------------------------------------------+  |
|  |  Modal Title                               [X Close]   |  |
|  |  ────────────────────────────────────────────────────   |  |
|  |                                                         |  |
|  |  Modal Body                                             |  |
|  |  Content / Form / Information                           |  |
|  |                                                         |  |
|  |  ────────────────────────────────────────────────────   |  |
|  |                   [Cancel]  [Primary Action]            |  |
|  +--------------------------------------------------------+  |
+--------------------------------------------------------------+

Border-radius: radius-lg (12px)
Shadow: shadow-xl
Padding: header 24px, body 24px, footer 24px
Max-height: 90vh (body scrollable)
Position: centered
Z-index: z-modal (50)

Animation:
  Overlay: fadeIn 200ms
  Modal: fadeIn + scaleUp(0.95 -> 1.0) 300ms ease-out
```

#### Confirm Modal (destructive)

```
+--------------------------------------------+
|  Подтверждение                    [X]      |
|  ──────────────────────────────────────    |
|                                            |
|  [Warning Icon, 48px, color-error]         |
|                                            |
|  Вы уверены, что хотите заблокировать      |
|  пользователя @username?                   |
|                                            |
|  Это действие можно отменить позже.        |
|                                            |
|  ──────────────────────────────────────    |
|           [Отмена]  [Заблокировать]        |
|                     ^^^ Button danger      |
+--------------------------------------------+
```

#### Props

```typescript
interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  title: string;
  size?: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
  footer?: React.ReactNode;
  closeOnOverlayClick?: boolean;
  closeOnEscape?: boolean;
  showCloseButton?: boolean;
}

interface ConfirmModalProps {
  isOpen: boolean;
  onClose: () => void;
  onConfirm: () => void;
  title: string;
  description: string;
  icon?: React.ReactNode;
  confirmLabel: string;
  cancelLabel?: string;
  variant?: 'danger' | 'warning' | 'info';
  isLoading?: boolean;
}
```

#### Accessibility

- `role="dialog"`, `aria-modal="true"`
- Focus trap внутри модалки
- Escape закрывает
- Focus возвращается к trigger при закрытии
- `aria-labelledby` ссылается на title

---

### 4.4. Tooltip

Контекстная подсказка при hover/focus.

#### Anatomy

```
         +-----------------------+
         |  Tooltip text         |
         |  (optional 2nd line)  |
         +-----------▼-----------+
                     ^
                  [Element]

Background: neutral-900
Text: neutral-100, text-xs
Padding: 6px 10px
Border-radius: radius-md (6px)
Shadow: shadow-md
Max-width: 240px
Arrow: 6px triangle
Z-index: z-tooltip (70)

Placement: top (default), bottom, left, right
Offset: 8px from trigger

Show delay: 500ms
Hide delay: 0ms
Animation: fadeIn 150ms
```

#### Props

```typescript
interface TooltipProps {
  content: string | React.ReactNode;
  children: React.ReactElement;
  placement?: 'top' | 'bottom' | 'left' | 'right';
  delay?: number;
  maxWidth?: number;
}
```

#### Accessibility

- `role="tooltip"`
- `aria-describedby` на trigger
- Показывается и при focus (не только hover)

---

### 4.5. Empty State

Заглушка при отсутствии данных.

#### Anatomy

```
+--------------------------------------------+
|                                            |
|           [Illustration / Icon]            |
|           48px, neutral-300                |
|                                            |
|           Title (text-lg, font-semibold)   |
|           neutral-700                      |
|                                            |
|           Description text                 |
|           text-sm, neutral-500             |
|           max-width: 400px, centered       |
|                                            |
|           [Primary Action Button]          |
|           (optional)                       |
|                                            |
+--------------------------------------------+

Padding: 48px vertical, 24px horizontal
Text-align: center
```

#### Контексты использования

| Контекст | Icon | Title | Description | Action |
|----------|------|-------|-------------|--------|
| No applications | ClipboardList | Нет заявок | Заявки появятся когда пользователи заполнят анкету | -- |
| No users | Users | Нет пользователей | Пользователи появятся после запуска бота | -- |
| No search results | Search | Ничего не найдено | Попробуйте изменить параметры поиска | Сбросить фильтры |
| No payments | CreditCard | Нет платежей | Платежи появятся после первой оплаты | -- |
| Error loading | AlertTriangle | Ошибка загрузки | Не удалось загрузить данные | Попробовать снова |

#### Props

```typescript
interface EmptyStateProps {
  icon?: React.ReactNode;
  title: string;
  description?: string;
  action?: {
    label: string;
    onClick: () => void;
    variant?: 'primary' | 'secondary';
  };
}
```

---

### 4.6. Loading

Индикаторы загрузки.

#### Variants

##### Spinner

```
  ◠◡  ← animated rotation (brand-accent)

Size: 16px (inline), 24px (button), 40px (page)
Color: brand-accent (default), white (on dark/primary bg)
Animation: rotate 750ms linear infinite
Border: 2px solid, top-color transparent
```

##### Skeleton

```
+--------------------------------------------+
|  ████████████████  ← title skeleton        |
|  ████████████████████████████  ← text      |
|  ████████████████████  ← text shorter      |
|                                            |
|  [████████]  [████████]  [████████]        |
|  ← card skeletons                          |
+--------------------------------------------+

Background: neutral-200
Animation: pulse (opacity 0.4 -> 1.0 -> 0.4), 2s ease-in-out infinite
Border-radius: radius-sm (text), radius-DEFAULT (cards)
```

##### Skeleton Variants

| Context | Skeleton pattern |
|---------|-----------------|
| Table row | Repeating row with column-width blocks |
| KPI Card | Circle (icon) + long bar (value) + short bar (trend) |
| User card | Circle (avatar) + bars (name, email) |
| Form | Label bar + input bar, repeated |
| Chart | Rectangle placeholder with pulse |

##### Progress Bar

```
+--------------------------------------------+
|  ████████████████░░░░░░░░░░░░░░░░░         |
+--------------------------------------------+

Track: neutral-200, height 4px, radius-full
Fill: brand-accent, radius-full
Animation: width transition 300ms ease-out
```

#### Props

```typescript
interface SpinnerProps {
  size?: 'sm' | 'md' | 'lg';
  color?: 'accent' | 'white' | 'neutral';
}

interface SkeletonProps {
  variant?: 'text' | 'circle' | 'rect';
  width?: string | number;
  height?: string | number;
  lines?: number;         // для text variant
  className?: string;
}

interface ProgressBarProps {
  value: number;          // 0-100
  showLabel?: boolean;
  size?: 'sm' | 'md';
  color?: 'accent' | 'success' | 'warning' | 'error';
}
```

---

## 5. Layout

### 5.1. Page Layout

Основной layout Admin Panel.

#### Anatomy

```
+--------------------------------------------------------------+
|  +----------+  +------------------------------------------+  |
|  |          |  |  HEADER (h: 64px, sticky)                |  |
|  |          |  |  Breadcrumb | Search | Bell | User        |  |
|  |          |  +------------------------------------------+  |
|  |          |  |                                           |  |
|  | SIDEBAR  |  |  PAGE CONTENT                            |  |
|  | w: 260px |  |                                           |  |
|  | (fixed)  |  |  Page Title                               |  |
|  |          |  |  Page Description (optional)              |  |
|  |          |  |                                           |  |
|  |          |  |  +--------+  +--------+  +--------+      |  |
|  |          |  |  | Card 1 |  | Card 2 |  | Card 3 |      |  |
|  |          |  |  +--------+  +--------+  +--------+      |  |
|  |          |  |                                           |  |
|  |          |  |  +------------------------------------+   |  |
|  |          |  |  | Table / Content                    |   |  |
|  |          |  |  +------------------------------------+   |  |
|  |          |  |                                           |  |
|  +----------+  +------------------------------------------+  |
+--------------------------------------------------------------+

Content padding: 32px (space-8)
Content max-width: 1180px (при sidebar 260px на 1440px viewport)
Page title: text-2xl, font-bold, neutral-900
Page description: text-sm, neutral-500
Gap (title to content): 24px (space-6)
```

#### Page Header Pattern

```
+----------------------------------------------------------+
|  Page Title                        [Filter] [+ Create]   |
|  Optional description or tab navigation                   |
+----------------------------------------------------------+

Title zone: flex, justify-between, align-center
Actions: Button group, right-aligned
```

#### Props

```typescript
interface PageLayoutProps {
  children: React.ReactNode;
}

interface PageHeaderProps {
  title: string;
  description?: string;
  actions?: React.ReactNode;
  tabs?: React.ReactNode;
  breadcrumbs?: Array<{ label: string; path?: string }>;
}
```

---

### 5.2. Container

Обёртка для ограничения ширины контента.

#### Sizes

| Size | Max-width | Назначение |
|------|-----------|------------|
| `sm` | 640px | Narrow forms (login, simple settings) |
| `md` | 768px | Forms, single-column content |
| `lg` | 1024px | Wide content |
| `xl` | 1280px | Full-width content areas |
| `full` | 100% | No max-width |

#### Props

```typescript
interface ContainerProps {
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full';
  children: React.ReactNode;
  className?: string;
}
```

---

### 5.3. Grid / Flex Helpers

Utility компоненты для layout.

#### Grid

```typescript
interface GridProps {
  cols?: 1 | 2 | 3 | 4 | 6 | 12;
  gap?: 'sm' | 'md' | 'lg';   // 12px, 16px, 24px
  responsive?: {
    sm?: number;
    md?: number;
    lg?: number;
    xl?: number;
  };
  children: React.ReactNode;
}
```

#### Stack (Vertical)

```typescript
interface StackProps {
  gap?: 'xs' | 'sm' | 'md' | 'lg' | 'xl';  // 4, 8, 16, 24, 32px
  align?: 'start' | 'center' | 'end' | 'stretch';
  children: React.ReactNode;
}
```

#### Inline (Horizontal)

```typescript
interface InlineProps {
  gap?: 'xs' | 'sm' | 'md' | 'lg' | 'xl';
  align?: 'start' | 'center' | 'end' | 'baseline';
  justify?: 'start' | 'center' | 'end' | 'between';
  wrap?: boolean;
  children: React.ReactNode;
}
```

---

### 5.4. Divider

Визуальный разделитель.

#### Variants

| Variant | Описание |
|---------|----------|
| `horizontal` | Горизонтальная линия (default) |
| `vertical` | Вертикальная линия |
| `with-text` | Линия с текстом посередине |

#### Anatomy

```
Horizontal:
  ─────────────────────────────────
  Height: 1px, bg neutral-200
  Margin: 16px vertical

With text:
  ──────────  OR  ──────────
  text-xs, neutral-500, uppercase, tracking-wide

Vertical:
  │
  Width: 1px, bg neutral-200
  Height: auto (fills parent)
  Margin: 16px horizontal
```

#### Props

```typescript
interface DividerProps {
  orientation?: 'horizontal' | 'vertical';
  text?: string;
  spacing?: 'sm' | 'md' | 'lg';  // 8, 16, 24px margin
}
```

---

## Appendix: Component Composition Examples

### Dashboard Page

```
PageLayout
  Header (breadcrumbs: [Dashboard])
  PageHeader (title: "Dashboard", actions: [DateRangePicker])
  Grid (cols: 4, gap: md)
    StatCard (Всего пользователей)
    StatCard (Активные подписки)
    StatCard (Доход за период)
    StatCard (Конверсия воронки)
  Grid (cols: 2, gap: md)
    ChartContainer (Revenue chart - Area)
    ChartContainer (New users chart - Bar)
  Card
    Table (Recent applications, compact, 5 rows)
```

### Applications Page

```
PageLayout
  Header (breadcrumbs: [Dashboard, Applications])
  PageHeader (title: "Заявки", actions: [Filter, Export])
  Tabs (All | Pending | Approved | Rejected)
  Card
    Table
      columns: [Checkbox, User (avatar+name), Date, Status Badge, Actions]
      pagination: true
      selectable: true
      sortable: true
      emptyState: EmptyState (No applications)
```

### User Detail Page

```
PageLayout
  Header (breadcrumbs: [Dashboard, Users, "John Doe"])
  Grid (cols: 12, gap: md)
    Col (span: 4)
      Card (User profile)
        Avatar (xl)
        Name, Username
        Badge (status)
        Meta: joined, last active
        Actions: [Edit, Ban, Grant Lifetime]
    Col (span: 8)
      Tabs (Subscription | Payments | Applications | Activity)
      Tab: Subscription
        Card (Current subscription info)
        Card (Subscription history table)
      Tab: Payments
        Table (payment history)
      Tab: Applications
        Table (application history)
```

---

*Документ создан: UI Agent | Дата: 2026-02-24*
