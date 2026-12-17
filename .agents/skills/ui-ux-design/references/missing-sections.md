# Frontend Complete Reference — Previously Missing Sections

Covers everything that wasn't in the original skill:
UI/UX research tools, fonts, icons, design systems, 3D/WebGL/AR/VR, canvas,
data visualization, maps, forms, media, i18n, browser APIs, CSS-in-JS, advanced CSS, animation additions.

---

## Table of Contents
1. [CSS-in-JS & Advanced CSS](#css-advanced)
2. [Fonts & Typography](#fonts)
3. [Icon Libraries](#icons)
4. [Color & Design Tokens](#color-tokens)
5. [Design Systems Reference](#design-systems)
6. [Prototyping & Handoff Tools](#prototyping)
7. [UX Research Tools](#ux-research)
8. [3D / WebGL / Shaders](#3d-webgl)
9. [AR / VR (WebXR)](#ar-vr)
10. [Canvas & 2D Graphics](#canvas-2d)
11. [Data Visualization & Charts](#data-viz)
12. [Animation — Missing Libraries](#animation-missing)
13. [Maps](#maps)
14. [Forms & Validation](#forms)
15. [Internationalization (i18n)](#i18n)
16. [Media — Images, Video, Audio](#media)
17. [Browser Native APIs](#browser-apis)

---

## 1. CSS-in-JS & Advanced CSS <a name="css-advanced"></a>

### CSS Modules (Zero-runtime, file-scoped)
```css
/* Button.module.css */
.button { background: var(--color-accent); padding: 0.5rem 1rem; border-radius: 8px; }
.button:hover { background: var(--color-accent-hover); }
```
```tsx
import styles from './Button.module.css'
export function Button({ children }) {
  return <button className={styles.button}>{children}</button>
}
```
**Best for**: Next.js, any React project — zero runtime cost, local scope, TypeScript support via `typed-css-modules`

---

### Styled Components (Runtime CSS-in-JS)
```tsx
import styled, { css } from 'styled-components'
const Button = styled.button<{ $primary?: boolean }>`
  padding: 0.5rem 1.5rem;
  border-radius: 8px;
  background: ${p => p.$primary ? 'var(--color-accent)' : 'transparent'};
  border: 2px solid var(--color-accent);
  ${p => p.$primary && css`color: white;`}
  &:hover { opacity: 0.85; }
`
// Usage: <Button $primary>Click me</Button>
```

---

### Emotion
```tsx
import { css, cx } from '@emotion/css'
import { Global, css as globalCss } from '@emotion/react'
import styled from '@emotion/styled'

// Object styles (TypeScript-friendly)
const button = css({ padding: '0.5rem 1rem', background: 'blue', '&:hover': { opacity: 0.8 } })
// Composing
const primaryButton = cx(button, css({ fontWeight: 700 }))
```

---

### Vanilla Extract (Zero-runtime, type-safe)
```ts
// styles.css.ts — runs at build time, generates static CSS
import { style, createTheme, createVar } from '@vanilla-extract/css'
export const [themeClass, vars] = createTheme({
  color: { accent: '#6030ff', bg: '#0a0a0a' },
  space: { sm: '0.5rem', md: '1rem' }
})
export const button = style({
  background: vars.color.accent,
  padding: `${vars.space.sm} ${vars.space.md}`,
  selectors: { '&:hover': { opacity: 0.85 } }
})
```
**Best for**: Design systems, monorepos, teams wanting full type safety + zero runtime

---

### Stitches (Component variants)
```tsx
import { styled } from '@stitches/react'
const Button = styled('button', {
  padding: '0.5rem 1.5rem', borderRadius: '8px',
  variants: {
    variant: {
      filled: { background: '$accent', color: 'white' },
      outlined: { background: 'transparent', border: '2px solid $accent' },
      ghost: { background: 'transparent', color: '$accent' }
    },
    size: {
      sm: { fontSize: '0.875rem', padding: '0.25rem 0.75rem' },
      lg: { fontSize: '1.125rem', padding: '0.75rem 2rem' }
    }
  },
  defaultVariants: { variant: 'filled', size: 'sm' }
})
// <Button variant="outlined" size="lg">
```

---

### UnoCSS (Atomic CSS engine — faster than Tailwind)
```ts
// uno.config.ts
import { defineConfig, presetUno, presetIcons, presetTypography } from 'unocss'
export default defineConfig({
  presets: [presetUno(), presetIcons(), presetTypography()],
  shortcuts: {
    'btn-primary': 'bg-accent-500 text-white px-4 py-2 rounded-lg hover:bg-accent-600 transition'
  },
  theme: { colors: { accent: { 500: '#6030ff', 600: '#4a20df' } } }
})
```

---

### Open Props (CSS custom properties design system)
```css
@import "https://unpkg.com/open-props";
@import "https://unpkg.com/open-props/normalize.min.css";

.card {
  padding: var(--size-4);           /* 1rem */
  border-radius: var(--radius-3);   /* 6px */
  box-shadow: var(--shadow-3);
  background: var(--surface-2);
  transition: box-shadow var(--animation-fade-in);
}
/* 200+ well-named design tokens out of the box */
```

---

## 2. Fonts & Typography <a name="fonts"></a>

### Google Fonts (Free, CDN)
```html
<!-- Fastest: preconnect + display=swap -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
```
```css
body { font-family: 'Inter', sans-serif; }
h1   { font-family: 'Playfair Display', serif; }
```

---

### Fontsource (Self-hosted, npm)
```bash
npm install @fontsource/inter @fontsource/playfair-display
```
```tsx
// In layout.tsx or _app.tsx
import '@fontsource/inter/400.css'
import '@fontsource/inter/600.css'
import '@fontsource/playfair-display/700.css'
```
**Best for**: Next.js, Vite projects — no external requests, GDPR safe, tree-shakeable

---

### Variable Fonts
```css
/* Single font file, infinite weights/widths/opticals */
@font-face {
  font-family: 'InterVariable';
  src: url('/fonts/Inter.var.woff2') format('woff2');
  font-weight: 100 900;           /* Full range */
  font-display: swap;
}
/* Animate weight with CSS (unique to variable fonts) */
.heading { font-variation-settings: 'wght' 700, 'opsz' 32; }
.heading:hover { font-variation-settings: 'wght' 900, 'opsz' 32; transition: font-variation-settings 0.3s; }
```

---

### Next.js Font Optimization
```tsx
// app/layout.tsx — zero layout shift, self-hosted automatically
import { Inter, Playfair_Display } from 'next/font/google'
const inter = Inter({ subsets: ['latin'], variable: '--font-body', display: 'swap' })
const playfair = Playfair_Display({ subsets: ['latin'], variable: '--font-display', weight: ['700'] })
export default function RootLayout({ children }) {
  return <html className={`${inter.variable} ${playfair.variable}`}>{children}</html>
}
```
```css
body { font-family: var(--font-body); }
h1   { font-family: var(--font-display); }
```

---

### Typography Scale — Fluid Type
```css
/* Fluid typography — no breakpoints needed */
:root {
  --text-sm:   clamp(0.8rem,  0.17vw + 0.76rem,  0.89rem);
  --text-base: clamp(1rem,    0.34vw + 0.91rem,   1.19rem);
  --text-lg:   clamp(1.25rem, 0.61vw + 1.1rem,    1.58rem);
  --text-xl:   clamp(1.56rem, 1vw + 1.31rem,      2.11rem);
  --text-2xl:  clamp(1.95rem, 1.56vw + 1.56rem,   2.81rem);
  --text-3xl:  clamp(2.44rem, 2.38vw + 1.85rem,   3.75rem);
}
```

---

## 3. Icon Libraries <a name="icons"></a>

| Library | Style | React | Vue | Count | Size |
|---|---|---|---|---|---|
| **Lucide** | Outline/stroke | ✅ | ✅ | 1400+ | Tree-shakeable |
| **Heroicons** | Outline/solid | ✅ | ✅ | 290+ | Tiny |
| **Phosphor** | 6 weights | ✅ | ✅ | 1200+ | Tree-shakeable |
| **Tabler Icons** | Outline | ✅ | ✅ | 4700+ | Tree-shakeable |
| **Iconify** | 200k+ from all sets | ✅ | ✅ | 200k+ | On-demand |
| **Font Awesome** | Mixed | ✅ | ✅ | 2000+ | Larger bundle |
| **Radix Icons** | Minimal UI | ✅ | — | 300+ | Tiny |

```tsx
// Lucide (recommended — matches shadcn/ui default)
import { Search, X, ChevronDown, Loader2 } from 'lucide-react'
<Search size={20} strokeWidth={1.5} className="text-muted" />

// Iconify — access ANY icon set on demand
import { Icon } from '@iconify/react'
<Icon icon="mdi:home" width="24" />
<Icon icon="logos:react" width="32" />   // Brand logos
<Icon icon="emojione:fire" width="24" /> // Emojis

// SVG sprite technique (best performance for many icons)
// Build sprite with svg-sprite, reference with <use>
<svg><use href="/sprite.svg#icon-name" /></svg>
```

---

## 4. Color & Design Tokens <a name="color-tokens"></a>

### Radix Colors (Semantic, accessible palette)
```ts
// 12-step scale per color, dark mode built-in
import { blue, blueDark, red, redDark } from '@radix-ui/colors'
// Step 1-2: Background, Step 3-5: Component bg, Step 6-8: Borders,
// Step 9: Solid fills, Step 10: Hover, Step 11-12: Text
```
```css
/* Direct CSS — best approach */
@import '@radix-ui/colors/blue.css';
@import '@radix-ui/colors/blue-dark.css';
.button { background: var(--blue-9); color: white; }
.button:hover { background: var(--blue-10); }
```

---

### Style Dictionary (Design Token Pipeline)
```json
// tokens/color.json
{ "color": { "accent": { "value": "#6030ff", "type": "color" },
             "accent-hover": { "value": "#4a20df", "type": "color" } } }
```
```js
// style-dictionary.config.js — transform once, output to CSS, iOS, Android, JS
module.exports = {
  source: ['tokens/**/*.json'],
  platforms: {
    css:     { transformGroup: 'css',     buildPath: 'src/tokens/', files: [{ destination: 'tokens.css', format: 'css/variables' }] },
    ios:     { transformGroup: 'ios',     buildPath: 'ios/Tokens/', files: [{ destination: 'Tokens.swift', format: 'ios-swift/class.swift' }] },
    android: { transformGroup: 'android', buildPath: 'android/tokens/', files: [{ destination: 'tokens.xml', format: 'android/resources' }] }
  }
}
```

---

### Color Tools Reference
| Tool | Use |
|---|---|
| **Coolors.co** | Generate palettes |
| **Realtime Colors** | Preview on real UI |
| **Radix Colors** | Accessible 12-step scales |
| **Open Color** | Open-source palette |
| **Huemint** | AI-generated palettes |
| **ColorBox** | Accessible scale generator |
| **Contrast Checker** | WCAG contrast ratios |

---

## 5. Design Systems Reference <a name="design-systems"></a>

| System | By | Components | Tokens | When to Use |
|---|---|---|---|---|
| **Material Design 3** | Google | 100+ | Full | Android-aligned, consumer apps |
| **Apple HIG** | Apple | Guidelines | Full | iOS/macOS aligned apps |
| **Carbon** | IBM | 100+ | Full | Enterprise data-heavy apps |
| **Atlassian DS** | Atlassian | 100+ | Full | B2B productivity apps |
| **Adobe Spectrum** | Adobe | 80+ | Full | Creative/professional tools |
| **Fluent 2** | Microsoft | 100+ | Full | Windows/Teams-aligned apps |
| **Base Web** | Uber | 50+ | Full | Highly customizable |

**For solo devs**: Use these as reference/inspiration. Implement with shadcn/ui + your own tokens.

---

## 6. Prototyping & Handoff Tools <a name="prototyping"></a>

### Figma Workflow (Most Important)
```
Design → Dev Mode workflow:
1. Use Variables (not styles) for design tokens → export with Tokens Studio plugin
2. Auto Layout everywhere → translates to CSS flexbox/grid 1:1
3. Component variants → map to component props
4. Dev Mode: Inspect panel shows exact CSS, spacing, colors
5. Export assets: SVG for icons/illustrations, WebP for photos

Key Figma plugins for devs:
- Tokens Studio — sync design tokens to code
- Figma to Code — generate HTML/Tailwind/SwiftUI
- Iconify — access all icon sets
- Unsplash — stock photos in designs
- Stark — accessibility checker inside Figma
```

### Framer (Code-Based Prototyping)
```tsx
// Components in Framer are real React — export to production
import { motion, animate, useMotionValue } from "framer-motion"
// Build in Framer canvas, publish directly or export code
// Best for: Marketing sites, interactive prototypes with real data
```

### Micro-interaction Prototyping
| Tool | Best For |
|---|---|
| **Principle** | Mobile gesture animations, timeline |
| **ProtoPie** | Complex conditional interactions |
| **Origami Studio** | Facebook-style gesture prototypes |
| **Framer** | Code-backed prototypes |

---

## 7. UX Research Tools <a name="ux-research"></a>

| Tool | Type | Best For |
|---|---|---|
| **Hotjar** | Heatmaps + recordings | See where users click/scroll |
| **PostHog** | Analytics + heatmaps + flags | Full product analytics, self-hostable |
| **FullStory** | Session replay | Debug UX issues in production |
| **Maze** | Usability testing | Test prototypes with real users |
| **UserTesting** | Moderated/unmoderated tests | Professional UX research |
| **Lookback** | Live user interviews | Qualitative research |
| **LogRocket** | Session replay + errors | Dev + UX combined debugging |
| **Microsoft Clarity** | Heatmaps + recordings | Free Hotjar alternative |

```ts
// PostHog — analytics + heatmaps + feature flags in one
import posthog from 'posthog-js'
posthog.init(KEY, { api_host: 'https://app.posthog.com', capture_heatmaps: true })
posthog.capture('checkout_started', { cart_value: 99.99, item_count: 3 })
posthog.identify('user_123', { email: 'user@example.com', plan: 'pro' })
```

---

## 8. 3D / WebGL / Shaders <a name="3d-webgl"></a>

### Babylon.js (Game-Grade 3D Engine)
```ts
import { Engine, Scene, FreeCamera, HemisphericLight, MeshBuilder, Vector3 } from '@babylonjs/core'
const engine = new Engine(canvas, true)
const scene = new Scene(engine)
const camera = new FreeCamera('cam', new Vector3(0, 5, -10), scene)
camera.setTarget(Vector3.Zero())
camera.attachControl(canvas)
new HemisphericLight('light', new Vector3(0, 1, 0), scene)
const sphere = MeshBuilder.CreateSphere('sphere', { diameter: 2 }, scene)
engine.runRenderLoop(() => scene.render())
```
**When to use Babylon.js over Three.js**: Games, physics simulations, editor-like apps, AR/VR with physics

---

### PlayCanvas (Game Engine, Editor + Runtime)
```js
// PlayCanvas Editor: cloud-based 3D editor + scripting
// Runtime: lightweight engine for embedded 3D
import * as pc from 'playcanvas'
const app = new pc.Application(canvas)
app.start()
const box = new pc.Entity('Box')
box.addComponent('model', { type: 'box' })
app.root.addChild(box)
```

---

### Spline (No-Code 3D for Web)
```html
<!-- Embed Spline scene in any website — zero code -->
<script type="module" src="https://unpkg.com/@splinetool/viewer/build/spline-viewer.js"></script>
<spline-viewer url="https://prod.spline.design/your-scene/scene.splinecode"></spline-viewer>
```
```tsx
// React integration
import Spline from '@splinetool/react-spline'
<Spline scene="https://prod.spline.design/your-scene/scene.splinecode"
  onLoad={spline => { /* Access scene objects, trigger animations */ }} />
```
**Best for**: Marketing hero sections, product showcases, interactive 3D without Three.js complexity

---

### GLSL Shaders in Three.js / R3F
```glsl
/* vertex.glsl */
uniform float uTime;
varying vec2 vUv;
varying float vElevation;
void main() {
  vUv = uv;
  vec3 pos = position;
  float elevation = sin(pos.x * 3.0 + uTime) * sin(pos.y * 3.0 + uTime) * 0.1;
  vElevation = elevation;
  pos.z += elevation;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
}
```
```glsl
/* fragment.glsl */
uniform vec3 uColorLow;
uniform vec3 uColorHigh;
varying float vElevation;
void main() {
  vec3 color = mix(uColorLow, uColorHigh, vElevation + 0.1);
  gl_FragColor = vec4(color, 1.0);
}
```
```tsx
// In R3F
import vertexShader from './vertex.glsl'
import fragmentShader from './fragment.glsl'
<mesh>
  <planeGeometry args={[5, 5, 64, 64]} />
  <shaderMaterial vertexShader={vertexShader} fragmentShader={fragmentShader}
    uniforms={{ uTime: { value: 0 }, uColorLow: { value: new THREE.Color('#0030ff') }, uColorHigh: { value: new THREE.Color('#ff6030') } }} />
</mesh>
```

---

### OGL (Minimal WebGL)
```js
import { Renderer, Camera, Transform, Program, Mesh, Plane, Vec3 } from 'ogl'
const renderer = new Renderer({ dpr: Math.min(window.devicePixelRatio, 2) })
const gl = renderer.gl
document.body.appendChild(gl.canvas)
const camera = new Camera(gl, { fov: 35 })
camera.position.set(0, 0, 5)
// Lighter than Three.js — good for single-effect pages
```

---

### Curtains.js (WebGL + HTML Elements)
```js
import { Curtains, Plane } from 'curtainsjs'
const curtains = new Curtains({ container: 'canvas' })
const plane = new Plane(curtains, document.querySelector('.plane'), {
  vertexShader: `/* distort HTML element in WebGL */`,
  fragmentShader: `/* add effects to real DOM images */`
})
// Applies WebGL effects ON TOP of real HTML — images, videos, any element
```

---

## 9. AR / VR (WebXR) <a name="ar-vr"></a>

### WebXR API (Native)
```js
// Check support
const supported = await navigator.xr.isSessionSupported('immersive-ar')

// Start AR session
const session = await navigator.xr.requestSession('immersive-ar', {
  requiredFeatures: ['hit-test', 'dom-overlay'],
  domOverlay: { root: document.getElementById('overlay') }
})
```

---

### A-Frame (VR on the Web)
```html
<!-- Declarative VR — works on any headset browser -->
<html><head><script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script></head>
<body>
  <a-scene>
    <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9" shadow></a-box>
    <a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E" shadow></a-sphere>
    <a-sky color="#ECECEC"></a-sky>
    <a-camera><a-cursor></a-cursor></a-camera>
  </a-scene>
</body>
```

---

### AR.js (Marker + Location AR)
```html
<script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
<script src="https://raw.githack.com/AR-js-org/AR.js/master/aframe/build/aframe-ar.js"></script>
<a-scene embedded arjs>
  <a-marker preset="hiro">
    <a-box position="0 0.5 0" material="color: red;"></a-box>
  </a-marker>
  <a-entity camera></a-entity>
</a-scene>
```

---

### Model Viewer (Google — 3D/AR Embed)
```html
<!-- Drop-in 3D viewer with AR on mobile -->
<script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.3.0/model-viewer.min.js"></script>
<model-viewer src="/model.glb" alt="3D Model" ar ar-modes="webxr scene-viewer quick-look"
  camera-controls auto-rotate shadow-intensity="1"
  style="width: 400px; height: 400px;">
  <button slot="ar-button">View in AR</button>
</model-viewer>
```

---

### 8th Wall (Web AR Platform)
- Marker-less AR, surface detection, face AR
- Works in mobile Safari + Chrome without app install
- Used by: Niantic, major brand campaigns
- Pricing: Subscription-based

---

## 10. Canvas & 2D Graphics <a name="canvas-2d"></a>

### HTML Canvas API (Native)
```ts
const canvas = document.getElementById('canvas') as HTMLCanvasElement
const ctx = canvas.getContext('2d')!
// Shapes
ctx.fillStyle = '#6030ff'
ctx.fillRect(10, 10, 100, 50)
ctx.beginPath(); ctx.arc(200, 50, 40, 0, Math.PI * 2); ctx.fill()
// Image
const img = new Image(); img.src = '/photo.jpg'
img.onload = () => ctx.drawImage(img, 0, 0, 300, 200)
// Text
ctx.font = '24px Inter'; ctx.fillStyle = '#000'; ctx.fillText('Hello Canvas', 10, 100)
// Gradient
const grad = ctx.createLinearGradient(0, 0, 300, 0)
grad.addColorStop(0, '#6030ff'); grad.addColorStop(1, '#ff6030')
ctx.fillStyle = grad; ctx.fillRect(0, 0, 300, 200)
```

---

### PixiJS (2D WebGL Renderer — Fastest 2D)
```ts
import * as PIXI from 'pixi.js'
const app = new PIXI.Application({ width: 800, height: 600, backgroundColor: 0x1099bb })
document.body.appendChild(app.view)
// Sprites
const texture = await PIXI.Assets.load('/bunny.png')
const sprite = new PIXI.Sprite(texture)
sprite.anchor.set(0.5); sprite.x = 400; sprite.y = 300
app.stage.addChild(sprite)
// Animate
app.ticker.add(() => { sprite.rotation += 0.01 })
// Interactive
sprite.eventMode = 'static'
sprite.on('pointerover', () => sprite.tint = 0xff0000)
```
**Best for**: Games, particle effects, interactive data viz, image editors, anything needing 60fps 2D

---

### Konva.js (Shapes + Drag & Drop Canvas)
```tsx
import { Stage, Layer, Rect, Circle, Text, Image, Transformer } from 'react-konva'
function Canvas() {
  const [selected, setSelected] = useState<string | null>(null)
  return (
    <Stage width={800} height={600}>
      <Layer>
        <Rect x={20} y={20} width={100} height={100} fill="#6030ff" draggable
          onClick={() => setSelected('rect')} />
        <Circle x={300} y={100} radius={50} fill="#ff6030" draggable />
        {selected && <Transformer />}
      </Layer>
    </Stage>
  )
}
```
**Best for**: Whiteboards, image editors, diagram tools, anything needing drag/resize/transform

---

### Fabric.js (Interactive Canvas Objects)
```ts
import { Canvas, Rect, Circle, IText, FabricImage } from 'fabric'
const canvas = new Canvas('c', { width: 800, height: 600 })
canvas.add(new Rect({ left: 100, top: 100, width: 200, height: 100, fill: '#6030ff', selectable: true }))
canvas.add(new IText('Edit me', { left: 200, top: 200, fontSize: 24 }))
// Export
const json = canvas.toJSON()  // Save state
const png = canvas.toDataURL() // Export image
```

---

### Paper.js (Vector Graphics & Path Math)
```html
<script src="https://unpkg.com/paper/dist/paper-full.min.js"></script>
<canvas id="myCanvas" resize></canvas>
<script type="text/paperscript" canvas="myCanvas">
  var path = new Path()
  path.strokeColor = 'black'
  var start = new Point(100, 100)
  path.moveTo(start)
  path.lineTo(start + [200, 50])
  // Mathematical path operations, boolean operations, hit testing
</script>
```

---

## 11. Data Visualization & Charts <a name="data-viz"></a>

| Library | Best For | Learning | React | Vue | Size |
|---|---|---|---|---|---|
| **D3.js** | Custom, anything | High | With hooks | Manual | 87kb |
| **Chart.js** | Standard charts fast | Low | react-chartjs-2 | vue-chartjs | 63kb |
| **Recharts** | React charts | Low | Native | ❌ | 108kb |
| **ECharts** | Rich interactive charts | Medium | echarts-for-react | vue-echarts | 900kb |
| **Visx** | D3 + React | High | Native | ❌ | Modular |
| **Observable Plot** | Data exploration | Medium | ✅ | ✅ | 75kb |
| **Highcharts** | Enterprise | Medium | ✅ | ✅ | Large |
| **Nivo** | D3 + React + motion | Low | Native | ❌ | Modular |

---

### D3.js (The Foundation)
```ts
import * as d3 from 'd3'
// Scales
const xScale = d3.scaleLinear().domain([0, 100]).range([0, width])
const yScale = d3.scaleBand().domain(data.map(d => d.name)).range([0, height]).padding(0.1)
const colorScale = d3.scaleSequential(d3.interpolateViridis).domain([0, d3.max(data, d => d.value)!])

// Line chart
const line = d3.line<DataPoint>().x(d => xScale(d.x)).y(d => yScale(d.y)).curve(d3.curveCatmullRom)
svg.append('path').datum(data).attr('d', line).attr('fill', 'none').attr('stroke', '#6030ff').attr('stroke-width', 2)

// Axes
svg.append('g').attr('transform', `translate(0,${height})`).call(d3.axisBottom(xScale))

// Transitions
d3.selectAll('.bar').transition().duration(750).ease(d3.easeCubicOut).attr('height', d => height - yScale(d.value))
```

---

### Recharts (Easiest React Charts)
```tsx
import { LineChart, Line, BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, Area, AreaChart } from 'recharts'

function SalesChart({ data }) {
  return (
    <ResponsiveContainer width="100%" height={300}>
      <AreaChart data={data} margin={{ top: 10, right: 30, left: 0, bottom: 0 }}>
        <defs>
          <linearGradient id="colorRevenue" x1="0" y1="0" x2="0" y2="1">
            <stop offset="5%" stopColor="#6030ff" stopOpacity={0.3} />
            <stop offset="95%" stopColor="#6030ff" stopOpacity={0} />
          </linearGradient>
        </defs>
        <CartesianGrid strokeDasharray="3 3" stroke="var(--color-border)" />
        <XAxis dataKey="month" tick={{ fill: 'var(--color-text-muted)' }} />
        <YAxis tick={{ fill: 'var(--color-text-muted)' }} />
        <Tooltip contentStyle={{ background: 'var(--color-bg-secondary)', border: 'none' }} />
        <Area type="monotone" dataKey="revenue" stroke="#6030ff" fill="url(#colorRevenue)" strokeWidth={2} />
      </AreaChart>
    </ResponsiveContainer>
  )
}
```

---

### Observable Plot (Quick Exploratory Viz)
```tsx
import * as Plot from '@observablehq/plot'
import { useEffect, useRef } from 'react'

function PlotChart({ data }) {
  const ref = useRef<HTMLDivElement>(null)
  useEffect(() => {
    const chart = Plot.plot({
      marks: [
        Plot.dot(data, { x: 'x', y: 'y', fill: 'category', r: 5, tip: true }),
        Plot.linearRegressionY(data, { x: 'x', y: 'y', stroke: 'red' })
      ],
      color: { legend: true }
    })
    ref.current!.append(chart)
    return () => chart.remove()
  }, [data])
  return <div ref={ref} />
}
```

---

## 12. Animation — Missing Libraries <a name="animation-missing"></a>

### Rive (Interactive State-Machine Animations)
```tsx
import { useRive, useStateMachineInput } from '@rive-app/react-canvas'
function LoadingButton() {
  const { rive, RiveComponent } = useRive({ src: '/button.riv', stateMachines: 'ButtonSM', autoplay: true })
  const isHovered = useStateMachineInput(rive, 'ButtonSM', 'isHovered')
  return (
    <button onMouseEnter={() => isHovered && (isHovered.value = true)}
            onMouseLeave={() => isHovered && (isHovered.value = false)}>
      <RiveComponent style={{ width: 200, height: 60 }} />
    </button>
  )
}
```
**Best for**: Logo animations, loading states, interactive characters, game-quality UI animations

---

### Lenis (Smooth Scroll)
```ts
import Lenis from 'lenis'
const lenis = new Lenis({ lerp: 0.08, smoothWheel: true, syncTouch: false })
// Connect to GSAP ticker
gsap.ticker.add(time => lenis.raf(time * 1000))
gsap.ticker.lagSmoothing(0)
// Or requestAnimationFrame
function raf(time: number) { lenis.raf(time); requestAnimationFrame(raf) }
requestAnimationFrame(raf)
```

---

### Theatre.js (Timeline Animation Editor)
```ts
import { getProject, types } from '@theatre/core'
import studio from '@theatre/studio'
studio.initialize() // Dev only — opens visual editor
const project = getProject('My Project')
const sheet = project.sheet('Scene')
const obj = sheet.object('Box', { position: types.compound({ x: types.number(0), y: types.number(0) }), opacity: types.number(1, { range: [0, 1] }) })
obj.onValuesChange(({ position, opacity }) => {
  box.style.transform = `translate(${position.x}px, ${position.y}px)`
  box.style.opacity = String(opacity)
})
```
**Best for**: Cinematic scroll animations, precisely timed sequences, scroll-driven storytelling

---

### Motion Canvas (Code-Based Animations for Video)
```ts
// Create programmatic animations — export as video
import { makeScene2D, Circle, Rect, waitFor, all, chain } from '@motion-canvas/2d'
export default makeScene2D(function*(view) {
  const circle = createRef<Circle>()
  view.add(<Circle ref={circle} size={200} fill="#6030ff" />)
  yield* all(
    circle().position.x(300, 1),
    circle().fill('#ff6030', 1)
  )
  yield* waitFor(0.5)
  yield* circle().scale(0, 0.5)
})
```

---

### Auto Animate (Zero-Config List Animations)
```tsx
import { useAutoAnimate } from '@formkit/auto-animate/react'
function SortableList({ items }) {
  const [parent] = useAutoAnimate({ duration: 250, easing: 'ease-in-out' })
  return (
    <ul ref={parent}>
      {items.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  )
}
// Any DOM change inside the ref is automatically animated
// Reorder, add, remove — all handled
```

---

### CSS Scroll-Driven Animations (Native 2024)
```css
/* Animate based on scroll position — no JS! */
@keyframes fade-in { from { opacity: 0; translate: 0 2rem; } }

.reveal {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 30%;
}

/* Progress bar tied to page scroll */
.progress {
  animation: grow-width linear;
  animation-timeline: scroll(root);
}
@keyframes grow-width { from { width: 0% } to { width: 100% } }
/* Chrome 115+, Firefox 110+ */
```

---

### Typed.js (Text Typing Animations)
```ts
import Typed from 'typed.js'
const typed = new Typed('#element', {
  strings: ['Frontend Dev', 'UI Designer', 'Creative Coder'],
  typeSpeed: 60, backSpeed: 40, backDelay: 1500, loop: true,
  smartBackspace: true
})
// Cleanup: typed.destroy()
```

---

## 13. Maps <a name="maps"></a>

| Library | Rendering | Best For | Pricing |
|---|---|---|---|
| **Mapbox GL JS** | WebGL vector | Custom styled maps, 3D terrain | Freemium |
| **Leaflet.js** | SVG/Canvas | Simple maps, light bundle | Free |
| **Google Maps JS** | Canvas | Familiar UX, business data | Pay-per-use |
| **MapLibre GL** | WebGL vector | Open-source Mapbox alternative | Free |
| **Deck.gl** | WebGL | Data visualization on maps | Free |

```tsx
// Mapbox GL JS — most powerful
import mapboxgl from 'mapbox-gl'
import 'mapbox-gl/dist/mapbox-gl.css'
mapboxgl.accessToken = MAPBOX_TOKEN
const map = new mapboxgl.Map({
  container: 'map', style: 'mapbox://styles/mapbox/dark-v11',
  center: [-74.0, 40.7], zoom: 12
})
// 3D buildings
map.on('load', () => {
  map.addLayer({ id: '3d-buildings', source: 'composite', 'source-layer': 'building',
    type: 'fill-extrusion', paint: { 'fill-extrusion-color': '#6030ff', 'fill-extrusion-height': ['get', 'height'] } })
})

// React Map GL (Mapbox + React)
import Map, { Marker, Popup, NavigationControl } from 'react-map-gl'
<Map mapboxAccessToken={TOKEN} initialViewState={{ longitude: -74, latitude: 40.7, zoom: 12 }}
  style={{ width: '100%', height: 400 }} mapStyle="mapbox://styles/mapbox/dark-v11">
  <Marker longitude={-74} latitude={40.7}><div className="marker">📍</div></Marker>
  <NavigationControl />
</Map>
```

```tsx
// Leaflet (simplest)
import L from 'leaflet'; import 'leaflet/dist/leaflet.css'
const map = L.map('map').setView([40.7, -74.0], 13)
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '© OpenStreetMap contributors'
}).addTo(map)
L.marker([40.7, -74.0]).addTo(map).bindPopup('Hello!').openPopup()
```

```tsx
// Deck.gl — data visualization layers on maps
import DeckGL from '@deck.gl/react'
import { ScatterplotLayer, HeatmapLayer } from '@deck.gl/layers'
const layers = [
  new HeatmapLayer({ data, getPosition: d => [d.lng, d.lat], getWeight: d => d.value, radiusPixels: 60 }),
  new ScatterplotLayer({ data: points, getPosition: d => d.coords, getColor: [255, 96, 48], getRadius: 100 })
]
<DeckGL initialViewState={{ longitude: -74, latitude: 40.7, zoom: 11 }} controller layers={layers}>
  <Map mapStyle="mapbox://styles/mapbox/dark-v11" mapboxAccessToken={TOKEN} />
</DeckGL>
```

---

## 14. Forms & Validation <a name="forms"></a>

### React Hook Form (Best Performance)
```tsx
import { useForm, Controller } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Min 8 characters').regex(/[A-Z]/, 'Needs uppercase'),
  age: z.number().min(18, 'Must be 18+').max(120),
  role: z.enum(['admin', 'user', 'guest'])
})
type FormData = z.infer<typeof schema>

function LoginForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting }, watch, setValue } = useForm<FormData>({
    resolver: zodResolver(schema), defaultValues: { role: 'user' }
  })
  const onSubmit = async (data: FormData) => {
    await submitToAPI(data)
  }
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} placeholder="Email" aria-invalid={!!errors.email} />
      {errors.email && <p role="alert">{errors.email.message}</p>}
      <input {...register('password')} type="password" />
      {errors.password && <p role="alert">{errors.password.message}</p>}
      <button type="submit" disabled={isSubmitting}>{isSubmitting ? 'Saving...' : 'Submit'}</button>
    </form>
  )
}
```

---

### Zod (Schema Validation — Framework Agnostic)
```ts
import { z } from 'zod'

// Schemas compose
const Address = z.object({ street: z.string(), city: z.string(), zip: z.string().regex(/^\d{5}$/) })
const User = z.object({
  id: z.string().uuid(),
  name: z.string().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().positive().optional(),
  role: z.enum(['admin', 'user']).default('user'),
  address: Address.optional(),
  tags: z.array(z.string()).max(10).default([]),
  createdAt: z.coerce.date()                   // String → Date
})
type User = z.infer<typeof User>

// Validate
const result = User.safeParse(rawData)
if (!result.success) console.error(result.error.flatten())
else console.log(result.data) // Fully typed

// Transform
const TrimmedUser = User.transform(u => ({ ...u, name: u.name.trim() }))

// Zod + tRPC + React Hook Form = end-to-end type safety
```

---

### VeeValidate (Vue)
```vue
<script setup>
import { useForm, useField } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { z } from 'zod'

const { handleSubmit, errors } = useForm({
  validationSchema: toTypedSchema(z.object({ email: z.string().email(), password: z.string().min(8) }))
})
const { value: email } = useField('email')
const { value: password } = useField('password')
const onSubmit = handleSubmit(values => console.log(values))
</script>
<template>
  <form @submit="onSubmit">
    <input v-model="email" /><span>{{ errors.email }}</span>
    <input v-model="password" type="password" /><span>{{ errors.password }}</span>
    <button type="submit">Submit</button>
  </form>
</template>
```

---

## 15. Internationalization (i18n) <a name="i18n"></a>

### react-i18next (Most Widely Used)
```ts
// i18n.ts
import i18n from 'i18next'
import { initReactI18next } from 'react-i18next'
import LanguageDetector from 'i18next-browser-languagedetector'
i18n.use(LanguageDetector).use(initReactI18next).init({
  fallbackLng: 'en', interpolation: { escapeValue: false },
  resources: {
    en: { translation: { greeting: 'Hello {{name}}!', items: '{{count}} item', items_other: '{{count}} items' } },
    es: { translation: { greeting: '¡Hola {{name}}!', items: '{{count}} artículo', items_other: '{{count}} artículos' } }
  }
})
```
```tsx
import { useTranslation } from 'react-i18next'
function Greeting({ name, count }) {
  const { t, i18n } = useTranslation()
  return (
    <>
      <h1>{t('greeting', { name })}</h1>
      <p>{t('items', { count })}</p>  {/* Auto plural */}
      <button onClick={() => i18n.changeLanguage('es')}>Español</button>
    </>
  )
}
```

---

### Next.js App Router i18n
```ts
// middleware.ts — locale detection + redirect
import { match } from '@formatjs/intl-localematcher'
import Negotiator from 'negotiator'
export function middleware(request: NextRequest) {
  const headers = { 'accept-language': request.headers.get('accept-language') ?? '' }
  const languages = new Negotiator({ headers }).languages()
  const locale = match(languages, ['en', 'es', 'fr', 'de', 'ja'], 'en')
  if (!request.nextUrl.pathname.startsWith(`/${locale}`)) {
    return NextResponse.redirect(new URL(`/${locale}${request.nextUrl.pathname}`, request.url))
  }
}
// File structure: app/[lang]/page.tsx, app/[lang]/layout.tsx
```

---

### Lingui (Lightweight + IDE Support)
```tsx
import { Trans, useLingui } from '@lingui/react'
import { t, plural } from '@lingui/macro'
function Component({ name, count }) {
  const { i18n } = useLingui()
  const title = t`Hello ${name}!`  // Extracted by Lingui CLI at build time
  return (
    <>
      <h1>{title}</h1>
      <Trans>Welcome to our app</Trans>
      <p>{plural(count, { one: '# item', other: '# items' })}</p>
    </>
  )
}
```

---

## 16. Media — Images, Video, Audio <a name="media"></a>

### Image Optimization
```tsx
// Next.js Image (always use this)
import Image from 'next/image'
<Image src="/hero.jpg" alt="Hero image" width={1200} height={600} priority  // Above fold
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  placeholder="blur" blurDataURL={blurDataUrl} />

// Cloudinary transforms via URL
const optimized = `https://res.cloudinary.com/demo/image/fetch/w_800,f_auto,q_auto/${originalUrl}`

// Sharp (server-side image processing)
import sharp from 'sharp'
await sharp('input.jpg').resize(800, 600, { fit: 'cover' }).webp({ quality: 80 }).toFile('output.webp')
// Also: rotate, blur, composite, extract, metadata
```

### Modern Image Formats
```html
<!-- Progressive enhancement: AVIF → WebP → JPEG -->
<picture>
  <source srcset="hero.avif" type="image/avif">
  <source srcset="hero.webp" type="image/webp">
  <img src="hero.jpg" alt="Hero" width="1200" height="600" loading="lazy">
</picture>
```

### Custom Video Player (Plyr)
```tsx
import Plyr from 'plyr'; import 'plyr/dist/plyr.css'
import { useEffect, useRef } from 'react'
function VideoPlayer({ src }) {
  const ref = useRef<HTMLVideoElement>(null)
  useEffect(() => {
    const player = new Plyr(ref.current!, {
      controls: ['play', 'progress', 'current-time', 'mute', 'volume', 'fullscreen'],
      quality: { default: 1080, options: [1080, 720, 480] }
    })
    return () => player.destroy()
  }, [])
  return <video ref={ref} src={src} playsInline />
}
```

### HLS.js (Adaptive Streaming)
```ts
import Hls from 'hls.js'
if (Hls.isSupported()) {
  const hls = new Hls({ maxBufferLength: 30, maxMaxBufferLength: 60 })
  hls.loadSource('https://stream.example.com/video.m3u8')
  hls.attachMedia(videoElement)
  hls.on(Hls.Events.MANIFEST_PARSED, () => videoElement.play())
} else if (videoElement.canPlayType('application/vnd.apple.mpegurl')) {
  videoElement.src = 'https://stream.example.com/video.m3u8' // Safari native HLS
}
```

### Web Audio API + Howler.js
```ts
// Howler.js — easiest audio management
import { Howl, Howler } from 'howler'
const sound = new Howl({
  src: ['/audio/click.webm', '/audio/click.mp3'], // Fallback formats
  volume: 0.5, loop: false,
  sprite: { click: [0, 300], success: [400, 800], error: [1200, 600] } // Audio sprites
})
sound.play('click')
Howler.volume(0.8) // Global volume

// Tone.js — music synthesis
import * as Tone from 'tone'
const synth = new Tone.Synth().toDestination()
await Tone.start() // Requires user gesture
synth.triggerAttackRelease('C4', '8n')
// Sequences
const seq = new Tone.Sequence(time => synth.triggerAttackRelease('C4', '8n', time), ['C4', 'E4', 'G4'], '4n')
await Tone.Transport.start()
seq.start(0)
```
