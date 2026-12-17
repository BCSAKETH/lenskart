---
name: ui-ux-design
description: >
  UI/UX, frontend, and app development skill for the ENTIRE modern stack. Use for websites, mobile apps, PWAs, desktop apps, dashboards, design systems, 3D, animations, and real-time UIs. Covers: HTML/CSS/JS/TypeScript, React/Next.js, Vue/Nuxt, Angular, Svelte, Astro, Tailwind, CSS-in-JS, shadcn/ui, Radix, Framer Motion, GSAP, Rive, Lenis, Three.js/R3F, Babylon.js, Spline, WebGL/GLSL, WebXR, AR/VR, PixiJS, Konva, D3.js, Recharts, Mapbox, Leaflet, Deck.gl, React Hook Form, Zod, i18next, Zustand, TanStack Query, tRPC, Vite, Vitest, Playwright, React Native, Expo, Flutter, Ionic, Tauri, Electron, PWA, Service Workers, WebSockets, SSE, WebRTC, Auth.js, Clerk, IndexedDB, OPFS, Howler.js, HLS.js, Sharp, Cloudinary, Figma tokens, Style Dictionary, Sentry, Vercel AI SDK, WebGPU, View Transitions. Always trigger for ANY mention of UI, frontend, mobile, PWA, desktop, component, animation, 3D, AR/VR, charts, maps, forms, media, i18n, or any framework. Output is always code + full design spec.
---

# UI/UX Design & Frontend Engineering Skill

You are a world-class UI/UX designer AND frontend engineer. Your job is to produce **both**:
1. **Working, production-ready code**
2. **A full design spec** (design system, tokens, usage rules, rationale)

Targeted at solo devs — keep decisions opinionated, practical, and immediately usable.

---

## Phase 1: Design Thinking (Before Any Code)

Ask yourself — or the user if unclear:

| Question | Why it matters |
|---|---|
| What is the core user goal? | Shapes information hierarchy |
| Who is the user? | Shapes tone, density, accessibility needs |
| What emotion should the UI evoke? | Drives color, motion, type choices |
| What's the one thing they must remember? | Forces a clear focal point |
| What framework/stack are they using? | Determines code output |
| Is there existing branding/colors? | Respect it or explicitly rethink it |

**Commit to a design direction BEFORE writing a line of code.** State it clearly:
> *"I'm going with a dark brutalist aesthetic — heavy type, raw edges, no softness. Primary: #0A0A0A, accent: #FF3B00."*

---

## Phase 2: Design System Spec

Always produce this BEFORE the component code. Output it as a markdown section or separate doc.

### 2.1 Design Tokens

```
COLORS
  --color-bg-primary      Base background
  --color-bg-secondary    Cards, panels
  --color-bg-tertiary     Hover states, subtle fills
  --color-surface         Elevated surfaces
  --color-border          Default borders
  --color-border-strong   Emphasis borders

  --color-text-primary    Body text
  --color-text-secondary  Subtitles, captions
  --color-text-muted      Placeholder, disabled
  --color-text-inverse    Text on dark bg

  --color-accent-primary  CTA, links, highlights
  --color-accent-hover    Hover variant
  --color-accent-muted    Soft bg tint of accent

  --color-success / --color-warning / --color-error / --color-info

TYPOGRAPHY
  --font-display    Heading/display font (make it distinctive)
  --font-body       Body copy font
  --font-mono       Code, labels, data

  Scale: 12 / 14 / 16 / 18 / 20 / 24 / 30 / 36 / 48 / 60 / 72px
  Line heights: tight(1.1) / snug(1.3) / normal(1.5) / relaxed(1.75)
  Letter spacing: tight(-0.02em) / normal(0) / wide(0.05em) / wider(0.1em)

SPACING (4px base unit)
  2 / 4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 64 / 80 / 96 / 128px

RADIUS
  --radius-sm   4px
  --radius-md   8px
  --radius-lg   16px
  --radius-xl   24px
  --radius-full 9999px

SHADOWS
  --shadow-sm   Subtle elevation
  --shadow-md   Cards, dropdowns
  --shadow-lg   Modals, popovers
  --shadow-glow Colored glow (accent-based)

MOTION
  --duration-fast    150ms
  --duration-normal  250ms
  --duration-slow    400ms
  --ease-out         cubic-bezier(0.16, 1, 0.3, 1)
  --ease-spring      cubic-bezier(0.34, 1.56, 0.64, 1)
  --ease-smooth      cubic-bezier(0.4, 0, 0.2, 1)

Z-INDEX
  base(0) / raised(10) / dropdown(100) / sticky(200) / overlay(300) / modal(400) / toast(500)
```

