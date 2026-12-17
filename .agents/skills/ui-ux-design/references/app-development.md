# App Development — Complete Reference (2024–2025)

Covers mobile, PWA, desktop, device APIs, real-time, auth, storage, deployment, and emerging tech.

## Table of Contents
1. [Mobile App Frameworks](#mobile)
2. [Progressive Web Apps (PWA)](#pwa)
3. [Cross-Platform Desktop](#desktop)
4. [Native Device APIs (Web)](#device-apis)
5. [Performance & Optimization](#performance)
6. [Real-Time & Communication](#realtime)
7. [Auth & Security](#auth)
8. [Client-Side Storage](#storage)
9. [Mobile-Specific UI/UX Patterns](#mobile-ux)
10. [Deployment & Infrastructure](#deployment)
11. [Emerging Tech (2024–2025)](#emerging)
12. [Master Comparison Table](#comparison)
13. [Recommended Learning Path](#learning)

---

## 1. Mobile App Frameworks <a name="mobile"></a>

### React Native
- **Language**: JavaScript / TypeScript
- **By**: Meta | **Stars**: ~120k | **npm/week**: ~4–5M
- **Maturity**: Stable — New Architecture (Fabric + TurboModules) now mainstream
- **Learning Curve**: Medium
- **Companies**: Meta, Shopify, Discord
```tsx
import { View, Text, StyleSheet } from 'react-native'
export default function App() {
  return <View style={s.container}><Text style={s.text}>Hello RN</Text></View>
}
const s = StyleSheet.create({ container: { flex: 1, justifyContent: 'center' }, text: { fontSize: 24 } })
```
**Pros**: Massive ecosystem, shared codebase with web React, huge job market, JSI native bridge
**Cons**: Native debugging complexity, animation performance weaker than Flutter
**Best for**: Startup MVPs, teams already using React, enterprise apps

---

### Expo
- **Built on**: React Native | **Maturity**: Stable
- **Learning Curve**: Low
```bash
npx create-expo-app@latest MyApp
npx expo start
```
**Key features**: OTA updates (no app store deploy needed), EAS Build, Expo Go for instant device testing
**Pros**: Zero native setup, managed workflow, great DX
**Cons**: Some native module limitations (mostly solved with Expo Modules API)
**Best for**: Solo devs, MVPs, React Native beginners

---

### Flutter
- **Language**: Dart | **By**: Google | **Stars**: ~165k
- **Maturity**: Stable | **Learning Curve**: Medium
- **Companies**: Google, BMW, Alibaba
```dart
import 'package:flutter/material.dart';
void main() => runApp(MaterialApp(
  home: Scaffold(body: Center(child: Text('Hello Flutter', style: TextStyle(fontSize: 24))))
));
```
**Pros**: Skia engine = pixel-perfect cross-platform rendering, exceptional animation performance, web + mobile + desktop from one codebase
**Cons**: Larger bundles, Dart ecosystem smaller, platform-authentic look requires extra work
**Best for**: Highly animated apps, pixel-perfect UI, consumer apps needing consistent UI across platforms

---

### Ionic + Capacitor
- **Stack**: Web app (HTML/CSS/JS) inside native WebView shell
- **Supports**: Angular, React, Vue | **Maturity**: Stable
```bash
npm install @ionic/react @capacitor/core @capacitor/cli
npx cap init MyApp com.example.myapp
npx cap add ios && npx cap add android
```
**Pros**: Web devs transition easily, fast development, one codebase for web + mobile + desktop
**Cons**: Performance ceiling (WebView), less native feel
**Best for**: Internal enterprise apps, teams with web skills, cross-platform dashboards

---

### NativeScript
- **Language**: JS/TS + Angular/Vue/Svelte | **Maturity**: Stable
- **Unique feature**: Direct access to native APIs from JS — no bridge layer
```ts
import { Utils } from '@nativescript/core'
Utils.openUrl('https://example.com') // Direct native call
```
**Best for**: When you need real native widgets without Dart/Swift/Kotlin

---

### Cordova
- **Status**: ⚠️ Legacy — avoid for new projects
- **Replaced by**: Capacitor (drop-in replacement with modern plugin system)

---

### Tauri (Mobile — v2+)
- **Stack**: Rust backend + native WebView | **Stars**: ~82k
- **Maturity**: Stable (desktop), Beta (mobile)
```bash
npm create tauri-app@latest
# Supports: iOS, Android, Windows, macOS, Linux
```
**Pros**: Tiny binaries (~2MB vs Electron's ~80MB), better security, Rust performance
**Cons**: Rust learning curve, smaller ecosystem than Electron
**Best for**: Lightweight cross-platform apps, security-conscious teams

---

### Electron (Desktop)
- **Stack**: Chromium + Node.js | **Stars**: ~115k
- **Maturity**: Stable | **Learning Curve**: Low
- **Companies**: VS Code, Discord, Slack, Figma, Notion
```js
const { app, BrowserWindow } = require('electron')
app.whenReady().then(() => {
  const win = new BrowserWindow({ width: 1200, height: 800, webPreferences: { nodeIntegration: true } })
  win.loadFile('index.html')
})
```
**Pros**: Largest ecosystem, easy deployment, proven at scale
**Cons**: High RAM (~300MB+), large bundle size (~80–200MB), security concerns
**Best for**: Feature-rich desktop apps, teams needing proven stability

---

### .NET MAUI
- **Language**: C# | **By**: Microsoft | **Maturity**: Stable
- **Best for**: Enterprises already invested in .NET ecosystem
```csharp
public class App : Application {
  public App() { MainPage = new ContentPage { Content = new Label { Text = "Hello MAUI" } }; }
}
```

---

### Kotlin Multiplatform (KMM)
- **Language**: Kotlin | **Maturity**: Stable (KMP), Beta (Compose Multiplatform)
- **Key idea**: Share business logic; native UI per platform
```kotlin
// Shared module
expect fun getPlatformName(): String // Implemented per platform
class Greeting { fun greet() = "Hello from ${getPlatformName()}" }
```
**Pros**: Native UI, excellent Android integration, shared logic reduces bugs
**Cons**: Smaller ecosystem, iOS support still maturing
**Best for**: Android-first teams expanding to iOS

---

## 2. Progressive Web Apps (PWA) <a name="pwa"></a>

### Service Worker — Core Setup
```js
// sw.js — register in main app
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js').then(reg => console.log('SW registered:', reg.scope))
}
```

### Cache Strategies
```js
// Cache First — static assets (fonts, images, CSS)
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(cached => cached || fetch(event.request).then(res => {
      caches.open('v1').then(cache => cache.put(event.request, res.clone()))
      return res
    }))
  )
})

// Network First — API calls
// Stale While Revalidate — feeds, content that can be slightly stale
```

| Strategy | Use Case | Freshness |
|---|---|---|
| Cache First | Static assets, fonts | Stale OK |
| Network First | Auth, user data | Always fresh |
| Stale While Revalidate | News feeds, product lists | Near-fresh |
| Network Only | Payments, live data | Always fresh |
| Cache Only | App shell | Static |

### Workbox (Simplifies Everything)
```js
import { registerRoute } from 'workbox-routing'
import { CacheFirst, NetworkFirst, StaleWhileRevalidate } from 'workbox-strategies'
import { ExpirationPlugin } from 'workbox-expiration'

// Images: cache first, expire after 30 days
registerRoute(({ request }) => request.destination === 'image',
  new CacheFirst({ cacheName: 'images', plugins: [new ExpirationPlugin({ maxAgeSeconds: 30 * 24 * 60 * 60 })] }))

// API: network first, fallback to cache
registerRoute(({ url }) => url.pathname.startsWith('/api/'),
  new NetworkFirst({ cacheName: 'api-cache', networkTimeoutSeconds: 3 }))
```

### Web App Manifest
```json
{
  "name": "My App",
  "short_name": "App",
  "description": "My awesome PWA",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "orientation": "portrait",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ],
  "shortcuts": [{ "name": "New Post", "url": "/new", "icons": [{ "src": "/new-icon.png", "sizes": "192x192" }] }]
}
```

### Push Notifications
```js
// Request permission + subscribe
const reg = await navigator.serviceWorker.ready
const sub = await reg.pushManager.subscribe({
  userVisibleOnly: true,
  applicationServerKey: urlBase64ToUint8Array(PUBLIC_VAPID_KEY)
})
await fetch('/api/subscribe', { method: 'POST', body: JSON.stringify(sub) })

// Service worker: handle push
self.addEventListener('push', event => {
  const data = event.data.json()
  event.waitUntil(self.registration.showNotification(data.title, {
    body: data.body, icon: '/icon-192.png', badge: '/badge.png', data: { url: data.url }
  }))
})
```

### Background Sync — Retry Failed Requests
```js
// Queue failed requests
self.addEventListener('sync', event => {
  if (event.tag === 'retry-form') {
    event.waitUntil(retryFailedSubmissions())
  }
})
```

---

## 3. Cross-Platform Desktop <a name="desktop"></a>

| Framework | Engine | Bundle | Performance | Security | Native Access |
|---|---|---|---|---|---|
| **Electron** | Chromium | ~80–200MB | Medium | Medium | Excellent |
| **Tauri** | Native WebView | ~2–5MB | High | High | Good (Rust) |
| **NW.js** | Chromium | ~80MB | Medium | Medium | Good |
| **Neutralino.js** | Native | ~2MB | High | Medium | Limited |

```js
// Tauri: calling Rust from JS
import { invoke } from '@tauri-apps/api'
const result = await invoke('my_rust_command', { arg: 'value' })

// Tauri: Rust command
#[tauri::command]
fn my_rust_command(arg: String) -> String { format!("Hello from Rust: {}", arg) }
```

---

## 4. Native Device APIs (Web) <a name="device-apis"></a>

### Geolocation
```js
navigator.geolocation.getCurrentPosition(
  pos => console.log(pos.coords.latitude, pos.coords.longitude),
  err => console.error(err),
  { enableHighAccuracy: true, timeout: 5000 }
)
// Watch position
const watchId = navigator.geolocation.watchPosition(callback)
navigator.geolocation.clearWatch(watchId)
```

### Camera / MediaDevices
```js
// Camera
const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' }, audio: false })
videoEl.srcObject = stream
// Screen share
const screenStream = await navigator.mediaDevices.getDisplayMedia({ video: true })
// Device list
const devices = await navigator.mediaDevices.enumerateDevices()
```

### Web Bluetooth (BLE)
```js
const device = await navigator.bluetooth.requestDevice({
  filters: [{ services: ['heart_rate'] }]
})
const server = await device.gatt.connect()
const service = await server.getPrimaryService('heart_rate')
const char = await service.getCharacteristic('heart_rate_measurement')
await char.startNotifications()
char.addEventListener('characteristicvaluechanged', e => console.log(e.target.value))
```

### File System Access API
```js
// Open file picker
const [fileHandle] = await window.showOpenFilePicker({ types: [{ accept: { 'text/*': ['.txt', '.md'] } }] })
const file = await fileHandle.getFile()
const contents = await file.text()
// Save file
const writable = await fileHandle.createWritable()
await writable.write(contents)
await writable.close()
```

### Web Share API
```js
if (navigator.canShare({ files: [file] })) {
  await navigator.share({ title: 'Check this out', text: 'Description', url: 'https://example.com', files: [file] })
}
```

### Screen Wake Lock
```js
let wakeLock = null
try {
  wakeLock = await navigator.wakeLock.request('screen')
  wakeLock.addEventListener('release', () => console.log('Wake lock released'))
} catch (err) { console.error(err) }
// Release: await wakeLock.release()
```

### Notifications API
```js
const permission = await Notification.requestPermission()
if (permission === 'granted') {
  new Notification('Hello!', { body: 'This is a notification', icon: '/icon.png', badge: '/badge.png' })
}
```

### Web APIs Browser Support Summary
| API | Chrome | Firefox | Safari | Mobile |
|---|---|---|---|---|
| Geolocation | ✅ | ✅ | ✅ | ✅ |
| MediaDevices | ✅ | ✅ | ✅ | ✅ |
| Web Bluetooth | ✅ | ❌ | ❌ | ✅ Chrome |
| File System Access | ✅ | Partial | ✅ | Partial |
| Web Share | ✅ | ✅ | ✅ | ✅ |
| Wake Lock | ✅ | ✅ | ✅ | ✅ |
| WebUSB | ✅ | ❌ | ❌ | ✅ Chrome |
| WebNFC | ✅ Android | ❌ | ❌ | ✅ Android |
| WebGPU | ✅ | Partial | ✅ | Growing |

---

## 5. Performance & Optimization <a name="performance"></a>

### Code Splitting
```tsx
// Route-based (React lazy)
const Dashboard = lazy(() => import('./pages/Dashboard'))
<Suspense fallback={<Skeleton />}><Dashboard /></Suspense>

// Next.js dynamic import
import dynamic from 'next/dynamic'
const HeavyChart = dynamic(() => import('./HeavyChart'), { ssr: false, loading: () => <Spinner /> })

// Preload on hover (instant perceived navigation)
const load = () => import('./HeavyComponent') // Call on mouseenter
```

### Virtual Lists (Critical for Long Lists)
```tsx
// TanStack Virtual — most flexible
import { useVirtualizer } from '@tanstack/react-virtual'
function List({ items }) {
  const parentRef = useRef(null)
  const virt = useVirtualizer({ count: items.length, getScrollElement: () => parentRef.current, estimateSize: () => 60 })
  return (
    <div ref={parentRef} style={{ height: 600, overflow: 'auto' }}>
      <div style={{ height: virt.getTotalSize() }}>
        {virt.getVirtualItems().map(vItem => (
          <div key={vItem.key} style={{ position: 'absolute', top: vItem.start, height: vItem.size }}>
            {items[vItem.index].name}
          </div>
        ))}
      </div>
    </div>
  )
}
```

### Web Workers — Move CPU Work Off UI Thread
```js
// worker.ts
self.onmessage = ({ data }) => {
  const result = heavyComputation(data) // Won't freeze UI
  self.postMessage(result)
}

// main.ts
const worker = new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' })
worker.postMessage(largeDataset)
worker.onmessage = ({ data }) => setResult(data)
```

### WebAssembly — When to Use
```js
// Load WASM module
const { instance } = await WebAssembly.instantiateStreaming(fetch('/module.wasm'))
const result = instance.exports.expensiveFunction(input)
```
**Use WASM when**: Video/image processing, games, CAD, ML inference, cryptography, codec work
**Don't use WASM for**: Normal business logic, DOM manipulation, async I/O

### Streaming SSR (Next.js)
```tsx
// app/page.tsx — Suspense boundaries enable streaming
export default function Page() {
  return (
    <>
      <Header />                            {/* Sent immediately */}
      <Suspense fallback={<HeroSkeleton />}>
        <HeroSection />                     {/* Streams when ready */}
      </Suspense>
      <Suspense fallback={<FeedSkeleton />}>
        <Feed />                            {/* Streams independently */}
      </Suspense>
    </>
  )
}
```

### Islands Architecture (Astro)
```astro
---
const posts = await getPosts()  // Server only — zero JS
---
<Layout>
  <StaticHeader />                          <!-- 0kb JS -->
  {posts.map(p => <PostCard {...p} />)}     <!-- 0kb JS -->
  <SearchBar client:idle />                 <!-- JS loads when idle -->
  <LiveChat client:visible />              <!-- JS loads when visible -->
  <AnalyticsBeacon client:only="react" />  <!-- Client render only -->
</Layout>
```

### Content Visibility
```css
/* Paint only visible sections — massive perf win for long pages */
.section { content-visibility: auto; contain-intrinsic-size: 0 500px; }
```

### Bundle Analysis Tools
```bash
# Next.js
npm install @next/bundle-analyzer
ANALYZE=true next build

# Vite
npm install rollup-plugin-visualizer
# Add to vite.config.ts → visualizer({ open: true })

# Generic
npx webpack-bundle-analyzer stats.json
```

---

## 6. Real-Time & Communication <a name="realtime"></a>

### WebSockets — Native
```ts
const ws = new WebSocket('wss://api.example.com/ws')
ws.onopen = () => ws.send(JSON.stringify({ type: 'subscribe', channel: 'updates' }))
ws.onmessage = ({ data }) => handleMessage(JSON.parse(data))
ws.onerror = (err) => console.error('WS error:', err)
ws.onclose = () => scheduleReconnect()

// Always implement reconnection logic
function scheduleReconnect(delay = 1000) {
  setTimeout(() => { connect() }, Math.min(delay * 2, 30000)) // Exponential backoff, cap at 30s
}
```

### Socket.IO (Managed WebSocket)
```ts
// Client
import { io } from 'socket.io-client'
const socket = io('https://api.example.com', { auth: { token }, transports: ['websocket'] })
socket.on('message', (data) => handleMessage(data))
socket.emit('join-room', { room: 'general' })
socket.on('disconnect', () => setConnected(false))

// Server (Node.js)
io.on('connection', (socket) => {
  socket.on('join-room', ({ room }) => socket.join(room))
  io.to('general').emit('message', { text: 'Hello room!' })
})
```

### Server-Sent Events (SSE) — One-Way Streaming
```ts
// Client — perfect for AI streaming responses
const source = new EventSource('/api/stream')
source.onmessage = ({ data }) => appendText(JSON.parse(data).text)
source.onerror = () => source.close()

// Server (Next.js Route Handler)
export async function GET() {
  const encoder = new TextEncoder()
  const stream = new ReadableStream({
    async start(controller) {
      for await (const chunk of aiStream) {
        controller.enqueue(encoder.encode(`data: ${JSON.stringify({ text: chunk })}\n\n`))
      }
      controller.close()
    }
  })
  return new Response(stream, { headers: { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache' } })
}
```

### WebRTC — Peer-to-Peer
```ts
// Basic peer connection setup
const pc = new RTCPeerConnection({ iceServers: [{ urls: 'stun:stun.l.google.com:19302' }] })

// Add local stream
const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true })
stream.getTracks().forEach(track => pc.addTrack(track, stream))

// Create offer
const offer = await pc.createOffer()
await pc.setLocalDescription(offer)
// Send offer to peer via signaling server (WebSocket/HTTP)

// Handle incoming stream
pc.ontrack = ({ streams }) => { remoteVideo.srcObject = streams[0] }
```

### Managed Real-Time
```ts
// Pusher
import Pusher from 'pusher-js'
const pusher = new Pusher(PUSHER_KEY, { cluster: 'us2' })
const channel = pusher.subscribe('my-channel')
channel.bind('my-event', (data) => console.log(data))

// PartyKit — multiplayer/collab
import PartySocket from 'partysocket'
const socket = new PartySocket({ host: PARTYKIT_HOST, room: 'doc-123' })
socket.addEventListener('message', e => handlePresence(JSON.parse(e.data)))
```

| Tool | Specialty | Pricing |
|---|---|---|
| Socket.IO | Self-hosted, rooms/events | Free (self-host) |
| Pusher | Notifications, simple pub/sub | Freemium |
| Ably | Enterprise-scale pub/sub | Freemium |
| PartyKit | Multiplayer, collaborative apps | Freemium |
| Supabase Realtime | Postgres change events | Freemium |

---

## 7. Auth & Security <a name="auth"></a>

### JWT Storage — Decision Matrix
| Location | XSS Risk | CSRF Risk | Best Use |
|---|---|---|---|
| **Memory (variable)** | None | None | ✅ Best for SPAs |
| **httpOnly Cookie** | None | Yes (mitigate w/ SameSite) | ✅ Best for SSR apps |
| **localStorage** | High | None | ❌ Avoid for auth tokens |
| **sessionStorage** | High | None | ❌ Avoid for auth tokens |

### OAuth 2.0 + PKCE (for SPAs/Mobile)
```ts
// 1. Generate code verifier + challenge
const verifier = crypto.randomUUID() + crypto.randomUUID() // 43-128 chars
const encoder = new TextEncoder()
const data = encoder.encode(verifier)
const hash = await crypto.subtle.digest('SHA-256', data)
const challenge = btoa(String.fromCharCode(...new Uint8Array(hash)))
  .replace(/\+/g, '-').replace(/\//g, '_').replace(/=/g, '')

// 2. Redirect to auth server
const authUrl = new URL('https://auth.example.com/authorize')
authUrl.searchParams.set('client_id', CLIENT_ID)
authUrl.searchParams.set('code_challenge', challenge)
authUrl.searchParams.set('code_challenge_method', 'S256')
authUrl.searchParams.set('response_type', 'code')
authUrl.searchParams.set('redirect_uri', REDIRECT_URI)
window.location.href = authUrl.toString()

// 3. Exchange code for token (with verifier)
const tokens = await fetch('/token', {
  method: 'POST',
  body: new URLSearchParams({ code, code_verifier: verifier, client_id: CLIENT_ID })
}).then(r => r.json())
```

### Auth Libraries Comparison
```ts
// Auth.js (Next.js) — v5
import NextAuth from 'next-auth'
import GitHub from 'next-auth/providers/github'
export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub],
  callbacks: {
    authorized: async ({ auth }) => !!auth  // Protect routes
  }
})

// Clerk — full auth UI + user management
import { ClerkProvider, SignInButton, UserButton, useUser } from '@clerk/nextjs'
// Wrap app in <ClerkProvider>, use <UserButton /> anywhere

// Lucia — lightweight, custom session management
import { Lucia } from 'lucia'
const lucia = new Lucia(adapter, { sessionCookie: { attributes: { secure: true } } })
const session = await lucia.createSession(userId, {})
```

| Library | Best For | Auth Methods | Pricing |
|---|---|---|---|
| **Auth.js** | Next.js apps | OAuth, credentials, email | Free |
| **Clerk** | Full auth SaaS with UI | OAuth, MFA, passkeys | Freemium |
| **Supabase Auth** | Supabase projects | OAuth, magic link, phone | Freemium |
| **Firebase Auth** | Firebase ecosystem | OAuth, phone, email | Freemium |
| **Lucia** | Custom lightweight auth | Sessions, custom | Free |

### Security Headers & Patterns
```ts
// CSP (Next.js next.config.ts)
const cspHeader = `
  default-src 'self';
  script-src 'self' 'nonce-${nonce}';
  style-src 'self' 'unsafe-inline';
  img-src 'self' blob: data:;
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
`

// XSS Prevention — React is safe by default, but:
// ❌ Never: <div dangerouslySetInnerHTML={{ __html: userInput }} />
// ✅ Always sanitize: import DOMPurify from 'dompurify'; DOMPurify.sanitize(userInput)

// Secure Cookie flags
Set-Cookie: token=abc; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=604800
```

---

## 8. Client-Side Storage <a name="storage"></a>

| Storage | Capacity | Sync | Persists | XSS Safe | Best For |
|---|---|---|---|---|---|
| **localStorage** | ~5MB | Yes | Yes | ❌ | Non-sensitive prefs |
| **sessionStorage** | ~5MB | Yes | Tab only | ❌ | Temp form state |
| **IndexedDB** | Huge (GBs) | Async | Yes | ❌ | Offline data, files |
| **Cache API** | Huge | Async | Yes | ❌ | Network caches (PWA) |
| **httpOnly Cookie** | ~4KB | Yes | Configurable | ✅ | Auth tokens |
| **OPFS** | Huge | Async | Yes | ❌ | Files, databases |
| **Memory/State** | RAM | — | No | ✅ | Sensitive tokens |

### IndexedDB with Dexie.js
```ts
import Dexie, { type Table } from 'dexie'

interface Todo { id?: number; title: string; done: boolean; createdAt: Date }

class AppDB extends Dexie {
  todos!: Table<Todo>
  constructor() {
    super('AppDB')
    this.version(1).stores({ todos: '++id, done, createdAt' })
  }
}
const db = new AppDB()

// CRUD
const id = await db.todos.add({ title: 'Buy milk', done: false, createdAt: new Date() })
const todos = await db.todos.where('done').equals(0).toArray()
await db.todos.update(id, { done: true })
await db.todos.delete(id)
// Bulk operations
await db.todos.bulkPut(items)
```

### Origin Private File System (OPFS) — for Editors/Media Apps
```ts
const root = await navigator.storage.getDirectory()
const fileHandle = await root.getFileHandle('data.json', { create: true })
const writable = await fileHandle.createWritable()
await writable.write(JSON.stringify(data))
await writable.close()

// Read
const file = await fileHandle.getFile()
const text = await file.text()
```

---

## 9. Mobile-Specific UI/UX Patterns <a name="mobile-ux"></a>

### Safe Areas (iPhone notch/Dynamic Island/home bar)
```css
/* Always include for mobile web and PWA */
:root {
  --safe-top: env(safe-area-inset-top);
  --safe-bottom: env(safe-area-inset-bottom);
  --safe-left: env(safe-area-inset-left);
  --safe-right: env(safe-area-inset-right);
}
.header { padding-top: calc(1rem + env(safe-area-inset-top)); }
.bottom-nav { padding-bottom: calc(0.5rem + env(safe-area-inset-bottom)); }

/* React Native */
import { useSafeAreaInsets } from 'react-native-safe-area-context'
const insets = useSafeAreaInsets()
<View style={{ paddingTop: insets.top, paddingBottom: insets.bottom }}>
```

### Gesture Handling
```ts
// use-gesture (React) — most flexible
import { useGesture } from '@use-gesture/react'
const bind = useGesture({
  onDrag: ({ offset: [x, y] }) => api.start({ x, y }),
  onPinch: ({ offset: [scale] }) => api.start({ scale }),
  onSwipe: ({ direction: [dx] }) => dx === 1 ? goNext() : goPrev()
})
return <animated.div {...bind()} style={springStyle} />

// Swiper.js — for carousels/sliders
import { Swiper, SwiperSlide } from 'swiper/react'
import { Navigation, Pagination, A11y } from 'swiper/modules'
<Swiper modules={[Navigation, Pagination, A11y]} spaceBetween={16} slidesPerView={1.2}>
  {slides.map(s => <SwiperSlide key={s.id}>{s.content}</SwiperSlide>)}
</Swiper>
```

### Bottom Sheet
```tsx
// React Native — Gorhom Bottom Sheet
import BottomSheet, { BottomSheetView } from '@gorhom/bottom-sheet'
const snapPoints = ['25%', '50%', '90%']
<BottomSheet ref={ref} snapPoints={snapPoints} enablePanDownToClose>
  <BottomSheetView><Text>Content</Text></BottomSheetView>
</BottomSheet>

// Web — Vaul (Radix-based drawer)
import { Drawer } from 'vaul'
<Drawer.Root><Drawer.Trigger>Open</Drawer.Trigger>
  <Drawer.Portal><Drawer.Content>Content</Drawer.Content></Drawer.Portal>
</Drawer.Root>
```

### Haptic Feedback
```ts
// Web
navigator.vibrate(100)                  // Single pulse
navigator.vibrate([100, 50, 100])       // Pattern: on-off-on

// React Native
import { Haptics, ImpactFeedbackStyle } from 'expo-haptics'
await Haptics.impactAsync(ImpactFeedbackStyle.Medium)
await Haptics.notificationAsync(NotificationFeedbackType.Success)
```

### Pull-to-Refresh (React Native)
```tsx
import { FlatList, RefreshControl } from 'react-native'
const [refreshing, setRefreshing] = useState(false)
const onRefresh = async () => { setRefreshing(true); await refetch(); setRefreshing(false) }
<FlatList refreshControl={<RefreshControl refreshing={refreshing} onRefresh={onRefresh} tintColor="#000" />} ... />
```

### Mobile Navigation Patterns
| Pattern | Use Case | Libraries |
|---|---|---|
| **Tab Bar** | 3–5 core sections | React Navigation BottomTabs, Expo Router tabs |
| **Stack** | Drill-down navigation | React Navigation Stack, Expo Router |
| **Drawer** | Secondary/settings nav | React Navigation Drawer |
| **Top Tabs** | Content switching | React Navigation MaterialTopTabs |

```tsx
// Expo Router (file-based routing — like Next.js for RN)
// app/(tabs)/index.tsx → / tab
// app/(tabs)/profile.tsx → /profile tab
// app/[id].tsx → dynamic route
```

### App Shell Model (PWA)
```html
<!-- Cache this HTML shell immediately — data loads async -->
<body>
  <nav><!-- Static nav --></nav>
  <main id="app"><!-- Content injected by JS --></main>
  <!-- Shell = instant, content = streamed -->
</body>
```

---

## 10. Deployment & Infrastructure <a name="deployment"></a>

### Platform Comparison
| Platform | Best For | Free Tier | Edge? |
|---|---|---|---|
| **Vercel** | Next.js, React | ✅ Generous | ✅ Edge Functions |
| **Netlify** | JAMstack, Astro | ✅ | ✅ Edge Functions |
| **Cloudflare Pages** | Edge-first, performance | ✅ Excellent | ✅ Workers |
| **Railway** | Simple full-stack | Limited | ❌ |
| **Fly.io** | Docker, global deploy | Limited | ✅ |

### GitHub Actions — CI/CD
```yaml
# .github/workflows/deploy.yml
name: Deploy
on: [push]
jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test
      - run: pnpm build
      - uses: amondnet/vercel-action@v25
        with: { vercel-token: ${{ secrets.VERCEL_TOKEN }}, vercel-org-id: ${{ secrets.ORG_ID }}, vercel-project-id: ${{ secrets.PROJECT_ID }} }
```

### Error Monitoring (Sentry)
```ts
import * as Sentry from '@sentry/nextjs'
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 0.1,    // 10% of transactions
  replaysOnErrorSampleRate: 1.0  // 100% of error sessions
})

// Capture manually
Sentry.captureException(error)
Sentry.captureMessage('Something happened', 'warning')
```

### Feature Flags (PostHog)
```ts
import posthog from 'posthog-js'
posthog.init(process.env.POSTHOG_KEY, { api_host: 'https://app.posthog.com' })

// Check flag
if (posthog.isFeatureEnabled('new-checkout')) { renderNewCheckout() }

// React hook
import { useFeatureFlagEnabled } from 'posthog-js/react'
const showNewUI = useFeatureFlagEnabled('new-ui')
```

### Analytics Comparison
| Tool | Privacy | Cost | Best For |
|---|---|---|---|
| **Plausible** | ✅ GDPR, no cookies | Paid | Privacy-first, small teams |
| **PostHog** | Self-hostable | Freemium | Product analytics + flags + replays |
| **Mixpanel** | Configurable | Freemium | Event-based product analytics |
| **Amplitude** | Configurable | Freemium | Enterprise product analytics |
| **Google Analytics 4** | ❌ GDPR concerns | Free | General web analytics |

---

## 11. Emerging Tech (2024–2025) <a name="emerging"></a>

### React Server Components + Server Actions
```tsx
// Server Component — runs on server, zero JS sent to client
async function ProductPage({ id }: { id: string }) {
  const product = await db.product.findUnique({ where: { id } }) // Direct DB access
  return <ProductClient product={product} updateAction={updateProduct} />
}

// Server Action — direct server mutation from client component
'use server'
async function updateProduct(formData: FormData) {
  const name = formData.get('name') as string
  await db.product.update({ where: { id: formData.get('id') as string }, data: { name } })
  revalidatePath('/products')
}
```

### Signals (Fine-Grained Reactivity)
```ts
// Angular 17+ signals — replace Zone.js detection
import { signal, computed, effect } from '@angular/core'
const count = signal(0)
const doubled = computed(() => count() * 2)
effect(() => console.log('Count is', count())) // Reactive side effect
count.set(5) // Triggers only affected computeds/effects

// Vue 3 signals (already uses similar model under the hood via ref/computed)
// SolidJS — everything is a signal
// Svelte 5 runes ($state, $derived, $effect)
```

### View Transitions API
```ts
// Native page transitions without a framework
document.startViewTransition(async () => {
  await updateDOM() // Any DOM change
})

// Name elements for matched transitions
// CSS: 
// .card { view-transition-name: card-1; }
// ::view-transition-old(card-1) { animation: slide-out 0.3s; }
// ::view-transition-new(card-1) { animation: slide-in 0.3s; }
```

### Popover API (Native HTML)
```html
<!-- Zero JS, fully accessible, no library needed -->
<button popovertarget="menu">Open Menu</button>
<div id="menu" popover>
  <a href="/profile">Profile</a>
  <a href="/settings">Settings</a>
</div>
<!-- popovertarget="menu" automatically wires the button -->
<!-- Popover handles: backdrop, dismiss on Esc, focus trap, top-layer -->
```

### Speculation Rules API (Instant Navigation)
```html
<script type="speculationrules">
{
  "prerender": [{ "where": { "href_matches": "/product/*" }, "eagerness": "moderate" }],
  "prefetch": [{ "where": { "selector_matches": "a[href]" }, "eagerness": "conservative" }]
}
</script>
<!-- Browser preloads pages the user is likely to navigate to -->
<!-- Chrome 121+. Next.js and Nuxt experimenting with automatic injection. -->
```

### WebGPU
```ts
// Next-gen graphics — replaces WebGL
const adapter = await navigator.gpu.requestAdapter()
const device = await adapter.requestDevice()
const context = canvas.getContext('webgpu')
context.configure({ device, format: navigator.gpu.getPreferredCanvasFormat() })
// Use cases: GPU ML inference, advanced 3D, compute shaders, VFX
// Libraries: babylon.js (WebGPU backend), three.js (WebGPU renderer in progress)
```

### AI-Powered UI (Vercel AI SDK)
```tsx
// Streaming chat UI
import { useChat } from 'ai/react'
export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit, isLoading } = useChat({ api: '/api/chat' })
  return (
    <div>
      {messages.map(m => <div key={m.id} className={m.role}>{m.content}</div>)}
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} disabled={isLoading} />
      </form>
    </div>
  )
}

// Server route (Next.js)
import { streamText } from 'ai'
import { anthropic } from '@ai-sdk/anthropic'
export async function POST(req: Request) {
  const { messages } = await req.json()
  const result = streamText({ model: anthropic('claude-sonnet-4-5'), messages })
  return result.toDataStreamResponse()
}
```

### CSS Anchor Positioning
```css
/* Position tooltips/popovers relative to any element — no JS needed */
.button { anchor-name: --btn; }
.tooltip {
  position: absolute;
  position-anchor: --btn;
  top: anchor(bottom);
  left: anchor(center);
  translate: -50% 8px;
}
```

---

## 12. Master Comparison Table <a name="comparison"></a>

| Framework | Performance | Bundle | Learning | Ecosystem | Mobile | SSR | TypeScript | Job Market |
|---|---|---|---|---|---|---|---|---|
| **React 18** | ⭐⭐⭐⭐ | Medium | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Via RN | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Next.js 15** | ⭐⭐⭐⭐⭐ | Medium | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Web | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Vue 3** | ⭐⭐⭐⭐ | Small | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Via Ionic | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Nuxt 3** | ⭐⭐⭐⭐ | Small | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Via Nuxt | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Angular 17+** | ⭐⭐⭐⭐ | Large | ⭐⭐ | ⭐⭐⭐⭐ | Via Ionic | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Svelte 5/SvelteKit** | ⭐⭐⭐⭐⭐ | Tiny | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Limited | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **SolidJS** | ⭐⭐⭐⭐⭐ | Tiny | ⭐⭐⭐ | ⭐⭐ | SolidStart | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **Astro 4** | ⭐⭐⭐⭐⭐ | Tiny | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Limited | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **React Native** | ⭐⭐⭐⭐ | Medium | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Excellent | N/A | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Flutter** | ⭐⭐⭐⭐⭐ | Large | ⭐⭐⭐ | ⭐⭐⭐⭐ | Excellent | Limited | N/A (Dart) | ⭐⭐⭐⭐ |
| **Expo** | ⭐⭐⭐⭐ | Medium | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Excellent | No | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Ionic+Capacitor** | ⭐⭐⭐ | Small | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Good | Yes | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Electron** | ⭐⭐⭐ | Huge | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Desktop | No | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Tauri 2** | ⭐⭐⭐⭐⭐ | Tiny | ⭐⭐ | ⭐⭐⭐ | Beta | No | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **.NET MAUI** | ⭐⭐⭐⭐ | Medium | ⭐⭐ | ⭐⭐⭐ | Excellent | No | Native C# | ⭐⭐⭐ |
| **KMM** | ⭐⭐⭐⭐⭐ | Small | ⭐⭐ | ⭐⭐⭐ | Excellent | No | Native Kotlin | ⭐⭐⭐ |

### Quick Decision Guide
| Need | Best Choice |
|---|---|
| Web app (content-heavy) | Astro + React/Vue islands |
| Web app (dynamic SPA) | Next.js 15 + RSC |
| Web app (lightweight) | SvelteKit |
| Cross-platform mobile | React Native + Expo |
| Design-heavy mobile | Flutter |
| Desktop app (small) | Tauri 2 (~5MB bundle) |
| Desktop app (feature-rich) | Electron |
| Enterprise mobile | .NET MAUI or KMM |

---

## 13. Recommended Learning Path (2025) <a name="learning"></a>

### Beginner (0–6 months)
1. HTML semantics + CSS (flexbox, grid, custom properties)
2. JavaScript ES2024+ fundamentals
3. TypeScript basics (types, interfaces, generics)
4. React + hooks
5. Next.js App Router
6. Tailwind CSS
7. REST APIs + basic auth

### Intermediate (6–18 months)
1. PWA (service workers, Workbox, offline)
2. Real-time (WebSockets, SSE)
3. Performance (code splitting, virtual lists, Web Workers)
4. React Native + Expo (mobile)
5. State management (Zustand + TanStack Query)
6. Testing (Vitest + Playwright)
7. CI/CD + GitHub Actions

### Advanced (18+ months)
1. Edge rendering + Cloudflare Workers
2. WebAssembly (Rust → WASM)
3. AI UI streaming (Vercel AI SDK)
4. WebGPU + advanced Three.js/R3F
5. Distributed real-time collaboration (CRDT, PartyKit)
6. Offline-first architecture (IndexedDB + sync strategies)
7. Design systems at scale (tokens, multi-theme, multi-platform)
