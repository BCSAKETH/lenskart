# LENSKART STUDIO // AI — Master Engineering & Design Spec (Vision Hack 2026)

## Mandatory Skills
Always activate and follow `.agents/skills/frontend-design/SKILL.md` and `.agents/skills/ui-ux-design/SKILL.md` (including its `references/` files) for all UI, layout, 3D, animation, accessibility, and mobile-responsive decisions.

## Core Architecture (Unified Next.js App Router Monorepo)
- **Framework:** Next.js (App Router, TypeScript, `src/` directory), Tailwind CSS, shadcn/ui, Lucide icons, Framer Motion, Lenis smooth scroll, Zustand state management.
- **Database & Auth:** Supabase (`@supabase/supabase-js`) for Auth (Guest-first with localStorage fallback + 1-click Google/Email sign-in), PostgreSQL (`biometric_passports`, `frames`, `cart_items`, `photoreal_renders`), and Storage.
- **Tier 1 Live 3D Engine (Browser, ₹0 cost):** `@mediapipe/tasks-vision` (FaceLandmarker, 478 landmarks + 4×4 facial transformation matrix) + `three` (WebGL renderer, 63° camera match, invisible 3D head occluder mesh for ear-hiding, real-time ambient luminance/color matching, physical glass lens material).
- **Unlimited 2D Frame Upload:** `@imgly/background-removal` in-browser WASM/WebGPU to strip background from any uploaded 2D frame photo and map it onto a curved 3D cylinder plane mesh.
- **Tier 2 Photo-Real API (`/api/photoreal`):** Next.js Route Handler receiving a cropped `512×256` eye-nose ROI PNG + bounding box metadata. Supports `PHOTOREAL_PROVIDER` env switch:
  1. `openai`: OpenAI Images Edit API (`POST https://api.openai.com/v1/images/edits` via `multipart/form-data` or official `openai` Node SDK `client.images.edit`).
     - Default model: `process.env.OPENAI_IMAGE_MODEL || "gpt-image-2.6-flare"` (fast interactive editing); supports switching to `"gpt-image-2.6-sunburst"` for maximum detail.
     - Parameters: `complexity: "low"` (minimizes facial drift on targeted local edits), `quality: "medium"`, `output_format: "png"`, `size: "auto"`.
     - IMPORTANT: Do NOT pass deprecated `gpt-image-1` or `input_fidelity` (unsupported on 2.x models). Parse `data[0].b64_json` from response.
  2. `custom_gpu`: Self-hosted FastAPI FLUX.1-schnell / SDXL-Turbo endpoint on GCP/AWS (`CUSTOM_GPU_ENDPOINT`).
  3. `mock`: Local studio enhancement fallback (contrast/shadow/reflection simulation) for offline zero-key development.
  Client composites returned patch back onto full-res snapshot (resized cleanly to `roiBox`) using a 16px Gaussian-feathered elliptical alpha mask.

## Brand & Visual Design System (Lenskart Signature Navy & Teal)
- **Canvas Light:** `#F8FAFC` (crisp optical ice-white) / `#FFFFFF` cards
- **Primary Navy:** `#010045` (deep Lenskart midnight navy — primary buttons, studio sidebar, headlines)
- **Secondary Navy:** `#053A66` (elevated surfaces, borders)
- **Optical Teal Accent:** `#00BAC6` (active match borders, Rx slider, scan wireframe, telemetry highlights)
- **Pearl Aqua Highlight:** `#72C7C0` (subtle glow, secondary badges)
- **Typography:** Editorial Serif display (`Instrument Serif` / `Cormorant Garamond`) + clean UI sans (`Plus Jakarta Sans`) + technical monospace (`JetBrains Mono`) for millimeter telemetry (`138.4 mm`, `PD 62.0 mm`, `-5.00 D`).
- **Sound:** Optional subtle Web Audio API synthesized optical shutter/click cues (muted toggle in top nav).

## Optical Math & Physics Modules (`src/lib/optics/`)
1. `biometrics.ts`:
   - 11.7 mm iris constant across landmarks (469,471) & (474,476) averaged over 30 stable frames (`|yaw| < 8°`).
   - Computes `pd_mm` (468↔473), `face_width_mm` (234↔454), `face_shape` (`Oval|Round|Square|Heart|Diamond` via L/C, J/C, F/C landmark ratios).
   - Samples 20×20px left/right malar cheek patches (118, 347), trims top/bottom 15% luminance, converts sRGB → CIE XYZ → CIELAB (`L*, a*, b*`), calculates ITA° and hue angle `h_ab = atan2(b*, a*)` → `Cool` (≤50°), `Neutral` (50–60°), `Warm` (≥60°).
2. `rxPhysics.ts`:
   - Worst meridian `P_eff = max(|SPH|, |SPH + CYL|)`.
   - Exact spherical sagitta for refractive index `n ∈ {1.50, 1.56, 1.61, 1.67, 1.74}`:
     `r = ((n - 1) * 1000) / P_eff`, `s = r - sqrt(r^2 - (d/2)^2)`, `t_edge = 2.0 + s`.
   - Compares `t_edge` against `frame.rim_depth_mm` to compute overhang, rim penalty, and recommended high-index lens tier.
3. `recommender.ts`:
   - Filters catalog by active user filters (shape, material, rim_type, color, width, max_price, category).
   - Multi-factor score (0–100): `0.30*fit_gaussian(σ=6mm) + 0.25*shape_matrix + 0.20*rx_physics + 0.15*undertone_harmony + 0.10*trend_score`.
   - Outputs Top 10 ranked frames + 3 human-readable explainability reasons per frame.

## Required Routes (Desktop + Mobile Responsive)
- `/` — 4-Chapter Editorial Scrollytelling Landing Page (01 Scan, 02 Physics, 03 Hybrid Engine + Unit Economics, 04 Enter Studio).
- `/studio` — Split-screen Live 60 FPS AR Canvas + Biometric HUD + Floating Bottom Pill (`Live 3D` | `Photo-Real AI` | `Upload 2D Frame`) + Right/Bottom-Sheet Top 10 Curated Matches with live Prescription Power slider (`0.00 D` to `-10.00 D`) & full facet filters.
- `/frame/[id]` — Interactive Before/After comparison slider (Tier 1 3D AR vs Tier 2 Photo-Real), live SVG Lens Thickness Cross-Section diagram, 360° 3D inspect, Add to Bag.
- `/catalog` — Full filterable gallery with match scores & 1-click Try On Live.
- Global Components: Slide-over Cart Drawer (auto-attaching measured PD, Rx, and recommended lens index), Guest-first Auth Modal (Supabase), and `/profile` Biometric Face Passport.

## Build Quality Rules
- Zero login wall to try `/studio` — judges must land and scan in 1 click.
- Include a `"Demo Face Mode"` toggle (loads a high-res sample portrait image if webcam is blocked or testing without camera).
- Must build cleanly with `npm run build` for 1-click Vercel deployment on Windows 11 localhost.