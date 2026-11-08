# Developer documentation

Everything needed to understand and change Live Test Runner without reading the code first. The full contents of the docs, including features and requirements, are in [docs/README.md](Home).

| Document | What it covers |
|----------|----------------|
| [developer-guide.md](Developer-Guide) | Setup, build, logging, adding a framework, unit and end-to-end tests, the real-repository matrix, releases, the website |
| [architecture.md](Architecture) | System design: packages, VS Code layout, data model (result, trace and coverage stores), execution flow, instrumentation protocol, editor decorations, views, key design decisions |
| [design/](https://github.com/EshanDias/live-test-runner/tree/main/docs/development/design) | One page per feature: how it is built, its key files, its design decisions: [test runs](Test-runs-design), [Test Explorer and editor](Test-Explorer-and-editor-design), [on-save reruns](On-save-reruns-design), [Results panel](Results-panel-design), [coverage](Coverage-design), [debugging](Debugging-design), [monorepos and mixed frameworks](Monorepos-and-mixed-frameworks-design) |
| [framework-features.md](Framework-feature-matrix) | What each framework supports (the matrix the README and guide are generated from: `node scripts/framework-matrix.js`) |
| [ai-context.md](AI-context) | A dense summary of the whole codebase for AI coding assistants (see also [CLAUDE.md](https://github.com/EshanDias/live-test-runner/blob/main/CLAUDE.md)) |

Package-level READMEs: [runner](https://github.com/EshanDias/live-test-runner/blob/main/packages/runner/README.md) · [core](https://github.com/EshanDias/live-test-runner/blob/main/packages/core/README.md) · [extension](https://github.com/EshanDias/live-test-runner/blob/main/packages/vscode-extension/README.md) (the Marketplace page).

User documentation: the [user guide](https://eshandias.github.io/live-test-runner/guide/) (published at the website's `/guide/`, and shown in VS Code by **Live Test Runner: Open Guide**).

New bugs and feature ideas go to [GitHub Issues](https://github.com/EshanDias/live-test-runner/issues); see [CONTRIBUTING.md](https://github.com/EshanDias/live-test-runner/blob/main/CONTRIBUTING.md).

---

<sub>Source: [docs/development/README.md](https://github.com/EshanDias/live-test-runner/blob/main/docs/development/README.md). This Wiki is generated from the repository; to change a page, open a pull request that edits its file in `docs/`.</sub>
