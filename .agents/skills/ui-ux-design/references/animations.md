# Animation Recipes

## Framer Motion

### Page Transitions (Next.js App Router)
```jsx
// app/template.tsx — use template, not layout, for per-route animation
'use client'
import { motion } from 'framer-motion'
export default function Template({ children }) {
  return (
    <motion.div initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -8 }} transition={{ duration: 0.3, ease: [0.16,1,0.3,1] }}>
      {children}
    </motion.div>
  )
}
```

### Staggered Card Grid
```jsx
const grid = { hidden: {}, show: { transition: { staggerChildren: 0.06, delayChildren: 0.1 } } }
const card = { hidden: { opacity: 0, scale: 0.96, y: 16 },
  show: { opacity: 1, scale: 1, y: 0, transition: { duration: 0.4, ease: [0.16,1,0.3,1] } } }

<motion.ul variants={grid} initial="hidden" animate="show">
  {items.map(item => <motion.li key={item.id} variants={card} />)}
</motion.ul>
```

### Scroll Reveal
```jsx
import { useInView } from 'framer-motion'
function RevealOnScroll({ children }) {
  const ref = useRef(null)
  const isInView = useInView(ref, { once: true, margin: '-10% 0px' })
  return (
    <motion.div ref={ref} initial={{ opacity: 0, y: 40 }}
      animate={isInView ? { opacity: 1, y: 0 } : {}}
      transition={{ duration: 0.6, ease: [0.16,1,0.3,1] }}>
      {children}
    </motion.div>
  )
}
```

### Magnetic Button
```jsx
function MagneticButton({ children }) {
  const ref = useRef(null)
  const x = useMotionValue(0), y = useMotionValue(0)
  const handleMouse = (e) => {
    const { left, top, width, height } = ref.current.getBoundingClientRect()
    x.set((e.clientX - left - width/2) * 0.35)
    y.set((e.clientY - top - height/2) * 0.35)
  }
  return (
    <motion.button ref={ref} style={{ x, y }} onMouseMove={handleMouse}
      onMouseLeave={() => { x.set(0); y.set(0) }}
      transition={{ type: 'spring', stiffness: 200, damping: 20 }}>
      {children}
    </motion.button>
  )
}
```

### Number Counter
```jsx
function Counter({ from = 0, to, duration = 1.5 }) {
  const nodeRef = useRef(null)
  const isInView = useInView(nodeRef, { once: true })
  useEffect(() => {
    if (!isInView) return
    const controls = animate(from, to, {
      duration, ease: 'easeOut',
      onUpdate: v => nodeRef.current.textContent = Math.round(v).toLocaleString()
    })
    return controls.stop
  }, [isInView])
  return <span ref={nodeRef}>{from}</span>
}
```

---

## GSAP Recipes

### Hero Text Split Reveal
```js
import { gsap } from 'gsap'
import SplitType from 'split-type'

const text = new SplitType('.hero-title', { types: 'chars' })
gsap.from(text.chars, {
  opacity: 0, y: '100%', duration: 0.8,
  stagger: 0.02, ease: 'power3.out',
  clipPath: 'inset(0 0 100% 0)',
  onComplete: () => text.revert()
})
```

### Parallax Scroll
```js
gsap.registerPlugin(ScrollTrigger)
gsap.utils.toArray('.parallax').forEach(el => {
  const depth = el.dataset.depth || 0.5
  gsap.to(el, {
    y: () => -(el.offsetHeight * depth),
    ease: 'none',
    scrollTrigger: { trigger: el, start: 'top bottom', end: 'bottom top', scrub: true }
  })
})
```

### Horizontal Scroll Section
```js
const sections = gsap.utils.toArray('.panel')
gsap.to(sections, {
  xPercent: -100 * (sections.length - 1),
  ease: 'none',
  scrollTrigger: {
    trigger: '.container', pin: true, scrub: 1,
    snap: 1 / (sections.length - 1),
    end: () => '+=' + document.querySelector('.container').offsetWidth
  }
})
```

### Cursor Follower
```js
const cursor = document.querySelector('.cursor')
let mouseX = 0, mouseY = 0, curX = 0, curY = 0
document.addEventListener('mousemove', e => { mouseX = e.clientX; mouseY = e.clientY })
gsap.ticker.add(() => {
  curX += (mouseX - curX) * 0.12
  curY += (mouseY - curY) * 0.12
  gsap.set(cursor, { x: curX, y: curY })
})
```

---

## Anime.js Recipes

### SVG Path Morph
```js
anime({ targets: '#blob path',
  d: [{ value: 'M 0 100 Q 50 0 100 100 Q 50 200 0 100' }],
  duration: 3000, easing: 'easeInOutQuad', loop: true, direction: 'alternate'
})
```

### Typing Effect
```js
const text = 'Hello, World!'
let i = 0
anime({ duration: text.length * 80, easing: 'linear',
  update: anim => {
    const chars = Math.floor((anim.progress / 100) * text.length)
    el.textContent = text.slice(0, chars) + (chars < text.length ? '|' : '')
  }
})
```

### Grid Wave
```js
anime({ targets: '.grid-item',
  scale: [{ value: 0.8 }, { value: 1.2 }, { value: 1 }],
  rotate: [{ value: '-10deg' }, { value: '10deg' }, { value: '0deg' }],
  duration: 1200, delay: anime.stagger(100, { grid: [10, 5], from: 'center' }),
  easing: 'easeInOutSine', loop: true
})
```

---

## CSS-Only Recipes

### Shimmer Skeleton
```css
.skeleton {
  background: linear-gradient(90deg, var(--color-bg-secondary) 25%, var(--color-bg-tertiary) 50%, var(--color-bg-secondary) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: var(--radius-md);
}
@keyframes shimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }
@media (prefers-reduced-motion: reduce) { .skeleton { animation: none; } }
```

### Entrance Animations
```css
@keyframes fadeUp   { from { opacity: 0; transform: translateY(20px); } }
@keyframes fadeIn   { from { opacity: 0; } }
@keyframes scaleIn  { from { opacity: 0; transform: scale(0.95); } }
@keyframes slideIn  { from { opacity: 0; transform: translateX(-20px); } }
@keyframes blurIn   { from { opacity: 0; filter: blur(8px); } }
```

### Hover Underline Draw
```css
.link { position: relative; }
.link::after {
  content: ''; position: absolute; bottom: -2px; left: 0;
  width: 100%; height: 2px; background: currentColor;
  transform: scaleX(0); transform-origin: right;
  transition: transform 0.3s var(--ease-out);
}
.link:hover::after { transform: scaleX(1); transform-origin: left; }
```
