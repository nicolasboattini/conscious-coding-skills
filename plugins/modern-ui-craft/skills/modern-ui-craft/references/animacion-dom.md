# Animación en el DOM: referencia para UI web moderna (React/Next + Tailwind)

Fuentes verificadas contra los repos clonados (2026-12-14); versiones y últimos commits por sección.
## 0. Tabla de decisión

| Necesidad | Usar | Motivo |
|---|---|---|
| Hover, focus, aparición simple, cambio de estado, color/opacidad | **CSS** (`transition`, `animation`, `@keyframes`, `@starting-style`, clases Tailwind `transition`/`duration`) | Cero dependencias, GPU, sin JS |
| Cambio entre vistas o estados de página | **View Transitions API** (`document.startViewTransition`, `view-transition-name`) | Nativo; en React 19.3+ ver `AnimateView` de Motion |
| Componente React con entrada/salida, gestos, layout animado, drag | **Motion** (`motion/react`) | Integración declarativa con React |
| Timelines complejas sobre DOM/SVG/texto sin React o con control fino | **anime.js v5** (`animejs`) | Timelines, stagger, SVG, scroll observer, split de texto |
| Tween programático en JS puro con promesas y playback (pausa, seek) | **shifty** (`shifty`) | Mínimo, sin DOM, `async/await` |
| Seguir un valor numérico en el tiempo (suavizar posición del mouse) | **ola** (`ola`) | Interpolación por física, sin keyframes |
| Código legado de EaselJS/CreateJS | **TweenJS** (`tweenjs`) | Solo mantenimiento; no elegir para proyectos nuevos |

Regla: empezar por CSS/View Transitions. Agregar una librería solo cuando haya que coordinar estado de React, salidas animadas o timelines que CSS no expresa.

---

## 1. CSS / View Transitions (baseline, sin dependencias)

- Respetar reduced motion en CSS:

```css
@media (prefers-reduced-motion: reduce) {
  .card { transition: none; animation: none; }
}
```

```tsx
// Tailwind: motion-safe / motion-reduce
<div className="transition-transform duration-300 motion-safe:hover:-translate-y-1 motion-reduce:transition-none" />
```

- View Transitions: soportado en navegadores modernos; usar `if (!document.startViewTransition)` como fallback y no depender de él para contenido crítico.

---

## 2. Motion (`motion`, antes Framer Motion)

- **Qué es**: librería de animación para React (y JS vanilla/Vue). Paquete `motion` 15.0.2 (2026-12-08); internamente `framer-motion` 15.0.2 (el código sigue ahí, pero el import nuevo es `motion/react`).
- **Cuándo usar**: componentes React con `AnimatePresence` (salida), `layout` animado, gestos (`whileHover`, `whileTap`, `drag`), `useScroll`/`useInView`, valores ligados a estado (`useSpring`, `useTransform`).
- **Cuándo NO usar**: hover/focus simples (usar CSS); animaciones de una sola propiedad sin React; timelines largas no-React (usar anime o `animate()` vanilla); si la página es mayormente estática y el bundle es crítico sin medir antes.
- **Instalar**: `npm i motion`
- **Licencia**: MIT. **Mantenimiento**: activo (commit HEAD 2026-12-14; changelog 15.0.2).

```tsx
"use client"
import { AnimatePresence, motion, useReducedMotion } from "motion/react"

export function Toasts({ items }: { items: { id: string; text: string }[] }) {
  const reduce = useReducedMotion()
  return (
    <AnimatePresence initial={false}>
      {items.map((t) => (
        <motion.li
          key={t.id}
          layout={!reduce}
          initial={reduce ? false : { opacity: 0, y: 8 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0 }}
          transition={{ duration: 0.2 }}
          className="rounded-md bg-white p-3 shadow"
        >
          {t.text}
        </motion.li>
      ))}
    </AnimatePresence>
  )
}
```

Vanilla (sin React), misma librería:

```js
import { animate } from "motion"
const controls = animate(".box", { x: 100 }, { duration: 0.4 })
await controls.finished   // promesa; controls.stop() para cancelar
```

