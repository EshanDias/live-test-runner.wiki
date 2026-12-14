# Live Test Runner documentation

Live Test Runner is a VS Code extension that reruns the tests affected by each save and shows the results in the editor, for Jest, Vitest, Angular, pytest and Go.

The docs come in three kinds. Pick the one for your question:

| I want to know… | Read |
|---|---|
| **What a feature does**, in plain language | [Features](#features) |
| **What a feature must do**, and how that is checked | [Requirements](#requirements) |
| **How it is built**, to change or fix it | [Development](#development) |
| **How to use it** day to day | The [user guide](https://eshandias.github.io/live-test-runner/guide/) |

## Features

What each feature is for, how it behaves, and its limits. No code knowledge needed.

- [Test runs](Test-runs): Start, batches that fit your machine, hanging tests, Stop
- [Test Explorer and editor](Test-Explorer-and-editor): every test listed before it runs; icons, durations, `▶ Run` in the editor
- [On-save reruns](On-save-reruns): save a file, only the affected tests run
- [Ignoring tests](Ignoring-tests): leave a test, suite or file out until Stop; run only the ones you pick
- [Results panel](Results-panel): results, console output and failures per test
- [Coverage](Coverage): bars on every line, and the tests that ran it
- [Debugging](Debugging): `▷ Debug` one test with breakpoints
- [Monorepos and mixed frameworks](Monorepos-and-mixed-frameworks): many projects in one window, Jest + Vitest + pytest + Go side by side
- [AI assistants](AI-assistants): Copilot, Cursor and terminal agents read live results and rerun tests themselves

## Requirements

What the extension must do, each requirement linked to the tests that check it.

- [Project-wide requirements](Project-wide-requirements): rules every feature follows (zero config, never touch the user's project, the resource budget…)
- [Test runs](Test-runs-requirements) · [Test Explorer and editor](Test-Explorer-and-editor-requirements) · [On-save reruns](On-save-reruns-requirements) · [Ignoring tests](Ignoring-tests-requirements) · [Results panel](Results-panel-requirements) · [Coverage](Coverage-requirements) · [Debugging](Debugging-requirements) · [Monorepos and mixed frameworks](Monorepos-and-mixed-frameworks-requirements) · [AI assistants](AI-assistants-requirements)

Requirements marked ⚠️ have no automated test yet.

## Development

How the code is organised and how to work on it.

- [Developer guide](Developer-Guide): setup, build, logging, adding a framework, tests, releases
- [Architecture](Architecture): packages, data model, execution flow, key decisions
- Feature designs:
  - [Test runs](Test-runs-design) · [Test Explorer and editor](Test-Explorer-and-editor-design) · [On-save reruns](On-save-reruns-design) · [Ignoring tests](Ignoring-tests-design) · [Results panel](Results-panel-design) · [Coverage](Coverage-design) · [Debugging](Debugging-design) · [Monorepos and mixed frameworks](Monorepos-and-mixed-frameworks-design) · [AI assistants](AI-assistants-design)
- [Framework feature matrix](Framework-feature-matrix): what each framework supports
- [AI context](AI-context): a dense summary of the codebase for AI coding assistants

## Keeping these docs current

The docs describe the code as it is. A change isn't finished until its docs match it, in the same pull request:

| You change… | Update |
|---|---|
| What users see a feature do (behaviour, UI, a limit) | `docs/features/<feature>.md`, the user guide (`docs/live-test-runner-guide.html`), both changelogs |
| What a feature must do, or a test that checks it | `docs/requirements/<feature>.md`: add or edit the row; when you add a test for a ⚠️ row, name it and drop the ⚠️ |
| How a feature is built (key files, flow, a design decision) | `docs/development/design/<feature>.md`; `docs/development/architecture.md` when the big picture changes |
| A setting or command | The feature page's settings table, the guide's settings or commands table, `packages/vscode-extension/README.md` |
| A project-wide rule | `docs/requirements/project-rules.md` and `CLAUDE.md` |
| A new feature | All three pages (copy an existing set as the template), and list them in `docs/README.md` |
| A removed feature | Delete its pages and every link to them |

Before opening the pull request, run `node scripts/build-wiki.js --check`. It fails on a broken link, and the PR checks run it too.

## Contributing

- Report a bug or ask for a feature on [GitHub Issues](https://github.com/EshanDias/live-test-runner/issues)
- [Contributing guide](https://github.com/EshanDias/live-test-runner/blob/main/CONTRIBUTING.md) · [Code of Conduct](https://github.com/EshanDias/live-test-runner/blob/main/CODE_OF_CONDUCT.md) · [Security policy](https://github.com/EshanDias/live-test-runner/blob/main/SECURITY.md) · [Changelog](https://github.com/EshanDias/live-test-runner/blob/main/CHANGELOG.md)

These pages are kept in the repository under `docs/` and copied to the [Wiki](https://github.com/EshanDias/live-test-runner/wiki) on every release. To change a page, open a pull request that edits the file in `docs/`.

---

<sub>Source: [docs/README.md](https://github.com/EshanDias/live-test-runner/blob/main/docs/README.md). This Wiki is generated from the repository; to change a page, open a pull request that edits its file in `docs/`.</sub>
