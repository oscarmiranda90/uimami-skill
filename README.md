# UIMAMI · Mobile UI references for coding agents

[Español](README.es.md) · [Website](https://uimami.com/en/) · [MCP setup](https://uimami.com/en/docs/mcp) · [Alpha pricing and limits](https://uimami.com/en/pricing)

UIMAMI is a mobile UI reference MCP for Claude Code, Codex and Cursor. The free Alpha includes 100 successful MCP calls per month, up to 25 per day. Sign up with email. No card or invitation required.

Try [one screen for one call](https://uimami.com/en/docs/mcp#prueba). Ask your agent to open `um_4109e342` and explain how the recipe search and category photos help two different kinds of visitors. Checking your balance with `get_credits` is free.

Use real screens to decide how a feature should work in your project. Uimami’s MCP server finds references. Its single skill helps your agent turn those references into a design brief, a targeted improvement or a critique.

## Start in your project

Run this from the project root. Choose your agent and project scope, review changes and restart your agent.

```sh
npx skills@latest add oscarmiranda90/uimami-skill --skill uimami --copy
```

[Connect the MCP server](setup.md) and sign in through your browser. Keep credentials and transfer codes out of chat. See the [full skill guide](skills/uimami/README.md).

## Try a task

| Goal | Claude Code | Codex | Example request |
| --- | --- | --- | --- |
| Choose a direction | `/uimami freshstart` | `$uimami freshstart` | Compare recipe apps for students. Recommend a profile and show the tradeoffs before writing code. |
| Improve a screen | `/uimami enhance` | `$uimami enhance` | Improve recipe search using my existing field and palette. Test with long category names. |
| Get a critique | `/uimami roast` | `$uimami roast` | What makes Save hard to find? Rank fixes by impact. Leave files unchanged. |
| Adapt a reference | `/uimami` | `$uimami` | Borrow the search hierarchy from um_4109e342 for Home. Preserve navigation. |

In other clients, name the task in a sentence such as “Use Uimami Enhance on my search screen.” Supply a route or screenshot if the target is unclear.

## Keep your direction

When the direction is open, UIMAMI shows app screens and asks whether to keep a restrained design based on those references or explore Styles. If you explore Styles, you see a preview before choosing what to apply. You can ask for more personality and keep your existing brand.

Choose **Producto** for everyday tasks, **Apple fluido** for depth and direct manipulation, **Editorial** for reading or **Showcase** for a product story. Materials, motion and density can change independently. Search might use Producto while recipe details use Editorial. See a [two-surface example](examples/design-profile.md).

When you approve saving a direction, your agent can reuse it in `.agents/design-profile.md` alongside your existing project decisions. Fresh Start can also write BRIEF.md and DESIGN.md. A critique stays read-only.

For UI controls, choose [Hugeicons, Solar or IconPark](skills/uimami/references/icons.md) according to the task. All three commands exclude Lucide and Expo icons.

## Credits

The skill download includes [emil-design-eng by Emil Kowalski](https://github.com/emilkowalski/skills) and selections from [Impeccable by Paul Bakaus](https://github.com/pbakaus/impeccable) and [TasteSkill by Leonxlnx](https://github.com/Leonxlnx/taste-skill). Their licenses and notices accompany the download.
