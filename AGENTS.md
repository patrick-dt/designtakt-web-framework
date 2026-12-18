# Working on this repo

Docs-only repo: shared web principles, a pre-launch checklist, and stack files. These rules apply to people and agents editing it. For using the docs in a client project, see [templates/AGENTS.md](templates/AGENTS.md).

## Every PR

- Add an entry to [CHANGELOG.md](CHANGELOG.md) under today's date: PR number, title, and what changed in plain words. CI fails without it. Typo-only PRs can use the `skip-changelog` label instead.
- One concern per PR when possible.
- Run `npx markdownlint-cli2` before pushing. CI also checks internal links and dashes.

## Writing

- Short, plain English. No em dashes or en dashes anywhere (CI enforces); use commas, colons, or separate sentences.
- Checklist items are clear pass/fail gates.
- Don't bloat with rare edge cases; open an issue first if unsure.

## Structure: one home per fact

- [PRINCIPLES.md](PRINCIPLES.md): rules for every project. [PRELAUNCH.md](PRELAUNCH.md): checklist for every project.
- Base stack files (`stacks/astro.md`, `next.md`, `sanity.md`, `supabase.md`): rules and checklist for one technology.
- Combination files (`stacks/astro-sanity.md`, ...): only what the pair adds. Link to the base file instead of repeating it.
- Put a rule in the narrowest file that owns it, and link to it from elsewhere. Never copy it.
- A new stack file needs a row in [PRINCIPLES.md](PRINCIPLES.md#stack-addenda) and in the README file table.
- [templates/](templates/) mirror rules from PRINCIPLES in agent format. When you change such a rule, update the template too.
- [templates/tooling/](templates/tooling/) holds the config files described in [TOOLING.md](TOOLING.md). Change both together.

## Versions

- Every stack file, PRINCIPLES.md, and TOOLING.md start with a **Verified against** line.
- When you change a file, check the touched rules against the current official docs and the latest package versions (`npm view <package> version`). Then update the versions and date in that line.
- Only bump the line for what you actually checked. If you could not verify a rule, say so in the PR.
