<h1 align="center">designtakt web framework</h1>

<p align="center">
  <a href="PRINCIPLES.md">Principles</a> |
  <a href="PRELAUNCH.md">Pre-launch</a> |
  <a href="TOOLING.md">Tooling</a> |
  <a href="stacks/astro.md">Astro</a> |
  <a href="stacks/next.md">Next.js</a> |
  <a href="stacks/sanity.md">Sanity</a> |
  <a href="stacks/supabase.md">Supabase</a> |
  <a href="CHANGELOG.md">Changelog</a> |
  <a href="LICENSE">License</a> |
  <a href="https://github.com/patrick-dt/designtakt-web-framework/issues">Issues</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT" /></a>
  <a href="https://github.com/patrick-dt/designtakt-web-framework/stargazers"><img src="https://img.shields.io/github/stars/patrick-dt/designtakt-web-framework" alt="Stars" /></a>
</p>

Shared **web development principles** and a **pre-launch checklist**, with stack files for Astro, Next.js, Sanity, and Supabase.

## Structure

```mermaid
flowchart TD
  principles[PRINCIPLES.md: shared rules]
  prelaunch[PRELAUNCH.md: All projects checklist]
  subgraph base [Base stacks: rules + checklist]
    astro[astro.md]
    next[next.md]
    sanity[sanity.md]
    supabase[supabase.md]
  end
  subgraph combo [Combinations: only what the pair adds]
    astroSanity[astro-sanity.md]
    nextSupabase[next-supabase.md]
  end
  principles --> base
  prelaunch --> base
  astro --> astroSanity
  sanity --> astroSanity
  next --> nextSupabase
  supabase --> nextSupabase
```

## What's in here

| File | Purpose |
|------|---------|
| [PRINCIPLES.md](PRINCIPLES.md) | Shared dev principles; which stack files to read |
| [PRELAUNCH.md](PRELAUNCH.md) | Pre-launch checklist: All projects |
| [TOOLING.md](TOOLING.md) | Formatting, linting, commit hooks, CI |
| [stacks/astro.md](stacks/astro.md) | Astro rules + checklist |
| [stacks/next.md](stacks/next.md) | Next.js rules + checklist |
| [stacks/sanity.md](stacks/sanity.md) | Sanity rules + checklist |
| [stacks/supabase.md](stacks/supabase.md) | Supabase rules + checklist |
| [stacks/astro-sanity.md](stacks/astro-sanity.md) | Astro + Sanity: visual editing, TypeGen, preview |
| [stacks/next-supabase.md](stacks/next-supabase.md) | Next.js + Supabase: SSR auth |
| [CHANGELOG.md](CHANGELOG.md) | What changed, per PR |
| [templates/](templates/) | Agent and tooling files to copy into client projects |

**Shared dev principles** cover sizing, a11y, markup/layout, local preview (HMR on one `dev` server; agents must not spawn extras), interactions, CSS/Tailwind, and motion (CSS first, GSAP when needed).

**References:** [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines). Deeper interaction and form UX detail; we adopt the parts that fit client/marketing sites.

## How to use

1. Open [PRINCIPLES.md](PRINCIPLES.md) for shared build rules.
2. Set up formatting, linting, and commit hooks with [TOOLING.md](TOOLING.md).
3. Find your stack in [Stack addenda](PRINCIPLES.md#stack-addenda): it lists the files to read and the checklists to walk.
4. Run the [version check](#version-check) for every stack file you use.
5. Before launch, walk [PRELAUNCH.md](PRELAUNCH.md) (**All projects**), then the stack checklists.
6. Copy [templates/AGENTS.md](templates/AGENTS.md) into the project so agents follow the same steps. Note the [changelog](CHANGELOG.md) date you synced with.

## Version check

Technical docs expire. Every stack file (and [PRINCIPLES.md](PRINCIPLES.md)) starts with a **Verified against** line: the package versions and the date the file was last checked against the official docs.

Before applying a file to a project (people and agents alike):

1. Read the installed versions (`package.json`, or `npm ls <package>`).
2. Compare them with the **Verified against** line.
3. **Same major:** apply as written.
4. **Newer major in the project** (for `0.x` packages such as `@supabase/ssr`, a newer minor): read the official upgrade guides and changelogs between the two versions first. Look for renamed APIs, deprecated patterns, and new recommended defaults.
5. **Older version in the project:** rules may use APIs that do not exist yet. Check before applying.
6. When the official docs disagree with this repo, the official docs win. Tell the person you are working with, and open an issue or PR here so the file gets updated.

Agents: do steps 1 to 5 before writing code, and report any conflict from step 6 before applying the rule.

## Changelog

[CHANGELOG.md](CHANGELOG.md) lists every merged PR, newest first. Projects record the changelog date they last synced with; on the next sync, read the entries since that date.

## Contribute

PRs and issues welcome. Rules for editing this repo (changelog entry per PR, re-verifying versions, one home per fact) live in [AGENTS.md](AGENTS.md), for people and agents alike.

## License

[MIT](LICENSE)