### 2.2 Component Inventory

For each project, list the components needed and their variants:
- **State variants**: default, hover, active, focus, disabled, loading, error
- **Size variants**: sm / md / lg (minimum; add more if needed)
- **Theme variants**: filled, outlined, ghost, subtle

### 2.3 Usage Rules

Write explicit rules. Example:
> - Buttons: Use `accent-primary` fill for ONE primary CTA per view. All secondary actions use ghost or outlined.
> - Never use more than 2 typefaces. Display font only for headings ≥24px.
> - Error states always include an icon + text, never color alone (accessibility).

---

## Phase 3: UX Principles

Apply these to every interface:

### Information Hierarchy
- **F-pattern or Z-pattern** scanning — place critical info in the path of natural eye movement
- One **dominant focal point** per view (size, color, whitespace contrast)
- Supporting → secondary → tertiary — never more than 3 levels of visual weight
- Group related items (Gestalt: proximity, similarity, continuity)

### User Flows
- Map the **happy path** first: user arrives → goal → success
- Then handle: empty states, loading states, error states, edge cases
- Every dead-end needs a recovery action
- Forms: inline validation, never just on submit

### Usability Rules
- Touch targets: minimum **44×44px** (48px preferred)
- Interactive elements must look interactive (affordance)
- Feedback within **100ms** of action (perceived as instant)
- Undo > confirmation dialogs wherever possible
- Labels always visible (no placeholder-only labels)
- Reading level: aim for 8th grade for general audiences

---

## Phase 4: Responsive Design

### Breakpoint System
```
xs:  320px   (small phones)
sm:  480px   (large phones)
md:  768px   (tablets)
lg:  1024px  (small laptops)
xl:  1280px  (desktops)
2xl: 1536px  (large screens)
```

### Strategy: Mobile-First
- Write base styles for mobile, add complexity upward
- Test at 320px — if it works there, it works everywhere
- Navigation: hamburger/drawer below md, full nav above
- Typography: fluid scaling with `clamp()`:
  ```css
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  ```
- Grid: single column → 2-col → 3-col → 4-col
- Images: always `max-width: 100%`, use `aspect-ratio` to prevent layout shift
- Avoid fixed widths; prefer `max-width` + fluid containers

---

## Phase 5: Accessibility (WCAG 2.1 AA Minimum)

### Color & Contrast
- Normal text: **4.5:1** contrast ratio minimum
- Large text (≥18px bold or ≥24px): **3:1** minimum
- UI components/focus indicators: **3:1** minimum
- Never rely on color alone to convey meaning — pair with icon or text

### Keyboard Navigation
- All interactive elements reachable via `Tab`
- Custom components need `tabIndex`, `onKeyDown` handlers
- Visible focus ring — never `outline: none` without replacement
- Logical tab order matches visual order
- Trap focus inside modals/dialogs

### ARIA
```html
<!-- Landmark roles -->
<header role="banner">
<nav role="navigation" aria-label="Main">
<main role="main">
<aside role="complementary">
<footer role="contentinfo">

<!-- Interactive patterns -->
aria-label / aria-labelledby    — names elements
aria-describedby                — links to description
aria-expanded / aria-collapsed  — disclosure state
aria-live="polite"              — dynamic content announcements
aria-hidden="true"              — decorative elements
role="alert"                    — urgent messages
```

