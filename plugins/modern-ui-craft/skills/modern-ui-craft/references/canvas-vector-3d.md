# Canvas, vector y 3D en la web: referencia para UI moderna (React/Next)

Fuentes: repos clonados el 2026-12-14 (ver cada sección). Verificado contra el código fuente, no solo contra el README.

## 1. Tabla de decisión

| Necesidad | Usar | No usar |
|---|---|---|
| Texto, botones, formularios, layout, navegación | HTML + CSS (Tailwind, CSS modules) | Cualquier librería de esta lista |
| Iconos, ilustraciones estáticas, gráficos simples, animación de transform/opacity | SVG inline o componente SVG; CSS/`transition` para animar | Canvas (pierde DOM, accesibilidad y selección) |
| Editor, whiteboard, diagrama, anotaciones sobre imagen, muchos objetos arrastrables | **Konva** (canvas 2D con escena y eventos por nodo) | Konva para formularios o texto de página (usar DOM) |
| Gráficos generativos 2D que deben correr en SVG, canvas o WebGL con la misma API | **Two.js** | Two.js si solo necesitás SVG estático (usar SVG directo) |
| Reproducir una animación exportada de After Effects (Bodymovin JSON) | **lottie-web** (renderer svg por defecto accesible) | Lottie para UI con estado complejo o interacción de app: usar CSS/JS |
| Escena 3D declarativa con elementos HTML (CSS3D o WebGL) | **Lume** (alpha, evaluar riesgo) | Lume para 3D de producción pesado o equipos sin tolerancia a alpha: evaluar Three.js por fuera de estos repos |
| Exportar GIF desde frames o canvas, en navegador o Node | **gifenc** | gifenc para fotos o video (sin dithering, cuantizador simple) |

Regla general: si el contenido debe ser leído, seleccionado, indexado o navegado con teclado, usá DOM (HTML/SVG). Canvas solo cuando la cantidad de objetos o el redibujado lo exige.

---

## 2. Konva (konvajs/konva)

- **Qué es:** framework de escena 2D sobre `<canvas>`. Cada forma es un nodo con eventos, drag, transformaciones, caché y exportación. Incluye `Transformer` para redimensionar/rotar.
- **Cuándo usar:** editores de diseño, whiteboards, diagramas, mapas, herramientas de anotación con cientos de objetos interactivos.
- **Cuándo NO:** UI de página, formularios, contenido textual extenso, o si la interacción es solo hover/click sobre pocos elementos (usar DOM/SVG).
- **Instalar:** `npm install konva`
- **Versión:** 10.14.0 (commit 2026-12-09). Mantenimiento activo.
- **Licencia:** MIT.

```tsx
'use client';
import { useEffect, useRef } from 'react';
import Konva from 'konva';

export function Lienzo() {
  const ref = useRef<HTMLDivElement>(null);
  useEffect(() => {
    const stage = new Konva.Stage({ container: ref.current!, width: 600, height: 400 });
    const layer = new Konva.Layer();
    layer.add(new Konva.Rect({ x: 50, y: 50, width: 120, height: 80, fill: '#00a8e8', draggable: true }));
    stage.add(layer);
    return () => stage.destroy(); // libera canvas, listeners y nodos
  }, []);
  return <div ref={ref} role="img" aria-label="Lienzo interactivo" />;
}
```

