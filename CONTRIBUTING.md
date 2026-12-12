# Contributing

## Setup

Requires Node.js 22 and pnpm 10.

    pnpm install
    pnpm dev      # open the printed URL + /editor/
    pnpm typecheck
    pnpm build

There is no automated test suite yet: describe how you verified your change in the PR.

## Workflow

1. Open or pick an issue. Maintainers triage with `status:`, `priority:` and `area:` labels; `good first issue` and `help wanted` mark where to start.
2. Branch from `main` (`feat/...`, `fix/...`, `chore/...`).
3. Keep PRs focused. Use Conventional Commits for titles (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`).
4. Fill in the PR template. CI must pass (`pnpm typecheck`, `pnpm build`).
5. A maintainer reviews and squash-merges. Every push to `main` deploys to GitHub Pages.

## Rules for elements and layout

The paginator measures the print rendering while the editor shows the edit rendering on the same pages, so both modes must produce boxes of the same size. See *Adding a built-in element* in the README.

## Label guide

- Type: `bug`, `enhancement`, `documentation`, `performance`, `security`, `refactor`, `chore`, `dependencies`, `question`
- Status: `status: needs-triage` (default), `needs-info`, `confirmed`, `blocked`
- Priority: `priority: critical | high | medium | low`
- Area: `area: paginator | editor-ui | components | elements | file-format | google-drive | print | ai-webmcp | build-ci`
- Flags: `breaking change`, `good first issue`, `help wanted`
- Closing: `duplicate`, `invalid`, `wontfix`

PR labels for `area:` and `documentation` are applied automatically from changed paths.
