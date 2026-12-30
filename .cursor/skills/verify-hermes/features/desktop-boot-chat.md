# desktop-boot-chat

The Electron desktop app boots to an interactive window and the first chat sends
and replies. This is the packaged-desktop equivalent of
[`webapp-chat-send.md`](webapp-chat-send.md), over the same gateway.

**Proof status: MAPPED, not driven on this host.** The Electron headful lane needs
a display; this host has no Xvfb (see `../SKILL.md` → Gotchas). On a host with a
display (or Xvfb), run the mapped specs and record the result here. Do **not**
report this as verified via the webapp lane — they are different surfaces.

## Sub-features

- `boot` — the app starts and reaches an interactive window.
- `first-chat` — send a message and get a reply in the desktop shell.
- `onboarding` — first-run provider setup, when not pre-seeded.

## How to get to it (user POV)

- **Desktop:** launch the built Electron app (`pnpm run dev` for development, or
  the packaged build). The window opens to the chat surface.
- The same composer/sidebar as the webapp, inside Electron.

## Driving it with the e2e harness

Preconditions: `apps/desktop/dist/electron-main.mjs` built (`pnpm run build`); a
display available (Xvfb or a live session); `HERMES_E2E_PYTHON` set; Doctor passes.
The desktop lane launches a real Electron + `hermes serve`, so it is heavier than
the webapp lane — run one worker.

- **Boot:** `launchCoreApp(...)` starts Electron; `waitForInteractive(page)` is the
  ready gate. Observable: the window is interactive (composer present), not just
  "process started."
- **First chat:** `send(page, "U<n>-<nonce> …")`; wait for the assistant bubble.
  Observable: the reply renders in the desktop transcript.
- **Oracle:** the transcript oracle (`e2e/core/oracle.ts`) checks each persisted
  message renders exactly once, in order, matching what the provider streamed.

Existing specs (re-runnable where a display exists): `boot-lifecycle.spec.ts`,
`onboarding-first-chat.spec.ts`. Run with the desktop lane config on a host with
Xvfb:

```bash
cd apps/desktop
xvfb-run -a env HERMES_E2E_PYTHON=<repo>/.venv/bin/python \
  pnpm exec playwright test -c e2e/core/playwright.config.ts boot-lifecycle
```

## Gotchas

- **No Xvfb here.** Without a display this lane cannot run; say so rather than
  substituting the webapp lane.
- Electron needs `--disable-gpu --no-sandbox` and (on Wayland) an ozone flag — the
  harness sets these; do not hand-roll the launch.
- The desktop lane spawns a real `hermes serve`; cleanup kills it in `finally`.
  Never leave it running or `pkill` by name.