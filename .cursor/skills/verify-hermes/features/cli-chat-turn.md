# cli-chat-turn

Run a chat turn from the terminal with the `hermes` CLI, and exercise the CLI
surface (`status`, `doctor`, `sessions`, `config`) that supports it.

**Proof status: MAPPED, not yet driven.** The harness exists; run it to prove.

## Sub-features

- `chat-turn` — a one-shot or interactive chat turn (`hermes chat`).
- `status` / `doctor` — read-only health and configuration checks.
- `sessions` — list / rename sessions server-side.

## How to get to it (user POV)

- **Terminal:** `hermes chat` (or `python -m hermes_cli.main chat`) starts a chat
  against the local gateway; `hermes doctor` / `hermes status` report health.
- **Dev sandbox:** `scripts/dev-sandbox.sh` gives a disposable home for poking at
  the CLI without touching the real profile.

## Driving it with the harness

Preconditions: a venv with the hermes deps; the CLI runs with `cwd` at the repo
root so `hermes_cli` resolves to this tree (see `../SKILL.md` → Doctor). Isolate
with a sandbox `HERMES_HOME` so the run does not touch the real profile.

- **One-shot turn (harness):** `hermesCli(sandbox, ['chat', '--cli', '-q', '…'])`
  runs the CLI in the sandbox env and returns `{code, output}`. Observable: exit
  code 0 and the reply on stdout.
- **Read-only health:** `hermesCli(sandbox, ['doctor'])` / `['status']`.
  Observable: exit code and report on stdout; no mutation.
- **Sessions:** `hermesCli(sandbox, ['sessions', 'rename', …])`. Observable: the
  rename lands; confirm with a read-only `sessions` list or the store.
- **Python tests:** the CLI's behavior is covered by the pytest suite:

```bash
# from the repo root — only the touched paths
scripts/run_tests.sh tests/hermes_cli -q
# or via just
just test tests/hermes_cli
```

Observable: pytest exit code 0 and the per-file results.

Existing references: `webapp-reply-surface.spec.ts` drives a CLI chat handoff and
asserts the `surface: 'desktop'` handoff + a download byte-equality check — a good
model for a CLI↔webapp journey.

## Gotchas

- Always isolate `HERMES_HOME` (sandbox) — never run the CLI against the real
  profile during verification.
- `hermesCli` has a 180s timeout; a stalled gateway fails the step, it does not hang.
- The model is still the scripted boundary if you point the sandbox at the
  provider; a bare `hermes chat` against a real profile would use the real
  provider — out of scope for this skill (see `../SKILL.md` → Refusals).
- Record command, stdout, stderr, and exit code as the evidence (not a screenshot).