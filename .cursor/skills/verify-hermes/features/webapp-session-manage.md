# webapp-session-manage

Manage chat sessions from the webapp sidebar: create, pin, reorder, rename, and
reopen chats. The sidebar is the user's index of conversations; these controls
keep it ordered and durable across reloads.

**Proof status: MAPPED, not yet driven.** The harness and specs exist; run them to
prove, and record the result here.

## Sub-features

- `new-chat` — start a fresh chat (sidebar "New chat", `Alt+N`).
- `pin` — pin a chat so it stays at the top.
- `reorder` — move pinned chats into a chosen order.
- `rename` — change a chat's title.
- `reopen` — reopen a pinned/renamed chat after reload.

## How to get to it (user POV)

- **Webapp sidebar:** the Chats panel lists sessions; right-click (or the row
  menu) exposes Pin / Rename; pinned chats live in a pinned section that can be
  dragged into order.
- **Desktop (Electron):** the same sidebar in the packaged app.
- **CLI:** `hermes sessions` can list/rename server-side (see
  [`cli-chat-turn.md`](cli-chat-turn.md)).

## Driving it with the e2e harness

Preconditions: as [`webapp-chat-send.md`](webapp-chat-send.md) (webapp lane up,
Doctor passes). Pinned/reordered state must be checked **after a reload** to prove
persistence, not just in-session.

- **Send a chat to pin:** `send(page, "U<n>-<nonce> …")`; wait for the reply.
  Observable: the session row appears in the sidebar.
- **Pin:** open the row menu, choose Pin. Observable: the session moves into
  `[data-slot="pinned-section"]`.
- **Reorder:** drag pinned rows into order (or use the menu). Observable: the
  `[data-slot="session-title"]` order changes.
- **Reload:** `page.reload()` (or re-open the launch link). Observable: the pinned
  order and titles survive — read `[data-slot="pinned-section"]` again.
- **Read-only second view:** `storedSessionForMarker` / the sessions REST view
  confirm the title/pin state landed in the store.

Existing specs (re-runnable): `webapp-pinned-order.spec.ts` (pin + reorder +
reload persistence), `webapp-session-pin-reopen.spec.ts`,
`webapp-agent-pin-order.spec.ts`. Run one with:

```bash
cd apps/desktop
HERMES_E2E_PYTHON=<repo>/.venv/bin/python \
HERMES_E2E_CHROMIUM=/usr/lib/chromium/chromium \
pnpm exec playwright test -c e2e/core/playwright.config.ts webapp-pinned-order
```

## Gotchas

- Pin/reorder state is client + store state; an in-session check alone does not
  prove persistence. Always reload and re-read.
- The pinned section selector is `[data-slot="pinned-section"]`; titles are
  `[data-slot="session-title"]`. Do not hardcode class names.
- Renaming may auto-derive a title from the first prompt; use a marker so the
  expected title is unambiguous.