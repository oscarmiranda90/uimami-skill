# Uimami for coding agents

[Español](README.es.md) · [Uimami](https://uimami.com/) · [Setup guide](https://uimami.com/#/mcp)

Use real screens to decide how a feature should work in your project. Uimami’s MCP server finds references. Its four local skills help your agent turn those references into a design brief, a targeted improvement or a critique.

## Start in your project

Open the project in your coding agent. On the Uimami landing page, choose **Use with agent** and paste the copied text into the agent chat. You can also paste this prompt directly.

> Inspect https://github.com/oscarmiranda90/uimami-skill and install its 4 skills in this project without overwriting files. Connect the MCP server at https://mcp.uimami.com/mcp, guide me through browser sign-in and open um_4109e342.

Finish sign-in in your browser. New accounts require an invitation or VIP code. Keep credentials and transfer codes out of chat. Restart the client after installing skills. Opening `um_4109e342` should show a dark recipe home screen with a search field.

## Install from the terminal

```sh
npx skills add oscarmiranda90/uimami-skill --skill '*' --copy
```

Choose the project scope and your agent. This installs the skills. Connect and authenticate the MCP server separately using the [client instructions](setup.md). See the [full skill guide](skills/uimami-usage/README.md).

## Try a task

| Goal | Claude Code | Codex | Example request |
| --- | --- | --- | --- |
| Choose a direction | `/freshstart` | `$freshstart` | Compare recipe apps for students. Recommend a profile and show the tradeoffs before writing code. |
| Improve a screen | `/enhance` | `$enhance` | Improve recipe search using my existing field and palette. Test with long category names. |
| Get a critique | `/roast` | `$roast` | What makes Save hard to find? Rank fixes by impact. Leave files unchanged. |
| Adapt a reference | `/uimami-usage` | `$uimami-usage` | Borrow the search hierarchy from um_4109e342 for Home. Preserve navigation. |

In other clients, name the task in a sentence such as “Use Uimami Enhance on my search screen.” Supply a route or screenshot if the target is unclear.

## Keep your direction

Choose **Producto** for everyday tasks, **Apple fluido** for depth and direct manipulation, **Editorial** for reading or **Showcase** for a product story. Materials, motion and density can change independently. Search might use Producto while recipe details use Editorial. See a [two-surface example](examples/design-profile.md).

When you approve saving a direction, your agent can reuse it in `.agents/design-profile.md` alongside your existing project decisions. Fresh Start can also write BRIEF.md and DESIGN.md. A critique stays read-only.

## Credits

The skill download includes [emil-design-eng by Emil Kowalski](https://github.com/emilkowalski/skills) and selections from [Impeccable by Paul Bakaus](https://github.com/pbakaus/impeccable) and [TasteSkill by Leonxlnx](https://github.com/Leonxlnx/taste-skill). Their licenses and notices accompany the download.
