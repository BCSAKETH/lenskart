# Frontend Tech Stack — Complete Reference

A full map of the frontend ecosystem. Use this to select the right tool for any job, understand tradeoffs, and write framework-specific code.

---

## Table of Contents
1. [Languages](#languages)
2. [CSS Frameworks & Preprocessors](#css)
3. [JavaScript Frameworks](#js-frameworks)
4. [Meta-Frameworks (SSR/SSG)](#meta-frameworks)
5. [Build Tools & Bundlers](#build-tools)
6. [Package Managers](#package-managers)
7. [UI Component Libraries](#ui-libs)
8. [Animation Libraries](#animation)
9. [State Management](#state)
10. [Data Fetching](#data-fetching)
11. [Testing](#testing)
12. [Design & Prototyping Tools](#design-tools)
13. [Version Control](#vcs)
14. [Browser DevTools & Auditing](#devtools)
15. [Accessibility & SEO](#a11y-seo)
16. [Selection Guide](#selection-guide)

---

## 1. Languages <a name="languages"></a>

### HTML
- Semantic elements: `<article>`, `<section>`, `<nav>`, `<main>`, `<aside>`, `<figure>`
- Always use landmark roles; heading hierarchy `<h1>`→`<h6>` never skips levels
- `<picture>` + `srcset` for responsive images
- Custom data attributes: `data-*` for JS hooks, never for styling

### CSS
- Custom properties (variables): `--token-name: value`
- Logical properties: `margin-inline`, `padding-block` (RTL-safe)
- Container queries: `@container (min-width: 400px)`
- `:has()` selector: parent selects based on children
- `@layer` cascade layers for specificity control
- `subgrid`: `grid-template-columns: subgrid` for nested alignment

### JavaScript (ES2024+)
```js
// Key patterns to always use
const { a, b, ...rest } = obj          // Destructuring + rest
const result = arr.flatMap(fn)         // FlatMap
const val = obj?.prop?.nested ?? 'default'  // Optional chaining + nullish
const copy = structuredClone(obj)       // Deep clone (native)
await Promise.allSettled([...])         // Parallel, don't fail fast
Object.groupBy(arr, item => item.type) // Grouping (ES2024)
```

### TypeScript
```ts
// Essential patterns
type Props = { name: string; count?: number }
interface User extends BaseUser { role: 'admin' | 'user' }
type Result<T> = { data: T; error: null } | { data: null; error: Error }

// Utility types
Partial<T>    // All optional
Required<T>   // All required
Pick<T, K>    // Select keys
Omit<T, K>    // Exclude keys
Record<K, V>  // Map type
ReturnType<typeof fn>
Parameters<typeof fn>

// Generic constraints
function merge<T extends object, U extends object>(a: T, b: U): T & U
```

---

## 2. CSS Frameworks & Preprocessors <a name="css"></a>

### Tailwind CSS
```js
// tailwind.config.js — extend, never override
module.exports = {
  content: ['./src/**/*.{ts,tsx,vue,astro}'],
  theme: {
    extend: {
      colors: { brand: { 50: '#...', 500: '#...', 900: '#...' } },
      fontFamily: { display: ['Playfair Display', 'serif'] },
      animation: { 'fade-up': 'fadeUp 0.5s ease-out both' },
      keyframes: { fadeUp: { from: { opacity: 0, transform: 'translateY(20px)' } } }
    }
  }
}
```
**Best for**: Rapid UI, design systems, when you own the markup
**Avoid**: Email templates, CMS-injected HTML

### Bootstrap 5
```html
<!-- Grid: always mobile-first -->
<div class="col-12 col-md-6 col-lg-4">
<!-- Utilities follow same pattern as Tailwind but less granular -->
<!-- Use for: admin panels, rapid prototypes, teams familiar with it -->
```
**Best for**: Admin dashboards, quick prototypes, teams not focused on design
**Avoid**: When you need pixel-perfect custom design

### Sass / SCSS
```scss
// Use @use not @import (deprecated)
@use 'tokens' as *;
@use 'sass:math';

// Mixins for responsive
@mixin respond-to($breakpoint) {
  @media (min-width: map.get($breakpoints, $breakpoint)) { @content; }
}

// Nesting (limit to 3 levels max)
.card {
  &__header { ... }
  &__body { ... }
  &--featured { ... }
}
```
**Best for**: Large codebases without Tailwind, design systems with tokens
**Avoid**: New projects — use CSS custom properties + PostCSS instead

### PostCSS
```js
// postcss.config.js
module.exports = {
  plugins: [
    require('postcss-import'),
    require('tailwindcss'),
    require('autoprefixer'),
    require('cssnano')({ preset: 'default' })
  ]
}
```

---

## 3. JavaScript Frameworks <a name="js-frameworks"></a>

### React 19
```tsx
// Server Components (default in Next.js App Router)
async function ProductList() {
  const products = await db.getProducts() // Direct async in component
  return <ul>{products.map(p => <ProductCard key={p.id} {...p} />)}</ul>
}

// Client Components — only when needed
'use client'
import { useState, useTransition } from 'react'
function Counter() {
  const [count, setCount] = useState(0)
  const [isPending, startTransition] = useTransition()
  return <button onClick={() => startTransition(() => setCount(c => c + 1))}>
    {isPending ? '...' : count}
  </button>
}

// React 19: use() hook
import { use } from 'react'
function Component({ promise }) {
  const data = use(promise) // Suspends until resolved
  return <div>{data.title}</div>
}
```

### Vue 3 (Composition API)
```vue
<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue'
import { useRoute, useFetch } from '#imports' // Nuxt auto-imports

const props = defineProps<{ id: number }>()
const count = ref(0)
const doubled = computed(() => count.value * 2)

watch(count, (newVal, oldVal) => console.log(newVal))
onMounted(() => { /* DOM ready */ })
</script>

<template>
  <div>{{ doubled }}</div>
</template>
```

### Angular 17+
```ts
// Standalone components (no NgModule needed)
@Component({
  selector: 'app-hero',
  standalone: true,
  imports: [CommonModule, RouterLink],
  template: `
    @for (item of items(); track item.id) {
      <li>{{ item.name }}</li>
    }
    @if (loading()) { <spinner /> }
  `
})
export class HeroComponent {
  items = signal<Item[]>([])  // Angular signals
  loading = computed(() => this.items().length === 0)
}
```

### Svelte 5
```svelte
<script>
  let { name = 'World' } = $props()  // Runes syntax
  let count = $state(0)
  let doubled = $derived(count * 2)
</script>

<button onclick={() => count++}>{doubled}</button>
```
**Best for**: Performance-critical apps, smaller bundles, less boilerplate
**Avoid**: Large teams with React/Vue expertise already

### SolidJS
```jsx
import { createSignal, createMemo, Show, For } from 'solid-js'
function App() {
  const [count, setCount] = createSignal(0)
  const doubled = createMemo(() => count() * 2)
  return <button onClick={() => setCount(c => c + 1)}>{doubled()}</button>
}
```
**Best for**: Maximum performance, React-like syntax with true reactivity
**Avoid**: When ecosystem/library support matters (smaller ecosystem)

### Astro
```astro
---
// Server-side (runs at build time or request time)
const posts = await fetch('/api/posts').then(r => r.json())
---

<!-- Zero JS by default; hydrate only what's interactive -->
<Layout>
  {posts.map(p => <PostCard {...p} />)}
  <!-- client:load = hydrate immediately -->
  <!-- client:idle = hydrate when browser is idle -->
  <!-- client:visible = hydrate when in viewport -->
  <InteractiveWidget client:visible />
</Layout>
```
**Best for**: Content sites, blogs, marketing pages, documentation
**Avoid**: Highly interactive apps (dashboards, social feeds)

---

## 4. Meta-Frameworks <a name="meta-frameworks"></a>

### Next.js 15 (App Router)
```
app/
├── layout.tsx          — Root layout (persistent shell)
├── page.tsx            — Index route
├── loading.tsx         — Streaming skeleton
├── error.tsx           — Error boundary
├── not-found.tsx       — 404
├── (group)/            — Route group (no URL segment)
│   └── dashboard/
│       └── page.tsx
└── api/
    └── route.ts        — API Route Handler
```
```ts
// Route Handler
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  return Response.json({ data: await getData(searchParams.get('id')) })
}

// Data fetching with caching
const data = await fetch('/api/data', {
  next: { revalidate: 3600 } // ISR: revalidate every hour
})
```

### Nuxt 3
```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxtjs/tailwindcss', '@pinia/nuxt', 'nuxt-icon'],
  routeRules: {
    '/': { prerender: true },        // SSG
    '/dashboard/**': { ssr: false }, // SPA
    '/api/**': { cors: true }
  }
})
```
```vue
<!-- Auto-imported composables -->
<script setup>
const { data, pending, error } = await useFetch('/api/posts')
const route = useRoute()
useHead({ title: computed(() => `Post: ${route.params.id}`) })
</script>
```

### Remix
```tsx
// loader runs on server, action handles mutations
export async function loader({ request, params }: LoaderFunctionArgs) {
  return json(await getPost(params.id))
}
export async function action({ request }: ActionFunctionArgs) {
  const form = await request.formData()
  await updatePost(Object.fromEntries(form))
  return redirect('/posts')
}
export default function Post() {
  const post = useLoaderData<typeof loader>()
  return <Form method="post"><input name="title" defaultValue={post.title} /></Form>
}
```

---

## 5. Build Tools & Bundlers <a name="build-tools"></a>

| Tool | Best For | Speed | Config |
|---|---|---|---|
| **Vite** | All modern projects | ⚡⚡⚡ | Minimal |
| **Turbopack** | Next.js 15+ | ⚡⚡⚡ | Zero |
| **esbuild** | Libraries, scripts | ⚡⚡⚡⚡ | Code-only |
| **Rollup** | Libraries (tree-shaking) | ⚡⚡ | Moderate |
| **Webpack** | Legacy/enterprise | ⚡ | Complex |
| **Parcel** | Zero-config prototypes | ⚡⚡ | Zero |

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
export default defineConfig({
  plugins: [react()],
  resolve: { alias: { '@': '/src' } },
  build: {
    rollupOptions: { output: { manualChunks: { vendor: ['react', 'react-dom'] } } }
  }
})
```

---

## 6. Package Managers <a name="package-managers"></a>

| Manager | Install Speed | Disk Usage | Monorepo | Lockfile |
|---|---|---|---|---|
| **pnpm** | ⚡⚡⚡ | Minimal (links) | ✅ Workspaces | pnpm-lock.yaml |
| **bun** | ⚡⚡⚡⚡ | Small | ✅ | bun.lockb |
| **yarn** | ⚡⚡ | Normal | ✅ Workspaces | yarn.lock |
| **npm** | ⚡ | Large | ✅ | package-lock.json |

**Recommendation for new projects**: pnpm (best disk efficiency) or bun (fastest raw speed)

---

## 7. UI Component Libraries <a name="ui-libs"></a>

| Library | Style | Accessible | Customizable | Framework |
|---|---|---|---|---|
| **shadcn/ui** | Copy-paste, Tailwind | ✅ (Radix) | ⭐⭐⭐⭐⭐ | React |
| **Radix UI** | Unstyled primitives | ✅ | ⭐⭐⭐⭐⭐ | React |
| **Headless UI** | Unstyled | ✅ | ⭐⭐⭐⭐ | React/Vue |
| **Material UI** | Material Design | ✅ | ⭐⭐⭐ | React |
| **Ant Design** | Enterprise | ✅ | ⭐⭐⭐ | React |
| **Chakra UI** | Utility-first | ✅ | ⭐⭐⭐⭐ | React |
| **Mantine** | Full-featured | ✅ | ⭐⭐⭐⭐ | React |
| **DaisyUI** | Tailwind classes | Partial | ⭐⭐⭐ | Any |

**For solo devs**: shadcn/ui + Radix — you own the code, full control, great defaults.

---

## 8. Animation Libraries <a name="animation"></a>

| Library | Best For | Bundle | Learning Curve |
|---|---|---|---|
| **Framer Motion** | React UI animations | ~50kb | Low |
| **GSAP** | Complex timelines, scroll | ~70kb | Medium |
| **Anime.js** | Lightweight keyframes, SVG | ~17kb | Low |
| **Motion One** | Web Animations API wrapper | ~4kb | Low |
| **Lottie** | After Effects exports | ~60kb | Very Low |
| **Three.js / R3F** | 3D / WebGL | ~600kb | High |
| **Auto Animate** | Automatic list transitions | ~3kb | Very Low |

```js
// Motion One — smallest for simple transitions
import { animate, scroll, inView } from 'motion'
inView('.card', ({ target }) => {
  animate(target, { opacity: [0, 1], y: [20, 0] }, { duration: 0.5 })
})

// Lottie — play After Effects animation
import Lottie from 'lottie-react'
<Lottie animationData={animData} loop={true} style={{ width: 200 }} />

// Auto Animate — zero-config list animations
import { useAutoAnimate } from '@formkit/auto-animate/react'
const [parent] = useAutoAnimate()
return <ul ref={parent}>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>
```

---

## 9. State Management <a name="state"></a>

### Selection Guide
```
Local UI state (toggle, form) → useState / ref
Shared across siblings       → Lift state up or Context
Server state (async data)    → TanStack Query / SWR
Global app state             → Zustand (React) / Pinia (Vue)
Complex state machines        → XState
Large-scale enterprise        → Redux Toolkit
```

### Zustand (React)
```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface CartStore {
  items: CartItem[]
  add: (item: CartItem) => void
  remove: (id: string) => void
  total: () => number
}

const useCart = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],
      add: (item) => set(s => ({ items: [...s.items, item] })),
      remove: (id) => set(s => ({ items: s.items.filter(i => i.id !== id) })),
      total: () => get().items.reduce((sum, i) => sum + i.price, 0)
    }),
    { name: 'cart-storage' }
  )
)
```

### Jotai (Atomic State)
```ts
import { atom, useAtom, useAtomValue } from 'jotai'
const countAtom = atom(0)
const doubledAtom = atom(get => get(countAtom) * 2) // Derived
const asyncAtom = atom(async () => fetch('/api/data').then(r => r.json()))
```

### Pinia (Vue)
```ts
export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])
  const total = computed(() => items.value.reduce((s, i) => s + i.price, 0))
  function add(item: CartItem) { items.value.push(item) }
  return { items, total, add }
})
```

### Redux Toolkit
```ts
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] as CartItem[] },
  reducers: {
    addItem: (state, action: PayloadAction<CartItem>) => { state.items.push(action.payload) },
    removeItem: (state, action: PayloadAction<string>) => {
      state.items = state.items.filter(i => i.id !== action.payload)
    }
  }
})
export const { addItem, removeItem } = cartSlice.actions
```

---

## 10. Data Fetching <a name="data-fetching"></a>

### TanStack Query
```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'

// Query
const { data, isLoading, error } = useQuery({
  queryKey: ['posts', page],
  queryFn: () => fetch(`/api/posts?page=${page}`).then(r => r.json()),
  staleTime: 5 * 60 * 1000, // 5 minutes
  placeholderData: keepPreviousData
})

// Mutation with optimistic update
const qc = useQueryClient()
const mutation = useMutation({
  mutationFn: (newPost) => fetch('/api/posts', { method: 'POST', body: JSON.stringify(newPost) }),
  onMutate: async (newPost) => {
    await qc.cancelQueries({ queryKey: ['posts'] })
    const prev = qc.getQueryData(['posts'])
    qc.setQueryData(['posts'], old => [...old, newPost])
    return { prev }
  },
  onError: (err, vars, ctx) => qc.setQueryData(['posts'], ctx.prev),
  onSettled: () => qc.invalidateQueries({ queryKey: ['posts'] })
})
```

### SWR
```tsx
import useSWR from 'swr'
const fetcher = (url: string) => fetch(url).then(r => r.json())
const { data, error, isLoading, mutate } = useSWR('/api/user', fetcher, {
  refreshInterval: 30000, // Poll every 30s
  revalidateOnFocus: true
})
```

### tRPC (Full-Stack TypeScript)
```ts
// server: router/post.ts
export const postRouter = router({
  list: publicProcedure.query(async () => db.post.findMany()),
  create: protectedProcedure
    .input(z.object({ title: z.string().min(1), body: z.string() }))
    .mutation(async ({ input, ctx }) => db.post.create({ data: { ...input, authorId: ctx.userId } }))
})

// client: fully typed, no codegen
const { data } = trpc.post.list.useQuery()
const create = trpc.post.create.useMutation()
await create.mutateAsync({ title: 'Hello', body: 'World' })
```

### Apollo (GraphQL)
```tsx
const GET_POSTS = gql`
  query GetPosts($limit: Int!) {
    posts(limit: $limit) { id title author { name } }
  }
`
const { data, loading } = useQuery(GET_POSTS, { variables: { limit: 10 } })
```

---

## 11. Testing <a name="testing"></a>

### Testing Pyramid
```
Unit (fast, isolated)    → Jest / Vitest + Testing Library
Integration              → Testing Library + MSW (mock service worker)
E2E (slow, full browser) → Playwright (preferred) or Cypress
Visual regression        → Storybook + Chromatic
```

### Vitest + Testing Library
```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { vi } from 'vitest'

test('submits form with valid data', async () => {
  const onSubmit = vi.fn()
  const user = userEvent.setup()
  render(<LoginForm onSubmit={onSubmit} />)

  await user.type(screen.getByLabelText(/email/i), 'test@example.com')
  await user.type(screen.getByLabelText(/password/i), 'password123')
  await user.click(screen.getByRole('button', { name: /sign in/i }))

  await waitFor(() => expect(onSubmit).toHaveBeenCalledWith({
    email: 'test@example.com', password: 'password123'
  }))
})
```

### Playwright (E2E)
```ts
import { test, expect } from '@playwright/test'

test('user can complete checkout', async ({ page }) => {
  await page.goto('/shop')
  await page.getByRole('button', { name: 'Add to cart' }).first().click()
  await page.getByRole('link', { name: 'Checkout' }).click()
  await expect(page.getByText('Order confirmed')).toBeVisible()
})
```

### MSW (Mock Service Worker)
```ts
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'

const server = setupServer(
  http.get('/api/posts', () => HttpResponse.json([{ id: 1, title: 'Test Post' }])),
  http.post('/api/posts', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ id: 2, ...body }, { status: 201 })
  })
)
beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

