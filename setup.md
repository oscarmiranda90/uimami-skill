# Client setup · Configuración por cliente

[English](README.md) · [Español](README.es.md)

[Download the repository ZIP](https://github.com/oscarmiranda90/uimami-skill/archive/refs/heads/main.zip). Extract it and copy the four directories inside `skills/` side by side into your project’s client folder. Inspect existing files before replacing them. Restart the client.

[Descarga el ZIP del repositorio](https://github.com/oscarmiranda90/uimami-skill/archive/refs/heads/main.zip). Descomprímelo y coloca las cuatro carpetas de `skills/` juntas en la ruta de tu cliente dentro del proyecto. Revisa los archivos existentes antes de reemplazarlos. Reinicia el cliente.

| Client | Project folder | MCP |
| --- | --- | --- |
| Codex | `.agents/skills/` | `codex mcp add uimami --url https://mcp.uimami.com/mcp` · `codex mcp login uimami` |
| Claude Code | `.claude/skills/` | `claude mcp add --transport http uimami https://mcp.uimami.com/mcp` · `/mcp` |
| Cursor | `.cursor/skills/` | `.cursor/mcp.json` |
| Antigravity | `.agents/skills/` | HTTP · `uimami` · `https://mcp.uimami.com/mcp` |

For Cursor, merge this entry with your existing servers. For Antigravity, add the HTTP server in MCP settings. Use a client with browser OAuth support.

En Cursor, incorpora esta entrada sin eliminar los otros servidores. En Antigravity, añade el servidor HTTP desde los ajustes MCP. Usa un cliente compatible con OAuth en el navegador.

```json
{ "mcpServers": { "uimami": { "url": "https://mcp.uimami.com/mcp" } } }
```

Missing commands? Check that `freshstart`, `enhance`, `roast` and `uimami-usage` each contain a SKILL.md directly inside their folder. If commands work but references fail, reconnect the MCP server and retry `um_4109e342`.

¿Faltan comandos? Comprueba que `freshstart`, `enhance`, `roast` y `uimami-usage` tengan un SKILL.md directamente en cada carpeta. Si los comandos funcionan pero no aparecen referencias, vuelve a conectar el MCP y prueba `um_4109e342`.
