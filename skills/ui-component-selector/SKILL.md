---
name: ui-component-selector
description: Choose mature open-source UI components, motion libraries, aesthetic skills, and production edge-case utilities instead of hand-rolling primitives from scratch. Use before scaffolding any frontend feature, form, table, toast, upload, animation, or landing page.
---

# UI Component & Library Selector Skill

**Core Rule**: Never waste tokens or risk broken accessibility by hand-rolling complex UI primitives when a battle-tested open-source library exists. Check the project's framework and `package.json` first, then select from the curated stack below.

## 1. Foundation & Base UI
- **Component Primitives (Copy-paste source)**: `shadcn/ui` (`github.com/shadcn-ui/ui`) + `Radix UI` (`github.com/radix-ui/primitives`)
- **Styling & Layout**: `Tailwind CSS` (`github.com/tailwindlabs/tailwindcss`)
- **Icons**: `Lucide` (`github.com/lucide-icons/lucide`) or `Hugeicons` (`https://hugeicons.com`) — never use raw emojis as UI icons
- **High-Taste Stock Photos & Backgrounds**: `Lummi` (`https://lummi.ai`), `Backgrounds Supply` (`https://backgrounds.supply/freebies`)
- **Design System Cross-Reference**: `Component Gallery` (`https://component.gallery`)
- **AI / Agent Workflow UI Components**: `affectUI` (`https://affectui.com`) — single-file `.tsx` components for tool calls, traces, approvals, and run steps
- **Self-Hosted Open Fonts**: `Fontsource` (`github.com/fontsource/fontsource`)
- **Algorithmic Perceptual Color Scales**: `Chroma.js` (`github.com/gka/chroma.js`) — derive harmonious `OKLCH`/`Lab` palettes and verify WCAG contrast from a single brand color
- **Open-Source Prototyping**: `Penpot` (`github.com/penpot/penpot`)

## 2. High-Impact Motion & Visual Libraries
- **Core Web Physics & Layout Animation**: `Motion` (`github.com/motiondivision/motion`)
- **Complex Timelines**: `GSAP` (`github.com/greensock/GSAP`) + `greensock/gsap-skills`
- **Zero-Dependency Canvas Shaders**: `Paper Shaders` (`github.com/paper-design/shaders`) — liquid metal, mesh gradients, and procedural textures without heavy video assets
- **3D Web Scenes**: `three.js` (`github.com/mrdoob/three.js`)
- **Code-to-Video & Launch Demos**: `Remotion` (`github.com/remotion-dev/remotion`), `Jitter` (`https://jitter.video`), `RecordMee` (`https://recordmee.com` / `https://3d.recordmee.com`), `Refs.video` (`https://refs.video`)
- **SaaS / AI Landing Page & Hero**: `Magic UI` (`https://magicui.design`), `Aceternity UI` (`https://ui.aceternity.com`)
- **High-Impact Visual Effects (Liquid, Particles, 3D)**: `React Bits` (`https://reactbits.dev`)
- **Micro-Interaction Primitives**: `Motion Primitives` (`https://motion-primitives.com`)
- **Animated Utility / Dashboard UI**: `Animate UI` (`https://animate-ui.com`)
- **Creative / Non-Template Interactions**: `Cult UI` (`https://cult-ui.com`)
- **Rolling Odometer Numbers**: `NumberFlow` (`github.com/barvian/number-flow`)

## 3. High-Frequency Interactive Controls (Do NOT Hand-Roll)
| UI Need | Recommended Library |
| :--- | :--- |
| Toast notifications | `Sonner` (`github.com/emilkowalski/sonner`) or `react-hot-toast` |
| Command palette (`⌘K`) | `cmdk` (`github.com/dip/cmdk`) |
| Verification / OTP code input | `Input OTP` (`github.com/guilhermerodz/input-otp`) |
| Touch-friendly carousel | `Embla Carousel` (`github.com/davidjerleke/embla-carousel`) |
| Drag-and-drop / Kanban sorting | `dnd kit` (`github.com/clauderic/dnd-kit`) |
| Calendar & date picker | `DayPicker` (`github.com/gpbl/react-day-picker`) |
| Drag-and-drop file upload zone | `React Dropzone` (`github.com/react-dropzone/react-dropzone`) |
| Complex sortable/filterable table | `TanStack Table` (`github.com/TanStack/table`) |
| Popover / Tooltip positioning | `Floating UI` (`github.com/floating-ui/floating-ui`) |
| Dashboard charts | `Recharts` (`github.com/recharts/recharts`) |

## 4. Production Edge-Case Essentials (What AI Usually Forgets!)
Always check whether the app needs these before calling a feature "done":
- **Instant blur image placeholder**: `ThumbHash` (`github.com/evanw/thumbhash`)
- **Offline retry, caching & stale state**: `TanStack Query` (`github.com/TanStack/query`)
- **Resumable large file upload**: `Uppy` (`github.com/transloadit/uppy`)
- **Crash fallback UI**: `react-error-boundary` (`github.com/bvaughn/react-error-boundary`)
- **Client-side fuzzy search**: `Fuse.js` (`github.com/krisk/Fuse`)
- **Strict schema & form validation**: `Zod` (`github.com/colinhacks/zod`)
- **Undo / Redo state history**: `Zundo` (`github.com/charkour/zundo`)
- **Session idle timeout / auto-logout**: `react-idle-timer` (`github.com/SupremeTechnopriest/react-idle-timer`)
- **Clean geometric default avatars**: `Boring Avatars` (`github.com/boringdesigners/boring-avatars`)

## 5. QA & Inspection
- **Component state gallery**: `Storybook` (`github.com/storybookjs/storybook`)
- **Automated accessibility audit**: `axe-core` (`github.com/dequelabs/axe-core`)
- **Real browser & visual regression testing**: `Playwright` (`github.com/microsoft/playwright`)
