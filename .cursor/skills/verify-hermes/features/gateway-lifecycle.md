# gateway-lifecycle

The local gateway starts, is attached to by the renderer, and stops cleanly — with
no orphaned backend processes left behind after the app exits.

**Proof status: MAPPED, not yet driven.** The harness and specs exist; run them to
prove.

## Sub-features

- `ensure` — the gateway is started (or attached to) on demand.
- `attach` — the renderer connects over the launch link / WebSocket.
- `stop` — the gateway stops and its backends are reaped.
- `no-orphan` — after cleanup, no backend process survives.

## How to get to it (user POV)

- **Invisible:** the user does not manage the gateway; it starts when the app or
  `hermes webapp`/`hermes serve` runs and stops with it. The user-visible property
  is "the app connects, and closing it does not leave a runaway backend."
- **CLI:** `hermes gateway service-status` reports the gateway's state read-only.

## Driving it with the harness

Preconditions: a sandbox (`createCoreSandbox`); `HERMES_E2E_PYTHON` set. The
harness tracks the PIDs it starts (`sandboxProcesses`, `backendProcesses`) and
stops them in cleanup (`stopSandboxGateway`); it never kills by name.

- **Start / attach:** `webappLaunchLink(sandbox)` starts the gateway and returns
  the launch link; the renderer attaches. Observable: the link is returned and the
  WebSocket connects (`recordWebSockets` sees `client.capabilities` /
  `server_requests`).
- **Service status (read-only):** `hermesCli(sandbox, ['gateway', 'service-status'])`.
  Observable: exit code + status on stdout; no mutation.
- **Stop / no orphan:** after the journey, `backendProcesses(sandbox)` is empty
  and `stopSandboxGateway` leaves nothing running. Observable: the process census
  is empty post-cleanup.
- **Idle behavior:** the gateway is not reaped while a session is live, and is when
  it should be — see `no-idle-reap.spec.ts`.

Existing specs (re-runnable): `no-idle-reap.spec.ts` (gateway pid stability under
idle windows), `webapp-gateway-attach.spec.ts` and `local-gateway-attach.spec.ts`
(attach path), `boot-lifecycle.spec.ts` (start/stop lifecycle).

```bash
cd apps/desktop
HERMES_E2E_PYTHON=<repo>/.venv/bin/python \
HERMES_E2E_CHROMIUM=/usr/lib/chromium/chromium \
pnpm exec playwright test -c e2e/core/playwright.config.ts no-idle-reap
```

## Gotchas

- The process census is the evidence for "no orphan" — assert it is empty after
  cleanup, do not assume the `finally` block worked.
- `HERMES_E2E_CORE_KEEP=1` keeps the sandbox (and its gateway) for inspection;
  turn it off for a clean run.
- The gateway is started by the run under test. Never attach to, or stop, a
  gateway this run did not start.