# Uimami para agentes de programación

[English](README.md) · [Uimami](https://uimami.com/) · [Guía de instalación](https://uimami.com/#/mcp)

El MCP de Uimami busca pantallas reales. Las cuatro skills ayudan a tu agente a elegir qué tomar de esas referencias y cómo adaptarlo a tu proyecto.

## Empieza en tu proyecto

En la portada de Uimami, pulsa **Usar con agente**. Pega el texto en el chat del agente que tiene abierto tu proyecto. También puedes copiar este prompt.

> Revisa https://github.com/oscarmiranda90/uimami-skill e instala sus 4 skills en este proyecto sin sobrescribir archivos. Conecta el MCP https://mcp.uimami.com/mcp, guíame para iniciar sesión en el navegador y abre um_4109e342.

Completa el acceso en tu navegador. La primera vez necesitas una invitación o un código VIP. Mantén tus credenciales y códigos de transferencia fuera del chat. Reinicia el cliente después de instalar las skills. Al abrir `um_4109e342` deberías ver una portada oscura de recetas con un buscador.

## Instala desde la terminal

```sh
npx skills add oscarmiranda90/uimami-skill --skill '*' --copy
```

Elige tu agente y el alcance del proyecto. El comando instala las skills. Para conectar y autorizar el MCP, consulta la [configuración por cliente](setup.md). También puedes leer la [guía completa](skills/uimami-usage/README.md).

## Elige una tarea

| Objetivo | Claude Code | Codex | Ejemplo |
| --- | --- | --- | --- |
| Elegir una dirección | `/freshstart` | `$freshstart` | Compara apps de recetas para estudiantes y recomienda un perfil antes de escribir código. |
| Mejorar una pantalla | `/enhance` | `$enhance` | Mejora el buscador con mi paleta y mis componentes. Prueba categorías largas. |
| Pedir una crítica | `/roast` | `$roast` | ¿Qué dificulta guardar la receta? Ordena los problemas por impacto sin modificar archivos. |
| Adaptar una referencia | `/uimami-usage` | `$uimami-usage` | Adapta la jerarquía de búsqueda de um_4109e342 a mi portada y conserva mi navegación. |

En otros clientes, escribe «Usa Uimami Enhance en mi buscador». Indica la ruta o adjunta una captura si hay varias pantallas posibles.

## Conserva tus decisiones

Elige **Producto** para tareas frecuentes, **Apple fluido** para profundidad y gestos, **Editorial** para lectura o **Showcase** para presentar un producto. Ajusta materiales, movimiento y densidad por separado. Un mismo proyecto puede usar [dos perfiles según la pantalla](examples/design-profile.md).

Cuando autorizas guardar la dirección, el agente puede reutilizarla en `.agents/design-profile.md`. Fresh Start también puede escribir BRIEF.md y DESIGN.md. Roast solo evalúa.

## Créditos

La descarga incluye [emil-design-eng de Emil Kowalski](https://github.com/emilkowalski/skills) y selecciones de [Impeccable de Paul Bakaus](https://github.com/pbakaus/impeccable) y [TasteSkill de Leonxlnx](https://github.com/Leonxlnx/taste-skill), junto con sus licencias y avisos.
