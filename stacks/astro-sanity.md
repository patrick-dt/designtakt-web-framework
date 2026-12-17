# Astro + Sanity

Only what the combination adds: content-driven Astro sites with Sanity Studio and visual editing. Read [astro.md](astro.md) and [sanity.md](sanity.md) first; their rules and checklists apply too.

> **Verified against:** `@sanity/astro@4.1`, `@sanity/visual-editing@6.2`, `@sanity/preview-url-secret@4.1`, `@sanity/image-url@2.2`, plus the versions in [astro.md](astro.md) and [sanity.md](sanity.md), checked 2026-12-17. Project on a newer major? Run the [version check](../README.md#version-check) first.

Shared rules: [PRINCIPLES.md](../PRINCIPLES.md). Shared checklist: [PRELAUNCH.md](../PRELAUNCH.md).

---

## Dev Principles

### Runtime

- Visual editing needs a server runtime. Set Astro `output: "server"` and an adapter. A static export cannot set the draft cookie.
- Two local processes: the site and Studio, each on its default port. See [Local preview](../PRINCIPLES.md#local-preview).
- `useCdn: false` on the server client when a token or drafts are involved. The CDN does not apply tokens.

### Env

- `PUBLIC_SANITY_PROJECT_ID` and `PUBLIC_SANITY_DATASET` may be public.
- `SANITY_API_READ_TOKEN` is the preview token with role `viewer` (reads drafts and release versions). Server only. Never prefix it with `PUBLIC_`. Create it from `studio/`:

```sh
npx sanity tokens create "Preview" --role=viewer --yes
```

- `PUBLIC_SANITY_STUDIO_URL` is the Studio origin used by stega (click-to-edit). Local default `http://localhost:3333`.
- Studio preview origin override: `SANITY_STUDIO_PREVIEW_URL` in the Studio project (local default `http://localhost:4321`).
- Document every key in `.env.example`. Never commit `.env`.

Verify anonymous published reads. If they fail (private dataset, or a type missing for anonymous clients), create a separate server-only token with `--role=viewer-published` (e.g. `SANITY_API_PUBLISHED_TOKEN`) for normal visits. Never use the drafts-capable preview token outside preview, and never send either token to the browser.

### Code layout

Frontend data lives in `src/lib/sanity/`:

| File | Role |
|---|---|
| `fragments.ts` | Shared GROQ projections (images, links, portable text) |
| `queries.ts` | `defineQuery` strings + one fetcher per query |
| `load-query.ts` | Perspective, stega, source map, token |
| `draft-mode.ts` | Read the preview cookie |
| `image.ts` | `@sanity/image-url` helpers, only for raw URLs (OG images, CSS backgrounds) |
| `clean.ts` | `stegaClean` for hrefs, ids, comparisons |
| `index.ts` | Public exports |

Pages stay thin. Every fetcher takes `{ perspectiveCookie }` from `getDraftModeProps(Astro.cookies)`. Navbar, footer, and shared components that fetch must pass the same cookie, or the preview iframe shows published content.

### TypeGen

Configure [TypeGen](https://www.sanity.io/docs/apis-and-sdks/sanity-typegen) in `studio/sanity.cli.ts` so Studio generates frontend types:

- `schemaExtraction.enabled: true` and `typegen.enabled: true`: `sanity dev` and `sanity build` regenerate both files automatically
- `typegen.generates`: `../src/lib/sanity/sanity.types.ts`
- `typegen.path`: `../src/**/*.{ts,tsx,astro}` (TypeGen reads queries in `.astro` files too)
- `typegen.overloadClientMethods: false` when a custom `loadQuery` is used

When Studio is not running (e.g. you only edited a query), regenerate by hand from `studio/`:

```sh
npx sanity schema extract --force && npx sanity typegen generate
```

Commit `schema.json` and `sanity.types.ts`; never hand-edit them. On a merge conflict, take either side and regenerate.

Queries use `defineQuery` from `groq`, each assigned to a uniquely named variable. Shared projections are string constants interpolated into those queries.

TypeGen reads source without running it. It follows constants, object properties (incl. `as const`), imports, and arrow functions called with literal arguments. It cannot follow ternaries, `+` concatenation, block-body functions, or calls with variable arguments. For projection variants with different field prefixes (`href`, `ctaHref`), use a const object property or an arrow function called with a literal. Values only known at runtime go in GROQ parameters (`$type`).

Fetcher return types come from the generated `*QueryResult` types. No `any`.

### Draft preview

Presentation tool:

- `previewUrl.previewMode.enable`: `/api/draft-mode/enable`
- `previewUrl.previewMode.disable`: `/api/draft-mode/disable`
- `allowOrigins`: localhost plus the real site origins (apex and `www` if both exist)

Enable route:

1. Require `SANITY_API_READ_TOKEN`.
2. `validatePreviewUrl` from `@sanity/preview-url-secret`. Reject invalid secrets.
3. Set the perspective cookie from `studioPreviewPerspective` (fallback `"drafts"`).

Cookie requirements (cross-site Studio iframe):

- `httpOnly: false` so visual editing can read it
- `sameSite: "none"`, `secure: true`, `path: "/"`
- `Partitioned` when the enable request is a cross-site iframe (`sec-fetch-dest: iframe` and `sec-fetch-site: cross-site`)

Disable route must expire **both** cookies: the partitioned one and the unpartitioned one (`Max-Age=0`, `SameSite=None`, `Secure`). Expiring only one leaves preview stuck.

`loadQuery`:

- No preview cookie → `perspective: "published"`, no stega, no source map, no token (or the `viewer-published` token when anonymous reads fail; see Env).
- Preview cookie → perspective from the cookie, `stega: true`, `resultSourceMap: "withKeyArraySelector"`, preview token required. Throw if the token is missing.

### Stega

Run `stegaClean` before a CMS string is used as an href, id, comparison, `<title>`, or meta description. Encoded characters break links and attributes. A small `cleanAttr` helper is enough.

### Framing and cache

- `Content-Security-Policy: frame-ancestors` allows `'self'`, the production Studio origin, and `http://localhost:3333`. Without this, Presentation shows a blank iframe.
- Do not cache draft HTML on the CDN. Skip public `Cache-Control` when the perspective cookie is set, or the edge can serve a draft to visitors.
- `/api/*` (enable/disable) is not cached.

### Visual editing client

Load `@sanity/visual-editing` only when the preview cookie is present.

- Turn off Astro `<ClientRouter />` in draft mode. View transitions fight the Studio history adapter.
- Studio-driven URL changes (`push` / `replace` / `pop`) use a full navigation, not the client router.
- On content refresh: fetch the current URL, patch `<img>` `src` / `srcset` / `alt` in place when the rest of the page is unchanged, otherwise hard-reload. Save scroll in `sessionStorage` and restore it after reload.
- Repeated uses of the same image need a stable `data-sanity-image` slot (field path). Otherwise overlays and in-place refresh cannot tell the copies apart.
- The "exit preview" control is `hidden` until script runs, and only when `window.self === window.top`. Inside the Studio iframe it stays hidden.

### Images

- CMS images render through [`<SanityImage>`](https://github.com/sanity-io/sanity-astro/tree/main/packages/sanity-astro#presenting-images) from `@sanity/astro/image`, wrapped in one project image component. It applies the Studio crop, crops around the hotspot when the aspect ratio changes, sets `object-position` from the hotspot, infers missing `width` / `height` without a request, and accepts stega-encoded values.
- Register `image: { service: sanityImageService() }` in `astro.config.mjs`. It hands `cdn.sanity.io` URLs to the Sanity CDN and leaves other images to Astro's default service.
- Pass the whole image field as `src`. Project `crop`, `hotspot`, and `asset->{ url, altText, metadata { lqip } }`; then `placeholder="blur"` uses the LQIP.
- Alt comes from the asset (`asset->altText`); see [sanity.md](sanity.md#images). `<SanityImage>` does not read it for you, so the project component passes it as `alt`.
- Use `@sanity/image-url` with `.auto("format")` only where you need a raw URL (OG images, CSS backgrounds).

### Links

Link fields resolve to a string `href` in GROQ (see [sanity.md](sanity.md#content-model)). Portable Text link marks use the same projection.

### Resources

- [`@sanity/astro`](https://www.sanity.io/plugins/sanity-astro): official Astro integration
- [`@sanity/preview-url-secret`](https://github.com/sanity-io/preview-url-secret)
- [`@sanity/visual-editing`](https://www.sanity.io/docs/visual-editing)
- [`astro-portabletext`](https://github.com/theisel/astro-portabletext) when body copy is Portable Text
- [Sanity Astro visual editing](https://www.sanity.io/docs/visual-editing/visual-editing-with-astro)

---

## Checklist

- [ ] Site is server-rendered; not a static export
- [ ] Preview token (`viewer`) and published token (`viewer-published`, if used) are server-only and documented in `.env.example`
- [ ] TypeGen ran after the last schema or GROQ edit; `schema.json` and `sanity.types.ts` are committed and not hand-edited
- [ ] Draft iframe shows unpublished content; a normal visit shows published only
- [ ] Enable and disable both work from the hosted Studio (partitioned cookie cleared)
- [ ] Studio can frame the site (`frame-ancestors`); draft HTML is not CDN-cached
- [ ] Click-to-edit overlays land on the right field, including repeated images
- [ ] CMS images use `<SanityImage>`; crop and hotspot match the Studio
- [ ] Links, ids, titles, and meta are stega-clean
- [ ] `<ClientRouter />` is off while preview is on
