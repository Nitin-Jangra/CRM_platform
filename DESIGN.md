---
name: FitClass Design System
version: 1.0.0
description: Design tokens, interaction guidelines, and component specifications for the FitClass SaaS Suite.
colors:
  primary:
    50: "#eef2ff"
    100: "#e0e7ff"
    500: "#6366f1"
    600: "#4f46e5"
    700: "#4338ca"
  neutral:
    50: "#f8fafc"
    100: "#f1f5f9"
    200: "#e2e8f0"
    300: "#cbd5e1"
    400: "#94a3b8"
    500: "#64748b"
    600: "#475569"
    700: "#334155"
    800: "#1e293b"
    900: "#0f172a"
    950: "#020617"
  status:
    new:
      bg: "#f0f9ff"
      text: "#0369a1"
      border: "#bae6fd"
    contacting:
      bg: "#fefce8"
      text: "#a16207"
      border: "#fef08a"
    scheduled:
      bg: "#faf5ff"
      text: "#7e22ce"
      border: "#e9d5ff"
    converted:
      bg: "#f0fdf4"
      text: "#15803d"
      border: "#bbf7d0"
    unqualified:
      bg: "#fff1f2"
      text: "#be123c"
      border: "#fecdd3"
typography:
  fontFamily:
    sans: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    mono: "'JetBrains Mono', 'Fira Code', monospace"
  fontSize:
    xs: "11px"
    sm: "12px"
    base: "13px"
    md: "14px"
    lg: "16px"
    xl: "18px"
    2xl: "22px"
rounded:
  sm: "4px"
  base: "6px"
  lg: "8px"
  xl: "12px"
  full: "9999px"
---

# FitClass Design System & Tokens

## 1. Overview & Core Aesthetic
FitClass is an operational multi-tenant SaaS for gym owners, sales reps, and HR managers.
The visual language balances **high data density** with **spacious, calm typography**:
- **Quiet Chrome:** Navigation, borders, and backgrounds use muted slate tones so operational data stands out.
- **Single Brand Accent:** Indigo (`#4f46e5`) is reserved for primary affordances (CTA buttons, active states, key focus rings).
- **No AI Slop:** No purple/pink gradient backgrounds, no decorative emoji badges, no ambient glows.
- **Tabular Precision:** All numeric columns, times, phone numbers, and badges enforce `tabular-nums`.

## 2. Core Interaction Archetypes
1. **App Shell:** Collapsible sidebar (240px expanded $\leftrightarrow$ 64px icon rail) + combined workspace switcher (`FitClass > Ashok Vihar Branch ▾`) + `Cmd+K` command palette.
2. **Data Grids:** Sticky table headers with faceted filter pills (replacing 4-6 bulky dropdowns).
3. **Slide-Over Drawers:** Contextual side-panels (replacing 5-tab center popups in LMS, HRMS, and TMS).
4. **Master-Detail Layouts:** 2-pane inspector for the 30+ Super-Admin lookup tables (eliminating 60+ individual page reloads).
5. **Kiosk & Full-Screen Views:** Dedicated high-contrast touch layouts for attendance kiosks and public complaint forms.
