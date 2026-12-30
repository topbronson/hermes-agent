# webapp-chat-send

Send a chat message in the browser-hosted webapp and receive the assistant's
reply. This is the core user journey: open a chat, type, send, watch the reply
stream in, and confirm the turn is persisted.

**Proof status: PROVEN** end-to-end through the repo's own harness (see below).

## Sub-features

- `send` — type into the composer and submit a message.
- `reply-stream` — the assistant reply renders as it streams.
- `persist` — the user turn and assistant reply land in the profile session store.

## How to get to it (user POV)

- **Webapp (browser):** start the gateway (`hermes webapp`), open the printed
  launch link, and the composer is ready in a fresh chat. This is the entry point
  proven here.
- **Desktop (Electron):** the same composer inside the packaged app — see
  [`desktop-boot-chat.md`](desktop-boot-chat.md). Not driven on a headless host.
- **CLI:** `hermes chat` in a terminal — see [`cli-chat-turn.md`](cli-chat-turn.md).

## Driving it with the e2e harness

Preconditions: `apps/desktop/dist-webapp/index.html` built (`pnpm run build:webapp`);
a venv with the hermes deps (`HERMES_E2E_PYTHON`); `HERMES_E2E_CHROMIUM` set to the
system Chromium; Doctor passes (backend resolves to this tree).

The driver composes the repo's harness primitives. Save this as
`apps/desktop/e2e/core/verify-webapp-chat-send.spec.ts` (the harness and
`@playwright/test` only resolve inside `apps/desktop`):

```ts
import fs from 'node:fs'
import path from 'node:path'
import { expect, test } from '@playwright/test'
import {
  composer, renderedTranscript, send, storedSessionForMarker, webappLaunchLink, withWebapp
} from './harness'

const EVIDENCE_DIR = process.env.HERMES_VERIFY_EVIDENCE ?? '/tmp/verify-hermes-proof'
const MARKER = 'U1-proof'
const REPLY = 'Proof reply for the chat-send feature.'

test('webapp chat: send a message, see the reply, and confirm it persists', async () => {
  await withWebapp('chat-send-proof', async (sandbox, provider, browser) => {
    provider.script(MARKER, [{ text: [REPLY] }])
    const page = await browser.newPage()
    await page.goto(await webappLaunchLink(sandbox))
    await expect(composer(page)).toBeVisible({ timeout: 90_000 })
    await send(page, `${MARKER} hello from the verification proof`)
    await expect(page.locator('[data-slot="aui_assistant-message-root"]').first())
      .toContainText(REPLY, { timeout: 60_000 })

    let sessionId: string | null = null
    for (let i = 0; i < 40 && sessionId === null; i += 1) {
      sessionId = storedSessionForMarker(sandbox, 'default', MARKER)
      if (sessionId === null) await new Promise(r => setTimeout(r, 500))
    }
    expect(sessionId).not.toBeNull()

    fs.mkdirSync(EVIDENCE_DIR, { recursive: true })
    await page.screenshot({ path: path.join(EVIDENCE_DIR, 'chat-send-reply.png'), fullPage: true })
    fs.writeFileSync(path.join(EVIDENCE_DIR, 'chat-send-transcript.json'),
      JSON.stringify(await renderedTranscript(page), null, 2))
    await page.close()
  })
})
```

Run it:

```bash
cd apps/desktop
HERMES_E2E_PYTHON=<repo>/.venv/bin/python \
HERMES_E2E_CHROMIUM=/usr/lib/chromium/chromium \
pnpm exec playwright test -c e2e/core/playwright.config.ts verify-webapp-chat-send
```

- **Open the webapp:** `webappLaunchLink(sandbox)` runs the real `hermes webapp`
  CLI; the returned link is the one-shot launch URL. Observable: the renderer loads.
- **Composer ready:** `expect(composer(page)).toBeVisible()`. Observable: the
  `[data-slot="composer-root"]` editor is visible (provider pre-seeded, no onboarding).
- **Send:** `send(page, "U1-proof …")` types and submits. Observable: the provider
  records a completion for the marker.
- **Reply renders:** the assistant bubble contains the scripted reply. Observable:
  `[data-slot="aui_assistant-message-root"]` shows the reply text.
- **Persist (read-only second view):** `storedSessionForMarker(sandbox, 'default', MARKER)`
  returns a session id. Observable: the turn is in `state.db`, independent of the DOM.

Existing specs that exercise this journey (re-runnable as-is):
`webapp-first-send-sidebar.spec.ts`, `webapp-pinned-order.spec.ts` (its first steps
are a send→reply).

**Verified result (this host):** `1 passed (9.1s)`. Evidence: user + assistant
bubbles rendered, `persistedSessionId` = `local-5255d13d…`, provider completions = 1,
screenshot shows the Hermes Agent UI with both messages.

## Gotchas

- The model is scripted. This proves the app's send/reply/persist path given a
  model response, not a real provider's behavior.
- The webapp lane is Linux-only and needs `dist-webapp/index.html`.
- `storedSessionForMarker` can read `null` mid-WAL-checkpoint; poll it (the driver
  does) rather than asserting once.
- Writing evidence inside the sandbox is lost on cleanup — write outside it.