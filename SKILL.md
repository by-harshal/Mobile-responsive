---
name: mobile-optimization
description: Optimize any website, landing page, or UI element for mobile devices. Use this skill whenever building, reviewing, or refining HTML/CSS for mobile responsiveness — including font sizing, touch targets, spacing, navigation, forms, images, animations, and performance. Apply it proactively any time you generate a webpage, landing page, section, or component, even if the user doesn't explicitly mention "mobile." Every web asset created through Antigravity must be mobile-optimized by default.
---

# Mobile Optimization Skill

This skill ensures every website, landing page, and UI component you create delivers a premium mobile experience across all device sizes. Mobile is not an afterthought — it is the primary design surface. Over 60% of web traffic is mobile, so every element you build must look and feel native-quality on small screens.

**When to apply this skill:** Always. Every time you write HTML and CSS — whether it's a full landing page, a single section, a component, or a quick prototype — apply these rules automatically. You don't need the user to ask for "mobile optimization"; it's built into how you work.

---

## 1. Typography

Good mobile typography is the single most impactful thing you can control. Phones are held closer to the eyes than monitors, so type can be smaller — but it must remain effortlessly readable.

### Font Size Rules

| Element | Mobile Size | Desktop Size | Notes |
|:---|:---|:---|:---|
| **Body text** | `16px` (1rem) | 16–18px | Never go below 14px for any visible text |
| **Small / caption text** | `14px` (0.875rem) | 14px | Absolute minimum for any readable text |
| **H1 (page title)** | `28–32px` | 40–56px | Scale down from desktop; still must feel bold |
| **H2 (section heading)** | `22–26px` | 32–40px | ~1.3–1.5× body size for clear hierarchy |
| **H3 (subheading)** | `18–20px` | 24–28px | Differentiate from body with weight/style, not just size |
| **H4–H6** | `16–18px` | 18–22px | Use bold weight or letter-spacing to separate from body |
| **Button text** | `16px` | 16px | Match body size; never smaller |
| **Input field text** | `16px` | 16px | iOS zooms on inputs below 16px — always use 16px minimum |
| **Nav links** | `16–18px` | 14–16px | Larger on mobile for fat-finger friendliness |

### The 1.3× Heading Rule

The user's guideline: headings should be approximately **1.3× the body text size**. This creates just enough visual contrast without overwhelming a small screen.

- Body: 16px → Heading: ~21px (round to 20 or 22px)
- Body: 18px → Heading: ~23px (round to 24px)

For subheadings that risk looking too similar to body text, don't just make them slightly bigger — use **formatting differentiators**: italic style, letter-spacing (`0.02–0.05em`), uppercase transforms, a different font weight (600 vs 400), or a subtle color shift.

### Fluid Typography with clamp()

Instead of hard media-query jumps, use `clamp()` for smooth scaling between mobile and desktop:

```css
/* Body text: 16px on mobile, scales to 18px on desktop */
body {
  font-size: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
}

/* H1: 28px on mobile, scales to 48px on desktop */
h1 {
  font-size: clamp(1.75rem, 1rem + 3vw, 3rem);
}

/* H2: 22px on mobile, scales to 36px on desktop */
h2 {
  font-size: clamp(1.375rem, 0.85rem + 2.2vw, 2.25rem);
}

/* H3: 18px on mobile, scales to 24px on desktop */
h3 {
  font-size: clamp(1.125rem, 0.9rem + 1vw, 1.5rem);
}
```

> **Accessibility note:** Always combine `vw` units with `rem` in the preferred value (e.g., `0.95rem + 0.25vw`) so the text still responds to browser zoom and user font-size preferences. Never use `vw` alone.

### Line Height & Spacing