---

## 12. Design & Prototyping Tools <a name="design-tools"></a>

| Tool | Best For | Handoff to Dev |
|---|---|---|
| **Figma** | Team design, components, prototypes | Dev Mode, tokens plugin |
| **Framer** | Interactive prototypes, code components | Export to React |
| **Sketch** | macOS design (legacy) | Zeplin |
| **Adobe XD** | Adobe ecosystem | Zeplin |
| **Zeplin** | Design → dev handoff specs | CSS values, assets |

**Figma → Code workflow:**
1. Use Figma Variables for design tokens → export with Tokens Studio plugin
2. Use Auto Layout everywhere → maps to flexbox/grid
3. Name layers semantically (component/variant naming)
4. Dev Mode: inspect exact values, copy CSS, view assets

---

## 13. Version Control <a name="vcs"></a>

### Git Workflow (Feature Branch)
```bash
git checkout -b feat/user-auth       # Branch from main
git add -p                           # Patch-stage (review each hunk)
git commit -m "feat(auth): add JWT validation"  # Conventional commits
git push origin feat/user-auth
# → Open PR → review → squash merge → delete branch
```

### Conventional Commits
```
feat:     New feature
fix:      Bug fix
docs:     Documentation
style:    Formatting (no logic change)
refactor: Code restructure (no feature/fix)
perf:     Performance improvement
test:     Test additions/changes
chore:    Build, tooling, deps
```

