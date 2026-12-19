# Client setup · Configuración por cliente

[English](README.md) · [Español](README.es.md)

[First MCP lookup](https://uimami.com/en/docs/mcp#prueba) · [Free Alpha limits](https://uimami.com/en/pricing) · [Primera consulta](https://uimami.com/docs/mcp#prueba) · [Límites de la Alpha](https://uimami.com/pricing)

Run in the project root. Choose your agent and project scope, then restart your client.

Ejecuta el comando en la raíz del proyecto. Elige tu agente y el alcance del proyecto, luego reinicia el cliente.

```sh
npx skills@latest add oscarmiranda90/uimami-skill --skill uimami --copy
```

Upgrading from the four-skill version? After checking that Uimami works, remove only the old Uimami entries (`uimami-usage`, `freshstart`, `enhance`, `roast`) from the original scope. Check ownership and back up edits first.

Si usabas la versión de cuatro skills, comprueba que Uimami funciona. Retira solo las entradas antiguas de Uimami (`uimami-usage`, `freshstart`, `enhance`, `roast`) del ámbito original. Verifica su origen y guarda tus cambios antes de retirarlas.

| Client | Project folder | MCP |
| --- | --- | --- |
| Codex | `.agents/skills/` | `codex mcp add uimami --url https://mcp.uimami.com/mcp` · `codex mcp login uimami` |
| Claude Code | `.claude/skills/` | `claude mcp add --transport http uimami https://mcp.uimami.com/mcp` · `/mcp` |
| Cursor | `.agents/skills/` | `.cursor/mcp.json` |
| Antigravity | `.agents/skills/` | HTTP · `uimami` · `https://mcp.uimami.com/mcp` |

For Cursor, merge this entry with your existing servers. For Antigravity, add the HTTP server in MCP settings. Use a client with browser OAuth support.

En Cursor, incorpora esta entrada sin eliminar los otros servidores. En Antigravity, añade el servidor HTTP desde los ajustes MCP. Usa un cliente compatible con OAuth en el navegador.

```json
{ "mcpServers": { "uimami": { "url": "https://mcp.uimami.com/mcp" } } }
```

Missing commands? Check for `uimami/SKILL.md` and its `references/` folder. Start with `/uimami roast` in Claude Code or `$uimami roast` in Codex. If commands work but references fail, reconnect the MCP server and retry `um_4109e342`.

¿Faltan comandos? Comprueba que existan `uimami/SKILL.md` y su carpeta `references/`. Prueba `/uimami roast` en Claude Code o `$uimami roast` en Codex. Si los comandos funcionan pero no aparecen referencias, vuelve a conectar el MCP y prueba `um_4109e342`.
