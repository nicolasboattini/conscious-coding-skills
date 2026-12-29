# Animate UI (imskyleen/animate-ui) — referencia para agentes

Fuente: repo clonado (HEAD `43ac1f4`, 2026-12-21; clon superficial, sin historial). Leído: README, docs MDX,
`package.json`, `packages/{react,cli}`, `apps/v2/registry`, changelog. No se instaló ni ejecutó nada.

## Qué es (OJO: v1 ≠ v2)
- **v1 (hasta 1.0.27, dic 2025)**: copy-paste vía registry shadcn. **v2 (2.0.0, 2026-10-18)** cambió el modelo: es
  un **paquete npm** `@animate-ui/react` (2.5.2) con *primitivas drop-in* de Radix UI, Base UI y React Aria
  (misma API que la librería original + props `transition`/`exitTransition`), hechas con Motion. Hay variante Vue.
- Tutoriales viejos de "copiar el componente de animate-ui.com" ya no aplican, salvo para el registry chico (abajo).
- Peers: `react ^19` (usa `inert`, `React.use`), `motion ^14 || ^15`; el resto (radix-ui, @base-ui/react,
  react-aria-components, embla, input-otp, shiki) son peers **opcionales**. CLI exige Node >=22.12.
- Incluye además un skill propio (`skills/animate-ui`, instalable con `npx skills add imskyleen/animate-ui` o como
  plugin de Claude Code): `references/catalog.md`, `feel.md`, recetas. Vale leerlo, pero es su visión de "feel".

## Flujo de instalación (3 vías distintas, riesgo distinto)
1. **Paquete npm** (principal): `npm i @animate-ui/react motion` y cambiar imports:
   `import { Tabs } from '@animate-ui/react/primitives/radix-ui'` en vez de `'radix-ui'`. Sin copiar código.
2. **CLI codemod** `npx @animate-ui/cli@latest animate <componente|all> [--dry-run]`: lee `components.json`, reescribe
   **localmente** (AST con `@babel/parser`) los imports de `components/ui/*` y **borra clases Tailwind de animación**
   (`animate-in/out`, `fade-*`, `zoom-*`, `slide-in-from-*`, y a veces re-centra modales con `inset-0 m-auto h-fit`).
   También `migrate` (v1→v2, **puede borrar archivos** `unlinkSync`, pregunta antes) y `audit` (solo lee).
3. **Registry shadcn** (`"registries": {"@animate-ui": "https://animate-ui.com/r/{name}.json"}`; `shadcn add
   @animate-ui/<categoria>-<nombre>`): solo backgrounds (9), buttons (liquid, flip, theme-toggler, github-stars),
   page-transition (Next/React Router/TanStack) y ~394 iconos Lucide + ~382 Hugeicons animados. Esos archivos
   **importan de `@animate-ui/react`**, así que son finos (lógica en el paquete); el JSON declara `dependencies`
   que shadcn instala solo.

## Supply chain: qué revisar (lo que vi y lo que no)
Vi en el código: el CLI **no hace red** (sin `fetch`/`child_process`; única dependencia `@babel/parser`), sin
`postinstall`/`preinstall` en ningún `package.json`, sin `eval`. En `packages/react/src` solo hay un `fetch` a
`api.github.com` (GitHub Stars, cliente) y un `dangerouslySetInnerHTML` (code-block, HTML de shiki).
No pude verificar: que el tarball publicado en npm coincida con el repo (no hay workflows en `.github/`, ni
provenance; publica un `pnpm release` manual), ni el contenido vivo de `animate-ui.com/r/*.json`.
Checklist antes de aplicar:
- Fijar versiones exactas (`@animate-ui/react@2.5.2`, `@animate-ui/cli@2.4.0`); evitar `@latest` en CI/agentes.
- `npm view @animate-ui/react dist.tarball dist.integrity maintainers` y `npm pack` + revisar `dist/` si es crítico;
  instalar con `--ignore-scripts`; commitear lockfile.
- Siempre `animate ... --dry-run` primero, árbol git limpio, y revisar `git diff` (borra clases CSS y reescribe imports).
- Para registry: `curl https://animate-ui.com/r/<nombre>.json` a un directorio temporal y leer `files[].content` y
  `dependencies` antes de `shadcn add`; verificar con `npx shadcn@latest add --help` si existe dry-run/diff/view.
- Un `components.json` con registry de terceros hace que el MCP de shadcn pueda **instalar código remoto a pedido
  del agente**: no habilitarlo sin supervisión; tratar el JSON como código no confiable.
**Alternativa manual más segura**: no usar el CLI ni el registry. Instalar el paquete fijado y cambiar los imports
a mano en los pocos componentes que importen (tabs, accordion, checkbox…); para iconos/backgrounds, leer el
archivo fuente en `apps/v2/registry/<cat>/<nombre>/index.tsx` y copiar solo lo que se use. O no depender: copiar
la *idea* (springs + tokens de abajo) a Motion plano.

## Qué sirve de verdad en un producto (vs decorativo)
Útil (reemplazo directo de primitivas accesibles; mejora el "feel" sin cambiar la API):
- **Tabs** (`radix-ui/tabs`, también `primitives/tabs` headless): indicador único que se desliza (spring 300/30),
  paneles con salida-entrada y altura animada, flechas/Home/End no esperan a la animación.
