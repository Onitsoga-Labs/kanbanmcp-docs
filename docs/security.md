# Security details

More detail behind the [security page](https://kanbanmcp.com/security).

## Requests

Every request needs a sign-in with access to what it asks for. The URL path is the scope: one workspace address, and the path decides which boards it reaches.

## OAuth and tokens

MCP clients sign in with OAuth. Access is short-lived and renews on its own while the grant stays active, and a sign-in unused for 90 days has to be done again. Tokens and client secrets are stored hashed, never in plain text. Public-link tokens are stored hashed, with an encrypted copy so owners can see their link again. Revoking a grant stops every token under it at once.

## Personas

Personas are chosen on the consent screen and bound to the grant. Only those personas may write, while reads stay open. A persona says who the agent acts as, and it is not a secret.

## Limit to one board

Free MCP connections reach the whole workspace. On Starter, a grant can point at one board, and on Team and Scale at a set of boards. That is MCP connection setup: every other board is refused for that agent, while people keep their usual access.

Scale adds permissions. Each person gets none, view, edit or admin on each board, and a private board is hidden from everyone without access. An MCP connection can be read-only on a board, so every change it tries there is refused. An access log records each change. After a move down from Scale the permissions stay in force, and only editing them is locked.

## Public links

Public `/p` pages are read-only views of a board. Live mode shows nothing beyond that same public view. Only the owner can create, rotate or turn off a token link. On paid plans, a board can also be public at a `/p/:org/:board` address that anyone can open. Public pages show a limited view and stay apart from the signed-in app.

## Isolation

Each workspace's data is kept apart from every other workspace. Boards, members, grants and billing belong to a workspace.

## Sign-in and cookies

Sign-in is GitHub or Google, with secure cookies. Sign-in and the support form are protected against bots and abuse.

## Webhooks

Payment and email webhooks are rejected unless they prove they came from the provider. Payloads are not logged.

## Data handling

What you type is stored and shown as plain text, never run as code. Error messages stay generic. Our internal admin tools open only for approved staff.

## Limits

> We hold no certifications. A leaked refresh token or client secret works for its scope until revoked. Revoke the grant on the MCP connections page and sign in again.

---

This is the markdown copy of https://kanbanmcp.com/docs/security