---

## 14. Browser DevTools & Auditing <a name="devtools"></a>

### Chrome DevTools Key Panels
- **Elements**: Inspect DOM, live-edit CSS, computed styles, box model
- **Console**: `console.table()`, `console.time()`, `$0` (selected element), `$$('.selector')`
- **Network**: Filter by type, check waterfall, throttle to 3G, replay XHR
- **Performance**: Record → look for Long Tasks >50ms, CLS shifts, layout thrash
- **Coverage**: Find unused JS/CSS (Ctrl+Shift+P → Coverage)
- **Lighthouse**: Runs in DevTools → performance, a11y, SEO, PWA scores

### Web Vitals Targets
```
LCP  (Largest Contentful Paint)  → < 2.5s   (loading)
INP  (Interaction to Next Paint) → < 200ms  (interactivity, replaces FID)
CLS  (Cumulative Layout Shift)   → < 0.1    (visual stability)
TTFB (Time to First Byte)        → < 800ms  (server response)
FCP  (First Contentful Paint)    → < 1.8s
```

### Performance Quick Wins
```
- Lazy load images: loading="lazy" on <img>
- Preload critical assets: <link rel="preload" as="font">
- Defer non-critical JS: <script defer> or dynamic import()
- Use next/image or <picture> for responsive images
- Avoid layout thrash: batch DOM reads before writes
- Use content-visibility: auto on off-screen sections
- Minimize CLS: always set width+height on images/videos
```

