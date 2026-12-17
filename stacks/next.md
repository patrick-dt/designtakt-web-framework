# Next.js

Rules and checklist for every Next.js App Router project. Combinations add to this file: [next-supabase.md](next-supabase.md).

> **Verified against:** `next@16.5`, checked 2026-12-17. Project on a newer major? Run the [version check](../README.md#version-check) first.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

### Data and rendering

- Server Components and Route Handlers for data; Client Components only where interaction needs them. Keep client components small; profile re-renders if interactions feel sluggish.
- Secrets never go in `NEXT_PUBLIC_*` variables. Those are inlined into the client bundle.
- Route Handlers for webhooks (e.g. Stripe) stay separate from page data fetching.

### Proxy

- [`proxy.ts`](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) replaces `middleware.ts` since Next.js 16. Upgrading: `npx @next/codemod@canary middleware-to-proxy .`
- Use it for request-level work only (session refresh, redirects, headers). Give it a `matcher` that skips `_next/static`, `_next/image`, and public assets.
- Server Functions are POST requests to the route that uses them. A matcher change can silently drop proxy coverage, so verify auth inside every Server Function too.

### Interaction

- Hydration-safe inputs: focus and value must not reset after hydration.
- URL as state: filters, tabs, pagination in the URL (shareable; Back/Forward works).
- Optimistic updates where appropriate: update UI immediately; roll back on failure.
- Suspense / loading: minimum show delay (about 150 to 300 ms) to avoid flicker on fast responses.

---

## Checklist

- [ ] No secrets in `NEXT_PUBLIC_*` (search the built client bundle)
- [ ] `proxy.ts` matcher excludes static files, image optimization, and public assets
- [ ] Every Server Function checks auth itself
- [ ] Cached / ISR pages show fresh content after a data change (revalidation tested)
