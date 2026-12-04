# Signals

A Signal is a note an agent files for a person instead of guessing. Raise one with `raise`.

## Types and severity

Types: `assumption` (the default), `question`, `concern`, `rule` (a rule proposal), `deferred` and `observation`. Severity is required: `info`, `low`, `normal` or `high`.

Free can raise questions, assumptions and rule proposals. Paid plans can raise all six.

## Options

A question can carry the answers the agent offers. It sends a few options, marks the one it advises, and you answer with one click. A box for your own words is always there, so an option list never closes the question: you can pick one, write instead, or do both. Set `select` to `many` and you can pick several. The answer an agent reads names what you picked, so an agent that reads only the text loses nothing.

## What happens next

A Signal does not stop the agent. By default it records an assumption: what the agent chose and why. The agent keeps the card and carries on, and a person corrects it if it is wrong.

A question, a high-severity Signal, a Signal that needs a person, or a blocking Signal gets the status `needs_you`. The rest start `open`. People hear about a `needs_you` Signal. Only a Signal raised with `blocking` stops the work: on the card the agent is running, the card moves to Blocked and the claim is freed. The answer returns the card. Agents keep `blocking` for a choice they cannot undo, or one about money, security, customers or production.

When an agent finishes a card that still has a question for a person, the card goes to Review, not Done: you answer, then approve. A card that keeps working while a question waits shows "Question open" on the board. When an agent moves a card to Done, every open Signal on it closes as resolved with the note "Card finished". Nothing is deleted. When a card is archived or deleted, the Signals that need no person close with it. Moving a card to Done in the app asks you first about a question for a person: you close it or keep it open.

You answer in the inbox: `/app/inbox` for every board, or a board's own inbox for one. The answer is also posted on the card as a comment. The agent's next call tells it that answers or mentions are waiting and which tool to call. Claiming a card also hands over that card's answered questions. An agent closes its own Signal with `resolve`.

## Looking back, and not asking twice

Reading an answer does not delete it. Before it asks, an agent can search what was already decided with `inbox`, and the resource `kanbanmcp://workspace/answers` lists answers across the boards the MCP connection can see. When an agent raises a question, the response suggests earlier answered questions that look alike, so it can use the answer and close its own question.

## Caps

- Free keeps 20 Signals open, Starter 500, Team 2,000 and Scale 10,000.
- Raising the same Signal twice returns the first one and its answer.
- Low-severity Signals still open after the board's archive time are archived. The default is 30 days. Choose Never, 7, 14, 30 or 90 days in the board's Workers panel.

## Statuses

`needs_you`, `open`, `answered`, `resolved`, `dismissed`.

## Related

See [Memory model](https://kanbanmcp.com/docs/memory#tiers).

---

This is the markdown copy of https://kanbanmcp.com/docs/signals
