<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/intentweave/intentweave.org/main/logo-github-org-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/intentweave/intentweave.org/main/logo-github-org.svg">
    <img alt="IntentWeave" src="https://raw.githubusercontent.com/intentweave/intentweave.org/main/logo-github-org.svg" width="128">
  </picture>
</p>

<h3 align="center">IntentWeave</h3>

<p align="center">
  <strong>From code graph to intent graph</strong><br/>
  Build a $0 index of your codebase, enrich it with semantic understanding, and weave code intent with implementation reality.
</p>

<p align="center">
  <a href="https://intentweave.org">Website</a> ·
  <a href="https://intentweave.org/docs/getting-started/">Getting Started</a> ·
  <a href="https://www.npmjs.com/org/intentweave">npm Packages</a> ·
  <a href="https://github.com/intentweave/intentweave/blob/main/LICENSE">Apache-2.0</a>
</p>

---

### 📦 Packages

| Package | Description |
|---------|-------------|
| [`@intentweave/cli`](https://www.npmjs.com/package/@intentweave/cli) | CLI + MCP server — `iw` commands for indexing, querying, and Copilot integration |
| [`@intentweave/core`](https://www.npmjs.com/package/@intentweave/core) | Shared types, LLM interfaces, and utilities |
| [`@intentweave/index`](https://www.npmjs.com/package/@intentweave/index) | CARI — SQLite index (annotator, IDF, queries, incremental) |
| [`@intentweave/analyzer`](https://www.npmjs.com/package/@intentweave/analyzer) | Pipeline stages (FX, KX, GX, KWX, COX, AX) |
| [`@intentweave/ast-extractor`](https://www.npmjs.com/package/@intentweave/ast-extractor) | AST-based code entity extraction (tree-sitter) |
| [`@intentweave/profiles`](https://www.npmjs.com/package/@intentweave/profiles) | Domain-specific extraction profiles |

### 🚀 Quick Start

```bash
npm install -g @intentweave/cli
cd /path/to/your/project

iw init
iw index build                          # < 3s for most projects
iw index retrieve "authentication"      # ranked file retrieval
iw index connections "AuthService"      # cross-layer connections
iw index check --changed src/auth.ts    # CI drift detection
```

### 🏗️ Repositories

| Repo | Description |
|------|-------------|
| [intentweave](https://github.com/intentweave/intentweave) | Core monorepo — CLI, CARI index, KG pipeline, server, UI |
| [intentweave.org](https://github.com/intentweave/intentweave.org) | Website — Astro + Starlight, deployed on Cloudflare Pages |