- **Accordion / Collapsible**: altura animada, panel cerrado queda `inert`; **Checkbox/Switch/RadioGroup**: check
  que se dibuja (`checkAnimation="pop"` opcional); **Dialog/Drawer/Sheet/Dropdown/Select/Popover/Tooltip**: entradas
  y salidas coherentes, tooltips que comparten un popup entre triggers.
- **Sidebar** (`primitives/sidebar`, headless): colapso a íconos con una sola curva y highlight compartido entre
  botones (hace falta edición manual: shadcn Sidebar no importa una primitiva Radix). Cookie `sidebar_state` 7 días.
- **Números**: `CountingNumber` (stats, KPIs; escribe al DOM sin re-render por frame), `SlidingNumber` (odómetro
  para precios/contadores que cambian). Con `fromNumber` cuenta; sin él, rueda directo al valor.
- **Highlight** (fondo que desliza en navs/listas), **AutoHeight**, **BottomNavigation** (mobile), **Input OTP**,
  **CopyButton**, **Pagination**, **ScrollProgress**, `AnimateUIProvider tempo` (un solo knob de velocidad).
Decorativo / úsese con criterio: backgrounds (bubble, fireworks, stars, hole, gradient…), Particles, Tilt, Magnetic,
Cursor, Shimmering/Gradient/Morphing/Rolling/Splitting/Typing Text, Liquid/Flip/Ripple Button, Shine, Motion Grid.
Chocan con "sin slop": gradientes/brillos y animación por animar. Iconos animados: sí en acciones (hover/tap), no en
cada fila. Registrar el costo: muchas transiciones usan `filter: blur(2–6px)` en paneles/tooltips (GPU en móviles
bajos) y, cuando el DOM cambia, `Tabs`/`Accordion` **desmontan** el contenido cerrado (afecta búsqueda Ctrl+F e
indexado si el contenido es largo; usar `forceMount` si hace falta).

## Reduced motion y accesibilidad (verificado en código y docs)
- Automático: `useShouldReduceMotion` lee `prefers-reduced-motion` en vivo (`useSyncExternalStore`) y respeta
  `<MotionConfig reducedMotion="always">`; override por app con `<AnimateUIProvider reducedMotion="user|never|always">`.
  Cada primitiva se envuelve en `ReducedMotionConfig`. Bajo reduced: sin escala/slide; overlays hacen fade,
  disclosures cambian altura al instante, indicadores saltan, iconos y loops no animan, backgrounds quedan en
  frame estático. Se sigue animando solo opacidad/blur donde ayuda a entender.
- Roles/ARIA/foco/teclado son los de Radix/Base UI/React Aria (no se tocan). Nada del teclado espera animación.
  Hover solo en `(hover: hover) and (pointer: fine)`. Contenido montado-cerrado queda `inert`.
- `CountingNumber`: nodo visual `aria-hidden` + `sr-only` con el valor final (lectores leen una vez). Ojo SSR: el
  HTML inicial muestra `fromNumber` (0) hasta hidratar; `initiallyStable` arranca en el valor final (sin conteo): usarlo si el KPI debe verse correcto sin JS.
- Tests: `e2e/run.sh` manual (crea proyectos shadcn, instala tarball, build, navegador); hay pocos unit tests
  (`packages/react/test` 3 archivos, vitest en el CLI). No hay CI visible en el repo.

## Licencia (importante)
**MIT + Commons Clause** (`LICENSE.md`, © 2025 Elliot Sutton): se puede usar en cualquier app/sitio/producto,
comercial o no; **prohibido vender o redistribuir los componentes en su forma original, solos o en bundle**.
No es open source OSI. Consecuencia: usarlo dentro de un producto propio está bien; **no copiar sus componentes
dentro de una skill, plantilla, starter o marketplace de skills**: enlazar o documentar patrones, sin pegar
su código. Mantener el aviso de copyright si se copian archivos al proyecto.

## Mantenimiento
Un solo mantenedor visible; v2.0.0 el 2026-10-18 y **17 releases en ~2 meses** hasta 2.5.2 (2026-12-21); CLI 2.4.0,
Vue 2.4.7. Activo pero joven y con cambios rápidos (v1→v2 rompió todo; hubo migración con CLI). Motion 14/15 como
peer. Fijar versión y leer el changelog (`apps/v2/content/docs/changelog.mdx`) antes de subir.

## Ejemplo de uso verificado (contra `primitives/radix-ui/index.tsx`, `tabs.tsx`, `counting-number`)
```tsx
// app/layout.tsx (opcional: ritmo/reduced-motion globales)
import { AnimateUIProvider } from '@animate-ui/react/provider';
// <AnimateUIProvider tempo={0.9}>{children}</AnimateUIProvider>   // 'use client' en el wrapper

// components/settings.tsx
'use client';
import { Tabs } from '@animate-ui/react/primitives/radix-ui';           // mismo API que radix-ui
import { CountingNumber } from '@animate-ui/react/primitives/texts/counting-number';

export function Settings() {
  return (
    <Tabs.Root defaultValue="account">
      <Tabs.List aria-label="Ajustes">
        <Tabs.Trigger value="account">Cuenta</Tabs.Trigger>
        <Tabs.Trigger value="usage">Uso</Tabs.Trigger>
      </Tabs.List>
      <Tabs.Content value="account">…</Tabs.Content>
      <Tabs.Content value="usage">
        <CountingNumber number={12840} thousandSeparator="." inView />
      </Tabs.Content>
    </Tabs.Root>
  );
}
```
Probar con `prefers-reduced-motion` emulado en DevTools y con teclado (flechas) antes de dar por bueno.
