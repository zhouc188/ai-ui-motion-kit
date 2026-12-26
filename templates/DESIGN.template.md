# DESIGN.md — Project Design System & Motion Specification

> **AI Agent Rule**: Read this file before creating or modifying any UI component. Never introduce ad-hoc spacing, radii, font sizes, colors, or easing curves outside the tokens defined here.

## 1. Design Foundation
- **Project Type**: `[e.g., SaaS Dashboard / Consumer Web App / Productivity Tool]`
- **Primary Reference System**: `[Choose ONE: Apple HIG / Material Design 3 / Fluent 2 / IBM Carbon / Atlassian / Ant Design / Custom Brand]`
- **Visual Tone**: `[e.g., Neutral studio canvas, crisp hairline borders, single hero accent, zero AI slop]`

## 2. Grid & Breakpoints
- **Columns**: `12` (or `24` for dense enterprise dashboards)
- **Max Container Width**: `1280px`
- **Gutter**: `16px` (mobile) / `24px` (desktop)
- **Breakpoints**:
  - `sm`: `640px`
  - `md`: `768px`
  - `lg`: `1024px`
  - `xl`: `1280px`

## 3. Spacing Scale (Strict 4px Base)
`4px (1)`, `8px (2)`, `12px (3)`, `16px (4)`, `24px (6)`, `32px (8)`, `48px (12)`, `64px (16)`
- **Forbidden**: Arbitrary values like `13px`, `18px`, `22px`, `30px`.

## 4. Concentric Radii (`R_inner = max(0, R_outer - padding)`)
- **Outer Card (`--radius-card`)**: `16px` (with `8px` padding -> inner tile `8px`)
- **Control / Button (`--radius-control`)**: `8px`
- **Badge / Pill (`--radius-pill`)**: `9999px`

## 5. Color Tokens
- **Canvas (`--bg-canvas`)**: `#FAFAFA` (light) / `#0B0C0E` (dark)
- **Surface (`--bg-surface`)**: `#FFFFFF` (light) / `#14161A` (dark)
- **Border Subtle (`--border-subtle`)**: `rgba(0,0,0,0.08)` / `rgba(255,255,255,0.08)`
- **Text Primary (`--text-primary`)**: `#111318` / `#F5F7FA`
- **Text Secondary (`--text-secondary`)**: `#5A6270` / `#9BA3B0`
- **Hero Accent (`--accent-primary`)**: `[Single brand accent hex]`

## 6. Typography Hierarchy
- **Display / Sans**: `[Font family via Fontsource]`
- **Mono / Data**: `[Mono font]` + mandatory `font-variant-numeric: tabular-nums` on all dynamic numbers.
- **Scale**:
  - `Display`: `40px / 1.15 / -0.02em / 600`
  - `H1`: `28px / 1.25 / -0.015em / 600`
  - `H2`: `20px / 1.35 / -0.01em / 600`
  - `Body`: `15px / 1.6 / 0 / 400`
  - `Caption`: `13px / 1.4 / 0 / 500`

## 7. Motion Physics Tokens (No `ease-in-out`)
- **Tactile / Pointer (`--spring-snappy`)**: `stiffness: 450, damping: 35, mass: 0.8`
- **Card / Widget Settle (`--spring-crisp`)**: `stiffness: 300, damping: 24, mass: 1.0`
- **Drawer / Sheet (`--spring-gentle`)**: `stiffness: 200, damping: 28, mass: 1.1`
- **CSS Deceleration Fallback**: `cubic-bezier(0.22, 1, 0.36, 1)`
- **State Swaps**: Layered opacity crossfade only; never hard-swap text at 50%.

## 8. Approved Component Stack
- Base UI: `shadcn/ui` + `Radix UI` + `Tailwind CSS` + `Lucide`
- Motion: `Motion` + `NumberFlow`
- Utilities: `Sonner`, `TanStack Query`, `Zod`, `react-error-boundary`, `Floating UI`
