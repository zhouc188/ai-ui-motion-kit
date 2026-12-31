---
name: ui-design-system
description: Select an official or brand design system, generate a project DESIGN.md with unified Design Tokens, eliminate generic AI slop styling, and verify visual quality in a real browser. Use whenever creating a new web/app UI, establishing design foundations, or redesigning an existing interface.
---

# UI Design System Skill

Use this skill to replace ad-hoc styling and "AI slop" (purple gradients, random emojis, inconsistent spacing) with a strict, professional design system.

## Step 1: Select the Right Design Foundation

Match the project type to an official design system pairing (do NOT mix conflicting systems):

| Project Type | Recommended Pairing | Focus |
| :--- | :--- | :--- |
| Personal site, consumer app, mobile-first | **Apple HIG** + **Material Design 3** | Generous whitespace, tactile clarity, responsive canonical layouts |
| SaaS dashboard, admin panel, data-heavy app | **IBM Carbon** + **Ant Design** | 2px–64px precision spacing scale, 24-column grid, high information density |
| Productivity tool, collaboration workspace | **Microsoft Fluent 2** + **Atlassian Design** | 4px base grid, cross-page spacing consistency, clear surface hierarchy |
| Brand-led / editorial / distinctive aesthetic | **Stringers 300+ Brand Gallery** (`https://stringers.io/brands/`) | Extract exact color proportions, typography pairing, and visual tone |

Official references:
- Apple HIG: `https://developer.apple.com/design/human-interface-guidelines/`
- Google Material Design 3: `https://m3.material.io/`
- Microsoft Fluent 2: `https://fluent2.microsoft.design/`
- IBM Carbon: `https://carbondesignsystem.com/`
- Atlassian Design: `https://atlassian.design/`
- Ant Design: `https://ant.design/`

## Step 2: Establish `DESIGN.md` & Unified Design Tokens

Before writing or editing UI components:
1. Check if `DESIGN.md` exists at the project root. If not, create one from `templates/DESIGN.template.md`.
2. Lock down six mandatory rule sets:
   - **Grid & Layout**: Column count (12 or 24), max container width, gutter sizes.
   - **Spacing Scale**: Strict 4px/8px progression (e.g., `4, 8, 12, 16, 24, 32, 48, 64`). Never invent arbitrary pixel gaps.
   - **Typography Hierarchy**: Display, H1–H3, Body, Caption, Monospace/Tabular numbers (`font-variant-numeric: tabular-nums`).
   - **Color System**: Neutral studio surfaces (zero muddy blue-tint slop), semantic text hierarchy, and **one hero accent** unless brand specs dictate otherwise. When deriving a full palette from one custom brand color, compute scales in perceptual color spaces (`OKLCH` / `Lab` / `LCH`, e.g., via `chroma.js`) instead of raw sRGB interpolation, and assert WCAG contrast (`>= 4.5:1` body text).
   - **Atmospheric Materials (Optional)**: If a hero surface needs organic texture or liquid-metal depth, prefer lightweight zero-dependency canvas shaders (`@paper-design/shaders`) over cheap CSS purple gradients or heavy video loops—strictly limited to one focal canvas, slow speed (`0.15–0.25`), and `speed={0}` under `prefers-reduced-motion`.
   - **Concentric Geometry**: Inner element border radius MUST follow `R_inner = max(0, R_outer - padding)`.
   - **Responsive Breakpoints**: Explicit mobile, tablet, and desktop adaptation rules.

When using a community brand reference, keep the approved project tokens authoritative and map only the chosen principles. For projects that explicitly adopt Google's structured DESIGN.md format, validate token references and review the token diff before export; successful export does not prove lint passed. See [the reference-to-token check](../../docs/01-design-systems.md). Do not automatically install tooling or migrate a prose-only design file.

## Step 3: Strict Anti-Slop & Spatial Hierarchy Rules

- **Flatten Content First (No Box-Soup / Glass-on-Glass)**: Put same-level read-only information (metrics, text, charts) on ONE flat print-like plane. Remove unnecessary nested card backgrounds, double borders, and heavy shadows. Group data using relative whitespace ratios (e.g., `8px` intra-item -> `18px` intra-group -> `32px` inter-section) and typography hierarchy; use at most a single `0.5px` hairline divider in dense views.
- **Containers & Glass = Affordance**: Reserve elevated surfaces or Liquid Glass strictly for **interactive controls** (navigation pills, buttons, clickable/draggable cards, shells). Never wrap static read-only blocks in stacked glass.
- **Optical Compensation on Transparent Overlays**: When floating UI sits over complex unpredictable backgrounds, use a subtle **smoked-glass dark scrim** instead of muddy opaque blur, and increase optical weight (bolder font weight + **filled/solid icons** instead of thin stroked icons).
- **Continuous Curvature & Token Convergence**: Prefer continuous corners (superellipse / `style: .continuous` on Apple platforms) with strict concentricity (`R_inner = max(0, R_outer - padding)`). Converge near-duplicate token values (e.g., fixed control heights like `20 / 28 / 36 / 44pt`) and provide explicit fallbacks for `reduceTransparency`, `increaseContrast`, and CJK/multilingual overflow.
- **Icon & Color Hygiene**: Replace decorative emojis in UI chrome with consistent vector icons (`Lucide` / `Hugeicons`). Avoid unrequested neon/purple gradients.
- Keep business logic intact when redesigning existing screens; focus edits on spatial hierarchy, typography, spacing, color discipline, and alignment.

## Step 4: Mandatory Visual Verification

After implementing or modifying any page:
1. Render the actual page in a real browser (via Playwright or built-in browser).
2. Capture and inspect both **desktop** and **mobile** viewports.
3. Check: grid alignment, whitespace rhythm, visual hierarchy, color contrast (`axe-core` / WCAG AA), and overflow/clipping.
4. Fix any visual defects automatically before presenting the result.
