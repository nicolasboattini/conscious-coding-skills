# Magic UI y React Bits: qué sirve en UI de producto y qué es "landing con IA"

Fuentes: clones superficiales (1 commit, sin historial) leídos, no instalados ni ejecutados. React Bits HEAD `9dccc7e`
(2026-12-29), Magic UI HEAD `d5042d9` (2026-12-27). Conteos hechos por script sobre el fuente. No pude verificar: el
contenido vivo de `reactbits.dev/r/*.json` y `magicui.design/r/*.json`, ni los términos de los planes Pro (no están en los repos).

## Veredicto corto
- Ambas son **catálogos de efectos para marketing**, no sistemas de UI. Magic UI lo dice en su intro ("geared towards
  landing pages"). Para producto interno/operativo (POS, paneles, formularios) casi todo es decoración.
- Orden de preferencia: (1) CSS/Motion propio o primitivas accesibles; (2) un componente puntual de abajo copiado y
  adaptado a los tokens de la marca; (3) nunca una página armada con el catálogo.
- Regla de `modern-ui-craft`: si quitar el efecto no cambia lo que el usuario entiende o hace, es decoración.

## Comparación rápida
| | Magic UI | React Bits |
|---|---|---|
| Qué es | 80 componentes (`registry/magicui`) + docs en Next 16 | 242 componentes en 5 categorías (Text 34, Animations 39, Components 49, Micro 51, Backgrounds 69) + ~200 sonidos + 5 "tools" web |
| Variantes | Solo TS + Tailwind **v4** (sintaxis `gap-(--gap)`, `bg-linear-to-r`) | JS/TS × CSS/Tailwind (4 por componente) |
| Tamaño medio | mediana 137 líneas/archivo; el mayor `dither` 1.898 | mediana **614** líneas; `GlassSurface` **6.901**, `NeonText` 2.511, `Folder` 2.461, `FlyingButton` 2.379 |
| Licencia | MIT | "MIT + Commons Clause" (texto propio, ver abajo) |
| Pro (pago) | `pro.magicui.design`, CTA muestra US$199 único: templates + 50+ componentes | `pro.reactbits.dev`, anual o lifetime: bloques, app UI, templates, MCP propio |

## Instalación y supply chain (aplica a las dos)
Ambas publican un **registry shadcn** (`/r/<nombre>.json`). Lo que ese JSON puede hacer al correr `shadcn add`:
escribir `files[].content` en tu repo, **instalar paquetes** (`dependencies`, sin pin en Magic UI: `motion`, `cobe@^0.6.4`;
con caret en React Bits: `gsap@^3.13.0`), **editar tu CSS global** (`css`/`cssVars`: `marquee` agrega keyframes y
`--animate-*` a tu `globals.css`) y arrastrar otros items por URL (`registryDependencies`). Los archivos de React Bits con
hoja de estilos usan `type: file` con `target: @components/<X>.css`: mirar siempre el `target` antes de aplicar.
- **Magic UI**: `components.json` → `"registries": {"@magicui": "https://magicui.design/r/{name}.json"}`; luego
  `npx shadcn@4.24.1 add @magicui/marquee`. Necesita `shadcn init` previo (`cn` en `@/lib/utils`; algunos piden `button`,
  `scroll-area`). Su propio skill recomienda **fijar versión de CLI (no `@latest`), `view` y `add --dry-run`, y revisar `git diff`**.
- **React Bits**: `npx shadcn@4.24.1 add https://reactbits.dev/r/StatusMark-TS-TW.json` (sufijo = `JS|TS` + `CSS|TW`);
  también `jsrepo`. Hay mapeo `@react-bits` para el MCP de shadcn. Su skill recomienda `search`/`view`/`--dry-run`.
- **MCP**: el MCP de shadcn con un registry de terceros deja que el agente **traiga código remoto a pedido**. No
  habilitarlo sin supervisión. El de Magic UI se instala con `npx @magicuidesign/cli@latest install <cliente>`
  (`@latest` + escribe config del cliente): no usarlo en CI ni con agentes sin revisión.
- **Código que hace red o carga de terceros (React Bits, visto)**: `GridScan` con `enableWebcam` inyecta
  `<script src="https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/...">` y baja pesos de jsdelivr, **sin SRI** (rompe CSP
  estricta y es script de terceros en tu origen); `ReflectiveCard`/`VoicePill`/`GridScan` piden cámara/micrófono;
  23 de 242 archivos inyectan `<style>` o `innerHTML` (CSP `style-src` sin `unsafe-inline` los rompe); los demos traen
  imágenes de Unsplash/picsum como defaults: sacarlas. En Magic UI no vi `fetch` ni scripts remotos en `registry/magicui`
  (el sitio de docs sí usa `posthog-js`, pero no viaja con los componentes); `tweet-card` consulta la API de X vía `react-tweet`.
- **Procedimiento seguro**: (1) `curl -o` el JSON a un directorio temporal; leer `files[].content`, `dependencies`,
  `css`, `target`; (2) `add --dry-run` y luego `--diff`; (3) `.npmrc` con `ignore-scripts=true`, lockfile, versiones
  exactas de lo que agregue; (4) leer el fuente completo si pasa de ~300 líneas (React Bits casi siempre);
  (5) **alternativa manual**: copiar solo el archivo, sacar lo que no uses, reemplazar colores/strings/íconos por los de la
  marca y commitear como código propio con el aviso de licencia.

## Dependencias que arrastra cada conjunto (contado por imports en el fuente)
- **Magic UI**: 37 de 80 sin ninguna; 32 con `motion`; el resto puntuales: `cobe` (globe), `canvas-confetti`,
  `rough-notation` (highlighter), `react-tweet`, `shiki` + `@shikijs/transformers` (code-comparison), `svg-dotted-map`,
  `@radix-ui/react-accordion` (file-tree), `lucide-react`, `class-variance-authority`. **No usa three, ogl ni gsap**;
  el WebGL (`dither`, `retro-grid`, `ripple-button-shader`) está escrito a mano. Importa `motion/react`, nunca `framer-motion`.
- **React Bits**: 142 de 242 sin dependencias (canvas/WebGL2 escrito a mano, p. ej. `Aurora`, `Particles`);
  `motion` en 40 (32 son Micro); **`@hugeicons/react` + `core-free-icons` en ~36** (segunda librería de íconos
  encima de Lucide: reemplazar a mano); `gsap` en 18 (usa plugins `SplitText` y `ScrollTrigger`, más `@gsap/react` en 2);
  `ogl` en 10; `three` en 6 (`ModelViewer` suma `@react-three/fiber` + `drei`; `Lanyard`, `Hyperspeed`, `BlobCursor`,
  `ColorBends`, `PaperCrumple`); `matter-js` en 2 (`FallingText`, `FolderFloat`); `vgpu` en 2; `@use-gesture/react` en 1.
  Pedir un componente puede meter `gsap` o `three` entero a un proyecto que hoy no los tiene.

## Qué es útil en producto y qué es slop
**Slop (no usar por defecto)**: todo lo que es brillo, haz, partícula, aurora o gradiente animado.
- Magic UI: `animated-beam`, `border-beam`, `meteors`, `shine-border`, `neon-gradient-card`, `rainbow-button`,
  `shimmer-button`, `pulsating-button`, `sparkles-text`, `aurora-text`, `animated-gradient-text`, `light-rays`,
  `warp-background`, `retro-grid`, `ripple`, `orbiting-circles`, `particles`, `flickering-grid`, `animated-grid-pattern`,
  `backlight`, `cool-mode`, `confetti`, `globe`, `icon-cloud`, `video-text`, `line-shadow-text`, `hyper-text`,
  `morphing-text`, `text-3d-flip`, `smooth-cursor`, `magic-card` (spotlight de cursor).
- React Bits: casi todo Backgrounds (`Aurora`, `SoftAurora`, `Beams`, `LightRays`, `LightPillar`, `Lightning`, `Galaxy`,
  `Particles`, `ParticleRays`, `PrismaticBurst`, `Plasma`, `Orb`, `Iridescence`, `Ballpit`, `Hyperspeed`, `LiquidChrome`);
  Animations de cursor/borde (`GlowCursor`, `SplashCursor`, `BlobCursor`, `ClickSpark`, `ElectricBorder`, `StarBorder`,
  `GlareHover`, `LaserFlow`, `MetaBalls`); `BorderGlow`, `SpotlightCard`, `MagicBento`, `FluidGlass`, `GlassIcons`,
  `Lanyard`, `ModelViewer`, `InfiniteMenu`, `DomeGallery`; texto `GlitchText`, `NeonText`, `FuzzyText`, `ASCIIText`,
  `DecryptedText`, `ScrambledText`, `TextPressure`, `GradientText`, `ShinyText`. Varios comentan "Inspired by" sitios
  concretos (Raycast, Vercel Labs, Antigravity): el resultado es justo la estética repetida que `modern-ui-craft` evita.

**Vale la pena, con condición** (lista corta):
| Componente | Condición |
|---|---|
| Magic UI `marquee` | Solo rail de logos/clientes reales en marketing. CSS puro, `motion-reduce:animate-none`, pausa con hover/focus, duplicados con `aria-hidden`. Con reduced-motion queda estático **y recortado** (`overflow-hidden`): agregar `motion-reduce:flex-wrap` o cortar la lista. Duplica `children` `repeat=4` veces |
| Magic UI `file-tree` | Árbol de archivos real (docs, explorador). Radix Accordion debajo (teclado/aria de Radix) |
| Magic UI `scroll-progress` | Solo en lectura larga. Trae gradiente morado→rosa→naranja: anularlo (`bg-none` + color de marca) |
| Magic UI `blur-fade` | Una entrada suave sobre bloques de marketing. Arranca en `opacity:0` + blur (contenido invisible hasta hidratar) y **sin reduced-motion**: envolver en `MotionConfig reducedMotion="user"` (ojo: eso apaga transform, no opacity/filter) |
| React Bits `StatusMark` | Estado de tarea con texto accesible (no solo color), usa `useReducedMotion`. Reemplazar hex `#22c55e/#ef4444` por tokens y traducir el mapa `TEXT` (`Pending`, `Completed`…): el lector de pantalla lo dice en inglés aun con `label` |
| React Bits `Stepper`, `HoldButton`, `ScrubField`, `SwipeRow`, `SquishSwitch` | Tienen aria/teclado/reduced-motion en el fuente, pero **no los audité con lector ni teclado**: compararlos con Radix/nativo y probar antes. 400-620 líneas c/u |
| React Bits `DotGrid` (fondo) | Un solo fondo sutil en hero o login; nunca en pantallas operativas. Pausa fuera de pantalla y reduced-motion verificados |
No usar: `NumberTicker` (Magic UI) ni `CountUp` (React Bits) para cifras reales en es-AR. NumberTicker fija `en-US`, renderiza el
valor inicial (0) en el HTML y no respeta reduced-motion; CountUp solo agrupa miles con `separator` y el decimal es siempre `.`.
Usar `@number-flow/react` (ver `efectos-numeros-easing.md`).

## Rendimiento, reduced-motion y accesibilidad
- **Magic UI** (`AGENTS.md` del repo): exige reduced-motion, `aria-hidden` en capas decorativas, pausar loops fuera de
  pantalla, limpieza de efectos y StrictMode-safe. Pero **47 de 80 archivos no mencionan reduced-motion** (varios son
  estáticos, pero también `text-animate`, `typing-animation`, `particles`, `number-ticker`, `blur-fade`, `hyper-text`,
  `morphing-text`, `confetti`, `flickering-grid`, `animated-list`, `dock`). Sí lo cubren `marquee`, `meteors`,
  `warp-background`, `light-rays`, `aurora-text`, `shimmer-button`, `border-beam`, `animated-beam`, `dither`.
- **React Bits**: 226 de 242 archivos referencian reduced-motion; **faltan** `GradualBlur`, `PixelTrail`, `Ribbons`,
  `ColorBends`, `EvilEye`, `BorderGlow`, `BubbleMenu`, `CurvedInput`, `DomeGallery`, `LineSidebar`, `OptionWheel`,
  `StaggeredMenu`, `BranchedMenu`, `FuseButton`, `GlideSelect`, `VoicePill`. "Referencia" no es "cumple": `SplitText` lee
  `matchMedia` una vez al animar (no escucha cambios); `CountUp` salta al valor final. Los fondos WebGL
  (`Aurora`, `Particles`, `DotGrid`) usan `IntersectionObserver`, pausan con `document.hidden` y revisan reduced-motion.
- **Costo real**: cada fondo WebGL es un contexto (los navegadores limitan ~16 y el móvil gasta batería); `three`/`gsap`
  suman bundle aunque uses un solo componente; blur/filtros animados cuestan GPU. Máximo un efecto continuo por vista y
  ninguno en pantallas de trabajo repetitivo. Verificar siempre con screenshots (desktop/tablet/móvil), reduced-motion
  emulado y consola limpia, según `modern-ui-craft`.
- Hardcodeado a corregir al adaptar: colores hex, textos en inglés para lectores de pantalla, locale `en-US`, demos con
  imágenes remotas.

## Licencias (leídas del `LICENSE.md` de cada repo)
- **Magic UI: MIT**, "Copyright (c) Magic UI". Uso comercial, modificación y redistribución permitidos; única obligación:
  conservar el aviso de copyright/licencia en copias o partes sustanciales. Los archivos copiados **no traen cabecera**:
  dejar el aviso en `THIRD_PARTY_NOTICES` o en un comentario. Pro es otro producto con términos propios (no verificados).
- **React Bits: "MIT + Commons Clause License Condition v1.0", texto propio, no es OSI-open-source.** Permite usar y
  modificar los componentes "as part of an application, website, or product", **incluido uso comercial y de pago**.
  **Prohíbe vender, sublicenciar o redistribuir los componentes en sí** (solos, en bundle o **portados**), y lo mismo con
  las 5 tools (Background Studio, Texture Lab, Shape Magic, Center Stage, Sound Lab) y los sonidos; no se puede ofrecer
  las tools como servicio alojado. Lo exportado con las tools es tuyo, pero no se revende como pack. Exige conservar
  el aviso de copyright en las copias. Consecuencias: usar en apps propias es válido; **no incluir su código en un
  starter, UI kit, plugin o skill que se distribuya a otros** (p. ej. un marketplace de skills): en skills solo
  referenciar y describir, sin pegar componentes. Pro: pago aparte (anual o lifetime), términos en `pro.reactbits.dev`,
  no verificados. El README admite que algunos componentes se inspiran en código público (pidiendo issue para dar crédito):
  procedencia no totalmente limpia. No es asesoría legal.
- **Dependencias** (de memoria, verificar en cada repo): `motion`, `three`, `ogl`, `matter-js`, `cobe` son MIT.
  **GSAP** (React Bits) no es MIT: desde 2025 es gratis también con plugins (`SplitText`, `ScrollTrigger`) bajo la
  "GSAP Standard License" de Webflow, con restricciones de uso (p. ej. no armar herramientas visuales competidoras);
  leer gsap.com/standard-license antes de depender de ella en un producto.

## Mantenimiento
- **Magic UI**: activo (último commit 2026-12-27, PR #1199). CI serio en `AGENTS.md`: lint (oxlint), typecheck, tests
  unitarios + Playwright por ejemplo, `registry-deps:check`, registry generado verificado en CI. Requiere Node >=22.14,
  pnpm >=11, Tailwind 4, React 19. Cambios de API requieren aviso (el repo lo trata como breaking).
- **React Bits**: activo (último commit 2026-12-29), un mantenedor (David Haz), releases mensuales, sponsors y upsell a
  Pro en README/skill. Tiene `check:prop-docs`, pero no vi tests de componentes. Código muy extenso y reescrito
  seguido: **fijar la copia en el repo y no re-sincronizar a ciegas**; sus propios docs dicen "preserve local edits".
- Ambas traen un skill propio para agentes (`skills/magic-ui`, `skills/react-bits`): útil como lectura, pero orientado a
  usar más componentes. Su heurística "1 componente central + 1 de apoyo" es razonable; el catálogo no lo es.

## Ejemplos verificados contra el fuente (props y exports leídos; no ejecutados)
Magic UI `marquee` (props reales: `reverse`, `pauseOnHover`, `vertical`, `repeat`; `--duration`/`--gap` por CSS):
```tsx
import { Marquee } from "@/components/ui/marquee"
// after: npx shadcn@4.24.1 add @magicui/marquee --dry-run   (then without --dry-run; check globals.css diff)
export function ClientLogos({ clients }: { clients: { id: string; name: string; logo: string }[] }) {
  return (
    <Marquee pauseOnHover className="[--duration:40s] [--gap:2rem] motion-reduce:flex-wrap">
      {clients.map((c) => <img key={c.id} src={c.logo} alt={c.name} className="h-8 w-auto" />)}
    </Marquee>
  )
}
```
React Bits `StatusMark` (default export; `progress` es 0–1, se recorta con `clamp01`; estados `pending|running|done|failed|cancelled`):
```tsx
'use client'
import StatusMark from '@/components/StatusMark/StatusMark' // final path: confirm with --dry-run
// npx shadcn@4.24.1 add https://reactbits.dev/r/StatusMark-TS-TW.json --dry-run
export function SyncRow({ pct, failed }: { pct: number; failed: boolean }) {
  return (
    <StatusMark
      status={failed ? 'failed' : pct >= 1 ? 'done' : 'running'}
      progress={pct}                       // 0..1
      label="Sincronizando stock"          // SR still reads the English TEXT[status] prefix ("In progress: ")
      doneColor="var(--color-success)"     // brand tokens instead of #22c55e / #ef4444
      errorColor="var(--color-danger)"
    />
  )
}
```
