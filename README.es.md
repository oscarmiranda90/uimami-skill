# UIMAMI · Referencias de interfaces móviles para agentes

[English](README.md) · [Web](https://uimami.com/) · [Guía MCP](https://uimami.com/docs/mcp) · [Precios y límites de la Alpha](https://uimami.com/pricing)

UIMAMI es un MCP de referencias de diseño móvil para Claude Code, Codex y Cursor. La Alpha gratuita incluye 100 llamadas MCP exitosas al mes, hasta 25 al día. Regístrate con tu correo, sin tarjeta ni invitación.

Prueba [una pantalla por una llamada](https://uimami.com/docs/mcp#prueba). Pídele al agente que abra `um_4109e342` y explique para quién sirve el buscador de recetas y a quién ayudan las fotos de las categorías. Consultar el saldo con `get_credits` es gratis.

El MCP de Uimami busca pantallas reales. El skill de Uimami ayuda a tu agente a elegir qué tomar de esas referencias y cómo adaptarlo a tu proyecto.

## Empieza en tu proyecto

Ejecuta este comando en la raíz del proyecto. Elige tu agente y el alcance del proyecto, revisa los cambios y reinicia el agente.

```sh
npx skills@latest add oscarmiranda90/uimami-skill --skill uimami --copy
```

[Conecta el MCP](setup.md) e inicia sesión en el navegador. Mantén las credenciales y los códigos de transferencia fuera del chat. Consulta la [guía completa](skills/uimami/README.md).

## Elige una tarea

| Objetivo | Claude Code | Codex | Ejemplo |
| --- | --- | --- | --- |
| Elegir una dirección | `/uimami freshstart` | `$uimami freshstart` | Compara apps de recetas para estudiantes y recomienda un perfil antes de escribir código. |
| Mejorar una pantalla | `/uimami enhance` | `$uimami enhance` | Mejora el buscador con mi paleta y mis componentes. Prueba categorías largas. |
| Pedir una crítica | `/uimami roast` | `$uimami roast` | ¿Qué dificulta guardar la receta? Ordena los problemas por impacto sin modificar archivos. |
| Adaptar una referencia | `/uimami` | `$uimami` | Adapta la jerarquía de búsqueda de um_4109e342 a mi portada y conserva mi navegación. |

En otros clientes, escribe «Usa Uimami Enhance en mi buscador». Indica la ruta o adjunta una captura si hay varias pantallas posibles.

## Conserva tus decisiones

Si la dirección está abierta, UIMAMI te muestra pantallas reales y te pregunta si prefieres una propuesta sobria basada en ellas o explorar Estilos. Si eliges explorar, verás una muestra antes de decidir qué aplicar. Puedes pedir más personalidad y conservar la identidad de tu app.

Elige **Producto** para tareas frecuentes, **Apple fluido** para profundidad y gestos, **Editorial** para lectura o **Showcase** para presentar un producto. Ajusta materiales, movimiento y densidad por separado. Un mismo proyecto puede usar [dos perfiles según la pantalla](examples/design-profile.md).

Cuando autorizas guardar la dirección, el agente puede reutilizarla en `.agents/design-profile.md`. Fresh Start también puede escribir BRIEF.md y DESIGN.md. Roast solo evalúa.

Para los controles de interfaz, elige [Hugeicons, Solar o IconPark](skills/uimami/references/icons.md) según la tarea. Los tres comandos excluyen Lucide y los iconos de Expo.

## Créditos

El skill incluye [emil-design-eng de Emil Kowalski](https://github.com/emilkowalski/skills) y selecciones de [Impeccable de Paul Bakaus](https://github.com/pbakaus/impeccable) y [TasteSkill de Leonxlnx](https://github.com/Leonxlnx/taste-skill), junto con sus licencias y avisos.
