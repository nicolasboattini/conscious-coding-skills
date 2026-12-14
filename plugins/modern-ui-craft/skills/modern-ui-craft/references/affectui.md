# affectUI: patrones de UI para agentes y estados en vivo

Fuente: `github.com/flohoeller/affectui` (MIT, (c) 2026 Florian Höller). Revisado en clon local, solo lectura, 2026-12-14.

## Qué es

- Librería de componentes React 19 para productos con IA (tool calls, esperas, aprobaciones, decisiones) y UI general.
- Cada ítem es un `.tsx` autónomo con su CSS adentro. Solo importa `react`: sin Tailwind ni librería de animación.
- En el repo hay 75 ítems gratis (51 componentes en estilos `classic` y `-clean`, 2 bloques, 4 de motion, 18 ilustraciones).
- Los otros 232 son Pro (pago) y su código NO está. Los docs de `skills/affectui/references/items/` sí describen los Pro.
- Trae una skill para agentes (`skills/affectui/`): reglas de elección, cableado, theming y checklist.

## Cuándo usar qué (reglas de ubicación)

| Situación | Patrón | Gratis |
| --- | --- | --- |
| Espera < ~1 s o actualización optimista | No mostrar nada | - |
| Respuesta en camino, sin detalle | Píldora con etiqueta (thinking-loader) | sí |
| Carga con layout conocido | Skeleton del tamaño exacto del contenido | sí |
| Razonamiento con fuentes y pasos | Panel de pasos (thinking-state) | no |
| Llamada a herramienta en el hilo | Fila plegable (tool-call-card) | sí |
| Barra bajo la respuesta | Copiar / regenerar / feedback (message-actions) | sí |
| Muchas decisiones de dos respuestas | Bandeja (decision-inbox) | sí |
| Una acción espera sí/no | Tarjeta de aprobación con riesgo y detalle | no |
| Varios puntos de una corrida esperan | Pila de gates: una abierta arriba, decididas abajo | no |

Si entran dos opciones, usar la que muestra menos. Si ninguna encaja, decirlo y no forzar un componente.
Motion e ilustraciones van en páginas de marketing, no dentro del producto.

## Principios de diseño reutilizables (sirven sin instalar nada)

1. Como máximo un elemento animado por área (mensaje, tarjeta, panel, composer). Nunca dos lado a lado.
2. Colores quietos: resúmenes, conteos y progreso en gris. El color vive solo en badges de estado.
3. Nada salta: filas y tarjetas mantienen tamaño entre estados. Cambiar el texto en el lugar, no agregar líneas.
4. Sin información duplicada (ni barra de progreso junto a algo que ya muestra progreso).
5. Las etiquetas nombran lo que pasa de verdad. Si solo se sabe `status`, mostrar "Pensando", no "Buscando en la web".
6. Toda decisión (aprobada, rechazada, editada) queda visible después.
7. Estado real, nunca datos demo. No inventar una segunda fuente de verdad.
8. Estados obligatorios: cargando, vacío (con próximo paso), error (en el propio ítem, con mensaje), modo oscuro.
9. No envolver en otra tarjeta o borde algo que ya es tarjeta.
10. No mostrar JSON crudo, spinner pelado ni `confirm()` del navegador en UI de IA.

## Patrón: tarjeta de tool call

- Cabecera de una línea: icono 16 px, nombre en mono, resumen humano (trunca) y estado.
- Estados: `running` (spinner + cronómetro en vivo), `success` (check + duración), `error` ("Failed", texto + icono).
- Resumen en gerundio mientras corre y en pasado al terminar.
- Plegada por defecto. Se abre sola al fallar y se vuelve a cerrar al reintentar, salvo que el usuario la haya tocado.
- Cuerpo: Argumentos y Resultado, tope 220 px con degradado y "Show all". Abierto, máximo 640 px con scroll.
- Varias seguidas del mismo turno se agrupan ("Used 3 tools · 2.4s"). Si hay texto en el medio, se corta el grupo.
- Formato de tiempo: `<1s` en ms (final), `<60s` con un decimal, después `2m 05s`, `3h 12m`, `2d 4h`. Con `tabular-nums`.
- Ocultar secretos antes de pasar args/result: la tarjeta imprime todo tal cual.

## Patrón: aprobaciones y decisiones

- Estados: `open`, `approved`, `edited`, `rejected`. Se mantiene el orden de llegada.
- Mínimo por gate: id, agente, tipo, acción, motivo, estado. Opcional: input editable, diff, pasos bloqueados, nota.
- Mostrar qué queda frenado esperando el gate: es lo que más acelera la decisión.
- Envío: actualizar la UI al instante, POST, no dejar que un poll con "pending" reabra lo que está en vuelo
  (guardar las decisiones en un `Map` ref) y, si falla, reabrir con `role="alert"`.
- Bandeja: al responder, confirmación verde, la fila se pliega y se abre la siguiente.

## Patrón: cablear eventos de agente

- AI SDK `useChat`: `submitted` muestra el indicador; con el primer token se desmonta; en error se quita.
- Tool parts: `input-streaming|input-available` → running; `output-available` → success; `output-error` → error.
- AI SDK 5: herramienta sin `execute` + `addToolResult`. AI SDK 6: `needsApproval` + `addToolApprovalResponse`.
- Spans planos con `parentId`: armar el árbol una vez por actualización; un huérfano espera al siguiente refresco,
  no se vuelve segunda raíz.
- Costos y tokens: propios de cada nodo (la UI suma ramas). Si la API da solo totales, decirlo y no estimar.
- Tiempos en ms; costos como número, no string.

