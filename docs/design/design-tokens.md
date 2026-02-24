---
title: "OX Private Bot - Design Tokens"
created_by: "UI Agent"
created_at: "2026-02-24"
version: "1.0"
---

# Design Tokens

> Экспорт дизайн-токенов в CSS Custom Properties и Tailwind CSS config

## 1. CSS Custom Properties

```css
/* ============================================
   OX Private Bot - Design Tokens
   Version: 1.0
   Generated: 2026-02-24
   ============================================ */

:root {
  /* ----------------------------------------
     BRAND COLORS
     ---------------------------------------- */
  --color-brand-primary: #0F1629;
  --color-brand-primary-light: #1A2342;
  --color-brand-primary-dark: #080D1A;
  --color-brand-secondary: #1E293B;
  --color-brand-secondary-light: #334155;
  --color-brand-accent: #D4A853;
  --color-brand-accent-light: #E8C97A;
  --color-brand-accent-dark: #B8922E;
  --color-brand-accent-muted: rgba(212, 168, 83, 0.15);

  /* ----------------------------------------
     SEMANTIC COLORS
     ---------------------------------------- */
  --color-success: #22C55E;
  --color-success-dark: #16A34A;
  --color-success-light: #DCFCE7;
  --color-success-border: #BBF7D0;

  --color-warning: #F59E0B;
  --color-warning-dark: #D97706;
  --color-warning-light: #FEF3C7;
  --color-warning-border: #FDE68A;

  --color-error: #EF4444;
  --color-error-dark: #DC2626;
  --color-error-light: #FEE2E2;
  --color-error-border: #FECACA;

  --color-info: #3B82F6;
  --color-info-dark: #2563EB;
  --color-info-light: #DBEAFE;
  --color-info-border: #BFDBFE;

  /* ----------------------------------------
     USER STATE COLORS
     ---------------------------------------- */
  /* new */
  --color-state-new-bg: #F1F5F9;
  --color-state-new-text: #475569;
  --color-state-new-border: #CBD5E1;

  /* applied */
  --color-state-applied-bg: #DBEAFE;
  --color-state-applied-text: #1D4ED8;
  --color-state-applied-border: #93C5FD;

  /* approved */
  --color-state-approved-bg: #D1FAE5;
  --color-state-approved-text: #047857;
  --color-state-approved-border: #6EE7B7;

  /* rejected */
  --color-state-rejected-bg: #FEE2E2;
  --color-state-rejected-text: #B91C1C;
  --color-state-rejected-border: #FCA5A5;

  /* paid */
  --color-state-paid-bg: #FEF3C7;
  --color-state-paid-text: #92400E;
  --color-state-paid-border: #FCD34D;

  /* active */
  --color-state-active-bg: #DCFCE7;
  --color-state-active-text: #166534;
  --color-state-active-border: #86EFAC;

  /* expired */
  --color-state-expired-bg: #FFEDD5;
  --color-state-expired-text: #9A3412;
  --color-state-expired-border: #FDBA74;

  /* lifetime */
  --color-state-lifetime-bg: #F3E8FF;
  --color-state-lifetime-text: #6B21A8;
  --color-state-lifetime-border: #C4B5FD;

  /* banned */
  --color-state-banned-bg: #450A0A;
  --color-state-banned-text: #FCA5A5;
  --color-state-banned-border: #7F1D1D;

  /* ----------------------------------------
     NEUTRAL SCALE
     ---------------------------------------- */
  --color-neutral-50: #F8FAFC;
  --color-neutral-100: #F1F5F9;
  --color-neutral-200: #E2E8F0;
  --color-neutral-300: #CBD5E1;
  --color-neutral-400: #94A3B8;
  --color-neutral-500: #64748B;
  --color-neutral-600: #475569;
  --color-neutral-700: #334155;
  --color-neutral-800: #1E293B;
  --color-neutral-900: #0F172A;

  /* ----------------------------------------
     SURFACE COLORS
     ---------------------------------------- */
  --surface-page: #F8FAFC;
  --surface-card: #FFFFFF;
  --surface-card-hover: #F8FAFC;
  --surface-sidebar: #0F1629;
  --surface-sidebar-hover: #1A2342;
  --surface-sidebar-active: rgba(212, 168, 83, 0.12);
  --surface-header: #FFFFFF;
  --surface-modal-overlay: rgba(15, 22, 41, 0.6);
  --surface-input: #FFFFFF;
  --surface-input-disabled: #F1F5F9;

  /* ----------------------------------------
     TYPOGRAPHY
     ---------------------------------------- */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', 'SF Mono', Consolas, monospace;

  /* Font Sizes */
  --text-xs: 0.75rem;       /* 12px */
  --text-sm: 0.875rem;      /* 14px */
  --text-base: 1rem;         /* 16px */
  --text-lg: 1.125rem;      /* 18px */
  --text-xl: 1.25rem;       /* 20px */
  --text-2xl: 1.5rem;       /* 24px */
  --text-3xl: 1.875rem;     /* 30px */
  --text-4xl: 2.25rem;      /* 36px */

  /* Line Heights */
  --leading-none: 1;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --leading-loose: 2;

  /* Font Weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;

  /* Letter Spacing */
  --tracking-tighter: -0.05em;
  --tracking-tight: -0.025em;
  --tracking-normal: 0;
  --tracking-wide: 0.025em;
  --tracking-wider: 0.05em;

  /* ----------------------------------------
     SPACING
     ---------------------------------------- */
  --space-0: 0px;
  --space-0-5: 2px;
  --space-1: 4px;
  --space-1-5: 6px;
  --space-2: 8px;
  --space-2-5: 10px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;

  /* ----------------------------------------
     SHADOWS
     ---------------------------------------- */
  --shadow-xs: 0 1px 2px 0 rgba(15, 22, 41, 0.05);
  --shadow-sm: 0 1px 3px 0 rgba(15, 22, 41, 0.1), 0 1px 2px -1px rgba(15, 22, 41, 0.1);
  --shadow-md: 0 4px 6px -1px rgba(15, 22, 41, 0.1), 0 2px 4px -2px rgba(15, 22, 41, 0.1);
  --shadow-lg: 0 10px 15px -3px rgba(15, 22, 41, 0.1), 0 4px 6px -4px rgba(15, 22, 41, 0.1);
  --shadow-xl: 0 20px 25px -5px rgba(15, 22, 41, 0.1), 0 8px 10px -6px rgba(15, 22, 41, 0.1);

  /* ----------------------------------------
     BORDER RADIUS
     ---------------------------------------- */
  --radius-none: 0px;
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-DEFAULT: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-full: 9999px;

  /* ----------------------------------------
     BORDERS
     ---------------------------------------- */
  --border-width-DEFAULT: 1px;
  --border-width-2: 2px;
  --border-color-DEFAULT: var(--color-neutral-200);
  --border-color-strong: var(--color-neutral-300);
  --border-color-subtle: var(--color-neutral-100);
  --border-color-focus: var(--color-brand-accent);
  --border-color-error: var(--color-error);

  /* ----------------------------------------
     TRANSITIONS
     ---------------------------------------- */
  --duration-75: 75ms;
  --duration-150: 150ms;
  --duration-200: 200ms;
  --duration-300: 300ms;
  --duration-500: 500ms;
  --ease-DEFAULT: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-in: cubic-bezier(0.4, 0, 1, 1);
  --ease-out: cubic-bezier(0, 0, 0.2, 1);
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);

  /* ----------------------------------------
     Z-INDEX
     ---------------------------------------- */
  --z-base: 0;
  --z-raised: 10;
  --z-dropdown: 20;
  --z-sticky: 30;
  --z-overlay: 40;
  --z-modal: 50;
  --z-toast: 60;
  --z-tooltip: 70;

  /* ----------------------------------------
     LAYOUT
     ---------------------------------------- */
  --sidebar-width: 260px;
  --sidebar-collapsed-width: 72px;
  --header-height: 64px;
  --container-max-width: 1440px;
  --content-max-width: 1180px;

  /* ----------------------------------------
     ICONS
     ---------------------------------------- */
  --icon-xs: 14px;
  --icon-sm: 16px;
  --icon-md: 20px;
  --icon-lg: 24px;
  --icon-xl: 32px;
  --icon-2xl: 48px;
}
```

