# verify-hermes feature map

The maintained source of truth for verifying Hermes Agent features. One file per
feature; each follows the same four-section contract (see any feature file). This
README holds the rules that apply to every feature.

## Baseline preconditions

Every feature proof starts from a clean, isolated baseline. Do not drive an app
instance that this run did not start.

- **Disposable data dir.** Each journey gets a fresh sandbox (`createCoreSandbox`):
  temp `HOME`, `HERMES_HOME`, and user-data. Nothing from a previous run is reused.
  Set `HERMES_E2E_CORE_ROOT` to relocate the sandbox parent; `HERMES_E2E_CORE_KEEP=1`
  to keep it for inspection.
- **Per-run env.** `HERMES_E2E_PYTHON` points at the venv that has the hermes deps;
  `HERMES_E2E_CHROMIUM` points at the browser binary. The harness strips credentials
  and `HERMES_*` from the child env and sets `HERMES_DESKTOP_HERMES_ROOT` to the repo
  root, so the backend is the checked-out tree.
- **Seeds.** The provider config (`writeProviderHome`) points the model at the
  scripted provider and pre-seeds UI prefs (e.g. discovery splashes seen) so a
  journey starts where a configured user starts, not at onboarding.
- **Doctor.** Confirm the backend resolves to this tree's code before driving
  (see `../SKILL.md` → Doctor). A proof against the wrong checkout is invalid.

## Driving conventions

- **Real selectors first.** Prefer `data-slot` / ARIA roles the harness already
  exposes (`composer`, `renderedTranscript`, session rows). Do not reach into
  brittle class names when a harness helper exists.
- **Literal commands.** Every step names the exact command or harness call and the
  observable result. No "then interact with the app."
- **Unique markers.** Scenario text carries a `U<n>-<nonce>` marker so rendering,
  persistence, and provider traffic can be counted independently.
- **Restore seeds / clean up.** The harness `finally` block kills the processes it
  started and removes the sandbox. Never `pkill` by name.
- **Keep proof artifacts.** Write evidence outside the sandbox so it survives
  cleanup; confirm it exists afterward.

## Proof and skip reporting

For each feature you drive, record:

- **UI:** a screenshot with the app identity visible + the rendered transcript
  (`renderedTranscript`). State the feature id and the entry point you drove.
- **CLI:** the exact command, stdout, stderr, and exit code.
- **Mutation:** a read-only second view (`storedSessionForMarker` /
  `persistedTranscript`) confirming the change landed in the store, not just the DOM.
- **Skip honesty.** If an entry point is skipped (e.g. the desktop lane on a
  headless host), say so explicitly. **Never report a skipped entry point as
  verified via another path.** Driving the webapp does not verify the Electron
  shell, and vice versa.

## Feature files

- [`webapp-chat-send.md`](webapp-chat-send.md) — send a chat message, get a reply.
- [`webapp-session-manage.md`](webapp-session-manage.md) — pin / reorder / rename / reopen chats.
- [`desktop-boot-chat.md`](desktop-boot-chat.md) — Electron boot + first chat.
- [`cli-chat-turn.md`](cli-chat-turn.md) — one-shot chat turn from the terminal.
- [`gateway-lifecycle.md`](gateway-lifecycle.md) — gateway ensure/attach/stop, no orphan backends.