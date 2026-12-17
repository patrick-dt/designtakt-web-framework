# Supabase

Rules and checklist for every project using Supabase for auth, database, or storage. Combinations add to this file: [astro-supabase.md](astro-supabase.md), [next-supabase.md](next-supabase.md).

> **Verified against:** `@supabase/supabase-js@2.120`, `@supabase/ssr@0.12`, checked 2026-12-17. Project on a newer version? Run the [version check](../README.md#version-check) first (`@supabase/ssr` is `0.x`: treat minor bumps as major).

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

### Keys

- [API keys](https://supabase.com/docs/guides/api/api-keys): **publishable key** (`sb_publishable_...`) for the browser, **secret key** (`sb_secret_...`) for server code only. Never put the secret key in a public env prefix.
- The legacy `anon` and `service_role` JWT keys are deprecated (removal planned for early 2027). New projects use the new keys; migrate existing ones.

### Auth and data

- Use [`@supabase/supabase-js`](https://supabase.com/docs/reference/javascript/introduction) via [`@supabase/ssr`](https://supabase.com/docs/guides/auth/server-side) for cookie-based auth. Refresh the session on the server; the framework file that does it is in the combination file.
- On the server, protect pages and data with `getClaims()` (verifies the token), not `getSession()`.
- [RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) is the security boundary, not app-layer checks alone. Enable it on every exposed table; document and test policies for anon vs authenticated.
- SQL you write yourself (migrations, RPC functions, Edge Functions): parameterized; never concatenate user input.
- [Storage](https://supabase.com/docs/guides/storage): signed URLs for private assets; CDN/public URLs only when intentionally public.
- Realtime subscriptions cleaned up on unmount (if used).

---

## Checklist

- [ ] Publishable key in public env vars; **secret key server-only** (never in client bundle); no legacy `anon` / `service_role` keys in new code
- [ ] [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) enabled on all public tables; policies tested for anon vs authenticated
- [ ] Auth redirect URLs set for production + preview domains
- [ ] Auth flows tested (sign up, sign in, sign out, password reset if used)
- [ ] [Storage](https://supabase.com/docs/guides/storage) buckets: public/private as intended; RLS on buckets if private
- [ ] Forms / mutations hit production Supabase project (not staging/local)
- [ ] Backups / point-in-time recovery match what was agreed with the client
- [ ] Realtime subscriptions cleaned up on unmount (if used)