---

## 2. Tailwind CSS Configuration

```js
// tailwind.config.js
// OX Private Bot - Design Tokens
// Version: 1.0 | Generated: 2026-02-24

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './src/**/*.{js,jsx,ts,tsx}',
    './index.html',
  ],
  theme: {
    extend: {
      /* ----------------------------------------
         COLORS
         ---------------------------------------- */
      colors: {
        brand: {
          primary: {
            DEFAULT: '#0F1629',
            light: '#1A2342',
            dark: '#080D1A',
          },
          secondary: {
            DEFAULT: '#1E293B',
            light: '#334155',
          },
          accent: {
            DEFAULT: '#D4A853',
            light: '#E8C97A',
            dark: '#B8922E',
            muted: 'rgba(212, 168, 83, 0.15)',
          },
        },
        success: {
          DEFAULT: '#22C55E',
          dark: '#16A34A',
          light: '#DCFCE7',
          border: '#BBF7D0',
        },
        warning: {
          DEFAULT: '#F59E0B',
          dark: '#D97706',
          light: '#FEF3C7',
          border: '#FDE68A',
        },
        error: {
          DEFAULT: '#EF4444',
          dark: '#DC2626',
          light: '#FEE2E2',
          border: '#FECACA',
        },
        info: {
          DEFAULT: '#3B82F6',
          dark: '#2563EB',
          light: '#DBEAFE',
          border: '#BFDBFE',
        },
        state: {
          new: {
            bg: '#F1F5F9',
            text: '#475569',
            border: '#CBD5E1',
          },
          applied: {
            bg: '#DBEAFE',
            text: '#1D4ED8',
            border: '#93C5FD',
          },
          approved: {
            bg: '#D1FAE5',
            text: '#047857',
            border: '#6EE7B7',
          },
          rejected: {
            bg: '#FEE2E2',
            text: '#B91C1C',
            border: '#FCA5A5',
          },
          paid: {
            bg: '#FEF3C7',
            text: '#92400E',
            border: '#FCD34D',
          },
          active: {
            bg: '#DCFCE7',
            text: '#166534',
            border: '#86EFAC',
          },
          expired: {
            bg: '#FFEDD5',
            text: '#9A3412',
            border: '#FDBA74',
          },
          lifetime: {
            bg: '#F3E8FF',
            text: '#6B21A8',
            border: '#C4B5FD',
          },
          banned: {
            bg: '#450A0A',
            text: '#FCA5A5',
            border: '#7F1D1D',
          },
        },
        neutral: {
          50: '#F8FAFC',
          100: '#F1F5F9',
          200: '#E2E8F0',
          300: '#CBD5E1',
          400: '#94A3B8',
          500: '#64748B',
          600: '#475569',
          700: '#334155',
          800: '#1E293B',
          900: '#0F172A',
        },
        surface: {
          page: '#F8FAFC',
          card: '#FFFFFF',
          'card-hover': '#F8FAFC',
          sidebar: '#0F1629',
          'sidebar-hover': '#1A2342',
          'sidebar-active': 'rgba(212, 168, 83, 0.12)',
          header: '#FFFFFF',
          'modal-overlay': 'rgba(15, 22, 41, 0.6)',
          input: '#FFFFFF',
          'input-disabled': '#F1F5F9',
        },
      },

      /* ----------------------------------------
         TYPOGRAPHY
         ---------------------------------------- */
      fontFamily: {
        sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
        mono: ['JetBrains Mono', 'Fira Code', 'SF Mono', 'Consolas', 'monospace'],
      },
      fontSize: {
        xs: ['0.75rem', { lineHeight: '1rem' }],
        sm: ['0.875rem', { lineHeight: '1.25rem' }],
        base: ['1rem', { lineHeight: '1.5rem' }],
        lg: ['1.125rem', { lineHeight: '1.75rem' }],
        xl: ['1.25rem', { lineHeight: '1.75rem' }],
        '2xl': ['1.5rem', { lineHeight: '2rem' }],
        '3xl': ['1.875rem', { lineHeight: '2.25rem' }],
        '4xl': ['2.25rem', { lineHeight: '2.5rem' }],
      },
      fontWeight: {
        normal: '400',
        medium: '500',
        semibold: '600',
        bold: '700',
      },
      letterSpacing: {
        tighter: '-0.05em',
        tight: '-0.025em',
        normal: '0',
        wide: '0.025em',
        wider: '0.05em',
      },

      /* ----------------------------------------
         SPACING (extends default Tailwind)
         ---------------------------------------- */
      spacing: {
        '0.5': '2px',
        '1': '4px',
        '1.5': '6px',
        '2': '8px',
        '2.5': '10px',
        '3': '12px',
        '4': '16px',
        '5': '20px',
        '6': '24px',
        '8': '32px',
        '10': '40px',
        '12': '48px',
        '16': '64px',
        'sidebar': '260px',
        'sidebar-collapsed': '72px',
        'header': '64px',
      },

      /* ----------------------------------------
         SHADOWS
         ---------------------------------------- */
      boxShadow: {
        xs: '0 1px 2px 0 rgba(15, 22, 41, 0.05)',
        sm: '0 1px 3px 0 rgba(15, 22, 41, 0.1), 0 1px 2px -1px rgba(15, 22, 41, 0.1)',
        md: '0 4px 6px -1px rgba(15, 22, 41, 0.1), 0 2px 4px -2px rgba(15, 22, 41, 0.1)',
        lg: '0 10px 15px -3px rgba(15, 22, 41, 0.1), 0 4px 6px -4px rgba(15, 22, 41, 0.1)',
        xl: '0 20px 25px -5px rgba(15, 22, 41, 0.1), 0 8px 10px -6px rgba(15, 22, 41, 0.1)',
      },

      /* ----------------------------------------
         BORDER RADIUS
         ---------------------------------------- */
      borderRadius: {
        none: '0px',
        sm: '4px',
        md: '6px',
        DEFAULT: '8px',
        lg: '12px',
        xl: '16px',
        '2xl': '24px',
        full: '9999px',
      },

      /* ----------------------------------------
         TRANSITIONS
         ---------------------------------------- */
      transitionDuration: {
        75: '75ms',
        150: '150ms',
        200: '200ms',
        300: '300ms',
        500: '500ms',
      },
      transitionTimingFunction: {
        DEFAULT: 'cubic-bezier(0.4, 0, 0.2, 1)',
        in: 'cubic-bezier(0.4, 0, 1, 1)',
        out: 'cubic-bezier(0, 0, 0.2, 1)',
        'in-out': 'cubic-bezier(0.4, 0, 0.2, 1)',
      },

      /* ----------------------------------------
         Z-INDEX
         ---------------------------------------- */
      zIndex: {
        base: '0',
        raised: '10',
        dropdown: '20',
        sticky: '30',
        overlay: '40',
        modal: '50',
        toast: '60',
        tooltip: '70',
      },

      /* ----------------------------------------
         LAYOUT
         ---------------------------------------- */
      maxWidth: {
        container: '1440px',
        content: '1180px',
        form: '720px',
      },
      width: {
        sidebar: '260px',
        'sidebar-collapsed': '72px',
      },
      height: {
        header: '64px',
      },
      minHeight: {
        screen: '100vh',
      },
    },

    /* ----------------------------------------
       BREAKPOINTS (override defaults)
       ---------------------------------------- */
    screens: {
      sm: '640px',
      md: '768px',
      lg: '1024px',
      xl: '1280px',
      '2xl': '1536px',
    },
  },

  plugins: [
    /* ----------------------------------------
       CUSTOM PLUGIN: Status Badge Utilities
       ---------------------------------------- */
    function({ addComponents, theme }) {
      const states = ['new', 'applied', 'approved', 'rejected', 'paid', 'active', 'expired', 'lifetime', 'banned'];
      const badges = {};

      states.forEach((state) => {
        badges[`.badge-${state}`] = {
          backgroundColor: theme(`colors.state.${state}.bg`),
          color: theme(`colors.state.${state}.text`),
          borderColor: theme(`colors.state.${state}.border`),
          borderWidth: '1px',
          borderStyle: 'solid',
          borderRadius: theme('borderRadius.full'),
          paddingLeft: theme('spacing.3'),
          paddingRight: theme('spacing.3'),
          paddingTop: theme('spacing.0.5'),
          paddingBottom: theme('spacing.0.5'),
          fontSize: theme('fontSize.xs[0]'),
          lineHeight: theme('fontSize.xs[1].lineHeight'),
          fontWeight: theme('fontWeight.medium'),
          letterSpacing: theme('letterSpacing.wide'),
          display: 'inline-flex',
          alignItems: 'center',
          gap: theme('spacing.1'),
          whiteSpace: 'nowrap',
        };
      });

      addComponents(badges);
    },
  ],
};
```

