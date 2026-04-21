# Mobile Optimization — Audit Checklist

Use this checklist to audit any webpage for mobile readiness. Go through each category and verify compliance. Every item marked as **[CRITICAL]** must pass — these are non-negotiable. Items marked **[RECOMMENDED]** are strong best practices.

---

## Viewport & Meta

- [ ] **[CRITICAL]** `<meta name="viewport" content="width=device-width, initial-scale=1">` is present
- [ ] **[CRITICAL]** No horizontal scroll on any screen width (320px to 428px)
- [ ] **[RECOMMENDED]** Page uses `100dvh` (dynamic viewport height) instead of `100vh` where full-screen layouts are needed
- [ ] **[RECOMMENDED]** `safe-area-inset` padding applied on fixed bottom elements for notched devices

---

## Typography

- [ ] **[CRITICAL]** Body text is at least `16px` (1rem)
- [ ] **[CRITICAL]** No text element is smaller than `14px` (0.875rem)
- [ ] **[CRITICAL]** Input/select/textarea font-size is at least `16px` (prevents iOS zoom)
- [ ] **[RECOMMENDED]** Headings use fluid sizing via `clamp()`
- [ ] **[RECOMMENDED]** Heading sizes follow the 1.3× rule (at least 1.3× body text)
- [ ] **[RECOMMENDED]** Body line-height is between `1.5` and `1.6`
- [ ] **[RECOMMENDED]** Heading line-height is between `1.1` and `1.3`
- [ ] **[RECOMMENDED]** Body text max-width is limited to `65ch` or `~38em`
- [ ] **[RECOMMENDED]** Google Fonts or system fonts are used (not browser defaults)
- [ ] **[RECOMMENDED]** `font-display: swap` is set on custom fonts

---

## Touch Targets

- [ ] **[CRITICAL]** All buttons are at least `44×44px`
- [ ] **[CRITICAL]** All navigation links are at least `48px` tall on mobile
- [ ] **[CRITICAL]** Spacing between adjacent touch targets is at least `8px`
- [ ] **[RECOMMENDED]** Icon-only buttons have padding expanding hit area to `44px+`
- [ ] **[RECOMMENDED]** Checkbox/radio labels are fully tappable (wrapped in `<label>`)
- [ ] **[RECOMMENDED]** `touch-action: manipulation` applied to interactive elements
- [ ] **[RECOMMENDED]** Primary CTA is in the thumb zone (bottom third of screen)

---

## Layout & Spacing

- [ ] **[CRITICAL]** Layout is single-column below `640px` for content-heavy pages
- [ ] **[CRITICAL]** Content has at least `16px` horizontal padding from screen edges (ideally `20px`)
- [ ] **[RECOMMENDED]** Spacing uses an 8px grid system (multiples of 8)
- [ ] **[RECOMMENDED]** Section padding is `48px` vertical on mobile
- [ ] **[RECOMMENDED]** Card padding is `16–20px` on mobile
- [ ] **[RECOMMENDED]** CSS is written mobile-first (`min-width` media queries, not `max-width`)
- [ ] **[RECOMMENDED]** Grid uses `auto-fit` / `minmax()` for natural collapse

---

## Navigation

- [ ] **[CRITICAL]** Mobile menu is accessible and all items are reachable
- [ ] **[CRITICAL]** Menu toggle button is at least `44×44px`
- [ ] **[CRITICAL]** Menu can be dismissed (close button or overlay tap)
- [ ] **[RECOMMENDED]** Body scroll is locked when mobile menu is open
- [ ] **[RECOMMENDED]** Menu opens/closes with smooth animation (200–300ms)
- [ ] **[RECOMMENDED]** Current page is highlighted in navigation
- [ ] **[RECOMMENDED]** Service lists use flat layout (no deep nested accordions)

---

## Forms

