# AGENTS.md — UI & Motion Craft Operating Manual

When building, refactoring, or reviewing any frontend UI or interactive animation in a workspace that references `ai-ui-motion-kit`, follow this operating protocol strictly.

## 1. Progressive Retrieval (Do Not Load Everything at Once)

1. Read `llms.txt` first to locate the exact file you need.
2. Match the user's task to one or more skills in `skills/`:
   - **Layout, styling, tokens, or visual redesign** -> load `skills/ui-design-system/SKILL.md`
   - **Animations, micro-interactions, widgets, or motion export** -> load `skills/ui-motion-designer/SKILL.md`
   - **Choosing libraries, components, or production edge-case utilities** -> load `skills/ui-component-selector/SKILL.md`
3. Query `registry/catalog.json` when you need exact GitHub URLs or library recommendations by tag/category.

## 2. Non-Negotiable Visual & Motion Laws

- **No AI Slop & No Box-Soup**: Never default to unrequested purple/neon gradients, oversized rounded cards everywhere, "glass stacked on glass", random decorative emojis instead of vector icons (`Lucide` / `Hugeicons`), or generic `translateY(20px)` fade-ins. Flatten same-level read-only content onto one Swiss-Style plane first, group via relative whitespace ratios, and reserve elevated/glass containers strictly for interactive affordance.
- **Token Discipline**: Establish or read `DESIGN.md` before writing UI code. Never invent ad-hoc spacing, border-radius, font-size, or shadow values outside the defined Design Token scale.
- **Concentric Geometry & Stable Numbers**: Before animating a pixel, ensure inner radii follow `R_inner = max(0, R_outer - padding)` and dynamic numbers use `font-variant-numeric: tabular-nums` so layouts never jitter.
- **Physics Over Arbitrary Beziers**: Kill symmetric `ease-in-out` on physical UI. Use springs (`stiffness`, `damping`, `mass`) tuned to object weight, crossfade layered state swaps instead of snapping text at 50%, use **Three-Phase Morph (Hide -> Morph -> Reveal)** for large container resizes, and enforce physical restraint (one clear focal action per beat).
- **Reuse Battle-Tested Libraries**: Never hand-roll complex UI primitives (toasts, command palettes, OTP inputs, carousels, DnD, data tables, floating popovers, form validation, error boundaries, undo/redo) when a mature open-source library fits the stack.
- **Verify in a Real Browser**: After building or editing UI, render the page in a real browser (desktop + mobile viewports), inspect alignment, whitespace, typography hierarchy, contrast (`axe-core`), and interactive motion, and fix defects before finishing.
