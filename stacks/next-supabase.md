# Next.js + Supabase

Only what the combination adds: Next.js App Router projects with Supabase. Read [next.md](next.md) and [supabase.md](supabase.md) first; their rules and checklists apply too.

> **Verified against:** the versions in [next.md](next.md) and [supabase.md](supabase.md), checked 2026-12-17. Project on a newer major? Run the [version check](../README.md#version-check) first.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

- Follow the [Supabase SSR guide for Next.js](https://supabase.com/docs/guides/auth/server-side/nextjs): server client in Server Components, Route Handlers, and Server Functions; session refresh in `proxy.ts`. On Next.js 15 and earlier the file is `middleware.ts`; a `proxy.ts` there is never called, so sessions silently stop refreshing.
- Env: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. The secret key is only used in Route Handlers / Server Functions, never `NEXT_PUBLIC_*`.
- Client Components only for auth UI and realtime.
- Server code authorizes with `getClaims()` inside each Server Function and Route Handler, not only in `proxy.ts`.

---

## Checklist

- [ ] Session refresh runs in `proxy.ts` (Next.js 16+); users stay signed in across reloads
- [ ] Protected routes redirect when signed out; Server Functions reject unauthenticated calls
- [ ] Server-side auth checks use `getClaims()`, not `getSession()`
