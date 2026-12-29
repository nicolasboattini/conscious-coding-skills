# Efectos, números y easing para UI React/Next + Tailwind

Fuentes: clones locales leídos (no ejecutados). Ejemplos contrastados contra el fuente. El cálculo de bezier se hizo a mano sobre la fórmula del fuente.

## Tabla de decisión

| Necesidad | Usar | No usar |
|---|---|---|
| Número que cambia (KPI, contador, importe) y conviene ver la transición | `@number-flow/react` | Animar a mano con rAF; un `<span>` que salta |
| Easing exacto de `cubic-bezier()` en JS (rAF, canvas, SVG, tween propio) | `bezier-easing` | Transiciones CSS: usar `ease-[cubic-bezier(0.2,0,0,1)]` de Tailwind |
| Panel o botón translúcido sobre imagen/mapa, un solo elemento de énfasis | `liquid-glass-react` (con reservas, ver abajo) | Tablas, formularios, texto denso, POS, reportes, varias instancias por vista |

Regla general: si quitar el efecto no cambia lo que el usuario entiende ni hace, es decoración. Con las reglas de `modern-ui-craft` (sin resplandor por defecto, sombras suaves, sin tarjetas anidadas), liquid-glass es la excepción que hay que justificar caso por caso.

---

## 1. liquid-glass-react 1.1.1 (MIT)

**Qué es:** componente `LiquidGlass`. Aplica un filtro SVG (`feDisplacementMap` x3 para aberración cromática, más blur) y `backdrop-filter: blur() saturate()` detrás del contenido.

**Cuándo sí:** un elemento de énfasis (barra flotante, botón de acción sobre foto o mapa) donde hay algo real detrás que se ve a través.
**Cuándo no:** contenido que se lee (texto largo, datos, formularios), listas o varias instancias en una vista, UI operativa, y cualquier caso donde Firefox o Safari sean el uso principal.

**Install:** `npm i liquid-glass-react` (peer `react >=18`).

```tsx
'use client'
import LiquidGlass from 'liquid-glass-react'

export function FloatingAction({ onClick }: { onClick: () => void }) {
  return (
    <LiquidGlass
      cornerRadius={16}        // default 999 (cápsula); ver regla de radios
      displacementScale={40}   // default 70
      blurAmount={0.08}        // default 0.0625
      saturation={120}         // default 140
      padding="12px 16px"      // default "24px 32px"
      mode="standard"          // standard | polar | prominent | shader
      elasticity={0}           // default 0.15; 0 quita el estiramiento al mover el mouse
      onClick={onClick}
    >
      <span className="text-sm font-medium">Exportar</span>
    </LiquidGlass>
  )
}
```

**Gotchas:**
- **Safari/Firefox:** el README dice soporte parcial. En el código, Firefox recibe `filter: null` en `.glass__warp` (sin refracción, solo blur y saturación). Safari no aplica el `filter:url(#id)` sobre HTML según el README. Probar en Safari y Firefox reales; no asumir el efecto.
- **Texto siempre blanco:** el wrapper del contenido tiene `text-white` y `text-shadow` oscuro. `overLight` sube el blur y la sombra de caja, pero no cambia el color del texto. Sobre fondo claro el contraste falla: sobreescribir color en el hijo y medir WCAG AA sobre el fondo real.
- **Tamaño del filtro:** `glassSize` arranca en 270x69 y se mide solo al montar y en `resize` de ventana (no hay ResizeObserver). Si el contenido cambia de tamaño, el mapa de desplazamiento queda desfasado.
- **SSR / hidratación:** `src/index.tsx` no tiene directiva `"use client"` y usa hooks, así que en App Router hay que envolverlo en un componente cliente (como arriba). Además lee `navigator.userAgent` en el render: en un servidor sin `navigator` (Node <21) rompe, y en Node >=21 el HTML del servidor y el de Firefox difieren (`filter` null vs url). Para Next Pages usar `dynamic(() => import(...), { ssr: false })`.
- **Accesibilidad:** `onClick` solo pone `cursor-pointer` en un `div`: sin `role="button"`, sin `tabIndex`, sin Enter/Space. Si es una acción, envolverlo en `<button>` (el SVG ya tiene `aria-hidden`). No hay chequeo de `prefers-reduced-motion`: `transition: all 0.2s` y el estiramiento por mouse siguen activos. Desactivarlos con `elasticity={0}` y una media query propia.
- **Performance:** cada instancia crea su propio SVG con 3 `feDisplacementMap` y su `backdrop-filter`. Cada `mousemove` hace `setState` y `getBoundingClientRect`. El modo `shader` genera el mapa en `useEffect` con un bucle JS por píxel sobre canvas 2D (`shader-utils.ts`) y `toDataURL`: costo en hilo principal, se repite al redimensionar. No usarlo en listas.
- **Bug menor:** `!globalMousePos.x` trata 0 como ausente.

