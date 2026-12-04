# Roles and access

Every person in a workspace has one Workspace role: Owner, Admin, Member or Viewer. A workspace role applies everywhere: in the app, the API and MCP connections.

## Workspace roles

Owners and admins can do the most, members work on boards, and viewers read.

| Can they | Owner | Admin | Member | Viewer |
| --- | --- | --- | --- | --- |
| See projects and cardsOn Scale, Project access can hide a project from members and viewers. | Yes | Yes | Yes | Yes |
| Create and edit cards | Yes | Yes | Yes | No |
| Comment on cards | Yes | Yes | Yes | No |
| Move cards | Yes | Yes | Yes | No |
| Hold, pin or hide cards | Yes | Yes | Yes | No |
| Edit project briefs and rules | Yes | Yes | Yes | No |
| Create and copy projectsUp to the project limit of your plan. | Yes | Yes | Yes | No |
| Delete projects | Yes | Yes | No | No |
| Change project settings and columns | Yes | Yes | No | No |
| Create or turn off a public link | Yes | No | No | No |
| Set Project access and read the access logScale only. | Yes | Yes | No | No |
| Manage Personas | Yes | Yes | No | No |
| Create MCP connectionsMembers connect to projects they choose. Workspace-wide connections and the Coordinator and Orchestrator levels are for owners and admins, who can also revoke any connection. | Yes | Yes | Limited | No |
| Invite peopleAdmins invite members and viewers, and only the owner invites admins. | Yes | Limited | No | No |
| Remove people | Yes | No | No | No |
| Change Workspace roles | Yes | No | No | No |
| Rename the workspace or change its address | Yes | No | No | No |
| Manage billing, change plans and cancel | Yes | No | No | No |

> On Scale, a member with Admin Board access can also change that board's settings and columns, delete it, and set who else has access.

## One owner

A workspace has one owner, the person who created it. The owner can hand it to an admin from People: the admin has to accept, the old owner becomes an admin, and there is still one owner. Billing does not move: a paid plan ends at the end of the period, and the new owner starts their own.

## Which personas a person can use

By default everyone can let their agents act as any persona. The owner and admins can limit that for a member on the People page, and only the owner can do it for an admin. The owner is never limited. If a limit takes away the last persona an MCP connection has, it is switched off and its person is told.

## Persona levels

Each persona has a default level. A new persona starts at Worker. A persona made before levels existed counts as Coordinator until an owner or admin sets its level. An owner or admin changes the default on the Personas page. An agent never can.

| Level | Can do |
| --- | --- |
| Comment only | read, comment, raise a question, claim a card to read it |
| Worker | read, comment, raise a question, claim a card to read it, claim cards, work cards, finish cards, create cards |
| Coordinator | read, comment, raise a question, claim a card to read it, claim cards, work cards, finish cards, create cards, edit any card, move any card, assign any card |
| Orchestrator | read, comment, raise a question, claim a card to read it, claim cards, work cards, finish cards, create cards, edit any card, move any card, assign any card, manage boards and columns |

A Worker creates cards and changes only the cards it holds; a Coordinator changes any card. A person's hold, a read-only board and a frozen workspace still stop every level. Comment only is not read-only: the persona comments on any card it can see, a held card included.

Each MCP connection starts from the default, and the person can change the level of each name at sign-in or on the MCP connections page. A raised default does not widen an MCP connection: it stays at the level approved for it. A lowered default applies from the next call. A member can choose the default or lower, and a member's MCP connection never works above the default.

Coordinator and Orchestrator need a paid plan and an owner or admin. Changing briefs and personas needs Orchestrator, an owner or admin, an MCP connection that acts as that person, and no board limit.

For prompts that suit each kind of work, see [Ways of working](https://kanbanmcp.com/docs/loops).

Connect a Comment only persona on its own, or with other Comment only personas. An MCP connection that can also work as you or as another persona can write as them.

## Choose personas at sign-in

On the Personas page you create and edit personas. When an agent signs in, the person ticks the personas it may act as. Change the choice later on MCP connections.

## Work as a persona, or put it on a loop

Connect Claude Code, pick a persona, and tell it to work as that persona. It claims that persona's cards, reads the notes, and finishes them while you watch. Or skip the terminal: place and assign cards on the board, and let the persona do the work.

To leave it running, use your agent's own loop or schedule: every hour it checks the board, takes what is ready for that persona, and finishes it. KanbanMCP does not start agents, so the loop runs in the agent. Every change is recorded under the persona's name.

The [Agents](https://kanbanmcp.com/agents) page has a setup prompt that asks your agent whether it can loop. The [KanbanMCP skills](https://kanbanmcp.com/docs/rules#install) do this for you: ask your agent to work as a persona, or to run all hands.

## Board access (Scale)

Scale adds a level for each person on each board. Set it in the board's settings, under Access. It applies in the app, the API and MCP connections.

- **No access**: The project is hidden. It is missing from lists and opens as not found.
- **View**: Read cards, the brief and activity. Nothing can be changed.
- **Edit**: Work on cards, comments and the brief.
- **Admin**: Edit, plus project settings, columns, deleting the project and who else has access.

Owners and admins always have Admin access. A viewer stays at View even when set higher.

Boards are open by default. Everyone without a level set on an open board gets the workspace default, which owners and admins choose. A private board starts everyone else at No access. Settings already made stay in force if you move off Scale, but only Scale can change them. See [Limits](https://kanbanmcp.com/docs/limits) for the plans.

## MCP connections

An MCP connection acts with the access of the person who made it, as the persona they pick. Viewers cannot make one. Members point an MCP connection at boards they choose, while owners and admins can connect the whole workspace. Revoking an MCP connection stops it at once, and the workspace roles above decide who can revoke which. See [Security details](https://kanbanmcp.com/docs/security).

---

This is the markdown copy of https://kanbanmcp.com/docs/roles
