# Changelog

Every merged PR, newest first, grouped by merge date. Projects note the date they last synced with; on the next sync, read everything above it.

## 2026-12-18

### #9 Shared tooling: prek, Prettier, markdownlint, Lint workflow

- New [TOOLING.md](TOOLING.md): hooks every project runs, one-time setup, rules (npm only, no `--no-verify`), and a checklist. Walked after PRELAUNCH in [Stack addenda](PRINCIPLES.md#stack-addenda).
- New [templates/tooling/](templates/tooling/) to copy into projects: `.pre-commit-config.yaml` (built-in hooks, gitleaks, markdownlint-cli2, editorconfig-checker, Prettier), `.editorconfig`, `.prettierrc.json` with Tailwind class sorting, `.prettierignore`, `.markdownlint-cli2.jsonc`, and a GitHub Actions `Lint` workflow that runs the same hooks.
- **Astro:** new Tooling section for `prettier-plugin-astro`.
- **templates/AGENTS.md:** use npm; run `prek run --all-files` before committing.

## 2026-12-17

### #8 Remove Astro + Supabase stack

- Removed `stacks/astro-supabase.md` and its links in PRINCIPLES, README, `astro.md`, and `supabase.md`. Not a recurring stack. `supabase.md` and `next-supabase.md` stay.

### #7 SanityImage, Astro background dev server, Studio v7

- **Astro + Sanity:** CMS images render through `<SanityImage>` from `@sanity/astro/image` (4.1+) with `sanityImageService()` registered; it handles crop, hotspot, dimensions, LQIP, and stega. `@sanity/image-url` is only for raw URLs (OG images, CSS backgrounds). Alt still comes from the asset.
- **Astro:** new Local preview section. Astro 7 runs `astro dev` in the background for coding agents (`.astro/dev.json` lock file); run `astro dev status` before starting anything. PRINCIPLES links to it.
- **Sanity:** Studio v7 requirements (Node.js 22.21+, React 19.3.1+, styled-components 6.7.0+), upgrade path via codemod or agent skill, and `/desk` links that no longer redirect. Two new checklist items.

### #6 Audit fixes: structure, versions, changelog

- **Versions:** every stack file and PRINCIPLES.md start with a **Verified against** line (package versions + check date). New [version check](README.md#version-check) in the README: compare with the installed versions before applying a file.
- **Changelog:** this file. CI fails a PR that doesn't add an entry (label `skip-changelog` for typo-only PRs).
- **Structure:** base stack files (`astro`, `next`, `sanity`, `supabase`) hold rules + checklist; combination files hold only what the pair adds. Removed duplicated local preview, Sharp, Supabase, and CORS rules. Every stack has a checklist; [Stack addenda](PRINCIPLES.md#stack-addenda) lists all of them.
- **README:** nav, file table, and diagram match the real files; removed the stale CMS step; repo links point to `designtakt-web-framework`. LICENSE holder renamed to match.
- **Next.js:** `proxy.ts` replaces `middleware.ts` (Next.js 16); Server Functions verify auth themselves. Removed leftover CMS checklist items from `next.md`.
- **Supabase:** publishable / secret keys replace deprecated `anon` / `service_role`; server auth uses `getClaims()`; backups in the checklist.
- **Sanity:** singletons via `document.singletons`; separate `viewer-published` token for published reads instead of reusing the drafts-capable preview token; TypeGen uses automatic generation, reads `.astro` files, and accepts arrow functions with literal arguments; content backup in the checklist.
- **Astro:** removed the "webhook on publish" item from the Astro-only checklist.
- **PRELAUNCH:** added self-hosted fonts, BFSG / European Accessibility Act, SPF/DKIM/DMARC for form mails, `lang` / `hreflang`, host env vars, security headers, monitoring, backups. Removed duplicate heading and label items. Webflow handoff item is now a general embed item.
- **PRINCIPLES:** `px` rule clarified (thresholds are minimums to check, not values to write); breakpoints in `rem`; removed dashes.
- **Agents:** [AGENTS.md](AGENTS.md) (+ `CLAUDE.md`) for editing this repo; [templates/](templates/) with an `AGENTS.md` and the brand-colors Cursor rule for client projects.
- **CI:** actions pinned to commit SHAs, read-only token permissions, dash check, changelog check.

### #5 Remove Next.js + Sanity stack

- Deleted `stacks/next-sanity.md`.

### #4 Add markdownlint and internal link check in CI

- `.markdownlint-cli2.jsonc` and the `Docs lint` workflow (markdownlint + offline lychee link check).

### #3 Require sanity-plugin-media and asset-level alt text

- `sanity-plugin-media` is required; alt text lives on the asset, not on document image fields.

### #2 Fold CMS checklist into PRELAUNCH and Sanity

- Removed `stacks/cms.md`; items moved to PRELAUNCH and `sanity.md`.
- Added campaign URL and top-landing-page redirect checks.

### #1 Split pre-launch checklist into PRELAUNCH.md

- Checklist moved out of PRINCIPLES.md into PRELAUNCH.md; motion recipe docs removed.

## Before PRs (2026-08-27 to 2026-09-22)

Direct commits to `main`, summarized:

- Initial principles, layered checklist, stack addenda (Astro, Sanity, Next.js, Supabase).
- Interaction rules inspired by the Vercel Web Interface Guidelines.
- Markup/layout and content/data file rules.
- Local preview rules: one `dev` server, default ports, IPv4 vs IPv6 listeners.
- Motion rules (CSS first, GSAP when needed).
- Brand color rules; Astro + Sanity runtime, env, code layout, and visual editing details.