---

## 15. Accessibility & SEO <a name="a11y-seo"></a>

### axe DevTools
```bash
npm install --save-dev @axe-core/playwright
# In tests:
const { checkA11y } = require('axe-playwright')
await checkA11y(page, null, { runOnly: { type: 'tag', values: ['wcag2a', 'wcag2aa'] } })
```

### SEO Essentials (Next.js)
```tsx
// app/layout.tsx
export const metadata: Metadata = {
  title: { default: 'Site Name', template: '%s | Site Name' },
  description: 'Page description (120–160 chars)',
  openGraph: { title: '...', description: '...', images: [{ url: '/og.png', width: 1200, height: 630 }] },
  twitter: { card: 'summary_large_image' },
  robots: { index: true, follow: true },
  alternates: { canonical: 'https://example.com' }
}
```

### Structured Data
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product Name",
  "offers": { "@type": "Offer", "price": "29.99", "priceCurrency": "USD" }
}
</script>
```

---

## 16. Selection Guide <a name="selection-guide"></a>

### By Project Type

| Project | Stack Recommendation |
|---|---|
| Marketing/landing page | Astro + Tailwind + GSAP |
| Blog / docs site | Astro or Next.js (SSG) + MDX |
| SaaS dashboard | Next.js + shadcn/ui + TanStack Query + Zustand |
| E-commerce | Next.js + Tailwind + Stripe |
| Portfolio / creative | Next.js or Astro + Three.js/R3F + Framer Motion |
| Internal admin tool | React + MUI or Ant Design + Redux Toolkit |
| High-perf interactive app | SolidJS or Svelte + Vite |
| Vue ecosystem | Nuxt 3 + Pinia + Tailwind |
| Full-stack type-safe | Next.js + tRPC + Prisma + Zustand |

### Decision Tree
```
Need SSR/SSG?
  Yes → Next.js (React) / Nuxt (Vue) / Astro (content)
  No  → Vite + React / Vue / Svelte / Solid

Need heavy interactivity?
  Yes → React / Vue / Solid
  No  → Astro (ship zero JS)

Need 3D?
  Simple → Three.js direct or R3F
  Complex → R3F + Drei helpers + postprocessing

Need animation?
  Micro-interactions → Framer Motion / Motion One
  Complex timelines  → GSAP
  SVG/canvas         → Anime.js
  After Effects      → Lottie

State management?
  Simple → useState + Context
  Async  → TanStack Query
  Global → Zustand (React) / Pinia (Vue)
  Complex → Redux Toolkit / XState
```