---

## 3. CSS Utility Classes

Дополнительные утилиты, которые не покрываются стандартным Tailwind:

```css
/* ============================================
   OX Private Bot - Utility Classes
   ============================================ */

/* Focus Ring (consistent across all interactive elements) */
.focus-ring {
  outline: none;
}
.focus-ring:focus-visible {
  box-shadow: 0 0 0 2px var(--surface-card), 0 0 0 4px var(--color-brand-accent);
}

/* Scrollbar Styling (webkit) */
.scrollbar-thin::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
.scrollbar-thin::-webkit-scrollbar-track {
  background: transparent;
}
.scrollbar-thin::-webkit-scrollbar-thumb {
  background: var(--color-neutral-300);
  border-radius: var(--radius-full);
}
.scrollbar-thin::-webkit-scrollbar-thumb:hover {
  background: var(--color-neutral-400);
}

/* Sidebar scrollbar (dark variant) */
.scrollbar-dark::-webkit-scrollbar-thumb {
  background: var(--color-brand-secondary-light);
}
.scrollbar-dark::-webkit-scrollbar-thumb:hover {
  background: var(--color-neutral-500);
}

/* Truncate with tooltip-ready */
.truncate-line {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* Line clamp */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Tabular numbers (for monetary values, IDs, stats) */
.tabular-nums {
  font-variant-numeric: tabular-nums;
}

/* Gold gradient text */
.text-gradient-gold {
  background: linear-gradient(135deg, var(--color-brand-accent-dark), var(--color-brand-accent), var(--color-brand-accent-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Card hover effect */
.card-hover {
  transition: box-shadow var(--duration-200) var(--ease-DEFAULT),
              transform var(--duration-200) var(--ease-DEFAULT);
}
.card-hover:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-1px);
}

/* Disabled overlay */
.disabled-overlay {
  position: relative;
  pointer-events: none;
}
.disabled-overlay::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(255, 255, 255, 0.5);
  border-radius: inherit;
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## 4. Token Usage Reference

Краткая таблица соответствия: какой токен использовать для каждого UI-элемента.

| Element | Background | Text | Border | Shadow | Radius |
|---------|-----------|------|--------|--------|--------|
| Page | `surface-page` | `neutral-800` | -- | -- | -- |
| Card | `surface-card` | `neutral-800` | `neutral-200` | `shadow-sm` | `radius-DEFAULT` |
| Card (hover) | `surface-card-hover` | -- | -- | `shadow-md` | -- |
| Sidebar | `surface-sidebar` | `neutral-400` | -- | -- | -- |
| Sidebar item (active) | `surface-sidebar-active` | `brand-accent` | -- | -- | `radius-md` |
| Header | `surface-header` | `neutral-800` | `neutral-200` (bottom) | `shadow-xs` | -- |
| Button Primary | `brand-accent` | `brand-primary` | -- | `shadow-xs` | `radius-DEFAULT` |
| Button Secondary | `transparent` | `neutral-700` | `neutral-300` | -- | `radius-DEFAULT` |
| Button Ghost | `transparent` | `neutral-600` | -- | -- | `radius-DEFAULT` |
| Button Danger | `error` | `white` | -- | `shadow-xs` | `radius-DEFAULT` |
| Input (default) | `surface-input` | `neutral-800` | `neutral-300` | `shadow-xs` | `radius-md` |
| Input (focus) | `surface-input` | `neutral-800` | `brand-accent` | focus-ring | `radius-md` |
| Input (error) | `surface-input` | `neutral-800` | `error` | -- | `radius-md` |
| Input (disabled) | `surface-input-disabled` | `neutral-400` | `neutral-200` | -- | `radius-md` |
| Badge (status) | `state-{state}-bg` | `state-{state}-text` | `state-{state}-border` | -- | `radius-full` |
| Table header | `neutral-50` | `neutral-600` | `neutral-200` (bottom) | -- | -- |
| Table row | `surface-card` | `neutral-700` | `neutral-200` (bottom) | -- | -- |
| Table row (hover) | `neutral-50` | -- | -- | -- | -- |
| Modal | `surface-card` | `neutral-800` | -- | `shadow-xl` | `radius-lg` |
| Modal overlay | `surface-modal-overlay` | -- | -- | -- | -- |
| Toast (success) | `success-light` | `success-dark` | `success-border` | `shadow-lg` | `radius-DEFAULT` |
| Toast (error) | `error-light` | `error-dark` | `error-border` | `shadow-lg` | `radius-DEFAULT` |
| Tooltip | `neutral-900` | `neutral-100` | -- | `shadow-md` | `radius-md` |
| Dropdown | `surface-card` | `neutral-700` | `neutral-200` | `shadow-lg` | `radius-DEFAULT` |
| KPI Card | `surface-card` | `neutral-800` | `neutral-200` | `shadow-sm` | `radius-lg` |
| KPI Number | -- | `neutral-900` / `brand-accent` | -- | -- | -- |

---

*Документ создан: UI Agent | Дата: 2026-02-24*
