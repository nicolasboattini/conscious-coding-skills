# Geometría y detalle

Valores de partida. Si el proyecto o la marca ya definen tokens (radios, espaciado, sombras), mandan los del proyecto y se aplican las mismas reglas con esos valores.

## Esquinas

- **Un radio por tamaño de componente:** 4 px (chips, checkbox, etiquetas de estado), 8 px (botones, inputs), 12 px (tarjetas), 16–24 px (paneles, modales, hojas). Cada tipo de componente usa siempre el mismo radio en toda la app.
- **Capa interna = radio externo − padding entre ambas**, con mínimo de 4 px (`max(externo − padding, 4)`). Una imagen dentro de una tarjeta de 12 px con 8 px de padding lleva 4 px.
- **Cápsula (`9999px`) solo** para avatares, toggles y etiquetas cortas de filtro. Botones y badges de estado toman el radio de su tamaño, no cápsula por defecto.

## Espaciado

- **Escala:** 4, 8, 12, 16, 24, 32, 48 px (o su equivalente en `rem`). Un valor fuera de la escala tiene un motivo escrito.
- **Dentro de un grupo, menos que entre grupos:** al menos la mitad (8 px entre líneas de un ítem, 24 px entre ítems).
- **Padding de tarjeta:** mínimo 16 px (12 px en densidad alta). El texto nunca toca el borde.
- **El espacio en blanco tiene función:** separa grupos o da foco a un punto. Vacío entre elementos sin relación, o tarjetas estiradas con la mitad vacía, se resuelve agrupando o bajando el alto.

## Alineación

- **Una grilla:** títulos, cuerpo, íconos y botones comparten bordes. Las tarjetas de una fila tienen el mismo alto (`display: grid` con `align-items: stretch`), sin columnas escalonadas ni huecos debajo de las más cortas. Cabeceras, divisores y botones quedan a la misma altura aunque el contenido varíe (alto mínimo en la cabecera, acciones al pie con `margin-top: auto`).
- **Íconos:** una familia, un grosor de trazo y un tamaño por contexto (16 px junto a texto de 14, 20 px junto a 16–18, 24 px solo en navegación), centrados con la línea de texto.
- **Niveles de menú:** cada nivel con sangría de 12–16 px y menor peso o tamaño; el color solo no los distingue.
- **Tarjetas según el peso de su contenido:** lo importante ocupa más columnas o filas. Una grilla de tarjetas idénticas para contenidos de distinto peso aplana la jerarquía.

## Jerarquía tipográfica

- **Un punto focal por área:** el dato o la acción principal. Todo lo demás se subordina a él.
- **Un solo nivel en negrita por bloque** (el título o el dato clave); el cuerpo va en regular.
- **Texto secundario:** menor tamaño o peso, con contraste de al menos 4.5:1. Más tenue que eso ya no se lee.
- **Cifras clave:** grandes, con `font-variant-numeric: tabular-nums` y alineadas por la coma decimal en columnas.

## Decoración

- **Íconos sin fondo de color.** Un contenedor tintado solo para el ícono principal de un estado vacío o de un hito.
- **Una capa de contenedor por contenido:** dentro de una tarjeta se separa con espacio o una línea fina, no con otra tarjeta con borde.
- **Sombras suaves, de dos capas y baja opacidad:** `0 1px 2px rgb(0 0 0 / .06), 0 4px 12px rgb(0 0 0 / .08)`. Un nivel de elevación por superficie; con borde, sin sombra.
- **Sin degradado azul–violeta ni glow por defecto.** Si la marca pide degradado, un solo uso y con los colores de la marca.

## Contenido real

- Datos de ejemplo verosímiles del dominio: nombres, importes y horarios con el formato local; sin "Lorem ipsum" ni cifras redondas.
- La pantalla muestra solo datos y acciones que el producto tiene. Si hay que simular algo, se rotula como demo.

## Estructura según el uso

- La estructura de la página sale del uso del producto: una consola de trabajo, un menú para el cliente y una landing no comparten esqueleto.
- Evitar la plantilla de landing (hero, tres tarjetas, banda de CTA). Si hay una landing, el orden de secciones sale del recorrido de la persona hasta su decisión.

## Cómo capturar

1. Servir la carpeta de la pantalla en local: `python -m http.server 8765 --bind 127.0.0.1` (en segundo plano; se apaga al terminar).
2. Con el navegador automatizado (Playwright), por cada tamaño: redimensionar, abrir `http://127.0.0.1:8765/<archivo>.html` y capturar. Tamaños: 1440×900, 768×1024, 390×844.
3. En el celular, comprobar que no hay desborde horizontal: `document.documentElement.scrollWidth <= innerWidth`.
4. No usar `msedge --headless --window-size` por debajo de unos 500 px de ancho: recorta la página y da falsos desbordes.
5. Si la captura se toma en pleno movimiento de entrada, repetirla con `prefers-reduced-motion` activado.

## Revisión punto por punto (antes de decir "listo")

1. **Esquinas:** radios por tamaño, internos calculados, cápsulas solo donde corresponde.
2. **Espaciado:** valores de la escala, grupos más compactos que sus separaciones, padding de tarjeta.
3. **Alineación:** bordes comunes, cabeceras y acciones a la misma altura entre tarjetas.
4. **Puntos focales:** un foco por área y un solo nivel de negrita.
5. **Decoración:** sin degradados ni glow, sin fondos en íconos, sin tarjetas anidadas, sombras suaves.
6. **Densidad:** ni espacio muerto ni apiñamiento; el texto secundario se lee.
7. **Color:** significado y contraste; ningún estado depende solo del color.
8. **Adaptación:** escritorio, tableta y celular, cada uno visto por separado.
9. **Identidad:** marca, tipografía y estilo de interacción coherentes en toda la pantalla.
