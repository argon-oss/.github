# Contributing to Argon OSS

Thanks for wanting to help. This file is the default for every Argon OSS repository; a repository's
own `CONTRIBUTING.md` or `AGENTS.md` takes precedence.

## Ground rules

- **License.** By contributing you agree that your contribution is licensed under
  [Apache-2.0](LICENSE), the license of every Argon OSS project.
- **Clean-room.** Work from behaviour, specifications and tests — do not copy code from other
  projects. For `glyph`, the reference implementation used during design is read-only and never a
  source to copy from.
- **Small, focused changes.** One concern per pull request. Do not reformat unrelated code.
- **No silent failures.** Handle every error; fail loud and early where the contract allows.

## Repository-specific contracts

Each repository documents its own rules:

- [`glyph`](https://github.com/argon-oss/glyph/blob/main/AGENTS.md) — layer architecture, import
  boundaries, strict TypeScript, supply-chain allowlist, tests and commit rules. Read it before
  changing code in that repository.
- [`argon-cdn`](https://github.com/argon-oss/argon-cdn/blob/main/README.md) — asset layout, URL
  patterns and tag bumping.
- [`argon-oss.github.io`](https://github.com/argon-oss/argon-oss.github.io/blob/main/README.md) —
  static site, published from `main`.

## Workflow

1. Open an issue or discussion first for anything larger than a bug fix, so the design can be
   agreed before code is written.
2. Fork, or create a branch in the repository if you are a member (`<topic>/<short-name>`).
3. Keep the change atomic: the tree must be green at every commit.
4. Open a pull request against `main` and fill in the template — what changed, which invariant it
   protects, and the command that proves it.

### Required checks

For `glyph`, `main` requires the `ci` check and one approving review; force-pushes and deletions are
disabled. CI runs, in order:

```sh
npm ci --ignore-scripts
npm run audit:deps
npm audit --omit=optional
npm run typecheck
npm test
npm run build
npm pack --dry-run
```

Run the same commands locally before you push. Never install a new dependency to fix a problem: the
dependency graph is an explicit allowlist in `scripts/audit-deps.mjs`, and adding a package is a
reviewed decision, not an `npm install`.

### Commits

- Imperative, concise subject: `input: decode bracketed paste`.
- Explain *why* in the body when it is not obvious from the diff.
- Stage only the files you changed. Do not use `git add -A` or `git add .`.

## Reporting

- Bugs and feature requests: issues on the repository (templates are provided).
- Questions and open-ended ideas: [discussions](https://github.com/argon-oss/glyph/discussions) where
  enabled.
- Security problems: privately, per [`SECURITY.md`](SECURITY.md) — never a public issue.
- Conduct issues: per [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
