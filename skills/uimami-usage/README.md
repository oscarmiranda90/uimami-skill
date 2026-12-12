# Uimami in your project

From the **target project**, install the four skills together using the [public repository](https://github.com/oscarmiranda90/uimami-skill). Select your client and project scope.

```sh
npx skills add oscarmiranda90/uimami-skill --skill '*' --copy
```

Alternatively, [download the repository ZIP](https://github.com/oscarmiranda90/uimami-skill/archive/refs/heads/main.zip) and copy the four folders inside `skills/` side by side into the project folder listed below. The [setup guide](https://uimami.com/#/mcp) also offers a skills-only ZIP. Inspect existing folders with these names before replacing them. Restart the client so it discovers the skills. The server connection and the local skills are separate.

| Client | Project folder | Connect | Start |
| --- | --- | --- | --- |
| Codex | `.agents/skills/` | Run `codex mcp add uimami --url https://mcp.uimami.com/mcp` then `codex mcp login uimami` if prompted to authenticate | `$freshstart A recipe app for students` |
| Claude Code | `.claude/skills/` | Run `claude mcp add --transport http uimami https://mcp.uimami.com/mcp`, open `/mcp`, choose uimami and authenticate | `/freshstart A recipe app for students` |
| Cursor | `.cursor/skills/` | Merge the server entry below into `.cursor/mcp.json` and connect in MCP settings | Ask “Use Uimami Fresh Start for a recipe app” |
| Antigravity | `.agents/skills/` | Add a remote HTTP server named uimami with the endpoint below in MCP settings. Use an OAuth-capable client if your version lacks interactive login. | Ask “Use Uimami Fresh Start for a recipe app” |

```json
{ "mcpServers": { "uimami": { "url": "https://mcp.uimami.com/mcp" } } }
```

## Connect your account

New accounts require an invitation or VIP code. Open the browser from your MCP client, enter your email, confirm the link, and approve the named client. If you opened the link on another device, enter the transfer code in the original browser. Existing accounts use their email. Keep credentials out of the project and chat.

Check the connection by asking the agent to use Uimami `get_screen` with `um_4109e342`. Expect a dark recipe home with a search field. If the tool is missing, check the server URL and restart the client. For an expired session, reconnect from the client. If a command is unavailable, check the skill folder or mention Uimami and the task directly.

## Choose a task

| Goal | Codex | Claude Code |
| --- | --- | --- |
| Decide a direction for a new product | `$freshstart` | `/freshstart` |
| Improve a specific existing interface | `$enhance` | `/enhance` |
| Get a critique without file changes | `$roast` | `/roast` |
| Adapt a selected reference | `$uimami-usage Adapt um_4109e342 to my Home screen. Keep my palette.` | `/uimami-usage Adapt um_4109e342 to my Home screen. Keep my palette.` |

For other clients, mention Uimami Fresh Start, Enhance or Roast in a normal message. If asked only for ideas, the skill stays read-only. You can mix decisions, for example “Use the hierarchy from A, search from B and the ingredient rows from C.” Include the feature and platform if the project does not already identify them.

## Design profiles and credits

[Choose or reuse a profile](references/design-profiles.md) for each surface. For example, “Use Editorial for recipe details, keep the search screen in Producto and use compact spacing on both.” Fresh Start combines the recommendation with reference selection. A clear brief skips that question. Accepted decisions stay in the project, usually in `.agents/design-profile.md`. Enhance preserves the direction. Roast only critiques it.

The ZIP includes the following readings. Full installations are optional for their additional specialists and executable checks. The third-party materials retain their own licenses.

- Interaction design by **Emil Kowalski**. [emil-design-eng](https://github.com/emilkowalski/skills/blob/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/emil-design-eng/SKILL.md) is included [unchanged under a reference filename](references/sources/emil-design-eng.md). [MIT](references/sources/emil-license.md).
- Product hierarchy by **Paul Bakaus**. [Impeccable](https://github.com/pbakaus/impeccable) mode excerpts selected and regrouped by Uimami. [Apache 2.0](references/sources/impeccable-license.md) and [notices](references/sources/impeccable-notice.md).
- Composition by **Leonxlnx**. [TasteSkill](https://github.com/Leonxlnx/taste-skill) layout examples selected and annotated by Uimami. [MIT](references/sources/taste-license.md).