**Licencia:** MIT. **Mantenimiento:** v1.1.1; último commit del clon 2025-06-13. Sin cambios en ~18 meses respecto de la fecha de revisión (2026-12-29). Sin tests en el repo.

**Veredicto para producto real:** decorativo. Aceptable como acento único (una barra flotante o un CTA sobre una imagen real). Rechazado para datos, formularios, tarjetas repetidas o cualquier vista que deba verse igual en Firefox. Alternativa sin filtros costosos y con soporte uniforme: `backdrop-blur-md bg-white/70 border border-white/40 rounded-2xl shadow-sm` en Tailwind (no probado visualmente aquí; validar en capturas).

---

## 2. @number-flow/react 0.6.2 (MIT) — núcleo `number-flow` 0.6.2

**Qué es:** componente que anima dígito por dígito (efecto odómetro) usando un Web Component `<number-flow-react>`. Formatea con `Intl.NumberFormat`.

**Cuándo sí:** KPIs, contadores, importes que cambian por interacción, totales de un dashboard.
**Cuándo no:** valores que cambian varias veces por segundo en tablas (usar `font-variant-numeric: tabular-nums` estático); listas largas de números; texto que no es número.

**Install:** `npm i @number-flow/react` (peer `react ^18 || ^19`). Sin React: `npm i number-flow`.

```tsx
'use client'
import NumberFlow from '@number-flow/react'

export function Revenue({ value }: { value: number }) {
  return (
    <NumberFlow
      value={value}
      locales="es-AR"
      format={{ style: 'currency', currency: 'ARS', maximumFractionDigits: 0 }}
      willChange   // opt-in: data-will-change; no lo activa por defecto
    />
  )
}
```

Exports verificados en `packages/react/src/index.tsx` y `NumberFlow.tsx`: default `NumberFlow`, `NumberFlowGroup`, `useIsSupported`, `usePrefersReducedMotion`, `useCanAnimate({ respectMotionPreference })`, `styles`, tipos `Value`, `Format`, `Trend`, y los plugins (`continuous`).

**Gotchas:**
- **SSR:** el servidor renderiza el valor ya formateado (`renderInnerHTML`) y el cliente anima desde ahí. El componente lleva `"use client"` y `suppressHydrationWarning`, así que no hace falta wrapper propio.
- **Accesibilidad:** el núcleo fija `role="img"` y `aria-label` con el valor formateado (`lite.ts`, `ssr.ts`). Sigue siendo bueno anunciar la unidad: pasar `suffix`/`prefix` o un texto visible alrededor.
- **Reduced motion:** `respectMotionPreference` es `true` por defecto y no anima con esa preferencia. Mantener el default.
- **Navegadores:** `canAnimate` exige `@property`, `linear()` y módulos CSS. Donde falla, el valor aparece sin animación (no rompe). Verificar que el fallback se lea bien.
- **Varios números juntos:** `NumberFlowGroup` sincroniza las animaciones. Sin grupo, cada instancia se actualiza por separado (`isolate` cambia el batching).
- **Cambios rápidos:** la dirección del dígito sigue `trend` (por signo del cambio por defecto). Para números que suben y bajan a ritmo alto, `plugins={[continuous]}` evita saltos bruscos.
- **Performance:** animación por dígito con Web Animations; pocas instancias por vista están bien. `format` se serializa con `JSON.stringify` en `useMemo`: un objeto literal estable evita trabajo extra, pero no es crítico.
- **Pre-1.0:** versión 0.x; fijar versión exacta en `package.json` porque un minor puede cambiar API.

