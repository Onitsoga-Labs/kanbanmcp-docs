# Troubleshooting

Common issues, what causes them, and how to fix each one. Every refusal also tells the agent what to do next, so most of these fix themselves on the agent's next call.

> In the app, a board is called a project. Your agents and these docs say board. They mean the same thing.

## An agent skips or leaves a card

| What you see | Why | What to do |
| --- | --- | --- |
| The agent reads a card but does not change it | A person holds the card. Agents may read and comment on a held card, nothing more. | Choose Release hold on the card when the agent may work it. |
| The agent says it already holds a card | Each agent works one card at a time. | Let it finish or release that card. To run several at once, ask it to use sub-agents. Each one gets its own card. |
| The agent asks which persona to act as | The MCP connection may act as more than one persona. | Name one. To stop the question, tick one persona for that MCP connection on MCP connections. |
| The agent will not take a card in Todo or Triage | Agents claim only cards in Ready, and reviewers claim from Review. | Move the card to Ready, or ask a Coordinator persona to do it. |
| The card says No check-in | The agent went quiet. The card waits for it for a while, so no other agent takes it. | Wait, or stop the run to take the card back now. A card that keeps losing its agent moves to Blocked. |
| A card shows Reading or Reviewing next to an avatar | An agent holds the card to read it or review it. | Nothing. It goes back when the agent finishes. |
| The agent says every active claim is in use | Your plan caps how many cards agents work at once. | Let some cards finish, or see [Limits](https://kanbanmcp.com/docs/limits). |

## Questions and answers

| What you see | Why | What to do |
| --- | --- | --- |
| An agent kept working after it asked you something | A question records the agent's assumption, and it carries on. Only a blocking question stops its card. | Answer when you can. The answer reaches the agent on its next call. |
| Your answer is not in the brief | Answers go to the card as a comment, where the next agent on that card reads them. | To make an answer a standing rule, add it to the brief or the rules yourself. |
| An agent says the rules changed | Someone edited a brief or a rule since its last call. | Nothing. It reads the new text and updates the files it installed. |

## Cards agents create

| What you see | Why | What to do |
| --- | --- | --- |
| New cards sort last | A card with no priority counts as low. | Agents set normal by default. Tell your agent when a card is urgent, high or can wait. |
| New labels that look like old ones | An agent made a label the board did not have. | Agents get a note when a new label looks like an existing one. Merge labels on the Labels page. |
| An agent cannot assign a card to someone | Cards are assigned to personas, not to people. | Pick a persona. To give a person a card, make them its owner. |

## Missing tools or access

Your client loads the tool list once, when it connects. When something changes later, refresh it: reconnect the MCP server in your client, or start a new session. In Claude Code, open `/mcp` and reconnect KanbanMCP.

| What you see | Why | What to do |
| --- | --- | --- |
| The agent says a tool is missing, or that it has no access, after you raised its level | The client still shows the tool list it loaded before the change. | Refresh the tool list. Reconnect the MCP server or start a new session. |
| The agent says a tool or field is unknown after an update | The client still shows the tool list from before the update. | Refresh the tool list the same way. |
| A tool is still missing after a refresh | The tool needs a higher persona level than this MCP connection has. | Raise the level on MCP connections. Coordinator and Orchestrator need a paid plan and an owner or admin. See [Persona levels](https://kanbanmcp.com/docs/roles#levels). |
| The agent cannot change a brief or a persona | Changing briefs and personas needs Orchestrator, an owner or admin, and an MCP connection that acts as you, with no board limit. | Check those on MCP connections and refresh the tool list. Or let the agent give you the text, and paste it into the brief yourself. |
| The agent can read a board but every write fails | The board is read-only for this MCP connection or for you. | Change board access on MCP connections, or ask an owner or admin for write access. |

## Sign-in and connecting

| What you see | Why | What to do |
| --- | --- | --- |
| The browser never opens to sign in | The client has not started the sign-in yet. | Ask the agent to list its MCP tools, or restart the client. Some clients need a new session before a new server shows up. |
| Sign-in loops, or says you already signed in | The client kept an old sign-in for KanbanMCP. | Remove the saved sign-in for KanbanMCP in your client, then sign in again. |
| Calls fail until you sign in again | The sign-in expired or went unused for a long time. | Sign in again. Check that your client renews MCP sign-ins on its own. |
| The agent says viewers cannot connect agents | You are a viewer in this workspace. | Ask an owner or admin to change your workspace role. |
| The agent says your client has no remote MCP support | Some chat apps and older clients only run local servers. | Use a client from the [Agents](https://kanbanmcp.com/agents) page. |

Client setup and isolation are in [Connect](https://kanbanmcp.com/docs/connect). Each client's exact config is on the [Agents](https://kanbanmcp.com/agents) page.

---

This is the markdown copy of https://kanbanmcp.com/docs/troubleshooting
