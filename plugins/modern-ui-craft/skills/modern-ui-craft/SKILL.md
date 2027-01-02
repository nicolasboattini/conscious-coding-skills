---
name: modern-ui-craft
description: Use when building, redesigning or reviewing any web UI, screen, dashboard, landing page or animation; when writing interface text (labels, buttons, error and empty states), modals, loading states or filters; when a result looks generic, AI-generated or "slop"; or when choosing an animation, canvas, 3D or programmatic video library (Motion, anime.js, Konva, Two.js, Lottie, Lume, Remotion, Manim, Motion Canvas, GIF export).
---

# Modern UI craft

La calidad sale de decisiones sobre el usuario y su tarea, no de efectos. Cada elemento, animación y dependencia tiene que responder "¿qué acción o comprensión mejora?". Si no hay respuesta, se saca.

## 1. Brief antes del código (5 líneas, escritas en la respuesta)

1. **Quién y dónde:** persona, dispositivo, distancia de lectura, luz, manos libres u ocupadas.
2. **Tarea principal:** una sola, en un verbo.
3. **Orden de urgencia:** qué se ve primero y por qué.
4. **Riesgo:** qué dato, si se lee mal, causa daño (alergia, monto, borrado).
5. **Marca:** la skill de branding de la empresa si existe (manda sobre todo lo de acá); si no, el sistema de diseño del repo.

## 2. Construir en este orden

