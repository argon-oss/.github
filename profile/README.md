<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@v2/avatar/avatar-dark.png" width="88" height="88" alt="Argon OSS">
  <h1>Argon OSS</h1>
  <p><strong>Open-source tools for terminal interfaces.</strong></p>
  <p>
    <a href="https://argon-oss.github.io/">Website</a> ·
    <a href="https://argon-oss.github.io/glyph/">glyph</a> ·
    <a href="https://github.com/argon-oss/glyph">Source</a> ·
    <a href="https://github.com/argon-oss/glyph/discussions">Discussions</a>
  </p>
</div>

---

We build the terminal stack bottom-up — input bytes, text, layout, the screen, output bytes — so terminal tools are owned end to end instead of assembled from a pile of single-purpose packages.

## Projects

| Repository | What it is | Status |
|---|---|---|
| [`glyph`](https://github.com/argon-oss/glyph) | A terminal UI engine for React on a single runtime: `react` + `react-reconciler`. Own ANSI/VT parser, grapheme-aware text engine, flex layout, cell-grid screen, DOM → screen paint, patch diffing, frame serialization and input decoding. | In progress — engine layers and input parsers built and tested; input dispatcher, components, hooks and session next |
| [`argon-cdn`](https://github.com/argon-oss/argon-cdn) | Brand assets served through jsDelivr (pinned `@v2` tag) and GitHub Pages — one source of truth for every Argon OSS site. | Stable |
| [`argon-oss.github.io`](https://github.com/argon-oss/argon-oss.github.io) | The organization landing page, published directly from `main` by GitHub Pages. | Live |
| [`.github`](https://github.com/argon-oss/.github) | This profile README and the organization-wide community health files. | — |

More projects — agent CLIs (starting with `nephrite`) and other terminal tools built on `glyph` — are planned under the same organization.

## How we build

- **One runtime.** `glyph` runs on `react` and `react-reconciler` (plus its transitive `scheduler`) and nothing else at runtime: no `chalk`, no `wrap-ansi`, no `bidi-js`, no Yoga.
- **Clean-room.** Behaviour is written as invariants and proven by tests against terminal semantics, not copied from another implementation.
- **Synchronous frames.** A terminal frame is committed in the tick it is produced; Suspense and transitions are admitted synchronously rather than shown half-built.
- **Reproducible supply chain.** Exact-pinned, registry-only, integrity-hashed, install-script-free dependencies, checked by `npm run audit:deps` in CI.
- **Apache-2.0.** Every Argon OSS project is licensed under the [Apache License 2.0](https://github.com/argon-oss/.github/blob/main/LICENSE) — permissive, with an explicit patent grant.

## Get involved

- **Bugs and ideas** — open an issue on the relevant repository; `glyph` uses [issues](https://github.com/argon-oss/glyph/issues) and [discussions](https://github.com/argon-oss/glyph/discussions).
- **Contributing** — read [`CONTRIBUTING.md`](https://github.com/argon-oss/.github/blob/main/CONTRIBUTING.md); inside `glyph`, [`AGENTS.md`](https://github.com/argon-oss/glyph/blob/main/AGENTS.md) is the binding architecture contract.
- **Security** — report vulnerabilities privately; see [`SECURITY.md`](https://github.com/argon-oss/.github/blob/main/SECURITY.md). Please do not open public issues for security reports.
- **Conduct** — participation is governed by the [Code of Conduct](https://github.com/argon-oss/.github/blob/main/CODE_OF_CONDUCT.md).

## Brand assets

The dark avatar is served from [`argon-cdn`](https://github.com/argon-oss/argon-cdn) via jsDelivr:
`https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@v2/avatar/avatar-dark.png` (a light variant, `avatar-light.png`, is kept for surfaces with a light theme). Our sites are dark-only, so they always use the dark variant.

---

© 2026 Argon OSS · Licensed under [Apache-2.0](https://github.com/argon-oss/.github/blob/main/LICENSE)