- **Body line-height:** `1.5` to `1.6` on mobile (slightly more generous than desktop's 1.4–1.5)
- **Heading line-height:** `1.2` to `1.3` — tighter keeps multi-line headings compact
- **Paragraph spacing:** `1em` to `1.25em` margin-bottom between paragraphs
- **Letter-spacing body:** `0` to `0.01em` — don't over-space body text on mobile
- **Max line width:** Limit body text to `65–75 characters` per line (`max-width: 38em` or similar)

---

## 2. Touch Targets

Mobile users interact with thumbs and fingers, not precise mouse pointers. Every interactive element must be comfortably tappable.

### Minimum Sizes (non-negotiable)

| Standard | Minimum Touch Target |
|:---|:---|
| **Apple HIG (iOS)** | 44 × 44 points |
| **Material Design (Android)** | 48 × 48 dp |
| **WCAG 2.2 (accessibility)** | 24 × 24 CSS px (minimum), 44 × 44 px (recommended) |
| **Your default** | **44 × 44 px** — use this as your baseline |

### Implementation Rules

- **Buttons:** Minimum height `44px`, minimum padding `12px 24px`. On mobile, full-width buttons (`width: 100%`) are often better than inline buttons.
- **Links in text:** Add vertical padding (`padding: 8px 0`) so the tap area extends above and below the text.
- **Icon buttons:** Even if the icon is 24px, the touch target must be 44px. Use padding to expand the hit area:
  ```css
  .icon-btn {
    padding: 10px; /* 24px icon + 10px padding on each side = 44px target */
    min-width: 44px;
    min-height: 44px;
  }
  ```
- **Spacing between targets:** Maintain at least `8px` gap between adjacent tap targets to prevent mis-taps. For critical actions (like "Delete" next to "Save"), use `16px+` spacing.
- **Checkbox / radio labels:** Make the entire label tappable, not just the tiny input element. Use `<label>` wrapping or `for` attributes.

### Thumb Zone Awareness

The bottom third of a phone screen is the easiest area to reach with the thumb. Place primary call-to-action buttons and critical navigation in this zone when possible.

- **Sticky bottom CTAs:** For landing pages, a fixed bottom bar with the primary CTA is highly effective on mobile.
- **Bottom navigation:** Preferred over top hamburger menus for apps and app-like pages.
- **Avoid top-right actions:** The hardest area for right-handed thumb use.

---

## 3. Layout & Spacing

### The 8px Grid

Use an **8px base unit** for all spacing (margins, padding, gaps). This creates visual harmony and consistency:

- `8px` — tight spacing (between related items)
- `16px` — standard spacing (padding inside cards, between form fields)
- `24px` — medium spacing (section sub-groups)
- `32px` — generous spacing (between content blocks)
- `48px` — large spacing (between major sections on mobile)
- `64px–80px` — section breaks on mobile (vs 96–120px on desktop)

### Mobile Layout Rules

1. **Single column by default.** On screens under 640px, almost everything should stack into a single column. Two-column layouts on a 375px screen feel cramped.

2. **Section padding:** Use `padding: 48px 20px` for major sections on mobile (vs `80px 40px` on desktop). The `20px` horizontal padding prevents content from touching screen edges.

3. **Card padding:** `16px` to `20px` inside cards on mobile. Don't use the desktop's `32px`+ padding on small screens.

4. **Grid to stack:** For multi-column grids, use CSS Grid with `auto-fit` and `minmax` to naturally collapse:
   ```css
   .grid {
     display: grid;
     grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
     gap: 24px;
   }
   ```

5. **Horizontal scroll prevention:** Always set `overflow-x: hidden` on the `body` or root container and test that nothing causes horizontal scroll. A common culprit is elements wider than the viewport (images, tables, code blocks).

6. **Full-bleed images:** Images should span the full width on mobile. Use `width: 100%; height: auto;` and `max-width: 100%`.

### Breakpoint Strategy

Use content-based breakpoints, but these ranges are reliable defaults:

```css
/* Mobile-first: base styles are for mobile */

/* Small tablets / large phones */
@media (min-width: 640px) { }

/* Tablets */
@media (min-width: 768px) { }

/* Small laptops */
@media (min-width: 1024px) { }

/* Desktops */
@media (min-width: 1280px) { }

/* Large screens */
@media (min-width: 1536px) { }
```

**Always write mobile-first CSS.** The base (un-media-queried) styles define the mobile layout. Use `min-width` media queries to add complexity for larger screens.

---

## 4. Navigation

### Mobile Navigation Patterns

- **Hamburger menu:** Standard for content-heavy sites. The menu overlay should be full-screen or a slide-in drawer, with large tap targets (min 48px height per link) and generous spacing.
- **Bottom tab bar:** Best for apps or sites with 3–5 primary sections. Fixed to the bottom, with icons + labels.
- **Flat service list:** For service pages, avoid nested accordions. Show a flat, scrollable list of all services — each item at least 48px tall.

### Mobile Menu Checklist

- [ ] Menu trigger button is at least 44×44px
- [ ] Menu items have at least 48px height
- [ ] Menu items have at least 16px vertical padding
- [ ] Close button is obvious and at least 44×44px
- [ ] Menu can be closed by tapping outside (overlay dismiss)
- [ ] Body scroll is locked when menu is open
- [ ] Menu animates smoothly (slide or fade, 200–300ms, ease-out)
- [ ] Current page is highlighted in the menu

---

## 5. Forms & Inputs

Mobile forms are where users abandon most. Make them frictionless.

### Input Field Rules

- **Font size: 16px minimum.** iOS Safari auto-zooms on focus if the input font is below 16px. This is jarring. Always use `font-size: 16px` or `1rem` on inputs.
  ```css
  input, select, textarea {
    font-size: 16px; /* Prevents iOS zoom */
    font-size: max(16px, 1rem); /* Safety — respects user preferences */
  }
  ```
- **Input height:** Minimum `48px` (matching touch target guidelines)
- **Input padding:** `12px 16px` for comfortable text entry
- **Label position:** Above the field, not beside it. Side-by-side labels waste horizontal space on mobile.
- **Input width:** Full-width (`width: 100%`) on mobile screens under 640px.

### Form UX Enhancements

- Use `inputmode` attributes for appropriate mobile keyboards:
  ```html
  <input type="email" inputmode="email">
  <input type="tel" inputmode="tel">
  <input type="text" inputmode="numeric" pattern="[0-9]*"> <!-- for numbers -->
  <input type="url" inputmode="url">
  ```
- Use `autocomplete` attributes to help autofill
- Show inline validation errors immediately below the field
- For multi-step forms, show a progress indicator
- Place the submit button full-width at the bottom

---

## 6. Images & Media

### Responsive Image Rules

```css
img, video {
  max-width: 100%;
  height: auto;
  display: block;
}
```

- **Use aspect-ratio:** Prevent layout shift by declaring dimensions:
  ```css
  .hero-img {
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }
  ```
- **Lazy loading:** Add `loading="lazy"` to all images below the fold.
- **Hero images:** On mobile, hero sections often need a different crop (taller, portrait-oriented). Consider using `<picture>` with `<source media="(max-width: 640px)">` to serve a mobile-optimized image.
- **Background images:** For CSS backgrounds, use `background-size: cover` and `background-position: center`.

### Icon Sizing

- Minimum icon size: `20px` on mobile (but touch target must still be 44px)
- Preferred icon sizes: `24px` body content, `28px` navigation
- Use SVG for icons whenever possible — they scale perfectly

---

## 7. Animations & Transitions

### Mobile Animation Rules

1. **Keep it subtle.** Large movements that feel premium on desktop can feel nauseating on mobile. Reduce distances and amplitudes.
2. **Shorter durations:** 150–250ms for micro-interactions (hover, focus, toggle). 200–400ms for entrances (slide-in, fade-in). Avoid anything over 500ms on mobile.
3. **GPU-accelerated properties only:** Animate `transform` and `opacity` — never `width`, `height`, `top`, `left`, `margin`, or `padding`. These trigger layout recalculation and cause jank.
   ```css
   .animate-in {
     transform: translateY(20px); /* not top: 20px */
     opacity: 0;
     transition: transform 300ms ease-out, opacity 300ms ease-out;
   }
   .animate-in.visible {
     transform: translateY(0);
     opacity: 1;
   }
   ```
4. **Respect reduced motion:** Always include a `prefers-reduced-motion` media query:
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
5. **No hover-dependent animations on mobile.** Touchscreens don't have hover. Use `@media (hover: hover)` to gate hover effects:
   ```css
   @media (hover: hover) {
     .card:hover {
       transform: translateY(-4px);
       box-shadow: 0 8px 24px rgba(0,0,0,0.15);
     }
   }
   ```

---

## 8. Performance

Mobile devices have less processing power and often slower connections. Performance directly impacts bounce rate.

### Critical Performance Rules

1. **Viewport meta tag** — always include:
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1">
   ```
2. **Font loading:** Use `font-display: swap` to prevent invisible text during font load:
   ```css
   @font-face {
     font-family: 'Inter';
     src: url('inter.woff2') format('woff2');
     font-display: swap;
   }
   ```
3. **Minimize render-blocking CSS:** Inline critical above-the-fold CSS when possible.
4. **Image optimization:** Recommend WebP format, appropriate sizing (don't send a 2000px image to a 375px screen), and lazy loading.
5. **Avoid large JS on page load:** Defer non-critical scripts with `defer` or `async`.

---

## 9. Accessibility

### Mobile Accessibility Checklist

- [ ] Color contrast ratio: at least 4.5:1 for normal text, 3:1 for large text (18px+ bold or 24px+)
- [ ] Focus styles are visible and not removed (`:focus-visible` for keyboard users)
- [ ] All tap targets meet 44×44px minimum
- [ ] Text is resizable — does not break at 200% browser zoom
- [ ] No information conveyed by color alone (use icons, text, or patterns too)
- [ ] `alt` text on all meaningful images
- [ ] Proper heading hierarchy (one `h1`, then `h2`, `h3`, etc.)
- [ ] Skip-to-content link for screen readers
- [ ] ARIA labels on icon-only buttons

---

## 10. Quick-Reference CSS Boilerplate

For detailed CSS snippets and a ready-to-use mobile boilerplate, read `references/css-boilerplate.md`.

For a comprehensive checklist to audit any page for mobile readiness, read `references/mobile-checklist.md`.

---

## Summary: The Non-Negotiables

When you're building anything for the web, these are the absolute rules that must never be violated on mobile:

1. **16px minimum font size** on body text and inputs (14px absolute minimum for captions)
2. **44×44px minimum touch targets** on all interactive elements
3. **Single-column layout** under 640px width
4. **Mobile-first CSS** — base styles are for mobile, `min-width` queries add desktop
5. **`overflow-x: hidden`** — no horizontal scroll, ever
6. **`font-size: 16px`** on all form inputs (prevents iOS zoom)
7. **GPU-only animations** — `transform` and `opacity` only
8. **Reduced motion respect** — `prefers-reduced-motion` media query included
9. **Viewport meta tag** present in every HTML document
10. **4.5:1 color contrast** minimum for all text
