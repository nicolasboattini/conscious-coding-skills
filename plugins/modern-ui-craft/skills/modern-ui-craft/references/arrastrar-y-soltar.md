# Arrastrar y soltar (dnd-kit) — referencia
Fuente: clon de `clauderic/dnd-kit` (main, 2026-12-18, todos los paquetes en **0.5.4**). Leído sobre el código y `apps/docs`; **nada se ejecutó ni se instaló**. Lo marcado `[no verificado]` no se pudo comprobar en el repo.

## 1. Tabla de decisión

| Necesidad | Usar | Notas |
|---|---|---|
| Lista corta reordenable (<~30 ítems), uso en escritorio | `@dnd-kit/react` + `useSortable` | Ejemplo §3 |
| Kanban / varias columnas | `useSortable` con `group` + `useDroppable` por columna | Ejemplo §4 |
| **Cola de pedidos de cocina (pantalla táctil, manos mojadas)** | **Botones "subir / bajar / al tope" como camino principal**; DnD solo como extra | Táctil exige mantener 250 ms; es lento y falla con guantes/grasa. El orden suele decidirlo el servidor (hora, prioridad), no el usuario |
| Arrastrar archivos/texto desde el SO u otra app | DnD nativo HTML5 (`ondrop`, `dataTransfer`) | dnd-kit no está pensado para eso `[no verificado]` |
| Orden por regla (fecha/estado) | Ordenar el dato, sin DnD | Lista >500: hay story `Virtualized`, probar antes |

Regla: todo DnD necesita alternativa sin arrastrar (botones); WCAG 2.2 criterio 2.5.7.

## 2. Estado del monorepo (verificado)

- **Paquetes nuevos en `packages/`** (todos `0.5.4`, MIT, `sideEffects:false`): `abstract`, `dom`, `react`, `collision`, `helpers`, `geometry`, `state` + `solid`, `svelte`, `vue`, `eslint-config`, `storybook-addon-codesandbox`.
  Capas: `abstract` (núcleo) → `dom` (sensores, plugins, sortable) → `react` (adaptador fino). Peers: `react`/`react-dom` `^18 || ^19`.
- **Legacy `@dnd-kit/core`, `sortable`, `modifiers`, `utilities`: NO existen en `packages/` de este repo.** Solo quedan como docs en `apps/docs/docs/legacy/`, con el aviso "There's a new version… we recommend you use the latest version". El clon es shallow (1 commit): no se pudo ver si viven en otra rama/tag. Versiones legacy (core 6.x, sortable 10.x) `[no verificado]`, salen de memoria.
- **Recomendado: `@dnd-kit/react`** (README y quickstart solo apuntan a él). No mezclar con imports legacy.
- **Migración** (existe `apps/docs/docs/react/guides/migration.mdx`): `DndContext`→`DragDropProvider`; `active/over`→`event.operation.source/target`; `onDragCancel`→`event.canceled` dentro de `onDragEnd`; `SortableContext` y las `*SortingStrategy` desaparecen; `arrayMove`→`move` (`@dnd-kit/helpers`, también exporta `arrayMove`, `swap`, `arraySwap`); `Mouse/TouchSensor`→un solo `PointerSensor`; `CSS.Transform`/`transform`/`transition` ya no se aplican a mano; `DragOverlay` recibe `source` como función hija.

## 3. Instalación y lista ordenable (mínimo)

```bash
npm i @dnd-kit/react @dnd-kit/helpers
# react re-exporta solo KeyboardSensor/PointerSensor; Accessibility, Feedback y PointerActivationConstraints
# salen de @dnd-kit/dom y CollisionPriority de @dnd-kit/abstract: con pnpm estricto instálalos también
```

```tsx
import {useState} from 'react';
import {DragDropProvider} from '@dnd-kit/react';
import {useSortable} from '@dnd-kit/react/sortable';
import {move} from '@dnd-kit/helpers';

function Row({id, index, label}: {id: string; index: number; label: string}) {
  const {ref, handleRef, isDragging} = useSortable({id, index, data: {label}});
  return (
    <li ref={ref} data-dragging={isDragging || undefined}>
      <button ref={handleRef} aria-label={`Reordenar ${label}`}>⠿</button>{label}
    </li>
  );
}

export function List({initial}: {initial: {id: string; label: string}[]}) {
  const [items, setItems] = useState(initial);
  return (
    <DragDropProvider
      onDragEnd={(event) => {
        if (event.canceled) return;
        setItems((items) => move(items, event)); // matchea por item === id o item.id === id
      }}
    >
      <ul>{items.map((it, index) => <Row key={it.id} index={index} {...it} />)}</ul>
    </DragDropProvider>
  );
}
```

Verificado en fuente: `useSortable` devuelve `ref, handleRef, sourceRef, targetRef, isDragging, isDropping, isDragSource, isDropTarget`; `id` e `index` obligatorios; opcionales `data, handle, group, type, accept, disabled` (bool u `{draggable, droppable}`), `transition, plugins, sensors, modifiers`. `move` acepta eventos `dragover`/`dragend`. Los ejemplos no se compilaron.

