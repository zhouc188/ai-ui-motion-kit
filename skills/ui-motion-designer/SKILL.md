---
name: ui-motion-designer
description: Design and engineer studio-grade, physics-based UI animations, interactive widgets, and deterministic 60/120fps motion. Use whenever animating cards, buttons, modals, transitions, micro-interactions, or translating vague motion ideas into concrete UI animations.
---

# UI Motion Designer Skill

Motion is not decoration sprinkled on at the end—it is **physics, geometry, and timing** working together so every element behaves like a real physical object living inside strict rules.

## The 5 Golden Rules of Studio-Grade UI Motion

1. **Kill `ease-in-out` on Physical UI**
   Real physical objects do not move on symmetric bezier curves. Use **springs (`stiffness`, `damping`, `mass`)**:
   - **Pointer tracking / tactile press**: Tight, lag-free (`stiffness: 420–500, damping: 32–38, mass: 0.8`)
   - **Card / widget landing**: Crisp with one subtle overshoot (`stiffness: 280–340, damping: 22–26, mass: 1`)
   - **Large drawers / panels / sheets**: Soft, weighted settle (`stiffness: 180–220, damping: 26–30, mass: 1.1`)
   - *(When CSS-only is required, use asymmetric deceleration like `cubic-bezier(0.22, 1, 0.36, 1)` rather than `ease-in-out`.)*

2. **Never Snap a State Change**
   When a button or label transitions (e.g., `"Monthly"` -> `"Lifetime"`, `"Claim"` -> `"Claimed"`), NEVER swap text abruptly at 50% progress. Layer both states in the same layout slot and **crossfade opacity** (optionally with subtle vertical/scale shift or blur dissolve).

3. **Fix Geometry & Numbers Before Animating a Pixel**
   - Enforce **concentric radii** (`innerRadius = max(0, outerRadius - padding)`) and prefer **continuous curvature (superellipse / `style: .continuous`)** so glass refraction and edge silhouettes flow without curvature jumps.
   - Enforce **tabular figures** (`font-variant-numeric: tabular-nums`) or rolling odometers (`NumberFlow`) on all counters/timers so digits never jitter horizontally.
   - Maintain neutral studio surfaces with one clear hero accent.

4. **Eliminate the 4 AI Motion Tells**
   Never ship an interface that defaults to:
   - Generic `translateY(20px)` + `opacity: 0 -> 1` fade-in on every element
   - Pulsing neon/purple glow or generic pulsing `"New"` badge
   - Drifting CSS `@keyframes` loops that drop frames on capture
   - Layout-jumping counters without `tabular-nums`
   *Rule of physical restraint*: One clear focal action per beat feels 10x more crafted than bouncing every element at once.

5. **Deterministic Time for Demo / Video Export (`renderAt(t)`)**
   When building showcase widgets or exportable product demos (e.g., for 60/120fps MP4 capture like `d3motion.pro`):
   - Drive every visual state from pure math `f(t)` rather than `setTimeout` / accumulated `requestAnimationFrame` drift.
   - Expose a deterministic hook `window.d3Motion = { renderAt(t) { ... } }`.
   - **Out-of-order scrubbing test**: Jump straight to `t = 3.2s`, then back to `t = 0.4s`. Both frames MUST render identically every single time.

6. **Three-Phase Liquid Morph for Large Container Transitions**
   When a single vessel/card/island changes size or shape significantly (e.g., notch -> floating pill, detail view -> sub-page):
   - Treat both states as **one continuous body of glass/liquid** rather than two unrelated modals.
   - Strictly sequence: **(1) Hide/fade old inner content first** -> **(2) Morph the outer vessel & move the focal anchor** (prevents ugly mid-morph text squishing/reflow) -> **(3) Reveal new content cleanly**.
   - On `prefers-reduced-motion: reduce`, skip spatial travel and crossfade directly.

## Motion Vocabulary Translation

When the user describes an effect casually, map it to its precise engineering pattern (see `docs/03-motion-vocabulary.md` for full table):
- “按钮分开时中间拉丝 / 像水滴融合” -> **Gooey Effect (液态融合)** (`feGaussianBlur` + `feColorMatrix` alpha contrast)
- “鼠标靠近按钮被吸过去” -> **Magnetic Button (磁吸交互)** (pointer-offset spring)
- “点击卡片平滑展开成详情页” -> **Shared Layout Transition / Morphing (共享元素形变)** (`layoutId` / View Transitions API)
- “数字像里程表一样翻滚变化” -> **Odometer / Rolling Counter (滚动数字)** (`NumberFlow` + `tabular-nums`)
- “列表依次优雅滑入” -> **Staggered Cascade (交错级联入场)** (`staggerChildren: 0.04–0.06s`)
- “鼠标移动时卡片边框跟着发光” -> **Spotlight Border (聚光灯边框)** (radial-gradient tracking pointer)

## Core Motion Tooling & Escalation Path

- **State-Driven UI Springs & Gestures**: `Motion` (`github.com/motiondivision/motion`) + `emilkowalski/skills` — default for React buttons, drawers, `layoutId` morphs, and interruptible gestures.
- **Cinematic Timelines & Scroll Choreography**: `GSAP` (`github.com/greensock/GSAP`) + **`greensock/gsap-skills`** (official GSAP AI skill repo; always use `useGSAP()` cleanup in React to avoid `ScrollTrigger` leaks).
- **Procedural Shader Materials**: `Paper Shaders` (`github.com/paper-design/shaders`) — zero-dependency canvas shaders (`MeshGradient`, liquid metal, `DotOrbit`) for restrained hero surfaces (`speed={0}` when `prefers-reduced-motion`).
- **Agent Motion Knowledge**: `LottieFiles/motion-design-skill` (`github.com/LottieFiles/motion-design-skill`), `figma-implement-motion` (`openai/plugins/plugins/figma`)
- **3D & Spatial Motion**: `three.js` (`mrdoob/three.js`), R3F + Rapier (`openai/plugins/plugins/game-studio`)
- **Video / Product Launch Demo Pipeline**: `Remotion` (`remotion-dev/remotion`), `HyperFrames` (HTML -> video with GSAP & audio-reactive captions), `Whisper` (word timings), `FFmpeg` (final encode), `refs.video/mcp` (shot-by-shot launch video references)

## Accessibility & Performance Guardrails

- Animate GPU-composited properties (`transform`, `opacity`, `clip-path`) rather than layout-thrashing properties (`top`, `left`, `width`, `height`).
- Respect `prefers-reduced-motion: reduce`: replace spatial travel with gentle opacity crossfades.
