# Astro + Supabase

Only what the combination adds: Astro projects with Supabase auth, database, or storage. Read [astro.md](astro.md) and [supabase.md](supabase.md) first; their rules and checklists apply too.

> **Verified against:** the versions in [astro.md](astro.md) and [supabase.md](supabase.md), checked 2026-12-17. Project on a newer major? Run the [version check](../README.md#version-check) first.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

- Follow the [Astro + Supabase quickstart](https://supabase.com/docs/guides/getting-started/quickstarts/astro) for client vs server usage.
- Create the server client from `Astro.cookies` and refresh the session in middleware (`src/middleware.ts`) or endpoints.
- Routes that read the session are server-rendered (`export const prerender = false`, or `output: "server"`) with an adapter.
- Keep Supabase calls in `.astro` frontmatter or API routes. Use `client:*` islands only for auth UI that needs the browser session; islands get the publishable key (`PUBLIC_SUPABASE_PUBLISHABLE_KEY`), never the secret key.

---

## Checklist

- [ ] Protected routes are server-rendered and redirect when signed out
- [ ] Session survives a full reload and refreshes after token expiry
- [ ] No secret key in any `client:*` island or `PUBLIC_` env var