**Ordenamiento optimista (por defecto)**: dnd-kit reordena el DOM durante el arrastre sin re-render; `source` y `target` pasan a ser el mismo elemento, **no compares `source.id` con `target.id`**. Para lógica manual usa `isSortable(source)` y sus `index`, `initialIndex`, `group`, `initialGroup`.

## 4. Kanban (varias columnas)

```tsx
import {useRef, useState} from 'react';
import {DragDropProvider, useDroppable} from '@dnd-kit/react';
import {useSortable} from '@dnd-kit/react/sortable';
import {CollisionPriority} from '@dnd-kit/abstract';
import {move} from '@dnd-kit/helpers';

type Board = Record<string, string[]>; // columna -> ids

function Column({id, children}: {id: string; children: React.ReactNode}) {
  const {ref, isDropTarget} = useDroppable({
    id, type: 'column', accept: 'card', collisionPriority: CollisionPriority.Low, // tarjetas ganan a columna
  });
  return <section ref={ref} data-over={isDropTarget || undefined} style={{minHeight: 120}}>{children}</section>;
}

function Card({id, index, column}: {id: string; index: number; column: string}) {
  const {ref} = useSortable({id, index, group: column, type: 'card', accept: 'card'});
  return <article ref={ref}>{id}</article>;
}

export function Kanban() {
  const [board, setBoard] = useState<Board>({nuevo: ['P1', 'P2'], cocina: ['P3'], listo: []});
  const before = useRef(board);
  return (
    <DragDropProvider
      onDragStart={() => { before.current = board; }}
      onDragOver={(e) => setBoard((b) => move(b, e))}
      onDragEnd={(e) => { if (e.canceled) setBoard(before.current); /* si no, guardar en servidor aquí */ }}
    >
      {Object.entries(board).map(([col, ids]) => (
        <Column key={col} id={col}>
          {ids.map((id, i) => <Card key={id} id={id} index={i} column={col} />)}
        </Column>
      ))}
    </DragDropProvider>
  );
}
```

- La columna **debe** ser droppable para poder soltar en una vacía.
- Estado en `onDragOver` ⇒ snapshot en `onDragStart` y restaurar si `canceled` (dnd-kit revierte su DOM, no tu estado). Persistir en API solo en `onDragEnd`.
- Con React Query/SWR: no copies la caché al estado local durante un arrastre (ítems duplicados); renderiza desde el estado local.

## 5. Accesibilidad

- Por defecto: `PointerSensor` + `KeyboardSensor` + plugin `Accessibility`. **Si pasas `sensors` como array, repón `KeyboardSensor`** o pierdes teclado. Usa la forma función `sensors={(d) => [...]}` y `plugins={(d) => [...d, ...]}` para extender.
- Teclado (por defecto): Espacio/Enter inicia y suelta, flechas mueven (10 px; Shift ×5), Esc cancela, Tab también suelta. Solo se activa con el foco en el handle (o en el elemento si no hay handle).
- El plugin pone `role="button"` (salvo `<button>`/links), `aria-roledescription="draggable"`, `aria-describedby`, `tabindex=0` y una región viva en `body`.
- **Textos por defecto en inglés** ("Picked up draggable item P1…"). Para una app en español hay que reemplazarlos:

```tsx
import {Accessibility} from '@dnd-kit/dom';
<DragDropProvider plugins={(d) => [...d, Accessibility.configure({
  screenReaderInstructions: {draggable: 'Espacio para tomar el ítem, flechas para moverlo, Espacio para soltar, Esc para cancelar.'},
  announcements: {
    dragstart: ({operation: {source}}) => source ? `Tomaste ${source.data?.label ?? source.id}` : undefined,
    dragend: ({operation: {source}, canceled}) =>
      source ? (canceled ? 'Cancelado' : `Soltaste ${source.data?.label ?? source.id}`) : undefined,
  },
})]}>
```
Opciones verificadas: `announcements` (`dragstart`, `dragend` obligatorias; `dragover`, `dragmove` opcionales), `screenReaderInstructions.draggable`, `debounce` (500 ms), `id`, `idPrefix`. Pasar `announcements` **reemplaza** el set por defecto, no se fusiona (por el `?? defaultAnnouncements` del constructor).
- El `dragover` por defecto devuelve `undefined` cuando `source.id === target.id`, y con orden optimista ambos coinciden → **inferido: en listas sortable casi no hay anuncio de posición**. Si importa, anuncia en `dragend` con `isSortable(source)` y `source.index + 1`; si lo haces en `dragover`, `[no verificado]` el orden de listeners respecto de la actualización de `index`.
- Handle = `<button>` real con `aria-label` en español. Siempre ofrecer también botones subir/bajar.
- Reduce-motion: la animación de soltar y la transición sortable pasan a `duration: 0` con `prefers-reduced-motion` (verificado en `dropAnimation.ts` y `sortable.ts`).

