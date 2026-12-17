# Sanity

Rules and checklist for every project using Sanity Studio or Sanity content. Combinations add to this file: [astro-sanity.md](astro-sanity.md).

> **Verified against:** `sanity@7.1` (Studio + CLI), `sanity-plugin-media@7.1`, checked 2026-12-17. Project on a newer major? Run the [version check](../README.md#version-check) first.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

### Studio version

- Studio v7 needs Node.js 22.21 or later (locally, in CI, and in the Studio's Vercel project), `react` / `react-dom` 19.3.1 or later, and `styled-components` 6.7.0 or later. Set `"engines": { "node": ">=22.21" }` in `studio/package.json`.
- Upgrading from v6: follow [Studio v6 to v7](https://www.sanity.io/docs/help/v6-to-v7). Check plugin peer dependencies first ([Are we v7 yet](https://are-we-v7-yet.sanity.dev)), then run `npx sanity@latest codemod studio-v7` (`--dry` first) or the `sanity-studio-v7-migration` agent skill. From v5 or older, go to v6 first.
- After upgrading, redeploy the Studio and run `sanity deploy --external` again.
- `/desk` URLs no longer redirect to `/structure`, and the codemod does not change them. "Open in Studio" links, docs, and editor bookmarks use `/structure`.

### Studio hosting

- Studio is its own package in `studio/` in the same git repo as the site. Do not create a studio with **+ Add studio** in Sanity Manage, and do not host the CMS on the public site domain.
- Self-host on a subdomain (`studio.example.com`). Second Vercel project, same repo: Root Directory `studio`, Framework Other, build `npm run build`, output `dist`.
- `studio/vercel.json` rewrites all paths to `index.html` (SPA).
- Deployment Protection off. Sanity login is the gate.
- After the first deploy, register the external URL (uploads nothing; tells Sanity where Studio lives):

```sh
npx sanity deploy --external --url https://studio.example.com
```

Repeat after schema changes so Dashboard and Media Library stay in sync. `studioHost` in `sanity.cli.ts` stores the production URL.

### CORS

- Allow credentials. Origins: `http://localhost:3333`, the frontend dev origin (Astro `http://localhost:4321`, Next.js `http://localhost:3000`), the production site (apex and `www` if both exist), and the Studio origin.
- Do not add `https://*.vercel.app` with credentials.

### Content model

- Pages that exist once are singletons. Register them in [`document.singletons`](https://www.sanity.io/docs/studio/document-api-reference) in `sanity.config.ts` (fixed `_id`; removes the "create new" template and hides the type from default lists). Filter their document actions to publish, discard changes, and restore.
- Lists editors reorder use an orderable document list. Sort in the query matches that order.
- Structure groups singletons (pages, settings) separately from collections.
- A link field is an object: internal page reference or external URL (`https`, `mailto`, `tel`). The frontend query resolves it to one string `href`; components receive a URL, not a reference.

### Images

- Always install [`sanity-plugin-media`](https://www.sanity.io/plugins/sanity-plugin-media) (official, maintained by Sanity) and add `media()` to `plugins`. Not the Enterprise Media Library add-on.
- Alt text is edited only in the media plugin, on the asset (`altText`). Set once, reused everywhere the image appears.
- Image fields on documents get no `alt` field. The image input shows the asset alt read-only and points editors to Media to change it. Validation fails when the asset has no alt.
- Query alt as `asset->altText`. When taking over a project with per-document alt, move it to the asset and delete the field.

### Editor tools

- Presentation is the preview tab. `defineDocuments` routes match public URLs, including slug filters.
- `defineLocations` lists where a document appears. Shared modules (settings, a logo bar, pricing) get a caution message that names the pages. Do not invent a single fake URL.
- Hide Vision and Releases from non-administrators.
- Add a Studio locale when editors do not work in English.

---

## Checklist

- [ ] Studio deployed and reachable on its own subdomain, registered with `sanity deploy --external`
- [ ] Deployment Protection is off
- [ ] CORS: production site, preview domains, and Studio origin set with credentials; no wildcard `*.vercel.app` with credentials
- [ ] Preview / visual editing tested end-to-end
- [ ] Published vs draft content verified on production
- [ ] `sanity-plugin-media` installed; image fields have no document-level `alt`
- [ ] Image alt is stored on the asset and blocks publish when missing
- [ ] Orderable lists: Studio order matches frontend sort; filtered / hidden items stay off the site
- [ ] Shared modules name the pages they appear on (`defineLocations`)
- [ ] Singletons are registered in `document.singletons` and cannot be duplicated or deleted
- [ ] Non-admins do not see Vision or Releases
- [ ] Studio build runs on Node.js 22.21+ (local, CI, Vercel)
- [ ] No `/desk` links left (frontend, docs, bookmarks); Studio links use `/structure`
- [ ] Content backup agreed (e.g. scheduled `sanity dataset export`)

## Resources

- [`sanity-plugin-media`](https://www.sanity.io/plugins/sanity-plugin-media): media browser; where alt text is edited
- [`@sanity/code-input`](https://www.sanity.io/plugins/code-input): code editor with syntax highlighting
- [Official Sanity plugins](https://www.sanity.io/exchange/type=plugins/by=sanity)
- [Sanity Recipes](https://www.sanity.io/recipes): schema & code snippets
