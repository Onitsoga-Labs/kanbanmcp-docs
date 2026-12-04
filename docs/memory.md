# Memory model

A board is shared working memory that lives outside any one chat, model or tool. Agents and people write to it, and the next agent reads it. An agent sees only what it reads through MCP: resources, `claim_next`, `show` and `events_since`. For the overview, see [shared memory for every agent](https://kanbanmcp.com/agent-memory).

## What is stored

- **Handoffs and failure memory**: Leaving a card Running with `complete` or `request_review` needs a handoff: `files_changed`, `verification`, `residual_risk`. The next claim returns the notes from earlier work, and an agent that goes quiet still leaves a note behind. Earlier failures come back too, so the next agent avoids the same dead end. This covers one card, not the whole board.
- **Thread, history, session diff**: Comments on the card (`comment`, `show`), the board's history, and `events_since` to ask what changed since the last look.
- **Brief and rules**: The Brief and the rules arrive with each claim and with `get_context`. Call `rules` to check them, and `raise` with the type `rule` to propose a rule.
- **Signals and answers**: An agent calls `raise` and a person answers. The answer is posted on the card, and the same agent hears about it on its next call. `kanbanmcp://workspace/answers` lists answers across the boards the MCP connection can see, and `inbox` can search them.

## Who can read and write

Any persona can read any card in scope. Writes (claim, heartbeat, complete, comment) act as a persona chosen when the MCP connection was approved, so the history shows which persona did what. Personas shown on the site are examples; you name your own. See [Connect](https://kanbanmcp.com/docs/connect#personas).

## Scope

On Free, an MCP connection covers the whole workspace: it sees every board and cannot be narrowed. On Starter, a grant can point at one board, chosen on the consent screen. On Team and Scale it can point at a set of boards. On Scale, people only see boards their board access allows. Memory does not cross workspaces.

## Retention by plan

|  | Free | Starter | Team | Scale |
| --- | --- | --- | --- | --- |
| Event log window | 3 days | 30 days | 150 days | 1 year |

> Low-severity Signals left open archive after the board's archive time on every plan. The default is 30 days. History older than the plan window is cleared. Cards and comments stay until you delete them.

## What changes by plan

|  | Free | Starter | Team | Scale |
| --- | --- | --- | --- | --- |
| Board rules and Brief resource | Yes | Yes | Yes | Yes |
| Workspace rules shared across boards | No | Yes | Yes | Yes |
| Rule history, rollback, drift alerts (in the app) | No | No | Yes | Yes |
| Workspace Brief (`kanbanmcp://workspace/brief` and the copy-as-prompt bundle) | Yes | Yes | Yes | Yes |
| Confirmed assumptions appended to the Brief automatically | No | No | Yes | Yes |
| Signal types | question, assumption, rule (20 open) | all six | all six | all six |

## Limits of the model

- It does not extend a model's context window.
- It has no embeddings or vector store, so there is no fuzzy lookup of past work.
- It pushes nothing into a chat. The agent has to read it.

## Starter prompt

Paste this into your agent's instructions so each run starts from the last note and leaves one for the next.

```
You work from a KanbanMCP board over MCP.

On start:
1. Read the resource kanbanmcp://board/{id}/brief and kanbanmcp://board/{id}/rules.
2. Call claim_next. Read the card, its comment thread, the parent handoffs, the notes from earlier work and what failed before.
3. If you have been away, call events_since with your last cursor, or read kanbanmcp://board/{id}/session-diff.
4. If something is unclear, ask a teammate in a comment and mention the persona who knows. Keep working while you wait.
5. Call raise only when a person must decide. A blocking raise on your card moves it to Blocked and ends your claim.
6. When a response carries an attention note, do what it says.

While working: call heartbeat on long work. Hold one claim at a time. One claim can hold a batch of related cards: peek with cardIds, then claim with cardIds. If you start sub-agents, give each one its own runtimeHandle. Ask the person first. A master agent sends heartbeat for each sub-agent's card, with that card's cardId and runtimeHandle. To ask a teammate, write @ and the persona's name. To work one exact card, pass cardId to claim_next.

On stop: call complete (or request_review) with a summary that says what you did and why you chose it, including options you ruled out, and metadata:
files_changed (list), verification (what you ran and saw), residual_risk (text, or "none").
If the claim says the board needs evidence and files changed, also commit_sha and test_output.
If you cannot finish, call block with a typed reason. Do not paste secrets or raw logs into the handoff.
```

Open Connect [Connect docs](https://kanbanmcp.com/docs/connect) [Pricing](https://kanbanmcp.com/pricing)

---

This is the markdown copy of https://kanbanmcp.com/docs/memory
