---
name: verify-hermes
description: Drive and verify the Hermes Agent app (webapp renderer, Electron desktop, hermes CLI) through the repo's own e2e harness. Use when proving a Hermes feature end-to-end.
---

# Verify Hermes Agent

Verification map for the **Hermes Agent** product (this repo). It covers the
browser-hosted **webapp**, the **Electron desktop** shell, and the **hermes CLI**,
each driven through harnesses that already exist in the repo. The feature map in
[`features/`](features/README.md) is the maintained source of truth for what to
verify, how a user reaches it, and how to drive it.

## Read this first: what "the real app" means here

The repo's real-app harness for the desktop/webapp surfaces **is a test runner**
(Playwright e2e, `apps/desktop/e2e/core/`). Using it *is* the repo's own way of
driving the real app — say so, and do not invent a separate driver.

A `withWebapp` (webapp lane) or `launchCoreApp` (desktop lane) journey stands up:

- the **real gateway backend** — `hermes serve` / `hermes webapp`, i.e. this repo's
  `hermes_cli`, spawned with `cwd` at the repo root so the code under test is the
  checked-out tree;
- the **real renderer** — `apps/desktop/dist-webapp` (webapp lane) or the built
  Electron app (desktop lane);
- a **real browser** — headless Chromium (webapp lane) or Electron (desktop lane);
- the **real session store** — the profile's `state.db`.

The only component that is *not* real is the **model**: a `ScriptedProvider`
(`e2e/core/provider.ts`) speaks OpenAI chat-completions at the production model
boundary. That is the one legitimate test double — the model API is an external
system the product already isolates behind a provider interface. Everything else on
the path is shipped code. Never claim a run verified a real provider, and never
route around the scripted boundary and call the result "end to end."

## Surfaces and harnesses

| Surface | How it starts | Harness |
|---|---|---|
| Webapp (browser) | `hermes webapp --no-open --skip-build` in a sandbox | `withWebapp` + headless Chromium |
| Desktop (Electron) | built Electron app over the same gateway | `launchCoreApp` + `waitForInteractive` |
| CLI | `hermes` / `python -m hermes_cli.main` in a sandbox | `hermesCli()`; Python tests via `scripts/run_tests.sh` |

## Launch

Prerequisites (a fresh worktree needs them once):

```bash
# node deps + the built renderers, from apps/desktop
cd apps/desktop
pnpm install --frozen-lockfile     # node_modules (Electron runtime is prepared by postinstall)
pnpm run build                     # dist/electron-main.mjs  (desktop lane)
pnpm run build:webapp              # dist-webapp/index.html  (webapp lane)

# a Python env with the hermes deps. In an isolated worktree, reuse the main tree's:
ln -sfn /path/to/hermes-agent/.venv .venv
```