## 6. Táctil y puntero: trampas

Valores por defecto de `PointerSensor` (leídos del código):
- **Táctil**: mantener **250 ms**, tolerancia 5 px; si el dedo se mueve más antes, se cancela y el navegador hace scroll (así convive con el scroll).
- **Mouse sobre el handle**: inmediato. Mouse sobre el elemento sin handle: 5 px de distancia (o 200 ms/10 px). Pen: igual que mouse sin handle.
- Inputs de texto: 200 ms, tolerancia 0.
- **Con handle, en táctil igual se exige el delay de 250 ms** (la excepción "inmediato" es solo para `pointerType === 'mouse'`).
- Cambiarlo: `sensors={(d) => [...d.filter(s => s !== PointerSensor), PointerSensor.configure({activationConstraints: (e) => e.pointerType==='touch' ? [new PointerActivationConstraints.Delay({value:150,tolerance:8})] : undefined})]}` (de `@dnd-kit/dom`). `undefined` = sin restricción (arranca al `pointerdown`), **no** restaura defaults.
- Arrastre táctil instantáneo desde handle: `undefined` para touch **y** `touch-action: none` en el handle; `[no verificado]`, no está en los docs.
- Elementos interactivos dentro del card (`button`, `input`, `a`) **no inician arrastre** (`preventActivation`). Por eso conviene un handle dedicado. Ajustable con `preventActivation` o `[data-no-drag]`.
- Un elemento hijo con `draggable="true"` nativo **cancela** la activación de dnd-kit. No mezclar.
- Tras activar: `preventDefault` de `touchmove`, sin `contextmenu` ni `click` posterior; solo sigue al primer dedo.
- Auto-scroll al borde: plugin `AutoScroller` por defecto. Columnas con scroll propio + scroll de página en móvil real: `[no verificado]`.

## 7. Animación y layout

- El elemento arrastrado sube a la **top layer (Popover API, `popover="manual"`)** con `position: fixed`: no lo recortan `overflow:hidden` ni `transform` de ancestros. Sin soporte de Popover, `showPopover` falla en silencio (try/catch) `[efecto visual no verificado]`; probar en navegadores actuales.
- Soltar: animación de 250 ms `ease` por defecto. `Feedback.configure({dropAnimation: null | {duration, easing} | async fn})` global o por elemento (`plugins: [Feedback.configure(...)]` en `useSortable`). `<DragOverlay dropAnimation={...}>` igual.
- Transición de reordenado: `transition` de `useSortable`, por defecto `{duration:250, easing:'cubic-bezier(0.25,1,0.5,1)', idle:false}`; `transition: null` la desactiva.
- Feedback: `'default'`, `'clone'` (copia queda en origen), `'move'`, `'none'` (con `DragOverlay` propio).
- `DragOverlay`: **uno por provider**; hijo puede ser función `(source) => ReactNode`. Solo hace falta si quieres que la tarjeta arrastrada se vea distinta; no es obligatorio.
- "Doble salto" al soltar: tu estado choca con la animación. Usa `move` en `onDragEnd` (reconcilia la posición optimista) o `dropAnimation: null`.

## 8. SSR / hidratación

- Los entry points de `@dnd-kit/react` llevan `'use client'` (CHANGELOG): importables desde Next App Router, pero los componentes que usan los hooks deben ser Client Components.
- No hay sección de SSR en los docs. Por código: no se toca `window`/`document` al renderizar (hooks usan `useIsomorphicLayoutEffect`, el manager se crea en un ref y se destruye en `useInsertionEffect`); el plugin Accessibility y el `StyleInjector` inyectan nodos en `document.body`/`head` en cliente. Renderizar la lista en servidor es correcto; **no probado** en hidratación real.
- CSP estricta: `StyleInjector.configure({nonce})` (en `plugins`) o los estilos inyectados se bloquean.
- `key` estable e `index` igual a la posición renderizada.

## 9. Licencia y mantenimiento

- **MIT**, © 2021 Claudéric Demers (verificado en `LICENSE` y cada `package.json`).
- `0.5.4` (dic 2026); changelog: 0.5.0 jun, 0.5.1–0.5.3 oct, 0.5.4 dic 2026; parches frecuentes (sensores, a11y, rendimiento). Changesets, docs y stories propias, adaptadores React/Vue/Svelte/Solid.
- Un solo mantenedor visible en el último commit; clon shallow, no se pudo medir historial de commits/issues. Estado en npm `[no verificado]`.
- Pre-1.0 (`^0.5.4` solo admite 0.5.x): fijar versión exacta y subir **todos** los `@dnd-kit/*` juntos; hubo cambios entre 0.x (p. ej. teclas por `key` en vez de `code` en 0.5.1). Leer `CHANGELOG.md` antes de subir.
