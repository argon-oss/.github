<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@v2/avatar/avatar-dark.png" width="88" height="88" alt="Argon OSS">
  <h1>Argon OSS</h1>
  <p><strong>Open-source tools for terminal interfaces.</strong></p>
  <p>
    <a href="https://argon-oss.github.io/">Website</a> ·
    <a href="https://github.com/argon-oss/glyph">glyph</a> ·
    <a href="https://github.com/argon-oss/garnet">garnet</a> ·
    <a href="https://github.com/argon-oss/spinel">spinel</a> ·
    <a href="https://github.com/argon-oss/nephrite">nephrite</a> ·
    <a href="https://github.com/argon-oss">Source</a> ·
    <a href="https://github.com/argon-oss/glyph/discussions">Discussions</a>
  </p>
</div>

---

We build the terminal stack bottom-up — input bytes, text, layout, the screen, output bytes — so terminal tools are owned end to end instead of assembled from a pile of single-purpose packages.

## Projects

| Repository | What it is | Status |
|---|---|---|
| [`glyph`](https://github.com/argon-oss/glyph) | A terminal UI engine for React on a single runtime: `react` + `react-reconciler`. Own ANSI/VT parser, grapheme-aware text engine with full UAX #9 bidi (Unicode 18.0.0 conformance), flex layout, cell-grid screen, DOM → screen paint, patch diffing, frame serialization and input dispatcher. | In progress / pre-release — every layer built and reviewed (components, hooks and session closed), 968 tests and two runnable demos; not published to npm yet |
| [`garnet`](https://github.com/argon-oss/garnet) | Agent workflow router: a single Go binary (standard library only) over a git-backed JSON task store. Claims are locks with leases; every state change is an audit commit; routing maps task shape to agent, model and budget. | MVP in progress — core task lifecycle commands implemented; `gate`, `worktree` and optional MCP later |
| [`spinel`](https://github.com/argon-oss/spinel) | A small, dependency-free linter for JavaScript and TypeScript: Node standard library only with a hand-written lexer. 20 rules cover type escapes, module state, markers, file naming, layer boundaries and platform confinement; CLI `spinel`/`spn` with `--json`, `--stdin`, `--list-rules`, `--init` and inline suppressions. 45 `node:test` tests, self-lints clean (15 files), and verified to report 0 problems on glyph's 182-file `src`+`test` tree with a glyph config. Apache-2.0, Node >= 18. | Public — MVP in progress |
| [`nephrite`](https://github.com/argon-oss/nephrite) | The agent CLI built on `glyph`: an interactive coding agent being ported clean-room to Node from the private clearcode agent. Not usable yet; no npm package or release. | Public — in development |
| [`argon-cdn`](https://github.com/argon-oss/argon-cdn) | Brand assets served through jsDelivr (pinned `@v2` tag) and GitHub Pages — one source of truth for every Argon OSS site. | Stable |
| [`argon-oss.github.io`](https://github.com/argon-oss/argon-oss.github.io) | The organization landing page, published directly from `main` by GitHub Pages. | Live |
| [`.github`](https://github.com/argon-oss/.github) | This profile README and the organization-wide community health files. | — |

Internal:

| Repository | What it is | Status |
|---|---|---|
| `hq` | Private internal task store (JSON data only: tasks, ideas, routing policy, project gates) operated by `garnet`. | Private, in use |
| `scratchpad` | Private notes and research. | Private |

## How we build

- **One runtime.** `glyph` runs on `react` and `react-reconciler` (plus its transitive `scheduler`) and nothing else at runtime: no `chalk`, no `wrap-ansi`, no `bidi-js`, no Yoga. `garnet` is Go with the standard library only — `go.mod` has no requirements. `spinel` is zero-dependency JavaScript: Node standard library only, with its own hand-written lexer.
- **Clean-room.** Behaviour is written as invariants and proven by tests against terminal semantics, not copied from another implementation. `nephrite` is a clean-room Node port in progress with a fresh history, not an imported repository history.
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
