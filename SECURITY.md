# Security policy

Argon OSS projects are pre-1.0 and `main` is the only supported line — fixes land on `main`, not on
older releases.

## Reporting a vulnerability

Do **not** open a public issue, discussion or pull request for a security problem.

Use GitHub **private vulnerability reporting** on the affected repository:
open the repository's **Security** tab → **Report a vulnerability**. The report stays private
between you and the maintainers until an advisory is published. If reporting is unavailable for a
repository, contact the organization owners through their GitHub profile.

Please include:

- the repository and commit (or version) affected;
- the impact and the conditions needed to trigger it;
- a minimal reproduction or proof of concept, if you have one;
- any suggested fix, if you want to share one.

## What to expect

- We aim to acknowledge a report within a few days.
- We investigate, keep you posted, and coordinate a fix and disclosure with you.
- Credit is given in the advisory unless you ask otherwise.

## Scope

In scope: code in `argon-oss` repositories — for `glyph`, the parser, text, layout, DOM, renderer,
screen, frame, input, components, hooks and session layers, and the published package contents.

Out of scope: vulnerabilities in third-party dependencies (report them upstream); issues that only
affect an unsupported fork; and findings that need a compromised terminal, shell or Node.js runtime
before reaching our code.

## Supply chain

`glyph` ships zero runtime dependencies: `react` and `react-reconciler` are peers. The installed
graph is exact-pinned, registry-only, integrity-hashed and install-script-free, and
`npm run audit:deps` plus `npm audit --omit=optional` run in CI on every change.
