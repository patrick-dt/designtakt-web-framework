# Astro

Rules and checklist for every Astro project, with or without a CMS. Combinations add to this file: [astro-sanity.md](astro-sanity.md), [astro-supabase.md](astro-supabase.md).

> **Verified against:** `astro@7.5`, checked 2026-12-17. Project on a newer major? Run the [version check](../README.md#version-check) first.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

- Reusable [`.astro` components](https://docs.astro.build/en/basics/astro-components/) for repeated patterns (buttons, sections, cards).
- Use Astro [`<Image>`](https://docs.astro.build/en/guides/images/) for local / optimized images.
- Prefer static where possible; add client JS only when needed ([`client:*` directives](https://docs.astro.build/en/reference/directives-reference/#client-directives)).
- Keep page files thin; markup lives in components. Keep page-specific copy in those files, not in a central `data.ts`.
- [View Transitions](https://docs.astro.build/en/guides/view-transitions/) (`<ClientRouter />`): init scripts on `astro:page-load` (first load and every client navigation). Tear down on `astro:before-swap` (ScrollTriggers, smooth-scroll, listeners).
- Idempotent init: `WeakSet` / `WeakMap` on elements, or a `dataset` flag. Swapped DOM is new, so flags do not leak.
- Turn `<ClientRouter />` off on any route where another library owns history (e.g. Sanity preview, see [astro-sanity.md](astro-sanity.md#visual-editing-client)).
- If `astro:assets` fails to load Sharp's native bindings, externalize `sharp` in Vite (`ssr.external` and `optimizeDeps.exclude`) for the server environments. Do not bundle it.

---

## Checklist

- [ ] Client-navigated pages re-init scripts and do not leave orphaned ScrollTriggers
- [ ] Reduced-motion and preview/draft routes do not depend on the client router