Run one webapp journey (the repo's own lane config):

```bash
cd apps/desktop
HERMES_E2E_PYTHON=/path/to/worktree/.venv/bin/python \
HERMES_E2E_CHROMIUM=/usr/lib/chromium/chromium \
pnpm exec playwright test -c e2e/core/playwright.config.ts <spec-file>
```

- **Ready signal:** Playwright prints `Running 1 test using 1 worker`; the spec's
  own first assertion (composer visible, or the desktop window interactive) is the
  app-ready gate. Do not treat "process started" as ready.
- **Teardown:** `withWebapp` / `launchCoreApp` clean up in a `finally` — they kill
  the sandbox processes, close the provider, and remove the sandbox. Set
  `HERMES_E2E_CORE_KEEP=1` to keep the sandbox for inspection. Never `pkill` by
  name; the harness tracks the PIDs it started.

## Doctor

One read-only check that the backend you are about to drive is **this tree's**
code (run from the repo root):

```bash
.venv/bin/python -c 'import hermes_cli, hermes_cli.main; print(hermes_cli.__file__)'
```

It must print `<repo>/hermes_cli/__init__.py`, not another checkout's path. The
editable install in the venv may map `hermes_cli` elsewhere; running with `cwd` at
the repo root makes the working tree win. If it prints the wrong path, fix the
cwd/venv before driving anything — a proof against the wrong tree is worthless.

## Drive

Drive through the repo's harness, not ad-hoc scripts. The primitives
(`apps/desktop/e2e/core/harness.ts`):

- `withWebapp(label, body)` — one webapp journey: scripted provider + sandbox +
  seeded config + headless Chromium. `body(sandbox, provider, browser)`.
- `webappLaunchLink(sandbox)` — runs the real `hermes webapp` CLI and returns the
  one-shot launch URL.
- `composer(page)` — `[data-slot="composer-root"] [contenteditable="true"]`.
- `send(page, text, key?, ws?)` — types into the composer and submits.
- Rendered bubbles: `[data-slot="aui_user-message-root"]`,
  `[data-slot="aui_assistant-message-root"]`; `renderedTranscript(page)` reads them.
- `provider.script(marker, steps)` / `provider.completions` / `provider.streamStarted(marker)`.
- Read-only persistence view: `storedSessionForMarker(sandbox, profile, marker)`
  reads `state.db` directly; `persistedTranscript(page, sessionId)` reads the same
  REST view the renderer hydrates from.

Scenario text carries a unique marker (`U<n>-<nonce>`) so "rendered exactly once,
in order" is a count over text — see `e2e/core/oracle.ts` for the full invariant.

## Feature map

[`features/README.md`](features/README.md) holds the baseline preconditions,
driving conventions, and proof/skip reporting rules. One file per feature, each
with the same four sections (sub-features, how a user reaches it, how to drive it
with the harness, gotchas). The map is maintained, not generated-once: when a
feature's harness or selectors change, update its file.

## Evidence and cleanup

- **UI proof:** a screenshot with the app identity visible plus the rendered
  transcript (`renderedTranscript`). Write both to a directory **outside** the
  sandbox so they survive `cleanup()`.
- **CLI proof:** the exact command, stdout, stderr, and exit code.
- **Mutation proof:** a read-only second view — `storedSessionForMarker` /
  `persistedTranscript` — confirming the change landed in the store, not just the DOM.
- Record the feature id and the entry point you drove. After cleanup, confirm the
  evidence still exists at the named location.

## Gotchas (verified on this host)

- **No Xvfb / no sudo.** The Electron headful lane cannot run under a virtual
  display here. Use the **webapp lane** (headless Chromium, no display needed), or
  a live session (`DISPLAY=:0`) at the cost of popping a window on the user's desk.
- **No Playwright-managed browser.** `~/.cache/ms-playwright` is absent. Point
  `HERMES_E2E_CHROMIUM` at the system binary (`/usr/lib/chromium/chromium`);
  `launchCoreChromium` honors it.
- **Fresh worktree has no `node_modules`/`.venv`.** Symlink the main tree's `.venv`
  and run `pnpm install --frozen-lockfile`. `cwd` at the worktree makes `hermes_cli`
  resolve to the worktree (see Doctor).
- **The webapp lane is Linux-only** (`withWebapp` skips elsewhere) and requires
  `dist-webapp/index.html` (`pnpm run build:webapp`).
- **`.cursor/` is gitignored** (`.gitignore`); force-add this skill
  (`git add -f .cursor/skills/verify-hermes`).

## What this skill refuses to cover

- **A real external model.** The model is the scripted boundary. Runs prove the
  app's behavior given a model response, not a specific provider's behavior.
- **Surfaces with no existing harness** — the native macOS/Windows shells, mobile,
  the WhatsApp bridge. No driver here; do not fake one.
- **The Electron headful lane on a headless host** without Xvfb — refused; use the
  webapp lane and say which lane you used.
- **A gateway the run did not start.** Never drive an instance this run did not
  launch; isolation is non-negotiable.
- **A skipped entry point reported as verified.** If an entry point was skipped
  (e.g. the desktop lane on a headless host), say so — do not substitute another
  path and call it covered.