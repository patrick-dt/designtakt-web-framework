# Pre-Launch Checklist

Dev rules: [PRINCIPLES.md](PRINCIPLES.md).

Walk **All projects** on every launch. Then walk the stack sections that apply (see [Stack addenda](PRINCIPLES.md#stack-addenda)).

## All projects

### Access

- [ ] DNS access confirmed, or contact person informed / reachable

### Legal & Utility

- [ ] Cookies / consent banner
- [ ] Imprint
  - [ ] Agency credit link carries UTM, e.g. `?utm_source=ClientName&utm_medium=referral&utm_campaign=imprint`
- [ ] Privacy policy
- [ ] 404 page
- [ ] Web fonts self-hosted (no Google Fonts CDN; GDPR)
- [ ] [BFSG / European Accessibility Act](https://www.bundesfachstelle-barrierefreiheit.de/DE/Fachwissen/Produkte-und-Dienstleistungen/Barrierefreiheitsstaerkungsgesetz/barrierefreiheitsstaerkungsgesetz_node.html) scope checked; if in scope (B2C e-commerce or services, not a micro-enterprise): WCAG 2.1 AA met and accessibility statement published

### Content & Assets

- [ ] No placeholder / lorem / dummy links
- [ ] No em dashes in user-facing copy
- [ ] Final logos, images, copy, contact details
- [ ] Favicon (+ apple-touch if needed), checked in light and dark mode
- [ ] Empty, error, and sparse states designed (not just happy path)
- [ ] Page `<title>` matches current page context
- [ ] [`theme-color`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta/name/theme-color) meta matches page background (mobile browser chrome)

### Forms

- [ ] All fields work (required, validation, error states)
- [ ] Success / error messaging
- [ ] Submit delivers to correct destination
- [ ] Spam protection (honeypot / captcha if needed)
- [ ] Every control has a visible `<label>` (or equivalent accessible name)
- [ ] Errors next to fields; first error focused on submit
- [ ] Mobile inputs ≥ 16px font size (avoids iOS auto-zoom)
- [ ] Paste works in all inputs (incl. OTP / codes)
- [ ] [`autocomplete`](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete) + meaningful `name` where autofill applies
- [ ] Submit: button disabled in-flight; original label still visible
- [ ] Notification mails pass SPF, DKIM, and DMARC for the sender domain (not landing in spam)
- [ ] Tested on mobile

### SEO

- [ ] Image alt tags
- [ ] Unique title + description per indexable page
- [ ] [Open Graph](https://ogp.me/) image & settings
- [ ] Social share preview checked
- [ ] [Schema.org](https://schema.org/)
- [ ] Semantic tags (nav, main, section, heading, footer)
- [ ] Landmark wraps the shared site-wide container (full-bleed only when intended)
- [ ] `<html lang>` matches the page language; multilingual sites have `hreflang` (incl. `x-default`)
- [ ] Canonical URLs
- [ ] `robots.txt` + sitemap
- [ ] No placeholder, draft, or test pages in the sitemap or index
- [ ] Client asked for live and past campaign URLs (Google / Meta / LinkedIn Ads, newsletters, QR codes / print, partner links)
- [ ] Top landing pages from analytics / Search Console covered by redirects
- [ ] 301 redirect map (old URL → new URL) documented and shared with the client
  - [ ] UTMs not passed through redirects
  - [ ] Google Ads redirects checked
  - [ ] No redirect chains

### Analytics

- [ ] Tracking installed ([GA4](https://developers.google.com/analytics/devguides/collection/ga4) / [GTM](https://developers.google.com/tag-platform/tag-manager) / agreed tool)
- [ ] Consent mode / cookie gate respects choice
- [ ] Key events fire (form submit, CTA clicks, etc.)
- [ ] No double-counting
- [ ] Test in debug / preview before go-live

### Google Search Console

- [ ] Property verified ([Google Search Console](https://search.google.com/search-console/about))
- [ ] Sitemap submitted
- [ ] No critical coverage / indexing errors
- [ ] Inspect key URLs (homepage + main landing pages)

### Performance

- [ ] [LCP, CLS, INP](https://web.dev/vitals/) in acceptable range (mobile + desktop)
- [ ] Images sized / compressed; lazy-load below fold
- [ ] Fonts not blocking render (subset / `font-display`)
- [ ] No unused heavy scripts
- [ ] Caching / CDN as agreed

### Links

- [ ] Footer links
- [ ] Menu links
- [ ] Deadlink check passed

### Go-live

- [ ] HTTPS live
- [ ] Correct production domain (www vs non-www)
- [ ] No staging URLs; no leftover `noindex`
- [ ] Forms hit production endpoint (not test)
- [ ] Production env vars and secrets set on the host

### Security & operations

- [ ] Security headers: HSTS, `X-Content-Type-Options`, `Referrer-Policy`, CSP (at least `frame-ancestors`)
- [ ] Uptime and error monitoring set up (agreed tool)
- [ ] Backup and restore plan for content and data agreed with the client

### A11y

- [ ] Heading hierarchy matches the outline; no skipped levels
- [ ] Skip link or equivalent landmark nav
- [ ] Contrast check on key text / CTAs
- [ ] Keyboard-only walkthrough of main flows (nav, forms, modals)
- [ ] Icon-only buttons have accessible names

### Testing

- [ ] Mobile
- [ ] Tablet / mid width
- [ ] Desktop
  - [ ] Chrome
  - [ ] Edge
  - [ ] Firefox
  - [ ] Safari
- [ ] Hover / focus states present
- [ ] Reduced-motion path verified
- [ ] No console errors on key pages

### Handoff

- [ ] Third-party embeds fully wired, or sandbox handed over
- [ ] CMS only: handoff doc for editors
- [ ] Client credentials / access documented

Stack-specific checklists live in the stack files; see [Stack addenda](PRINCIPLES.md#stack-addenda) for which ones to walk.