**Licencia:** MIT (Maxwell Barvian). **Mantenimiento:** 0.6.2; último commit del clon 2026-12-26 (activo). Monorepo pnpm con changesets y tests Playwright.

---

## 3. bezier-easing 3.2.0 (MIT)

**Qué es:** `BezierEasing(x1, y1, x2, y2)` devuelve `(x) => y`, equivalente a `cubic-bezier()` de CSS. Entrada `x` en [0,1] (clamp fuera de rango), salida `y` sin límite (puede haber overshoot).

**Cuándo sí:** animaciones en JS (rAF, canvas, SVG, scroll vinculado, tween propio) que deben coincidir con un easing del sistema de diseño o de CSS.
**Cuándo no:** transiciones CSS (usar `transition-timing-function` o `ease-[cubic-bezier(...)]` de Tailwind); si Motion ya anima ese elemento; cualquier caso sin necesidad de easing custom (`ease-out` alcanza).

**Install:** `npm i bezier-easing`. ESM: `import BezierEasing from 'bezier-easing'`. Tipos en `src/index.d.ts`.

```ts
import BezierEasing from 'bezier-easing'

const easeStandard = BezierEasing(0.2, 0, 0, 1) // === cubic-bezier(0.2, 0, 0, 1)

export function tween(from: number, to: number, ms: number, onFrame: (v: number) => void) {
  const t0 = performance.now()
  const step = (now: number) => {
    const p = Math.min(1, (now - t0) / ms)
    onFrame(from + (to - from) * easeStandard(p))
    if (p < 1) requestAnimationFrame(step)
  }
  requestAnimationFrame(step)
}
```

Verificado a mano: `BezierEasing(0, 0, 1, 0.5)(0.5)` da `0.3125`, igual al README. En la fórmula: x(t)=3t²−2t³ = 0.5 en t=0.5, y(t)=3(1−t)t²·0.5+t³ = 0.3125.

**Gotchas:**
- Lanza `Error` si `x1` o `x2` están fuera de [0,1]. `y1` e `y2` pueden salirse (overshoot tipo "back").
- Si `x1===y1 && x2===y2` devuelve identidad (lineal).
- **Docs desactualizadas:** README y `CLAUDE.md` describen una tabla de 11 muestras con Newton-Raphson. El `src/index.js` actual usa un solver algebraico cúbico (`x2t`, Cardano/trigonométrico) sin tabla. Fuente de verdad: el código.
- Costo O(1) por llamada, pero crear la función cada frame es desperdicio: crearla una vez fuera del loop.
- No resuelve accesibilidad: si la animación es decorativa, respetar `prefers-reduced-motion` por separado.
- Sin dependencias ni acceso a DOM: seguro en SSR. El `require` apunta a `dist/`, que se genera en `prepublish`, no está en el clon.
- Los tests (`test/test.test.js`, vitest) comparan contra la función identidad y contra precisión 1e-6; no se ejecutaron.

**Licencia:** MIT. **Mantenimiento:** 3.2.0; último commit del clon 2026-12-19 (merge de dependabot). Librería estable y muy portada (Motion, React Native, Popmotion, lottie-web).

---

## Checklist antes de usar cualquiera de las tres

- Reduced motion respetado (media query o hook de la librería).
- Contraste de texto medido sobre el fondo real, no sobre el mockup.
- Probado en Chrome, Safari y Firefox (liquid-glass) y en móvil.
- Sin `"use client"` faltante en App Router; sin `navigator`/`window` en render de SSR.
- Número visible con `tabular-nums` cuando hay columnas de cifras.