1. **Contenido y orden:** la lista se ordena con una función de urgencia explícita (`sort` por: riesgo, luego vencidos, luego tiempo de espera, luego el resto), que se reaplica al cambiar un estado. El primero de la pantalla es el que hay que atender ahora. El identificador que la persona usa para actuar (mesa, cliente, código) es el texto más grande del ítem.
2. **Jerarquía con tipografía y espacio** antes que con color o cajas. Se tiene que entender en escala de grises. Radios por tamaño, escala de espaciado, alineación y sombras: [geometria-y-detalle.md](references/geometria-y-detalle.md).
3. **Color con significado:** neutros, un acento para la acción y estados semánticos (siempre con texto o ícono). Tema claro u oscuro según el ambiente del brief.
4. **El riesgo sube al primer lugar y se ve primero:** el ítem con riesgo encabeza la lista; el aviso va justo debajo de la cabecera, antes de los platos y las notas, como bloque pleno con ícono y palabra ("ALERGIA") en el color de advertencia del proyecto (amarillo con texto negro si no hay otro). Una nota cualquiera nunca lo supera en peso visual.
5. **Texto y comportamiento:** el texto dice una cosa una vez, con las palabras de la persona (botón con verbo y objeto, error con qué pasó y qué hacer, sin saludo ni frases de catálogo, un formato de fecha e importe). Un solo nivel de modal, sin salto de layout, fila entera clicable, filtros en la URL. Criterios, umbrales y excepciones: [texto-y-comportamiento.md](references/texto-y-comportamiento.md).
6. **Todos los estados:** vacío (solo después de cargar), cargando (un esqueleto con la forma final), error, sin conexión, deshabilitado, éxito, y deshacer para acciones de un toque.
7. **Movimiento solo para explicar un cambio** (entra, sale, se mueve, confirma): 150–250 ms, ease-out, `transform`/`opacity`, respetando `prefers-reduced-motion`.
8. **Pasada crítica, borrando:** mirar la pantalla como un crítico y quitar lo que nadie extrañaría (primero lo obvio; después, por cada resto: quién actúa sobre esto, si ya está en pantalla, si se repite igual en cada fila). Si la pantalla ya está sana, no se toca.
9. **Verificar mirando, en un navegador real:** una captura por separado en escritorio (1440 px), tableta (768 px) y celular (390 px), tomadas con la receta de [geometria-y-detalle.md](references/geometria-y-detalle.md#cómo-capturar), más recorrido con teclado y consola sin errores. Cada captura se revisa con los nueve puntos de [geometria-y-detalle.md](references/geometria-y-detalle.md#revisión-punto-por-punto-antes-de-decir-listo). Lo que falla se corrige y se vuelve a capturar. Haber leído el código no cuenta como verificación: sin capturas revisadas, no se informa como terminada.

## 2b. Acabado: que además impacte

Correcto pero sin carácter también es un resultado fallido. Una vez resueltos orden y riesgo, la pantalla lleva estas cinco cosas:

1. **Dirección visual en una frase**, tomada del mundo del usuario (comandera térmica, pizarra de bodegón, tablero de aeropuerto) y sostenida en toda la pantalla.
2. **Un elemento firma** ligado a la tarea, que no tendría otro producto (ej.: el tiempo de espera como reloj grande que cambia de peso y color al acercarse al límite).
3. **Tipografía con carácter:** una familia elegida para la dirección (con fallback local), cifras tabulares y una escala con contraste fuerte, de 3x o más entre el dato principal y el texto.
4. **Color de marca con superficie:** además del acento de acción, al menos una zona grande de color decidido (encabezado, columna activa o estado urgente).
5. **Coreografía de los cambios:** al avanzar un estado, el ítem viaja a su nuevo lugar (View Transitions o FLIP), la cifra se actualiza en el sitio y la acción confirma al tacto. La entrada inicial se anima una sola vez, escalonada.

El acabado suma decisiones, no adornos: el elemento firma es un dato de la tarea (un reloj, una cifra), nunca un efecto. Todo lo que no está en la dirección visual se borra en la pasada crítica del paso 8.

## 3. Señales de slop y su reemplazo

| Señal | En su lugar |
|---|---|
| Fila de tarjetas KPI iguales arriba de todo, aunque pidan KPIs | Una línea de texto en el encabezado, cada dato con su etiqueta y separados por espacio, sin puntos ni barras: `5 activos   2 en cocina   $200.100` |
| Degradados (sobre todo azul–violeta), glow, círculos o blobs decorativos | Superficie plana, contraste y espacio |
| Todo en cápsula, ícono con fondo de color en cada ítem, tarjeta dentro de tarjeta, sombra pesada | Radio por tamaño, ícono sin fondo, separar con espacio o línea fina, sombra suave de dos capas |
| Landing de plantilla (hero, tres tarjetas, banda de CTA), datos inventados o "Lorem ipsum" | Estructura según el uso del producto y datos verosímiles del dominio |
| Fondos aurora, rayos, partículas, cursores con brillo, texto con efecto, vidrio líquido de adorno (típico de los catálogos de componentes) | Nada de eso; si el producto lo pide, una sola pieza, con movimiento reducido respetado y contraste comprobado |
| Oscuro con acento vibrante por defecto | El tema que pide el ambiente de uso |
| Badge, franja de color, stepper o barra de pasos y botón repitiendo el estado | El estado una sola vez (encabezado de grupo o etiqueta); el botón nombra la acción siguiente |
| Barras de progreso sin medida real | El dato real (minutos transcurridos / límite) |
| Animación en loop (pulso "en vivo") | Quieto; animar solo lo que pide atención |
| Mayúsculas espaciadas, itálica chica, gris sobre gris | Texto legible, contraste AA |
| Botón "Cerrado" deshabilitado, ítems repetidos sin agrupar | Quitar lo que no se puede usar, sumar cantidades |
| Franja de color a la izquierda de tarjetas o filas, fondo de grilla, página crema con títulos serif y botón terracota, índigo o violeta por defecto | Espacio, peso y alineación separan las filas; color solo para estados; paleta elegida para el producto |
| Saludo ("Buen día, Ana"), texto chico sobre el título, palabras de catálogo ("sin esfuerzo", "todo en un solo lugar"), botones "Enviar" o "Aceptar", "Ups, algo salió mal" | Empezar por el dato ("5 llegadas hoy"), título simple, botón con verbo y objeto, error con qué pasó y qué hacer |
| Emoji o chispas como íconos, flechas en los botones, punto "en vivo" fijo, cifras, logos o testimonios inventados | Un set de íconos, punto solo sobre lo que está en vivo, datos reales o un marcador visible |
| Modal dentro de modal, toast para lo obvio, fade-in al hacer scroll, "Sin resultados" mientras carga, un "Ver" chico como único acceso | Una sola capa, aviso en el lugar, contenido visible, un esqueleto con la forma final, fila entera clicable |

## 4. Slop de código

- CSS antes que librería: transiciones, `@starting-style`, View Transitions. Librería solo si falta algo concreto (física, gestos, layout compartido, secuencias).
- `transition` con propiedades nombradas, nunca `all`.
- Datos al DOM con `textContent` o el escape del framework, no `innerHTML`.
- Elementos nativos (`button`, `dialog`, `details`) y `:focus-visible`.
- APIs verificadas contra la versión instalada en el proyecto, no de memoria.
- Componentes que se instalan desde un registry o CLI (shadcn, Animate UI, Magic UI, React Bits) bajan código remoto al proyecto: leer el JSON antes, probar con `--dry-run`, fijar la versión del CLI y revisar el `git diff`. Antes de copiar o redistribuir, mirar la licencia: varias llevan Commons Clause y no permiten empaquetarlas en una skill o plantilla.
- Cifras que cambian en pantalla (importes, tiempos): NumberFlow, no un contador de catálogo, que no formatea en es-AR.
- Antes de cerrar, buscar candidatos de slop en el código (`border-left`, `gradient`, `Sparkles`, `>Enviar<`, `toast`, `IntersectionObserver`, `transition: all`…): lista completa en [texto-y-comportamiento.md](references/texto-y-comportamiento.md#búsquedas-para-encontrar-candidatos-en-el-código). Cada hallazgo se mira en contexto; no es un veredicto.

## 5. Qué referencia leer

| Necesidad | Archivo |
|---|---|
| Esquinas, espaciado, alineación, decoración, contenido real y revisión final | [geometria-y-detalle.md](references/geometria-y-detalle.md) |
| Texto de interfaz, modales, carga, filas clicables, filtros, paletas y fuentes por defecto, números de tipografía y movimiento, cuándo no aplicar una regla, proceso de borrado | [texto-y-comportamiento.md](references/texto-y-comportamiento.md) |
| Animación DOM/React: Motion, anime.js, Shifty, TweenJS, ola | [animacion-dom.md](references/animacion-dom.md) |
| Canvas, SVG, 3D, Lottie, GIF: Konva, Two.js, Lume, lottie-web, gifenc | [canvas-vector-3d.md](references/canvas-vector-3d.md) |
| Video: Remotion, Manim, Motion Canvas | [video-programatico.md](references/video-programatico.md) |
| UI de chat y agentes de IA | [affectui.md](references/affectui.md) |
| Cifras que cambian, curvas de easing, vidrio líquido: NumberFlow, bezier-easing, liquid-glass-react | [efectos-numeros-easing.md](references/efectos-numeros-easing.md) |
| Reordenar o mover ítems arrastrando (colas, tableros): dnd-kit | [arrastrar-y-soltar.md](references/arrastrar-y-soltar.md) |
| Primitivas animadas para React (tabs, acordeón, switch, sidebar): Animate UI | [animate-ui.md](references/animate-ui.md) |
| Catálogos de efectos para landing: Magic UI, React Bits | [efectos-react-magicui-reactbits.md](references/efectos-react-magicui-reactbits.md) |

## 6. Skills que complementan

- `impeccable:impeccable`: auditar y pulir una interfaz existente.
- `taste-skill:design-taste-frontend` o `frontend-design:frontend-design`: dirección visual en landings y marketing.
- `ux-motion-laws:ux-motion-laws` (de este mismo marketplace): tiempos y leyes de UX en detalle.
- `dataviz`: cualquier gráfico o dashboard.