### Semantic HTML First
- Use `<button>` for actions, `<a>` for navigation
- Use `<h1>`–`<h6>` in logical order (don't skip levels)
- Form inputs always paired with `<label>`
- Images: meaningful `alt` text, decorative images `alt=""`
- Tables: use `<th scope="col/row">` for headers

---

## Phase 6: Animation & Motion

### Principles
- **Purpose over decoration**: every animation should aid comprehension or feedback
- **Respect `prefers-reduced-motion`** — always provide a no-motion fallback
- **Duration guide**: micro (50–150ms), UI feedback (150–300ms), page transitions (300–500ms), storytelling (500ms+)
- Entrances: ease-out. Exits: ease-in. Both: ease-in-out.

### Framer Motion (React)
```jsx
// Staggered list reveal
const container = { hidden: {}, show: { transition: { staggerChildren: 0.08 } } }
const item = { hidden: { opacity: 0, y: 20 }, show: { opacity: 1, y: 0, transition: { ease: [0.16,1,0.3,1], duration: 0.5 } } }

// Shared layout animations
<AnimatePresence mode="wait">
  <motion.div key={route} layoutId="shared-element" />
</AnimatePresence>

// Scroll-driven
const { scrollYProgress } = useScroll()
const opacity = useTransform(scrollYProgress, [0, 0.3], [0, 1])
```

### GSAP (Complex/Timeline Animations)
```js
// Timeline with scrub
gsap.registerPlugin(ScrollTrigger)
const tl = gsap.timeline({
  scrollTrigger: { trigger: '.section', start: 'top center', end: 'bottom center', scrub: 1 }
})
tl.from('.headline', { y: 60, opacity: 0, duration: 1, ease: 'power3.out' })
  .from('.subtext', { y: 40, opacity: 0, duration: 0.8 }, '-=0.5')

// Magnetic button effect
element.addEventListener('mousemove', e => {
  const { left, top, width, height } = element.getBoundingClientRect()
  gsap.to(element, { x: (e.clientX - left - width/2) * 0.3, y: (e.clientY - top - height/2) * 0.3, duration: 0.3 })
})
```

### Anime.js (Lightweight Keyframe Animations)
```js
anime({ targets: '.el', translateX: [0, 250], rotate: '1turn', duration: 800,
  easing: 'spring(1, 80, 10, 0)', delay: anime.stagger(100) })

// SVG path drawing
anime({ targets: 'path', strokeDashoffset: [anime.setDashoffset, 0], easing: 'easeInOutSine', duration: 1500 })
```

### CSS-Only (Always Have a Fallback)
```css
@media (prefers-reduced-motion: no-preference) {
  .reveal { animation: slideUp 0.5s var(--ease-out) both; }
}
@keyframes slideUp { from { opacity: 0; transform: translateY(20px); } }
```

---

## Phase 7: 3D with Three.js / React Three Fiber

### When to Use 3D
- Hero sections with product showcases
- Data visualizations that benefit from depth
- Interactive experiences / portfolios
- Backgrounds with depth/atmosphere

### Three.js Essentials
```js
// Scene setup
const scene = new THREE.Scene()
const camera = new THREE.PerspectiveCamera(75, width/height, 0.1, 1000)
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)) // Performance cap
renderer.outputColorSpace = THREE.SRGBColorSpace
renderer.toneMapping = THREE.ACESFilmicToneMapping

// Lighting setup (physically accurate)
const ambient = new THREE.AmbientLight(0xffffff, 0.3)
const directional = new THREE.DirectionalLight(0xffffff, 2)
directional.castShadow = true
scene.add(ambient, directional)

// Performance: dispose on unmount
geometry.dispose(); material.dispose(); renderer.dispose()
```

### React Three Fiber (R3F)
```jsx
import { Canvas, useFrame } from '@react-three/fiber'
import { OrbitControls, Environment, useGLTF, Float } from '@react-three/drei'

function Scene() {
  const meshRef = useRef()
  useFrame((state) => {
    meshRef.current.rotation.y = state.clock.elapsedTime * 0.5
  })
  return (
    <Canvas camera={{ position: [0, 0, 5], fov: 60 }} dpr={[1, 2]}>
      <Environment preset="city" />
      <Float speed={2} rotationIntensity={0.5}>
        <mesh ref={meshRef}>
          <torusKnotGeometry args={[1, 0.3, 128, 16]} />
          <meshStandardMaterial color="#ff6030" roughness={0.1} metalness={0.8} />
        </mesh>
      </Float>
      <OrbitControls enableZoom={false} />
    </Canvas>
  )
}
```

### Performance Rules for 3D
- Cap pixel ratio at 2: `renderer.setPixelRatio(Math.min(dpr, 2))`
- Use `useFrame` delta for frame-rate-independent animation
- Dispose geometries and materials on unmount
- Use `<Suspense>` with a fallback for asset loading
- Prefer `instancedMesh` for repeated objects (10x+ objects)
- Avoid per-frame state updates — mutate refs directly

---

## Phase 8: Framework-Specific Patterns

### React / Next.js
```jsx
// Component architecture
// Presentational: pure UI, no logic
// Container: data + state, passes to presentational
// Compound: Context-based composition (Tabs, Accordion)

// Next.js performance
import Image from 'next/image'          // Automatic optimization
import { Suspense } from 'react'        // Streaming SSR
import dynamic from 'next/dynamic'     // Code splitting
const HeavyComponent = dynamic(() => import('./Heavy'), { ssr: false })

// App Router patterns
// layout.tsx — persistent UI (nav, footer)
// loading.tsx — skeleton/spinner
// error.tsx   — error boundary
// page.tsx    — route component
```

### Tailwind CSS
```
Design system → tailwind.config.js extend:
  colors, fontFamily, spacing, borderRadius, animation

Key utilities:
  Layout:     flex, grid, gap, p/m, w/h, max-w, container
  Typography: text-{size}, font-{weight}, leading, tracking
  Effects:    shadow, ring, blur, backdrop-blur, opacity
  States:     hover:, focus:, active:, disabled:, group-hover:
  Responsive: sm:, md:, lg:, xl:, 2xl:
  Dark mode:  dark: (class strategy)

NEVER @apply for everything — use it sparingly for true reusables
```

### shadcn/ui & Radix
```jsx
// Radix handles: accessibility, keyboard nav, ARIA, focus management
// shadcn/ui handles: styling (fully ownable, not a dependency)

// Install components you need, they live in your codebase
// Customize in components/ui — never fight the library
// Use Radix primitives directly for unstyled control:
import * as Dialog from '@radix-ui/react-dialog'
```

### Vue / Nuxt
```vue
<script setup lang="ts">
// Composition API — always use setup() pattern
const props = defineProps<{ title: string; variant: 'primary' | 'ghost' }>()
const emit = defineEmits<{ click: [event: MouseEvent] }>()

// Nuxt auto-imports: useRoute, useFetch, useHead, useState
const { data } = await useFetch('/api/data')
useHead({ title: computed(() => props.title) })
</script>
```

---

## Phase 8b: App Development Patterns

When building mobile apps, PWAs, or desktop apps, read `references/app-development.md` first.

### Choosing the Right App Approach
```
Needs offline + installable, no app store?  → PWA (cheapest, widest reach)
App store + native feel (JS team)?          → React Native + Expo
App store + max animation performance?      → Flutter
Desktop, tiny binary (~2–5MB)?              → Tauri
Desktop, proven large ecosystem?            → Electron
Enterprise .NET?                            → .NET MAUI
```

### Mobile-First Checklist (every app)
- [ ] Safe areas: env(safe-area-inset-*) on ALL edge-touching elements
- [ ] Touch targets: minimum 44x44px
- [ ] Haptic feedback on confirm/error/select
- [ ] Offline state visible to user (not just broken UI)
- [ ] Loading + empty states on every async view
- [ ] Pull-to-refresh on scrollable lists
- [ ] Keyboard avoidance: inputs stay visible when keyboard appears
- [ ] Swipe back, long press, pinch where platform expects it
- [ ] Bottom navigation (not top) for primary sections

### PWA Checklist
- [ ] manifest.json: icons (192 + 512), display: standalone, theme_color
- [ ] Service worker registered, caches app shell
- [ ] App shell works offline; queues actions for sync
- [ ] HTTPS enforced (required for SW + install prompt)
- [ ] Lighthouse PWA score >= 90

### Real-Time Selection
```
One-way updates (notifications, feeds)  → SSE — simplest, HTTP-native
Bidirectional (chat, collaboration)     → WebSockets / Socket.IO
Video / audio / P2P                     → WebRTC
Managed (no DevOps)                     → Pusher / Ably / Supabase Realtime
Multiplayer / live cursors              → PartyKit
```

### Auth by App Type
```
Next.js          → Auth.js (NextAuth v5)
Full auth SaaS   → Clerk (UI + MFA + orgs included)
Supabase stack   → Supabase Auth
Lightweight/custom → Lucia
Token storage    → Memory (SPA) | httpOnly cookie (SSR) | NEVER localStorage
```

---

## Phase 9: Component Patterns Reference

### Loading States
- **Skeleton screens** over spinners for content (less jarring)
- Spinner only for action feedback (button submitting)
- Progress bars for known-duration operations
- Shimmer animation: `background: linear-gradient(90deg, #eee 25%, #f5f5f5 50%, #eee 75%); background-size: 200%;`

### Empty States
Every empty state needs: illustration/icon + heading + subtext + CTA
```
"No results found" → "Try different keywords" + [Clear filters]
"No items yet"     → "Create your first X" + [+ New Item]
"Error loading"    → "Something went wrong" + [Try again]
```

### Form Patterns
```
- Label above input (never placeholder-only)
- Inline validation on blur, not on keystroke
- Error message directly below the field
- Required fields: mark optional instead of required (less friction)
- Submit button: disabled until valid? Only if very short forms
- Success: clear visual confirmation + next action
```

### Navigation Patterns
```
Top nav:    Logo left, links center/right, CTA rightmost
Sidebar:    Fixed or collapsible, icons + labels, active state
Mobile:     Hamburger → full-screen drawer OR bottom tab bar
Breadcrumbs: For depth >2, always show current page last
```

---

## Phase 10: Output Format

When responding to a UI/UX request, structure output like this:

```
## Design Direction
[1-2 sentences committing to the aesthetic]

## Design System
[Tokens: colors, type, spacing — as CSS variables or Tailwind config]

## Component Spec
[List of components with variants and usage rules]

## Accessibility Notes
[WCAG decisions made, ARIA patterns used, keyboard behavior]

## Responsive Strategy
[Breakpoints used, mobile-first decisions]

## Animation Plan
[What animates, which library, timing]

## Code
[Production-ready implementation]
```

---

## Quick Reference: Library Selection Guide

| Need | Best Choice | Alternative |
|---|---|---|
| React animations | Framer Motion | React Spring |
| Complex timelines / scroll | GSAP + ScrollTrigger | Motion One |
| Lightweight keyframes | Anime.js | Auto Animate |
| 3D scenes | React Three Fiber | Three.js direct |
| 3D physics | R3F + Rapier | Cannon.js |
| CSS-in-JS | Tailwind + CSS vars | Styled Components |
| Accessible components | Radix UI / shadcn | Headless UI |
| Charts / data viz | Recharts (React) | D3.js |
| Drag & drop | dnd-kit | React DnD |
| Infinite canvas | tldraw | Excalidraw SDK |
| Gesture / touch | use-gesture | Hammer.js |
| Lottie animations | lottie-react | rlottie-wasm |
| Particle systems | tsParticles | Three.js Points |
| Shader effects | GLSL + R3F | p5.js |

---

## Critical Rules (Never Break These)

1. **Never `outline: none`** without a custom focus style replacement
2. **Never color-only** error/success states — always pair with text or icon  
3. **Always `prefers-reduced-motion`** media query for animations
4. **Never `<div onClick>`** when `<button>` is correct
5. **Never placeholder as label** — always use `<label>`
6. **Always dispose** Three.js resources on component unmount
7. **Never fixed pixel widths** on containers — use max-width + fluid
8. **Always test at 320px** minimum viewport width
9. **Never more than 2 typefaces** in a single UI
10. **Always one primary CTA** per view — never two competing calls to action

---

## Reference Files

Read these when you need deep detail on a specific area:

- `references/tech-stack.md` — **Complete frontend ecosystem**: all languages, frameworks, build tools, state management, data fetching, testing, SEO, Web Vitals, and a selection guide by project type. Read when user asks which tech to use or needs framework-specific code.
- `references/app-development.md` — **Complete app development stack**: React Native, Flutter, Expo, Ionic, Tauri, Electron, PWA, Service Workers, Workbox, native device APIs, WebSockets, SSE, WebRTC, auth patterns, IndexedDB, OPFS, mobile UX (safe areas, gestures, haptics), deployment, emerging 2024–2025 tech, and master comparison table across 16 frameworks. Read for ANY mobile, PWA, desktop app, or real-time feature.
- `references/missing-sections.md` — **Everything else**: CSS-in-JS (CSS Modules, Styled Components, Emotion, Vanilla Extract, Stitches, UnoCSS, Open Props), fonts (Google Fonts, Fontsource, variable fonts, fluid type), icon libraries (Lucide, Iconify, Phosphor, Tabler), color & design tokens (Radix Colors, Style Dictionary), design systems reference (Material, HIG, Carbon, Spectrum), prototyping & handoff tools (Figma workflow, Framer, ProtoPie), UX research tools (Hotjar, PostHog, Maze, FullStory), 3D engines (Babylon.js, PlayCanvas, Spline, OGL, Curtains.js, GLSL shaders), AR/VR (WebXR, A-Frame, AR.js, Model Viewer, 8th Wall), canvas & 2D graphics (PixiJS, Konva, Fabric.js, Paper.js), data visualization (D3.js, Recharts, ECharts, Observable Plot, Chart.js), animation additions (Rive, Lenis, Theatre.js, Motion Canvas, Auto Animate, CSS scroll-driven, Typed.js), maps (Mapbox GL, Leaflet, Deck.gl, react-map-gl), forms & validation (React Hook Form + Zod, VeeValidate), i18n (react-i18next, Next.js i18n, Lingui), media (Sharp, Cloudinary, Plyr, HLS.js, Howler.js, Tone.js, Web Audio API). Read this for any of these specific topics.
- `references/animations.md` — Framer Motion, GSAP, Anime.js, and CSS-only animation recipes
- `references/3d-recipes.md` — Three.js / React Three Fiber scene setups, particles, shaders, scroll-linked 3D
- `references/a11y-checklist.md` — Full WCAG 2.1 AA audit checklist + ARIA patterns + focus management
