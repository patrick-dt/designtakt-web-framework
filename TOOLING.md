# Tooling

Formatting, linting, and commit checks for every project. The config files to copy live in [templates/tooling/](templates/tooling/).

> **Verified against:** `prettier@3.10`, `prettier-plugin-tailwindcss@0.8`, `prettier-plugin-astro@1.1`, `markdownlint-cli2@0.25`, `prek@0.6`, `gitleaks@8.30`, `editorconfig-checker@4.0`, checked 2026-12-18. Project on a newer major? Run the [version check](README.md#version-check) first.

---

## What runs

[prek](https://prek.j178.dev) runs the hooks in `.pre-commit-config.yaml` on every commit. The `Lint` workflow runs the same hooks on every PR and push to `main`, so a skipped local hook still fails CI.

| Hook | Checks |
|------|--------|
| Built-in hooks | Large files, valid YAML, private keys, final newline, line endings, trailing whitespace |
| [gitleaks](https://github.com/gitleaks/gitleaks) | Secrets and tokens in the staged changes |
| [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) | Markdown style |
| [editorconfig-checker](https://github.com/editorconfig-checker/editorconfig-checker) | Files follow `.editorconfig` |
| [Prettier](https://prettier.io) | Formats every file Prettier knows; Tailwind classes sorted by [prettier-plugin-tailwindcss](https://github.com/tailwindlabs/prettier-plugin-tailwindcss) |

Hooks that fix files (Prettier, final newline, whitespace) change them and fail the commit. Review the changes, stage them, and commit again.

## Setup

Once per machine:

```sh
brew install prek
```

Once per project:

1. Copy everything in [templates/tooling/](templates/tooling/) into the project root, including the dotfiles and `.github/workflows/lint.yml`.
2. Set `tailwindStylesheet` in `.prettierrc.json` to the CSS file that imports Tailwind. Add the stack plugins: [Astro](stacks/astro.md#tooling).
3. Install the dev dependencies:

   ```sh
   npm install --save-dev prettier prettier-plugin-tailwindcss
   ```

4. Add the scripts to `package.json`:

   ```json
   "format": "prettier --write .",
   "format:check": "prettier --check ."
   ```

5. Install the Git hook and format the existing code in one commit:

   ```sh
   prek install
   prek run --all-files
   ```

Every clone needs `prek install` once. Note it in the project README.

## Rules

- Use npm. Commit `package-lock.json`; CI installs with `npm ci`.
- Run `prek run --all-files` before pushing.
- Don't skip hooks with `--no-verify`. If a hook is wrong for a file, add an `exclude` to that hook with a comment saying why.
- Project-specific hooks (for example `tofu fmt` or a spell checker) go at the end of `.pre-commit-config.yaml`. Don't remove the shared hooks.
- `prek autoupdate` bumps the hook versions. Run it when you sync with the framework.

## Checklist

- [ ] `.pre-commit-config.yaml`, `.editorconfig`, Prettier and markdownlint configs from [templates/tooling/](templates/tooling/) are in the repo
- [ ] `prek run --all-files` passes
- [ ] `Lint` workflow passes on `main`
