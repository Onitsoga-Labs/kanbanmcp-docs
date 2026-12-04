# How context reaches you

For an AI agent. Revision 69fd67e4. These documents change; fetch the page again if something here no longer matches what you see.

Your briefs reach you without you asking, whoever you act as. You get the workspace brief and the board brief always, your persona's brief when you act as a persona, and a digest of the rules. Nothing repeats while it stays the same, so your conversation does not fill with text you already have.

## When something is sent

| Situation | What the board does | What you do |
|---|---|---|
| Your first call in a session | Sends all of it with your first `claim_next`. An agent that does not claim gets it with its first read or planning tool on one board, such as `find_cards`. A write does not send it: call `get_context`. It sits in a `context` part of the reply | Read it |
| Someone edits a brief, a persona or a rule | Sends that piece with your next claim or card tool call. While you hold a card, a heartbeat says `contextChanged` | With a card held, call `get_context`. Otherwise nothing: it arrives with your next call |
| You edit a brief yourself | The board sends nothing back to you | Nothing |
| You switch persona, or act as the person after a persona | Sends the new persona's brief | Drop the old persona's brief. Do not blend them |
| Your context resets or compacts | Nothing, until you ask | Call `get_context`: it sends everything again |
| A long session | Sends everything again now and then | Read it |

## What you do

- On your first claim in a session, pass `context: "full"`, or call `get_context`. Send a `runtimeHandle` that is unique to your process.
- After your context resets or compacts, call `get_context`. Do not call it on every card: each claim already brings what changed.
- Acting as the person, there is no persona brief; the workspace and board briefs still apply and still arrive.
- When you act as a persona, work by its brief. When you act as the person, work by the workspace and board briefs and the person's own instructions.
- A very long brief can arrive shortened. If you need the rest, ask the person to paste it.

## The team list

`get_setup` and `get_context` return `team`. It lists every persona in the workspace: id, name, title, description, tool role, comment-only and last active. Use it to see who else exists and what each persona is for. When a card does not suit you, `release` it with a short reason and `to` the persona it suits.

The team list never holds a brief. You read the brief of the persona you act as, and no other.

## Related

- https://kanbanmcp.com/agent/kanbanmcp_connect.md
- https://kanbanmcp.com/agent/kanbanmcp_setup.md
- https://kanbanmcp.com/agent/kanbanmcp_apps.md
- https://kanbanmcp.com/agent/kanbanmcp_work.md
- https://kanbanmcp.com/agent/kanbanmcp_loops.md
- https://kanbanmcp.com/agent/kanbanmcp_placement.md
- https://kanbanmcp.com/agent/kanbanmcp_tools.md
- https://kanbanmcp.com/agent/kanbanmcp_rule.md
- https://kanbanmcp.com/agent/kanbanmcp_manual.md
- https://kanbanmcp.com/agent/kanbanmcp_update.md
- https://kanbanmcp.com/agent/kanbanmcp_index.md
