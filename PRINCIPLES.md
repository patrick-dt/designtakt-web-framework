# Web Principles

Single source of truth for shared build rules.

> **Verified against:** `tailwindcss@4.3`, `gsap@3.15`, checked 2026-12-17. Project on a newer major? Run the [version check](README.md#version-check) first.

Pre-launch checklist: [PRELAUNCH.md](PRELAUNCH.md).

1. Follow **Dev Principles** while building.
2. Read the [stack files](#stack-addenda) for your stack.
3. Before launch, walk [PRELAUNCH.md](PRELAUNCH.md) (**All projects**), then only the checklist sections that match your stack.

---

## Stack addenda

Base files (`astro`, `next`, `sanity`, `supabase`) hold the rules and checklist for one technology. Combination files hold only what a pair adds, so read the base files too.

| Stack | Read | Checklists to walk |
|-------|------|-------------------|
| Astro only | [astro.md](stacks/astro.md) | [All projects](PRELAUNCH.md) → [Astro](stacks/astro.md#checklist) |
| Astro + Sanity | [astro.md](stacks/astro.md), [sanity.md](stacks/sanity.md), [astro-sanity.md](stacks/astro-sanity.md) | [All projects](PRELAUNCH.md) → [Sanity](stacks/sanity.md#checklist) → [Astro](stacks/astro.md#checklist) → [Astro + Sanity](stacks/astro-sanity.md#checklist) |
| Astro + Supabase | [astro.md](stacks/astro.md), [supabase.md](stacks/supabase.md), [astro-supabase.md](stacks/astro-supabase.md) | [All projects](PRELAUNCH.md) → [Supabase](stacks/supabase.md#checklist) → [Astro](stacks/astro.md#checklist) → [Astro + Supabase](stacks/astro-supabase.md#checklist) |
| Next.js + Supabase | [next.md](stacks/next.md), [supabase.md](stacks/supabase.md), [next-supabase.md](stacks/next-supabase.md) | [All projects](PRELAUNCH.md) → [Supabase](stacks/supabase.md#checklist) → [Next.js](stacks/next.md#checklist) → [Next.js + Supabase](stacks/next-supabase.md#checklist) |

Every stack file starts with a **Verified against** line. Before applying it, run the [version check](README.md#version-check).

---

## Dev Principles

- Fluid sizing. Prefer relative units over fixed.
- Size in `rem`. Write no `px` values except borders and outlines. Thresholds given in `px` below (hit targets, input font size, breakpoints) are minimums to check, not values to write.
- A11y: semantic HTML, contrast, [`focus-visible`](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible).
- One `h1` per page; heading order without skips.
- Interactive elements: keyboard reachable + visible focus.
- Optimize images (size, format, lazy-load below fold).
- No ugly / auto-generated class names (e.g. `DivBlock234`).
- Prefer reuse over one-off markup.
- No em dashes in copy. Use commas, colons, or separate sentences instead.

### Local preview

- Extra `dev` servers are not a framework need. They appear because Cursor and agents treat `npm run dev` as a default step without checking whether this project is already served.
- HMR is enough. A running process at the default URL picks up file changes on its own. A second server does nothing useful except occupy the next ports (`4322`, `4323`, … once Astro's `4321` is taken).
- Before starting anything, check existing terminals and open the URL already serving this project.
- Defaults (unless the project overrides them): Astro [`http://localhost:4321/`](http://localhost:4321/), Next.js [`http://localhost:3000/`](http://localhost:3000/), Sanity Studio [`http://localhost:3333/`](http://localhost:3333/).
- Same port can be two processes: `localhost` often binds IPv6 (`::1`), `--host 127.0.0.1` binds IPv4. They are not the same server. Don't treat two `:4321` listeners as duplicates; don't kill one to "clean up."
- Open the host the process bound to. Printed URL or `--host 127.0.0.1` → `http://127.0.0.1:<port>/`; otherwise `http://localhost:<port>/`. A response on `localhost:<port>` is not proof *this* project is already served: match cwd/command, then reuse that URL.
- If the default port belongs to a *different* project, do not kill that server. Use the next free port, or the URL this project's already-running server printed.
- Start `dev` only when nothing is serving this project.
- Use the framework's own check when it has one: Astro 7+ has `astro dev status` (see [astro.md](stacks/astro.md#local-preview)).

### Markup / layout

- Landmark outside, container inside: `<section>` (or `header` / `nav` / `main` / `article` / `aside` / `footer`) wraps a site-wide container, not the reverse.
- Landmarks for meaning: `<section>` only for a thematic block with its own heading. Generic wrappers stay `div`.
- One `<main>` per page. Don't wrap `header` / `footer` / `nav` in extra `<section>`s.
- Container is site-wide: one component or utility (`max-width`, horizontal padding, centering). Don't re-invent per block.
- Full-bleed bands (hero, background) stay full width; put the container only around the inner content.

### Content / data files

- Central `data.ts` (or `content.ts` / similar) is for site-wide, rarely-edited facts only: business address, social links, org name, phone.
- Page copy stays in the page or component: headlines, body, FAQs, testimonials, nav labels, section text.
- Content that editors will change often belongs in the CMS, not a TypeScript file.

### Interactions

- Links are links: use `<a>` (or framework `<Link>`) for navigation, not `<button>` or `<div>`.
- Hit targets: visual target < 24px → expand to ≥ 24px; on mobile ≥ 44px.
- Never disable browser zoom (no `maximum-scale=1` viewport hacks).
- Modals, menus, dialogs: trap focus while open; return focus on close ([WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)).
- Semantics before ARIA: prefer native elements (`button`, `label`, `table`) over `aria-*`.
- Icon-only controls need an accessible name (`aria-label` or visible text).
- Status cues beyond color: errors, success, and warnings include text, not color alone.
- Sticky headers, overlays, and fixed UI must not obscure the focused element.

### CSS / Tailwind

- Utility-first ([Tailwind](https://tailwindcss.com/docs)). Custom CSS only when utilities can't.
- Colors via design tokens / CSS vars (e.g. `--color-*`). No raw hex in components. Never invent or approximate colors: use only defined brand values, copied exactly. A lookalike hex (`#1A1A1A` vs `#111111`) is off-brand. If a needed color is missing from the palette, ask. Do not invent a close shade.
- Spacing via scale / tokens; no magic numbers.
- Typography via project `text-*` / type scale. No ad-hoc font sizes.
- Fonts: load once (e.g. `@font-face`); use designated font utilities only.
- Breakpoints: Tailwind defaults `md:` (`48rem`, 768px), `lg:` (`64rem`, 1024px) unless the project defines otherwise.
- Pair `:hover` with `:focus-visible` on interactive elements.
- Avoid `!important` unless overriding third-party.
- Keep class lists readable; extract repeated patterns into components.
- [`scroll-margin-top`](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-margin-top) on anchored headings (in-page nav / TOC links).
- `touch-action: manipulation` on tap controls (reduces double-tap zoom delay).

### Motion

- CSS first for hover, focus, simple transitions, and sticky/stacking scroll effects (`transition`, `@keyframes`, `position: sticky`).
- No JS for motion unless CSS can't do it (timeline, scroll-driven, sequenced, interruptible).
- When JS is needed: [GSAP](https://gsap.com/docs/v3/). Use clear easing (e.g. `power2.out`, `power3.inOut`); avoid linear unless intentional.
- Prefer `autoAlpha` over `opacity` (also toggles `visibility`).
- Prefer transforms + `autoAlpha` over layout props (`top`, `height`, etc.).
- Never `transition: all`: animate only intended properties (`opacity`, `transform`, etc.).
- Use `gsap.matchMedia()` for breakpoint-specific motion.
- Kill / clean up GSAP on unmount or page leave (no orphaned tweens / ScrollTriggers).
- Respect [`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion): reduce or disable non-essential motion.
