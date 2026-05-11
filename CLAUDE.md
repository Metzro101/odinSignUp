# CLAUDE.md — OdinSignUp

> AI assistant reference for this React front-end project.

---

## Project Overview

OdinSignUp is a React-based front-end application. All UI work must be
responsive-first, accessible, and follow current UX/UI best practices.

---

## Tech Stack

| Concern | Library |
|---------|---------|
| Framework | React 18+ (functional components, hooks only) |
| Styling | Tailwind CSS + Material UI (MUI) |
| Animation | Framer Motion |
| 3D (when prompted) | Three.js via `@react-three/fiber` + `@react-three/drei` |
| State | React Context / Zustand (prefer local state when possible) |
| Routing | React Router v6 |

---

## Project Structure

```
src/
  components/       # Shared, reusable UI components
    ComponentName/
      index.jsx
      ComponentName.css   # component-scoped styles
  pages/            # One folder per route/view
    PageName/
      index.jsx
      PageName.css        # page-scoped styles
  hooks/            # Custom React hooks
  context/          # Global state providers
  utils/            # Pure helper functions
  assets/           # Static images, fonts, icons
  App.jsx
  main.jsx
```

### CSS / Styling Rules

- **One CSS file per component or page** — no global monolith stylesheets.
- Use **Tailwind utility classes** for layout, spacing, and typography.
- Use **MUI components** for interactive elements (buttons, inputs, dialogs, etc.).
- Use component-scoped `.css` files only for styles not expressible via Tailwind.
- Never use inline `style={{}}` props except for dynamic values (e.g., animation targets).

---

## Responsive Design

All designs begin mobile-first and scale up to desktop.

- **Breakpoints** follow Tailwind defaults: `sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px.
- Every layout must be tested and functional at 375px (iPhone SE) and 1440px (desktop).
- Desktop layouts must not break at any intermediate width.
- Mobile-specific interactions to implement as appropriate:
  - Touch-friendly tap targets (minimum 44×44px).
  - Swipe gestures via Framer Motion `drag` or touch events.
  - Bottom-sheet / drawer patterns instead of modals where space is limited.
  - No hover-only states — pair with focus and active equivalents.

---

## UX / UI Principles

Follow current best practices from [Nielsen Norman Group](https://www.nngroup.com/) and [Material Design 3](https://m3.material.io/).

- **Clarity first** — every element has a clear purpose; remove decoration that adds noise.
- **Hierarchy** — use size, weight, and color to guide the eye; never rely on color alone.
- **Feedback** — every user action produces visible feedback within 100ms.
- **Consistency** — reuse MUI components and Tailwind tokens; don't invent one-off patterns.
- **Motion with purpose** — all Framer Motion animations convey state change, not style; keep
  durations 150–400ms; respect `prefers-reduced-motion`.

---

## Accessibility (WCAG 2.2 AA Required)

- All interactive elements must be keyboard navigable and have visible focus rings.
- Color contrast ratios: **4.5:1** for normal text, **3:1** for large text and UI components.
- Use semantic HTML (`<button>`, `<nav>`, `<main>`, `<section>`, `<article>`, etc.).
- Every image needs a descriptive `alt` attribute; decorative images use `alt=""`.
- Form inputs require associated `<label>` elements (or `aria-label`).
- Use `aria-live` regions for dynamic content updates.
- Screen reader test with VoiceOver (macOS/iOS) or NVDA (Windows) before marking complete.
- MUI components expose accessible props by default — use them (`aria-*`, `role`, etc.).

---

## Animation Guidelines (Framer Motion)

```jsx
// Respect reduced motion globally
import { useReducedMotion } from 'framer-motion';
const reduced = useReducedMotion();
const transition = reduced ? { duration: 0 } : { duration: 0.3, ease: 'easeOut' };
```

- Page transitions: fade + slight vertical slide (y: 8px → 0).
- Micro-interactions: scale or opacity only; avoid layout-affecting animations.
- Stagger lists with `staggerChildren: 0.05`.

---

## Performance Standards

All pages and components must meet these targets (measured via Lighthouse / Core Web Vitals):

| Metric | Target |
|--------|--------|
| Largest Contentful Paint (LCP) | ≤ 2.5 s |
| First Input Delay / INP | ≤ 200 ms |
| Cumulative Layout Shift (CLS) | ≤ 0.1 |
| Time to First Byte (TTFB) | ≤ 800 ms |
| Total bundle size (initial JS) | ≤ 200 KB gzipped |

### General Rules

- **Code-split every route** with `React.lazy` + `<Suspense>`.
- **Lazy-load images** with `loading="lazy"` and supply `width`/`height` to prevent layout shift.
- Prefer modern image formats (WebP / AVIF); never ship uncompressed assets.
- Tree-shake unused MUI components — import from the specific path, not the barrel:
  ```js
  import Button from '@mui/material/Button'; // correct
  import { Button } from '@mui/material';    // avoid
  ```
- Memoize expensive computations with `useMemo`; stabilize callbacks with `useCallback` only when passed as props to memoized children.

---

## 3D Visuals (Three.js — use only when explicitly prompted)

```
npm install three @react-three/fiber @react-three/drei
```

- Wrap canvas in a dedicated `<SceneName>.jsx` component inside `components/3d/`.
- Always lazy-load the scene component via `React.lazy` — never block the main bundle.
- Always provide a `<Suspense>` fallback with a lightweight placeholder.
- Use `frameloop="demand"` by default; switch to `"always"` only when continuous animation is required.
- Dispose geometries, materials, and textures on unmount to prevent memory leaks.
- Compress all 3D assets: use DRACO-compressed `.glb` for meshes, KTX2 for textures.
- Limit draw calls and polygon count; test performance on a mid-range mobile device.
- Show a progress indicator (`useProgress` from `@react-three/drei`) while assets load.

---

## Development Commands

```bash
npm install          # install dependencies
npm run dev          # start Vite dev server
npm run build        # production build
npm run lint         # ESLint check
npm run preview      # preview production build locally
```

---

## Commit Convention

```
feat: add signup form validation
fix: correct mobile nav overlap on iOS Safari
style: align button spacing with design tokens
a11y: add aria-label to icon buttons on header
```

Types: `feat` · `fix` · `style` · `a11y` · `refactor` · `chore` · `docs`
