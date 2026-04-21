# Mobile Optimization — CSS Boilerplate

Copy-paste ready CSS that implements every rule from the main SKILL.md. Use this as a foundation or reference when building any web page.

---

## Table of Contents

1. [Reset & Base](#1-reset--base)
2. [Typography System](#2-typography-system)
3. [Touch Targets](#3-touch-targets)
4. [Layout & Grid](#4-layout--grid)
5. [Navigation](#5-navigation)
6. [Forms & Inputs](#6-forms--inputs)
7. [Images & Media](#7-images--media)
8. [Animations](#8-animations)
9. [Utilities](#9-utilities)

---

## 1. Reset & Base

```css
/* ═══════════════════════════════════════════
   MOBILE-FIRST RESET & BASE
   ═══════════════════════════════════════════ */

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 16px;                /* Root = 1rem = 16px */
  -webkit-text-size-adjust: 100%; /* Prevent iOS text inflation */
  -moz-text-size-adjust: 100%;
  text-size-adjust: 100%;
  scroll-behavior: smooth;
}

body {
  min-height: 100vh;
  min-height: 100dvh;             /* Dynamic viewport height — accounts for mobile browser chrome */
  overflow-x: hidden;             /* NON-NEGOTIABLE: no horizontal scroll */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}

/* Prevent iOS zoom on input focus */
@supports (-webkit-touch-callout: none) {
  input, select, textarea {
    font-size: 16px !important;
  }
}
```

---

## 2. Typography System

```css
/* ═══════════════════════════════════════════
   FLUID TYPOGRAPHY SYSTEM
   Uses clamp() for smooth scaling.
   Mobile min → Fluid middle → Desktop max
   ═══════════════════════════════════════════ */

:root {
  /* --- Type Scale --- */
  --font-xs:    clamp(0.75rem, 0.7rem + 0.25vw, 0.8125rem);    /* 12→13px  — badges, fine print */
  --font-sm:    clamp(0.875rem, 0.84rem + 0.15vw, 0.9375rem);   /* 14→15px  — captions, small text (absolute minimum readable) */
  --font-base:  clamp(1rem, 0.95rem + 0.25vw, 1.125rem);        /* 16→18px  — body text */
  --font-lg:    clamp(1.125rem, 1rem + 0.5vw, 1.25rem);         /* 18→20px  — large body, nav links */
  --font-xl:    clamp(1.25rem, 1rem + 1vw, 1.5rem);             /* 20→24px  — H4, subheadings */
  --font-2xl:   clamp(1.375rem, 0.95rem + 1.5vw, 2rem);         /* 22→32px  — H3 */
  --font-3xl:   clamp(1.5rem, 0.85rem + 2.5vw, 2.5rem);        /* 24→40px  — H2 */
  --font-4xl:   clamp(1.75rem, 0.8rem + 3.5vw, 3.5rem);        /* 28→56px  — H1 hero */
  --font-5xl:   clamp(2rem, 0.5rem + 5vw, 4.5rem);             /* 32→72px  — Display / hero headline */

  /* --- Line Heights --- */
  --leading-tight:   1.2;   /* Headings */
  --leading-snug:    1.3;   /* Subheadings */
  --leading-normal:  1.5;   /* Body text mobile */
  --leading-relaxed: 1.6;   /* Body text desktop / long-form */

  /* --- Font Weights --- */
  --weight-normal:   400;
  --weight-medium:   500;
  --weight-semibold: 600;
  --weight-bold:     700;
  --weight-extrabold: 800;

  /* --- Letter Spacing --- */
  --tracking-tight:   -0.02em;  /* Large headings */
  --tracking-normal:   0;       /* Body text */
  --tracking-wide:     0.02em;  /* Subheadings, labels */
  --tracking-wider:    0.05em;  /* Uppercase text, badges */
}

/* Apply the type scale */
body {
  font-size: var(--font-base);
  line-height: var(--leading-normal);
  font-weight: var(--weight-normal);
  letter-spacing: var(--tracking-normal);
}

h1, .h1 {
  font-size: var(--font-4xl);
  line-height: var(--leading-tight);
  font-weight: var(--weight-extrabold);
  letter-spacing: var(--tracking-tight);
}

h2, .h2 {
  font-size: var(--font-3xl);
  line-height: var(--leading-tight);
  font-weight: var(--weight-bold);
  letter-spacing: var(--tracking-tight);
}

h3, .h3 {
  font-size: var(--font-2xl);
  line-height: var(--leading-snug);
  font-weight: var(--weight-semibold);
}

h4, .h4 {
  font-size: var(--font-xl);
  line-height: var(--leading-snug);
  font-weight: var(--weight-semibold);
  letter-spacing: var(--tracking-wide);
}

h5, .h5 {
  font-size: var(--font-lg);
  line-height: var(--leading-snug);
  font-weight: var(--weight-medium);
  letter-spacing: var(--tracking-wide);
}

h6, .h6 {
  font-size: var(--font-base);
  line-height: var(--leading-normal);
  font-weight: var(--weight-semibold);
  letter-spacing: var(--tracking-wider);
  text-transform: uppercase;
}

p {
  margin-bottom: 1em;
  max-width: 65ch;  /* Optimal line length for readability */
}

small, .text-sm {
  font-size: var(--font-sm);
}

.text-xs {
  font-size: var(--font-xs);
}

/* Subheading differentiation — when a subheading risks
   looking too similar to body text, use style + spacing */
.subheading {
  font-size: var(--font-lg);
  font-weight: var(--weight-medium);
  font-style: italic;
  letter-spacing: var(--tracking-wide);
  opacity: 0.85;
}
```

---

## 3. Touch Targets

```css
/* ═══════════════════════════════════════════
   TOUCH-SAFE INTERACTIVE ELEMENTS
   Minimum 44×44px on all tap targets
   ═══════════════════════════════════════════ */

:root {
  --touch-min: 44px;
  --touch-gap: 8px;  /* Minimum space between adjacent targets */
}

/* Buttons */
button,
.btn,
[role="button"] {
  min-height: var(--touch-min);
  min-width: var(--touch-min);
  padding: 12px 24px;
  font-size: var(--font-base);  /* 16px — match body */
  cursor: pointer;
  touch-action: manipulation;   /* Removes 300ms tap delay */
  -webkit-tap-highlight-color: transparent;
}

/* Full-width CTA on mobile */
@media (max-width: 639px) {
  .btn-primary,
  .btn-cta {
    width: 100%;
    display: block;
    text-align: center;
    padding: 16px 24px;
  }
}

/* Icon-only buttons — visual is small, hit area is large */
.icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: var(--touch-min);
  min-height: var(--touch-min);
  padding: 10px;
  background: none;
  border: none;
}

/* Links in body text — expand vertical tap area */
a {
  padding: 4px 0;
  touch-action: manipulation;
  -webkit-tap-highlight-color: rgba(0, 0, 0, 0.1);
}

/* Navigation links — bigger targets */
nav a,
.nav-link {
  display: flex;
  align-items: center;
  min-height: 48px;
  padding: 12px 16px;
  font-size: var(--font-lg);
}

/* Remove hover effects on touch devices */
@media (hover: none) {
  button:hover,
  a:hover,
  .btn:hover {
    /* Reset any hover transforms/shadows */
  }
}

/* Gate hover effects to pointer devices */
@media (hover: hover) and (pointer: fine) {
  .btn:hover {
    transform: translateY(-2px);
    transition: transform 200ms ease-out;
  }

  .card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
    transition: transform 250ms ease-out, box-shadow 250ms ease-out;
  }
}
```

---

## 4. Layout & Grid

```css
/* ═══════════════════════════════════════════
   LAYOUT SYSTEM — 8px Grid
   Mobile-first, single-column base
   ═══════════════════════════════════════════ */

:root {
  /* --- Spacing Scale (8px base) --- */
  --space-1:  4px;     /* Half-step for tight needs */
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  20px;
  --space-6:  24px;
  --space-7:  32px;
  --space-8:  40px;
  --space-9:  48px;
  --space-10: 56px;
  --space-11: 64px;
  --space-12: 80px;
  --space-13: 96px;
  --space-14: 120px;

  /* --- Container --- */
  --container-padding-mobile:  20px;
  --container-padding-tablet:  32px;
  --container-padding-desktop: 40px;
  --container-max-width: 1280px;
}

/* Container */
.container {
  width: 100%;
  max-width: var(--container-max-width);
  margin-left: auto;
  margin-right: auto;
  padding-left: var(--container-padding-mobile);
  padding-right: var(--container-padding-mobile);
}

@media (min-width: 768px) {
  .container {
    padding-left: var(--container-padding-tablet);
    padding-right: var(--container-padding-tablet);
  }
}

@media (min-width: 1024px) {
  .container {
    padding-left: var(--container-padding-desktop);
    padding-right: var(--container-padding-desktop);
  }
}

/* Section spacing */
section,
.section {
  padding-top: var(--space-9);      /* 48px on mobile */
  padding-bottom: var(--space-9);
}

@media (min-width: 768px) {
  section,
  .section {
    padding-top: var(--space-12);   /* 80px on tablet+ */
    padding-bottom: var(--space-12);
  }
}

@media (min-width: 1024px) {
  section,
  .section {
    padding-top: var(--space-13);   /* 96px on desktop */
    padding-bottom: var(--space-13);
  }
}

/* Auto-responsive grid */
.grid {
  display: grid;
  grid-template-columns: 1fr;       /* Single column on mobile */
  gap: var(--space-6);               /* 24px gap */
}

@media (min-width: 640px) {
  .grid-2 { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 768px) {
  .grid-3 { grid-template-columns: repeat(3, 1fr); }
}

@media (min-width: 1024px) {
  .grid-4 { grid-template-columns: repeat(4, 1fr); }
}

/* Auto-fit grid — collapses naturally based on content */
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--space-6);
}

/* Flex row that wraps on mobile */
.flex-row {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-4);
}

/* Stack everything on mobile */
@media (max-width: 639px) {
  .flex-row {
    flex-direction: column;
  }
}

/* Card component spacing */
.card {
  padding: var(--space-4);           /* 16px on mobile */
  border-radius: 12px;
}

@media (min-width: 768px) {
  .card {
    padding: var(--space-6);         /* 24px on tablet */
  }
}

@media (min-width: 1024px) {
  .card {
    padding: var(--space-7);         /* 32px on desktop */
  }
}
```

---

## 5. Navigation

```css
/* ═══════════════════════════════════════════
   MOBILE NAVIGATION
   ═══════════════════════════════════════════ */

/* Hamburger button */
.menu-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  padding: 12px;
  background: none;
  border: none;
  cursor: pointer;
  z-index: 1001;
}

@media (min-width: 1024px) {
  .menu-toggle {
    display: none;  /* Hide on desktop */
  }
}

/* Mobile menu overlay */
.mobile-nav {
  position: fixed;
  inset: 0;
  z-index: 1000;
  background: rgba(0, 0, 0, 0.95);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  display: flex;
  flex-direction: column;
  padding: 80px var(--container-padding-mobile) var(--space-9);
  overflow-y: auto;
  transform: translateX(100%);
  transition: transform 300ms ease-out;
}

.mobile-nav.open {
  transform: translateX(0);
}

/* Menu items — generous touch targets */
.mobile-nav a {
  display: block;
  padding: 16px 0;
  font-size: var(--font-lg);
  min-height: 48px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  text-decoration: none;
}

/* Lock body scroll when menu is open */
body.menu-open {
  overflow: hidden;
  position: fixed;
  width: 100%;
}

/* Sticky bottom CTA bar for landing pages */
.sticky-cta {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 900;
  padding: 12px var(--container-padding-mobile);
  padding-bottom: calc(12px + env(safe-area-inset-bottom));  /* iPhone notch safe */
  background: rgba(0, 0, 0, 0.95);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  transform: translateY(100%);
  transition: transform 300ms ease-out;
}

.sticky-cta.visible {
  transform: translateY(0);
}
```

---

## 6. Forms & Inputs

```css
/* ═══════════════════════════════════════════
   MOBILE-OPTIMIZED FORMS
   ═══════════════════════════════════════════ */

/* All inputs — 16px font to prevent iOS zoom */
input,
select,
textarea {
  width: 100%;
  min-height: 48px;
  padding: 12px 16px;
  font-size: 16px;                   /* CRITICAL: prevents iOS zoom */
  font-size: max(16px, 1rem);        /* Respects user preferences */
  line-height: 1.5;
  border: 1.5px solid rgba(0, 0, 0, 0.2);
  border-radius: 8px;
  background: #fff;
  appearance: none;
  -webkit-appearance: none;
  transition: border-color 200ms ease;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: var(--color-primary, #2563eb);
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

/* Labels — always above the field on mobile */
label {
  display: block;
  font-size: var(--font-sm);
  font-weight: var(--weight-medium);
  margin-bottom: var(--space-2);
}

/* Form group spacing */
.form-group {
  margin-bottom: var(--space-5);     /* 20px between fields */
}

/* Textarea */
textarea {
  min-height: 120px;
  resize: vertical;
}

/* Select dropdown arrow */
select {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='%23666' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  background-size: 18px;
  padding-right: 44px;
}

/* Checkbox & Radio — make label tappable */
.checkbox-group,
.radio-group {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  min-height: var(--touch-min);
  padding: var(--space-2) 0;
  cursor: pointer;
}

.checkbox-group input,
.radio-group input {
  width: 20px;
  height: 20px;
  min-height: unset;
  flex-shrink: 0;
}

/* Inline validation */
.field-error {
  font-size: var(--font-sm);
  color: #dc2626;
  margin-top: var(--space-1);
}

/* Submit button — full width on mobile */
.form-submit {
  width: 100%;
  min-height: 52px;
  padding: 14px 32px;
  font-size: var(--font-base);
  font-weight: var(--weight-semibold);
  border-radius: 8px;
  border: none;
  cursor: pointer;
  margin-top: var(--space-6);
}
```

---

## 7. Images & Media

```css
/* ═══════════════════════════════════════════
   RESPONSIVE IMAGES & MEDIA
   ═══════════════════════════════════════════ */

img,
picture,
video,
canvas,
svg {
  display: block;
  max-width: 100%;
  height: auto;
}

/* Prevent layout shift — declare aspect ratio */
.img-responsive {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: 8px;
}

.img-square {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
}

.img-portrait {
  width: 100%;
  aspect-ratio: 3 / 4;
  object-fit: cover;
}

/* Hero image — taller on mobile */
.hero-img {
  width: 100%;
  aspect-ratio: 4 / 3;              /* Taller on mobile */
  object-fit: cover;
}

@media (min-width: 768px) {
  .hero-img {
    aspect-ratio: 16 / 9;           /* Wider on desktop */
  }
}

/* Responsive video embed */
.video-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  border-radius: 12px;
  overflow: hidden;
}

.video-wrapper iframe {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border: 0;
}

/* Responsive tables — horizontal scroll on mobile */
.table-wrapper {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  border-radius: 8px;
}

.table-wrapper table {
  min-width: 600px;                   /* Prevents cramping */
}
```

---

## 8. Animations

```css
/* ═══════════════════════════════════════════
   MOBILE-SAFE ANIMATIONS
   GPU-accelerated only (transform + opacity)
   ═══════════════════════════════════════════ */

/* Scroll-reveal entrance */
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 400ms ease-out, transform 400ms ease-out;
  will-change: transform, opacity;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger children */
.reveal-stagger > * {
  opacity: 0;
  transform: translateY(16px);
  transition: opacity 350ms ease-out, transform 350ms ease-out;
}

.reveal-stagger.visible > *:nth-child(1) { transition-delay: 0ms; }
.reveal-stagger.visible > *:nth-child(2) { transition-delay: 80ms; }
.reveal-stagger.visible > *:nth-child(3) { transition-delay: 160ms; }
.reveal-stagger.visible > *:nth-child(4) { transition-delay: 240ms; }
.reveal-stagger.visible > *:nth-child(5) { transition-delay: 320ms; }
.reveal-stagger.visible > *:nth-child(6) { transition-delay: 400ms; }

.reveal-stagger.visible > * {
  opacity: 1;
  transform: translateY(0);
}

/* Fade in */
.fade-in {
  opacity: 0;
  transition: opacity 300ms ease-out;
}

.fade-in.visible {
  opacity: 1;
}

/* Scale up */
.scale-in {
  opacity: 0;
  transform: scale(0.95);
  transition: opacity 300ms ease-out, transform 300ms ease-out;
}

.scale-in.visible {
  opacity: 1;
  transform: scale(1);
}

/* Skeleton loading placeholder */
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.skeleton {
  background: linear-gradient(90deg,
    rgba(0,0,0,0.06) 25%,
    rgba(0,0,0,0.10) 50%,
    rgba(0,0,0,0.06) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

/* CRITICAL: Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }

  .reveal,
  .reveal-stagger > *,
  .fade-in,
  .scale-in {
    opacity: 1 !important;
    transform: none !important;
  }
}
```

---

## 9. Utilities

```css
/* ═══════════════════════════════════════════
   MOBILE UTILITY CLASSES
   ═══════════════════════════════════════════ */

/* Hide on mobile, show on desktop */
.desktop-only {
  display: none !important;
}
@media (min-width: 1024px) {
  .desktop-only {
    display: block !important;
  }
}

/* Show on mobile, hide on desktop */
.mobile-only {
  display: block !important;
}
@media (min-width: 1024px) {
  .mobile-only {
    display: none !important;
  }
}

/* Safe area padding for notched phones */
.safe-area-bottom {
  padding-bottom: env(safe-area-inset-bottom);
}

.safe-area-top {
  padding-top: env(safe-area-inset-top);
}

/* Text truncation */
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Visually hidden but accessible to screen readers */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

/* Disable text selection on interactive elements */
.no-select {
  -webkit-user-select: none;
  user-select: none;
}

/* Smooth scroll container */
.scroll-smooth {
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}
```
