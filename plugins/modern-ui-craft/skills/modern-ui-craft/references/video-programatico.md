# Video programático: Remotion, Manim, Motion Canvas

Basado en los repos remotion-dev/skills (v4.0.550), ManimCommunity/manim (0.22.1) y
motion-canvas/motion-canvas (3.17.2). Los ejemplos están contrastados con el código y la
documentación de esos repos; **no se ejecutaron**.

## Cuál usar

| Caso | Herramienta | Por qué |
|---|---|---|
| Demo de producto | Remotion | React/CSS, video y audio, captions, transiciones. Ver licencia |
| Showcase de UI (componentes reales) | Remotion | Reutiliza componentes React; adaptar animaciones CSS |
| Explicativo vectorial con voz en off | Motion Canvas | Animación secuencial con generadores y editor con audio |
| Matemática, fórmulas, gráficos | Manim | `MathTex`, ejes, transformaciones |
| Muchas variantes desde datos / SaaS | Remotion | Props, `<Player>`, render en servidor o Lambda |
| Sin presupuesto de licencia (más de 3 personas) | Motion Canvas o Manim | MIT |

## Licencias (revisar antes de elegir)

**Remotion**
- Lo único que dice el repo de skills (`remotion-license`): es gratis para personas y
  organizaciones con una plantilla **de hasta 3 personas**.
- Por encima de eso hace falta licencia de empresa (se habla de asientos "Creator",
  "Automators" y packs de 1.000 renders por mes, más opción Enterprise).
- **No está en el repo:** precios, texto completo de los términos, cómo se cuenta la
  plantilla (contratistas, grupo de empresas) ni excepciones de evaluación. Leer
  https://www.remotion.dev/docs/license y https://www.remotion.dev/docs/terms antes de usar.
- El repo de skills no trae archivo LICENSE.
- Render: quien necesita licencia pasa `--license-key=...`; quien califica gratis,
  `--license-key=free-license`. Para pruebas, `--is-production=false` (no se facturan).
  Ver https://www.remotion.dev/docs/telemetry.
- No comprar ni aceptar términos sin OK explícito del usuario.

**Manim Community:** MIT (doble copyright: `LICENSE` y `LICENSE.community`).

**Motion Canvas:** MIT. El paquete `@motion-canvas/ffmpeg` declara **GPLv3**.

## Remotion

Requisitos en Windows 11: Node.js y Git. La versión mínima de Node no figura en el repo de
skills. No hace falta instalar FFmpeg (`npx remotion ffmpeg`) ni un navegador (Remotion
descarga el suyo).

```powershell
winget install OpenJS.NodeJS.LTS   # winget IDs are not from the repos
npx create-video@latest --yes --blank --no-tailwind my-video
cd my-video
npx remotion studio                # live preview
npx remotion render Launch out/launch.mp4
```

```tsx
// src/Root.tsx
import {Composition, interpolate, useCurrentFrame, useVideoConfig} from 'remotion';

const Title = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const opacity = interpolate(frame, [0, 2 * fps], [0, 1], {extrapolateRight: 'clamp'});
  return <h1 style={{opacity, fontSize: 120}}>Hello World!</h1>;
};

export const RemotionRoot = () => (
  <Composition id="Launch" component={Title} durationInFrames={180} fps={30}
    width={1920} height={1080} />
);
```

Gotchas
- Las `transition`/`animation` de CSS y las clases de animación de Tailwind **no se
  renderizan**. Todo se anima con `useCurrentFrame()` + `interpolate()`.
- Pasar siempre el ID de composición a `render`; sin él abre un selector o falla en
  terminales no interactivas. Listar con `npx remotion compositions`.
- Agregar paquetes con `npx remotion add <pkg>` para que las versiones queden alineadas.
- Video y audio con `<Video>`/`<Audio>` de `@remotion/media`; assets en `public/` + `staticFile()`.
- Mapas y 3D (WebGL): `--gl=angle`, y a veces `--concurrency=1`.
- "Elements" instala código de terceros desde una URL: usar `--dry-run` y revisar.

## Manim (Community Edition)

Requisitos en Windows 11: Python >= 3.11 y `uv`. LaTeX (MiKTeX) solo para `Tex`/`MathTex`.
FFmpeg no es un requisito aparte (usa PyAV, dependencia `av`).

```powershell
winget install astral-sh.uv        # winget IDs are not from the repos
winget install MiKTeX.MiKTeX       # optional, for formulas
uv python install
uv init manimations
cd manimations
uv add manim
uv run manim checkhealth
uv run manim -pql example.py SquareToCircle
```

```python
# example.py
from manim import *


class SquareToCircle(Scene):
    def construct(self):
        circle = Circle()
        circle.set_fill(PINK, opacity=0.5)
        square = Square()

        self.play(Create(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```

Gotchas
- `manim` (Community) no es `3b1b/manim` (`manimgl`): no mezclar instrucciones ni código.
- Si `uv add manim` pide Microsoft Visual C++: instalar C++ Build Tools ("Desktop
  development with C++") y abrir una terminal nueva.
- Usar `uv run manim ...` si `manim` no se reconoce.
- Si `python` abre la Microsoft Store, desactivar los alias de ejecución de aplicaciones.
- `-ql` para iterar rápido, `-qh` para la versión final; `-s` genera solo el último cuadro.
- El README avisa de una refactorización grande en curso: fijar la versión.

## Motion Canvas

Requisitos en Windows 11: Node.js >= 16 (según la quickstart). FFmpeg lo trae el exportador.

```powershell
npm init @motion-canvas@latest     # pick TypeScript and the "Video (FFmpeg)" exporter
cd <project-path>
npm install
npm start                          # editor at http://localhost:9000/
```

```tsx
// src/scenes/example.tsx
import {makeScene2D, Circle} from '@motion-canvas/2d';
import {all, createRef} from '@motion-canvas/core';

export default makeScene2D(function* (view) {
  const circle = createRef<Circle>();
  view.add(<Circle ref={circle} x={-300} width={140} height={140} fill="#e13238" />);
  yield* all(
    circle().position.x(300, 1).to(-300, 1),
    circle().fill('#e6a700', 1).to('#e13238', 1),
  );
});
```

Gotchas
- Se renderiza desde el editor (botón `RENDER`, salida en `output/`); la quickstart no
  documenta un render por línea de comandos.
- Sin el exportador de video solo sale una secuencia de imágenes. Para agregarlo:
  `npm install --save @motion-canvas/ffmpeg` y sumar `ffmpeg()` a los plugins de `vite.config.ts`.
- Las escenas se importan con el sufijo `?scene`; las animaciones solo corren con `yield*`.
- El último release del CHANGELOG (3.17.2) es de diciembre de 2024: poco movimiento.
  Considerarlo antes de apostar un proyecto largo.
- En WSL2, no editar desde Windows archivos del proyecto: Vite no detecta los cambios.