Gotchas:
- **SSR:** `container` requiere DOM. En Next usá `'use client'` y crear el Stage solo en `useEffect`, o `next/dynamic` con `ssr: false`. En Node sin navegador, omití `container` y cargá un backend (`konva/canvas-backend`, `konva/skia-backend` o `konva/napi-backend`), que exige instalar `canvas`, `skia-canvas` o `@napi-rs/canvas`.
- **Cleanup:** en React StrictMode el efecto se monta dos veces. Siempre `stage.destroy()` en el cleanup. Un Stage no destruido deja listeners y canvas vivos.
- **Accesibilidad:** el contenido es un `<canvas>` sin nodos DOM. Dar `role`/`aria-label` al contenedor y ofrecer una alternativa textual o lista accesible fuera del canvas para la navegación por teclado.
- **Rendimiento:** usá `layer.batchDraw()` en animaciones (no `draw()` por frame). Para muchos nodos sin interacción, `new Konva.Layer({ listening: false })`; `Konva.FastLayer` está **deprecado** según el código. Para nodos complejos y estáticos, `node.cache()`.
- **Animación:** `new Konva.Animation(frame => {...}, layer).start()` (frame trae `timeDiff`), o `new Konva.Tween({ node, x: 100, duration: 1, easing: Konva.Easings.EaseInOut }).play()`. Llamá `stop()`/`destroy()` al desmontar.
- **Retina:** pasá `pixelRatio` si el canvas se ve borroso en pantallas de alta densidad.
- **Eventos:** `node.on('click', e => ...)` y `layer.on('click', '.nombre', fn)` (delegación por selector).
- **Bundle:** `import Konva from 'konva'` trae todo. Para bundle mínimo: `import Konva from 'konva/lib/Core'` y luego `import { Rect } from 'konva/lib/shapes/Rect'`.
- **Web Worker:** dibuja en `OffscreenCanvas` sin configuración; exportá con `toBlob()` (`toDataURL()` no está disponible ahí).
- **Integraciones:** `react-konva` (Vue, Svelte, Angular tienen paquetes propios) es un paquete aparte, no está en este repo.
- **Cambios 10.12 a 10.14:** el draw de capas tras redimensionar pasa a microtask; `dragend` se dispara antes de `destroy` al eliminar un nodo arrastrado. Revisar handlers de drag tras actualizar.

---

## 3. Two.js (jonobr1/two.js)

- **Qué es:** API de dibujo 2D agnóstica del renderer: el mismo código corre en SVG, Canvas 2D o WebGL (`Two.Types.svg | canvas | webgl`).
- **Cuándo usar:** gráficos generativos, motion graphics 2D, visualizaciones que querés portar entre renderers, o importar SVG saneado con `two.load()`.
- **Cuándo NO:** UI interactiva con muchos eventos y accesibilidad (usar DOM/SVG); si solo necesitás SVG estático, SVG directo es más simple.
- **Instalar:** `npm install two.js`
- **Versión:** v0.8.26 (commit 2026-12-11). Mantenimiento activo. Licencia MIT.
- **Fuente:** `src/two.js` (clase `export default class Two`).

```js
import Two from 'two.js';

const two = new Two({ fitted: true, type: Two.Types.svg, autostart: true })
  .appendTo(container);
const rect = two.makeRectangle(two.width / 2, two.height / 2, 50, 50);
two.bind('update', () => { rect.rotation += 0.001; });

// Cleanup (React useEffect, unmount):
// two.dispose();
```

Gotchas:
- **SSR:** `new Two()` y `appendTo` tocan el DOM. Cargar solo en cliente. Para server (PNG/frames), el README indica `canvas` de Node y `Two.Utils.polyfill(canvas, Image)`.
- **Cleanup:** `two.dispose()` es la vía actual: pausa, quita de `Two.Instances`, libera recursos y el elemento DOM. El patrón `unbind`/`pause`/`removeChild` del README es el viejo. Las llamadas repetidas a `dispose()` no hacen nada.
- **Bundle:** el import principal trae todos los módulos. El README dice explícitamente que **no hay tree shaking**. Para reducir peso, importá módulos concretos (`two.js/src/vector`) o compilá un build propio con `utils/build.js`. `build/two.min.js` pesa unos 210 KB sin gzip.
- **Seguridad SVG:** `two.load()` sanea el SVG (quita estilos y contenido activo). `two.interpret()` acepta nodos DOM confiables **sin sanear**: nunca pasarle SVG de usuario.
- **Accesibilidad:** el renderer SVG produce DOM; el canvas y WebGL no. Ver la regla general de la sección 1.
- **Performance:** `autostart` usa `requestAnimationFrame`; pausá cuando la pestaña o el componente no está visible.

---

## 4. Lume (lume/lume)

