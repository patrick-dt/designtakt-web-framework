# Agent instructions

Copy this file into the root of a client project as `AGENTS.md` (and a `CLAUDE.md` containing `@AGENTS.md` for Claude Code). For Cursor, also copy [cursor-rules/brand-colors.mdc](cursor-rules/brand-colors.mdc) to `.cursor/rules/`. Copy [tooling/](tooling/) as described in [TOOLING.md](../TOOLING.md). Fill in the two lines below, then delete this paragraph.

- **Stack:** Astro + Sanity <!-- edit: see Stack addenda -->
- **Framework synced:** 2026-12-17 <!-- edit: date of the newest CHANGELOG entry you read -->

This project follows the [designtakt web framework](https://github.com/patrick-dt/designtakt-web-framework).

## Before you write code

1. Read [PRINCIPLES.md](https://github.com/patrick-dt/designtakt-web-framework/blob/main/PRINCIPLES.md) and the stack files listed for this stack in [Stack addenda](https://github.com/patrick-dt/designtakt-web-framework/blob/main/PRINCIPLES.md#stack-addenda).
2. Run the [version check](https://github.com/patrick-dt/designtakt-web-framework/blob/main/README.md#version-check): compare the installed versions with each file's **Verified against** line. On a newer major, read the official upgrade guides first. If the official docs disagree with a rule, follow the official docs and tell the user before applying it.
3. If the framework [CHANGELOG](https://github.com/patrick-dt/designtakt-web-framework/blob/main/CHANGELOG.md) has entries newer than **Framework synced**, tell the user what changed.

## Always

- Don't start a second `dev` server. Check whether this project is already served first ([Local preview](https://github.com/patrick-dt/designtakt-web-framework/blob/main/PRINCIPLES.md#local-preview)).
- Use only defined brand colors, copied exactly. If a color is missing, ask. Never invent a close shade.
- No em dashes in user-facing copy.
- Use npm, never another package manager.
- Run `prek run --all-files` before committing. Never skip hooks with `--no-verify` ([Tooling](https://github.com/patrick-dt/designtakt-web-framework/blob/main/TOOLING.md)).

## Before launch

Walk [PRELAUNCH.md](https://github.com/patrick-dt/designtakt-web-framework/blob/main/PRELAUNCH.md) (All projects), then the stack checklists.