- [ ] **[CRITICAL]** All inputs have `font-size: 16px` minimum
- [ ] **[CRITICAL]** All inputs have `min-height: 48px`
- [ ] **[RECOMMENDED]** Labels are positioned above fields (not inline/beside)
- [ ] **[RECOMMENDED]** Inputs are full-width on mobile
- [ ] **[RECOMMENDED]** Appropriate `inputmode` attributes are used (`email`, `tel`, `numeric`, `url`)
- [ ] **[RECOMMENDED]** `autocomplete` attributes are present on common fields
- [ ] **[RECOMMENDED]** Inline validation errors are shown below the field
- [ ] **[RECOMMENDED]** Submit button is full-width and at the bottom

---

## Images & Media

- [ ] **[CRITICAL]** All images have `max-width: 100%` and `height: auto`
- [ ] **[CRITICAL]** No image causes horizontal overflow
- [ ] **[RECOMMENDED]** Images below the fold use `loading="lazy"`
- [ ] **[RECOMMENDED]** Images use `aspect-ratio` to prevent layout shift
- [ ] **[RECOMMENDED]** Hero images use a mobile-appropriate crop (taller aspect ratio)
- [ ] **[RECOMMENDED]** SVGs are used for icons (scalable, crisp at any size)
- [ ] **[RECOMMENDED]** Tables are wrapped in a horizontally scrollable container

---

## Animations & Transitions

- [ ] **[CRITICAL]** Only `transform` and `opacity` are animated (GPU-accelerated)
- [ ] **[CRITICAL]** `prefers-reduced-motion` media query is present and functional
- [ ] **[RECOMMENDED]** Animation durations are 150–400ms (nothing over 500ms)
- [ ] **[RECOMMENDED]** Hover effects are gated behind `@media (hover: hover)`
- [ ] **[RECOMMENDED]** Scroll-reveal animations use `translateY(20px)` max (subtle entrance)
- [ ] **[RECOMMENDED]** No layout-triggering animations (`width`, `height`, `top`, `left`, `margin`)

---

## Performance

- [ ] **[CRITICAL]** Page loads core content within 3 seconds on 3G
- [ ] **[RECOMMENDED]** Critical CSS is inlined or loaded first
- [ ] **[RECOMMENDED]** Non-critical JS uses `defer` or `async`
- [ ] **[RECOMMENDED]** Fonts use `font-display: swap`
- [ ] **[RECOMMENDED]** Images are optimized (WebP, appropriate dimensions)
- [ ] **[RECOMMENDED]** No unused CSS or JS is loaded on mobile

---

## Accessibility

- [ ] **[CRITICAL]** Text color contrast is at least `4.5:1` for normal text
- [ ] **[CRITICAL]** Text color contrast is at least `3:1` for large text (18px+ bold or 24px+)
- [ ] **[CRITICAL]** Focus styles are visible (`:focus-visible`)
- [ ] **[CRITICAL]** Only one `<h1>` per page with proper heading hierarchy
- [ ] **[RECOMMENDED]** All meaningful images have descriptive `alt` text
- [ ] **[RECOMMENDED]** ARIA labels on icon-only buttons
- [ ] **[RECOMMENDED]** Skip-to-content link present
- [ ] **[RECOMMENDED]** Page is fully navigable via keyboard
- [ ] **[RECOMMENDED]** No information is conveyed by color alone

---

## Device Testing Widths

Test your page at these critical widths:

| Width | Device Reference |
|:---|:---|
| **320px** | iPhone SE (smallest common phone) |
| **375px** | iPhone 12/13 Mini, iPhone SE 2/3 |
| **390px** | iPhone 14, iPhone 15 |
| **412px** | Samsung Galaxy S21–S24, Pixel 7–9 |
| **428px** | iPhone 14 Plus, iPhone 15 Plus |
| **768px** | iPad Mini, small tablets |
| **834px** | iPad Air |
| **1024px** | iPad Pro 11", small laptops |
| **1280px** | Standard laptop |
| **1440px** | Large laptop / standard desktop |
| **1920px** | Full HD desktop |

**The most critical test:** If it looks good at **320px** and **1440px**, it'll work everywhere in between.
