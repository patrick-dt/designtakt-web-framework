# Sanity

Checklist for projects using Sanity Studio or Sanity content.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

- Default Studio preview: [`http://localhost:3333/`](http://localhost:3333/). Don't spawn a second Studio. If another project already owns that port, don't kill it: use the next free one, or the URL this Studio already printed. The frontend still uses its own default (Astro [`http://localhost:4321/`](http://localhost:4321/), Next.js [`http://localhost:3000/`](http://localhost:3000/)). See [Local preview](../PRINCIPLES.md#local-preview).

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

- Allow credentials. Origins: `http://localhost:3333`, `http://localhost:4321` (or the Next dev origin), the production site (apex and `www` if both exist), and the Studio origin.
- Do not add `https://*.vercel.app` with credentials.

### Content model

- Pages that exist once are singletons: fixed `_id`, removed from "new document" templates, actions limited to publish, discard changes, and restore.
- Lists editors reorder use an orderable document list. Sort in the query matches that order.
- Structure groups singletons (pages, settings) separately from collections.
- A link field is an object: internal page reference or external URL (`https`, `mailto`, `tel`). The frontend query resolves it to one string.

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

- [ ] Studio deployed and reachable
- [ ] Studio is on its own subdomain, registered with `sanity deploy --external`
- [ ] Deployment Protection is off
- [ ] CORS origins set for production + preview domains
- [ ] CORS credentials on for site + Studio origins; no wildcard `*.vercel.app` with credentials
- [ ] Preview / visual editing tested end-to-end
- [ ] Published vs draft content verified on production
- [ ] `sanity-plugin-media` installed; image fields have no document-level `alt`
- [ ] Image alt is stored on the asset and blocks publish when missing
- [ ] Orderable lists: Studio order matches frontend sort; filtered / hidden items stay off the site
- [ ] Shared modules name the pages they appear on (`defineLocations`)
- [ ] Singletons cannot be duplicated or deleted from the desk
- [ ] Non-admins do not see Vision or Releases

## Resources

- [`sanity-plugin-media`](https://www.sanity.io/plugins/sanity-plugin-media) – media browser; where alt text is edited
- [`@sanity/code-input`](https://www.sanity.io/plugins/code-input) – code editor with syntax highlighting
- [`sanity-astro`](https://www.sanity.io/plugins/sanity-astro) – official Astro integration
- [Official Sanity plugins](https://www.sanity.io/exchange/type=plugins/by=sanity)
- [Sanity Recipes](https://www.sanity.io/recipes) – schema & code snippets