Gotchas:
- **Reduced motion**: preferir `<MotionConfig reducedMotion="user">` en la raíz: apaga las animaciones de transform para usuarios con la preferencia. `useReducedMotion()` devuelve `boolean | null` y **es un snapshot del primer render** (el código tiene un TODO sobre no actualizarse): si el usuario cambia la preferencia con la página abierta no se refleja.
- **SSR/Next**: `useReducedMotion()` puede ser `null` en servidor; no usar el valor para decidir el markup inicial sin cuidado (hidratación). Marcar como `"use client"` los archivos que usan `motion.*` o hooks.
- **Bundle**: v15 carga `layout` y `drag` bajo demanda en `motion`. Para recortar más: `LazyMotion features={domAnimation}` + `m` en lugar de `motion`, y `preloadFeatures` si conviene.
- **Cleanup**: `useAnimate()` detiene sus animaciones al desmontar. Con `animate()` vanilla, guardar los controles y llamar `stop()` en el cleanup de `useEffect`.
- **AnimatePresence**: los hijos necesitan `key` estable; `initial={false}` evita animar la primera carga; `mode="wait"` o `"popLayout"` cambian el orden de salida/entrada.
- `layout` anima por FLIP (medición + transform): caro en listas grandes; limitarlo a elementos que realmente cambian de posición.

---

## 3. anime.js v5 (`animejs`)

- **Qué es**: motor de animación con timelines, stagger, SVG (morph/draw), `onScroll`, `splitText`, `createDraggable`, `createScope` para limpieza. Paquete `animejs` 5.0.1 (2026-12-08).
- **Cuándo usar**: timelines con muchas etapas sobre DOM/SVG; animaciones de texto; sincronizar varios elementos sin React; sitios de marketing/landing con animación rica.
- **Cuándo NO usar**: componentes React que necesitan salidas animadas o layout (Motion es más natural); simple hover (CSS).
- **Instalar**: `npm i animejs`
- **Licencia**: MIT. **Mantenimiento**: activo (v5.0.1, 2026-12-08). El clon tenía un solo commit (superficial), así que no hay historial verificable.

```js
import { animate, createTimeline, stagger, createScope } from "animejs"

const scope = createScope({
  mediaQueries: { reduce: "(prefers-reduced-motion: reduce)" },
}).add((self) => {
  const reduce = self.matches.reduce
  createTimeline({ defaults: { ease: "outQuint", duration: reduce ? 0 : 600 } })
    .add(".card", { opacity: [0, 1], y: [16, 0], delay: stagger(60) })
    .add(".badge", { scale: [0, 1] }, "-=300")
})
// cleanup (React: en useEffect; en vanilla: al salir de la vista)
scope.revert()
```

```js
animate(".dot", { x: 320, rotate: { from: -180 }, delay: stagger(65, { from: "center" }), loop: true, alternate: true })
```

React (usar scope con el root del componente):

```tsx
"use client"
import { useEffect, useRef } from "react"
import { createScope, animate } from "animejs"

export function Hero() {
  const root = useRef<HTMLDivElement>(null)
  useEffect(() => {
    const scope = createScope({ root }).add(() => {
      animate(".title", { opacity: [0, 1], y: [24, 0], duration: 700, ease: "outExpo" })
    })
    return () => scope.revert()
  }, [])
  return <div ref={root}><h1 className="title">Hola</h1></div>
}
```

Gotchas:
- **v5 breaking**: ya no hay export por defecto ni función `anime({...})` (verificado: 0 `export default` en `src/`). Usar exports nombrados: `animate`, `createTimeline`, `stagger`, `createScope`, `createSpring`/`spring`, `splitText`, `onScroll`, `createDraggable`. `createSpring` está marcado `@deprecated` (usar `spring`); `text.split()` deprecado (usar `splitText`). Para v3→v4 y v4→v5 la fuente es la wiki de migración y las release notes, no verificadas aquí.
- **Thenable**: `await animate(...)` y `await tl` resuelven al completar (getter `then` en `Timer`). Con `loop: true` nunca resuelven.
- **Reduced motion**: no hay soporte automático. Usar `createScope({ mediaQueries })` y leer `self.matches.<nombre>`; el scope se refresca al cambiar la media query (`handleEvent` → `refresh()`).
- **Cleanup**: `scope.revert()` revierte animaciones y listeners; sin él, en React los nodos desmontados siguen con tweens activos.
- **Bundle**: el build ESM completo pesa ~131 KB minificado sin gzip (`dist/bundles/anime.esm.min.js`); importar solo lo necesario y dejar que el tree-shaking actúe (los adaptadores tienen `sideEffects` declarados).

---

## 4. shifty (`shifty`)