- **Qué es:** toolkit de elementos HTML personalizados para escenas 2D o 3D (CSS3D o WebGL), construido sobre `@lume/element` y Solid.js. Los elementos son `<lume-scene>`, `<lume-box>`, `<lume-element3d>`, `<lume-camera-rig>`, etc.
- **Cuándo usar:** prototipos o experiencias 3D declarativas en HTML, con elementos DOM que pueden tener eventos y CSS.
- **Cuándo NO:** producción con mucha geometría, rendimiento crítico o equipos que no toleran cambios de API. Versión **alpha**, último commit 2025-10-13 (más de un año antes de la fecha de referencia).
- **Instalar:** `npm install lume`
- **Versión:** 0.3.0-alpha.46. Licencia MIT.

```jsx
import { defineElements } from 'lume'; // registra los elementos (ver gotcha de autoDefine)

defineElements();

export function Cubo() {
  return (
    <lume-scene webgl style={{ width: 400, height: 400 }}>
      <lume-box size="100 100 100" />
    </lume-scene>
  );
}
```

Gotchas:
- **Registro de elementos:** en `src/LumeConfig.ts`, `autoDefineElements` vale `true` por defecto. Eso significa que los elementos se registran al importar el paquete. Solo importarlo en el cliente (en Next, `ssr: false`).
- **SSR:** los custom elements y Solid necesitan `window`/`document`. Renderizar solo en cliente.
- **React:** los ejemplos del repo (`examples/react*`) usan **React 17** y `.react-jsx.d.ts` para tipar JSX. Verificar con tu versión de React antes de adoptarlo, porque no hay ejemplo con React 18/19.
- **Tamaño:** el elemento `<lume-scene>` necesita tamaño explícito (la línea del `style` del ejemplo es una suposición no verificada en el repo; confirmar en la documentación).
- **Alpha:** los nombres de atributos y elementos pueden cambiar entre `alpha.N`. Fijar versión exacta.
- **Dependencias:** trae `solid-js`, `@lume/element`, `@lume/autolayout` y otras; el peso total es mayor que el de Konva o gifenc.

---

## 5. lottie-web (airbnb/lottie-web)

- **Qué es:** reproductor de animaciones exportadas desde After Effects con Bodymovin (JSON). Renderiza en `svg`, `canvas` o `html`.
- **Cuándo usar:** animaciones de marca, loaders, ilustraciones animadas diseñadas por un diseñador en AE.
- **Cuándo NO:** UI que cambia con estado de la app (usar CSS/JS); animaciones simples que podrían hacerse con CSS; si no tenés un JSON de AE.
- **Instalar:** `npm install lottie-web`
- **Versión:** 5.13.0. **Último commit 2024-11-19**: el mantenimiento es bajo. Evaluar antes de adoptar. Licencia MIT.

```tsx
'use client';
import { useEffect, useRef } from 'react';
import lottie from 'lottie-web';

export function Loader({ data }: { data: object }) {
  const ref = useRef<HTMLDivElement>(null);
  useEffect(() => {
    const anim = lottie.loadAnimation({
      container: ref.current!,
      renderer: 'svg',
      loop: true,
      autoplay: true,
      animationData: data,
      rendererSettings: { title: 'Cargando', description: 'Animación de carga' },
    });
    return () => anim.destroy();
  }, [data]);
  return <div ref={ref} />;
}
```

