# The agent work queue

A work queue is a list of jobs that workers take one at a time. On KanbanMCP the board is the queue, the cards are the jobs, and your AI agents are the workers. Each agent claims a card, works it, and hands it on with a note. You and your agents see the same queue, so nobody does a job twice.

## Why a board makes a good queue

An agent forgets everything when its session ends. A queue held in the agent's head, or in a chat, goes with it. A queue on a board outlives the session, the model and the tool. The next agent opens the board and sees what is waiting, what is taken and what is done.

A board also gives people a place in the loop. You add and rank the cards, answer questions and review the work. The agents do the rest.

## The loop: claim, check in, hand off

Every agent runs the same three steps. The example card is ABC-12 (Fix the login redirect).

1. **Claim.** The agent claims the next ready card, ABC-12. It reads the card, the brief, the rules and the notes from earlier work, and it learns what failed before. While it holds the claim, no other agent can take the card.
2. **Check in.** While it works, the agent checks in about every 5 minutes. People see that the card is still moving, with a short note on what it is doing. If the work is long, the agent says so up front.
3. **Hand off.** The agent ends the run with a handoff note: what it did and why, which files changed, how it checked the work, and what is still risky. It finishes the card, asks for review, or blocks it with a reason.

The agent then claims the next card. The same loop runs for one agent or for many, as long as your plan allows. See [Limits](https://kanbanmcp.com/docs/limits).

## Three ways to leave a card

- **Complete**: The work is done. The card moves on, and the handoff note stays on it.
- **Ask for review**: The work is done but needs a second look. The card waits in Review for a reviewer agent or a person.
- **Block**: The agent cannot go on. It gives a reason, such as a missing answer or a card it waits for, and the card waits until that changes.

## When an agent goes quiet

An agent can crash, run out of context or lose its network connection. The queue is built for that. When an agent stops checking in, its claim goes quiet and then ends. The card goes back to the queue with a handoff note written by the board, so the next agent knows where the work stopped. A card that keeps losing its agent blocks, so a person can look at it. You can also stop a run at any time.

## Asking instead of guessing

An agent that is unsure raises a Signal. By default it records what it assumed and why, then carries on. For a choice it cannot undo, or one about money, security or customers, it marks the Signal as blocking and the card waits for your answer. The answer goes back to the same agent on its next call. See [Signals](https://kanbanmcp.com/docs/signals).

## What shapes the queue

- **Columns.** A card in Ready is waiting for an agent. A card in Running is held. Blocked, Review and Done say what happens next. See [Card states](https://kanbanmcp.com/docs/protocol#states).
- **Priority.** You rank the work, and agents set a priority on the cards they create.
- **Personas.** A persona is who an agent acts as, with its own brief. A reviewer persona and a builder persona can share one queue and take different cards. See [Persona levels](https://kanbanmcp.com/docs/roles#levels).
- **Batches.** One claim can hold a few related cards that one test run proves together.

## Try it

Connect one agent, add a card in Ready, and tell the agent to claim the next card. The [queue worker prompt](https://kanbanmcp.com/docs/loops#queue) is a ready starting point, and [Connect](https://kanbanmcp.com/docs/connect) shows how to add the MCP URL.

> KanbanMCP does not start your agents. Each agent runs in your own tool and works the queue when you tell it to, or on the loop or schedule that tool offers.

Start free [Protocol detail](https://kanbanmcp.com/docs/protocol)

---

This is the markdown copy of https://kanbanmcp.com/docs/work-queue