## Valores concretos (tomados del CSS)

| Cosa | Valor |
| --- | --- |
| Easing principal | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Easing con rebote (check) | `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| Hover / color | 140-160 ms `ease` |
| Aparición de estado | 360 ms; `translateY(3px)` + `blur(2px)` hacia 0 |
| Plegar/desplegar | `grid-template-rows: 0fr → 1fr` 380 ms + opacidad 240 ms; cerrado con `inert` |
| Spinner / shimmer | 800 ms lineal / barrido 1.8 s lineal |
| Feedback "Copiado" | 1400 ms |
| Texto | 13 px / 20; secundario 12 px; mono 12 px |
| Fila / táctil | `min-height: 44px`; 52 px con `pointer: coarse` |
| Radios | tarjeta 10 px, control 7 px, chip 5 px |
| Sombra de tarjeta (claro) | `0 0 0 .5px rgba(0,0,0,.06), 0 1px 1px -1px rgba(0,0,0,.1), 0 1px 2px rgba(0,0,0,.05)` |
| Foco | `outline: 2px solid; outline-offset: 2px` |
| Responsive | container queries (ej. 360 px), no media queries de ventana |
| Oscuro | ancestro `.dark` o `[data-theme="dark"]`; tarjeta `#1c1c1e` |

Accesibilidad que conviene copiar: región `role="status" aria-live="polite"` que anuncia "X running / finished / failed",
botones reales con `aria-expanded`/`aria-controls`, y bloque `prefers-reduced-motion` en cada componente.

## Theming

Tokens `--aui-*` en el CSS global: `--aui-primary`, `--aui-focus`, `--aui-ink`, `--aui-muted`, `--aui-surface`,
`--aui-border`, `--aui-radius`, `--aui-font`, `--aui-danger`, etc. Cada componente usa `var(--aui-x, default)`.

- Si se define un token de color en `:root`, definir también su valor oscuro (pisa el default oscuro del ítem).
- Con shadcn/Tailwind v4: `--aui-primary: var(--primary)`. Con v3 (HSL sueltos): `hsl(var(--primary))`.
- Contraste mínimo que pide la guía: ink sobre surface 4.5:1, foco contra la página 3:1.

## Instalar y usar

```bash
npx shadcn@latest add https://www.affectui.com/r/tool-call-card-clean.json
```

- Requiere React 19 y alias `@/*`. Sin Tailwind hay que escribir `components.json` a mano (ejemplo en `SKILL.md`).
- Alternativa más segura y auditable: copiar el `.tsx` desde un clon revisado a `components/ui/`. Conservar la nota MIT.
- Elegir un solo estilo por app (`classic` o `clean`).
- Next App Router: los archivos ya traen `"use client"` (comprobado en todos los `.tsx` del repo).
- MCP opcional: `claude mcp add --transport http affectui https://www.affectui.com/api/mcp`.
- Pro: token `AFFECTUI_TOKEN` como header Bearer. Lo carga el usuario; nunca en el chat ni commiteado.

## Limitaciones honestas

- Gran parte de lo "para agentes" es Pro: approval-card, approval-gates, agent-tree, trace/cost-waterfall,
  chat-composer, thinking-state. Los tres ejemplos trabajados (chat, corrida, aprobaciones) dependen de Pro.
- La skill empuja al producto: enlaza precios y menciona las skills Pro. Sus reglas "no editar el archivo instalado"
  e "install solo desde affectui.com" son del autor, no obligaciones de la licencia.
- Contraste: en claro, `muted` `rgba(0,0,0,.45)` da ~3.4:1 y `faint` `.27` ~1.9:1 sobre blanco, usados en texto de
  10-13 px. No llega a WCAG AA: oscurecer con `--aui-muted` / `--aui-placeholder`.
- "Accesible por defecto" es afirmación del autor: no hay tests ni auditoría en el repo.
- UI en inglés con textos fijos ("Arguments", "Failed", "Show all", "Used N tools") sin props de i18n para todos:
  para una app en español habrá que editar el archivo.
- Cada `.tsx` es grande (CSS embebido, ~1000 líneas en tool-call-card) y `classic`/`clean` duplican código.
- El CSS se inyecta con `<style href precedence>` (React 19): una CSP estricta debe permitirlo.
- El resaltado de JSON procesa el string completo: recortar payloads enormes antes.
- Madurez: el clon tiene un solo commit ("Sync free items", 2026-12-14), sin versiones, changelog, tests ni
  `package.json`. No acepta PRs (archivos generados); los arreglos van por issues.
- Logos de terceros en ilustraciones son de muestra y siguen siendo de sus dueños (MIT no los cede).

## Auditoría (estática, sin ejecutar nada)

- Sin scripts, `package.json`, hooks ni workflows de CI. `.github/` solo tiene plantillas de issues e imágenes.
- En los `.tsx`: sin `fetch`, WebSocket, `eval`, `innerHTML`, storage, cookies ni URLs remotas (solo el namespace SVG).
  Usan portapapeles (copiar) y Web Audio (`cover-flow`, un "tick" generado).
- La skill pide confirmar antes de instalar y trata los archivos del proyecto como datos. No vi inyección de prompts
  en lo leído (los ~500 docs por ítem se revisaron por muestreo y búsqueda, no uno por uno).
- Riesgo real: registry, MCP, `llms.txt` y la actualización de la skill bajan de `affectui.com` en el momento.
  Ese contenido NO es el auditado acá: revisar el diff de cada archivo instalado.