Gotchas:
- **Cleanup:** `anim.destroy()` al desmontar. `lottie.destroy()` destruye todas las animaciones y no conviene en componentes.
- **Repeaters:** si cargás el mismo `animationData` varias veces con repeaters, clonalo en profundidad antes (issues #1159 y #2151 del README).
- **Accesibilidad:** el renderer `svg` acepta `title` y `description` (quedan en `aria-labelledby`) y `focusable`. Canvas no tiene DOM accesible: elegir `svg` salvo que el rendimiento lo exija.
- **Eventos:** `anim.addEventListener('complete', fn)` devuelve una función para desuscribirse.
- **SSR:** el changelog indica que el build evita ejecutar lottie en SSR, pero en Next cargalo en cliente (`next/dynamic` con `ssr: false`) si hay dudas.
- **Performance:** con muchas capas o `canvas`, el costo sube. `renderer: 'canvas'` puede ser más rápido en escenas grandes; medirlo.
- **Bundle:** `build/player/lottie.min.js` pesa unos 305 KB sin gzip. Usar la build `esm` si el bundler lo soporta.
- **Tipos:** `index.d.ts` declara `AnimationItem`, eventos y configuraciones de renderer.

---

## 6. gifenc (mattdesl/gifenc)

- **Qué es:** encoder GIF puro en JS (browser y Node, ESM y CJS). Incluye cuantizador (`quantize`), mapeo a paleta (`applyPalette`) y el encoder (`GIFEncoder`).
- **Cuándo usar:** exportar GIF de animaciones de canvas, capturas de UI o gráficos vectoriales con pocos colores.
- **Cuándo NO:** fotos o video (sin dithering, cuantizador básico); si necesitás calidad perceptual, usar herramientas nativas o ffmpeg fuera del navegador.
- **Instalar:** `npm install gifenc`
- **Versión:** 1.0.3. **Último commit 2024-09-19**. El README lo marca como *experimental*. Licencia MIT.

```js
import { GIFEncoder, quantize, applyPalette } from 'gifenc';

// rgba: Uint8ClampedArray de ctx.getImageData(...).data
const gif = GIFEncoder();
const palette = quantize(rgba, 256);          // rgb565 por defecto
const index = applyPalette(rgba, palette);
gif.writeFrame(index, width, height, { palette, delay: 100 }); // palette obligatoria en el primer frame
gif.finish();
const bytes = gif.bytes();                     // Uint8Array listo para Blob
```

Gotchas:
- **Bloqueo del hilo:** la codificación corre en el hilo principal. El README sugiere workers para varios frames. Para exportaciones largas, mover a un Web Worker.
- **Primer frame:** siempre pasar `palette`. Los frames siguientes la pueden omitir y usan la global.
- **Transparencia:** `quantize(..., { format: 'rgba4444', oneBitAlpha: true })` para transparencia de 1 bit; el formato por defecto no tiene alpha.
- **Memoria:** `bytes()` copia; `bytesView()` no copia (usarlo con cuidado).
- **Descarga:** `new Blob([bytes], { type: 'image/gif' })` y `URL.createObjectURL`. Revocar la URL al terminar.
- **Tamaño:** el README indica unos 9 KB antes de gzip.

---

## 7. Reglas transversales

- **SSR en Next:** toda librería que toque `window`/`document`/canvas va en un componente `'use client'`, con la instancia creada en `useEffect`. Si la importación de módulo ya falla en server, usar `next/dynamic(() => import(...), { ssr: false })`.
- **Cleanup:** cada instancia creada en `useEffect` se destruye en su cleanup: `stage.destroy()` (Konva), `two.dispose()` (Two.js), `anim.destroy()` (lottie), `stop()` de animaciones de Konva. React StrictMode monta dos veces: si no hacés cleanup, verás duplicados.
- **Accesibilidad:** un canvas no tiene contenido accesible. Darle `role="img"` con `aria-label` si transmite información; ofrecer la misma información en texto o lista. Respetar `prefers-reduced-motion` (pausar animaciones de lottie, Konva o Two.js).
- **Rendimiento:** en canvas, redibujar solo lo que cambió (`batchDraw`, capas separadas, `listening: false` en capas de fondo). Pausar cuando no está visible (`IntersectionObserver`). Medir con DevTools Performance antes de optimizar.
- **Bundle:** importar módulos concretos cuando la librería lo permite (Konva: `konva/lib/Core`); en Two.js no hay tree shaking, medir el peso real de la build.
- **Versionado:** Lume está en alpha y lottie-web/gifenc tienen meses sin commits. Fijar versión exacta en `package.json` y revisar el changelog antes de actualizar.
- **Licencias:** las cinco son MIT en su `package.json`. Verificar la licencia del archivo LICENSE antes de redistribuir.

## 8. Checklist rápido antes de elegir

1. ¿El contenido necesita DOM (texto, SEO, teclado, selección)? Si sí, no uses canvas.
2. ¿Cuántos objetos interactivos hay? Pocos: SVG. Muchos y con drag/transform: Konva.
3. ¿El contenido viene de After Effects? Lottie.
4. ¿Hay que exportar a GIF? gifenc.
5. ¿Es 3D declarativo y tolerás alpha? Lume. Si no, evaluar una alternativa fuera de estos repos.
