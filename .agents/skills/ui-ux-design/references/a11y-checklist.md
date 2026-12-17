# Accessibility Audit Checklist (WCAG 2.1 AA)

## Perceivable

- [ ] All images have meaningful `alt` text (decorative images use `alt=""`)
- [ ] Color contrast: 4.5:1 for normal text, 3:1 for large text
- [ ] Color is not the ONLY way to convey information
- [ ] Videos have captions; audio has transcripts
- [ ] Page can reflow to 320px width without horizontal scroll
- [ ] Text can be resized to 200% without loss of content or functionality
- [ ] No content flashes more than 3 times per second (seizure risk)

## Operable

- [ ] ALL functionality works via keyboard alone
- [ ] No keyboard traps (except intentional modal traps with escape to exit)
- [ ] Logical tab order that follows visual/reading order
- [ ] Visible focus indicator on all interactive elements (never removed without replacement)
- [ ] Skip navigation link at top of page
- [ ] Page has descriptive `<title>`
- [ ] Timing: no auto-expiring sessions without warning (or can be extended)
- [ ] Touch targets are minimum 44×44px

## Understandable

- [ ] `<html lang="...">` is set correctly
- [ ] Language changes within content marked with `lang` attribute
- [ ] Labels are descriptive and persistent (not just placeholders)
- [ ] Error messages identify the field AND describe how to fix
- [ ] Required fields are clearly indicated
- [ ] No unexpected context changes on focus or input
- [ ] Consistent navigation across pages

## Robust

- [ ] Valid semantic HTML (`<button>` for buttons, `<a>` for links, etc.)
- [ ] `id` attributes are unique per page
- [ ] All ARIA `role`, `state`, and `property` values are valid
- [ ] Custom widgets have correct ARIA pattern (see below)
- [ ] Works with VoiceOver (macOS/iOS) and NVDA/JAWS (Windows)

---

## ARIA Patterns Quick Reference

### Disclosure (Show/Hide)
```html
<button aria-expanded="false" aria-controls="content-id">Toggle</button>
<div id="content-id" hidden>Content</div>
```

### Modal Dialog
```html
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title" aria-describedby="dialog-desc">
  <h2 id="dialog-title">Title</h2>
  <p id="dialog-desc">Description</p>
  <button aria-label="Close dialog">×</button>
</div>
```
- Focus must be trapped inside while open
- Focus returns to trigger element when closed
- Escape key closes dialog

### Tabs
```html
<div role="tablist" aria-label="Settings">
  <button role="tab" aria-selected="true" aria-controls="panel-1" id="tab-1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2" id="tab-2" tabindex="-1">Tab 2</button>
</div>
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">Content 1</div>
<div role="tabpanel" id="panel-2" aria-labelledby="tab-2" hidden>Content 2</div>
```
- Arrow keys navigate tabs, not Tab key
- Active tab: `aria-selected="true"`, others `tabindex="-1"`

### Live Regions
```html
<!-- Polite: announced when user is idle -->
<div aria-live="polite" aria-atomic="true">Cart updated: 3 items</div>

<!-- Assertive: announced immediately (use sparingly) -->
<div role="alert">Error: Please enter a valid email</div>
```

### Loading State
```html
<button aria-busy="true" aria-label="Submitting...">
  <span aria-hidden="true">⟳</span> Submitting
</button>
```

---

## Focus Management

```js
// Trap focus in modal
function trapFocus(element) {
  const focusable = element.querySelectorAll(
    'a[href], button:not([disabled]), input, select, textarea, [tabindex]:not([tabindex="-1"])'
  )
  const first = focusable[0], last = focusable[focusable.length - 1]
  element.addEventListener('keydown', e => {
    if (e.key !== 'Tab') return
    if (e.shiftKey) { if (document.activeElement === first) { last.focus(); e.preventDefault() } }
    else { if (document.activeElement === last) { first.focus(); e.preventDefault() } }
  })
  first.focus()
}

// Return focus to trigger
const triggerRef = useRef(null)
// When closing modal:
triggerRef.current?.focus()
```

## Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

```js
// In JS animations
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
if (!prefersReducedMotion) { /* run animation */ }
```