- **Qué es**: motor de tween en TypeScript, sin dependencias y sin DOM. Devuelve un `Tweenable` con `pause`, `resume`, `seek`, `stop`, `dispose` y una promesa del tween. Paquete 3.0.9 (último commit 2026-12-06).
- **Cuándo usar**: tween programático en JS puro, con control de playback y `async/await`, por ejemplo dentro de un hook propio o de un motor de juego.
- **Cuándo NO usar**: si necesitás animar componentes React con salidas o layout (Motion); si necesitás timelines SVG/DOM ricas (anime).
- **Instalar**: `npm install shifty`
- **Licencia**: MIT. **Mantenimiento**: activo (commit 2026-12-06 sobre dependencias).

```ts
import { tween } from "shifty"

const el = document.querySelector<HTMLElement>("#box")!
const { tweenable } = await tween({
  from: { x: 0, scale: 1 },
  to: { x: 200, scale: 1.2 },
  duration: 500,
  easing: "easeInOutQuad",
  render: ({ x, scale }) => { el.style.transform = `translateX(${x}px) scale(${scale})` },
})
// control: tweenable.pause(); tweenable.resume(); tweenable.seek(250); tweenable.stop(); tweenable.dispose()
```

Gotchas:
- `await tween(...)` resuelve `{ state, data, tweenable }`, no el valor final directo.
- Sin soporte de reduced motion: decidir `duration` antes de llamar.
- Heartbeat continuo; en tests (Jest) usar `shouldScheduleUpdate(false)` según el README.
- Llamar `dispose()` al desmontar. Soporte declarado: evergreen, Safari y Node 10+.

---

## 5. ola (`ola`)

- **Qué es**: suaviza valores numéricos en tiempo real (interpolación con física: posición, velocidad, tiempo). No usa keyframes ni timelines.
- **Cuándo usar**: seguir el puntero, lerp de scroll o de posición, valores que cambian por eventos continuos.
- **Cuándo NO usar**: animaciones con inicio/fin definidos; secuencias; cualquier cosa que necesite callbacks de fin.
- **Instalar**: `npm i ola`
- **Licencia**: MIT. **Mantenimiento**: pequeño y estable (1.2.2, último commit 2026-10-25).

```js
import Ola from "ola"

const pos = Ola({ x: 0, y: 0 }, 300)        // tiempo de transición por defecto: 300 ms
window.addEventListener("pointermove", (e) => pos.set({ x: e.clientX, y: e.clientY }))

function frame() {
  el.style.transform = `translate(${pos.x}px, ${pos.y}px)`
  requestAnimationFrame(frame)               // leer por frame, no con setInterval
}
requestAnimationFrame(frame)
```

Gotchas:
- `get` lanza `Error("Cannot read in the past")` si se consulta un tiempo anterior: no mezclar `pos.get(name, now)` con relojes externos.
- El segundo argumento de `set(values, ms)` es el tiempo de la transición nueva; el de `Ola(values, ms)` es el default.

---

## 6. TweenJS (`tweenjs`) — no recomendado para proyectos nuevos

- **Qué es**: tween de CreateJS (parte del ecosistema EaselJS). Paquete 1.0.2; último commit 2021-03-27.
- **Cuándo usar**: solo mantener código existente de CreateJS/EaselJS.
- **Cuándo NO usar**: cualquier proyecto nuevo; preferir Motion, anime o shifty.
- **Instalar**: `npm i tweenjs` (o script/CDN `lib/tweenjs.min.js`).
- Uso: `createjs.Tween.get(el).to({ x: 300 }, 400)`. Gotchas: sin exports ESM (verificado: 0 `export`); expone el global `createjs`, así que en módulos ESM cargarlo como script clásico. Sin reduced motion. Sin mantenimiento desde 2021.

---

## 7. Checklist para el agente que construye UI

1. ¿Hover/focus/transición simple? CSS + Tailwind; `motion-reduce:` cuando corresponda.
2. ¿Componente React con salida o layout? Motion; `"use client"`; `MotionConfig reducedMotion="user"` en la raíz.
3. ¿Timeline sobre DOM/SVG? anime v5 con `createScope` y `scope.revert()` en cleanup.
4. ¿Tween puro en JS con control? shifty con `dispose()`.
5. Animar solo `transform` y `opacity`; evitar `width/height/top/left` en bucles.
6. Medir el bundle antes de sumar una librería; nunca animar con `setInterval`.
