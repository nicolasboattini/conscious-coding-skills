# Texto, comportamiento y señales de IA

Valores de partida para sacar lo que hace que una interfaz parezca generada. Si una regla choca con la marca o el sistema de diseño del proyecto, manda la marca y se avisa en el informe.

**El síntoma no es un estilo: es la suma de valores por defecto sin una sola decisión detrás.** Para cada elemento: ¿lo eligió alguien para esta tarea o salió solo? Al borrar un adorno, no poner otra moda en su lugar (vidrio, grano, neón, bento): se deja el espacio.

## 1. Texto

- **Cada cosa una vez.** Una etiqueta clara no lleva texto de ayuda. La explicación secundaria va en tooltip; el subtexto queda para un error o para algo de costo, límite o que no se puede deshacer. Prueba: leer el formulario en voz alta sin el texto gris; si no falta nada, sobraba.
- **Nombres simples, de la persona.** "Archivos", no "Tus archivos, por fin libres". Nada de nombres internos ni enums en pantalla (`PENDING_REVIEW`): un mapa de etiquetas tipado. Un término por concepto (no mezclar Clientes, Cuentas y Usuarios). Títulos de sección y de tarjeta de hasta 5 palabras, sin punto final.
- **El botón nombra la acción:** verbo y objeto ("Enviar invitación", "Cobrar con otra tarjeta"). Nunca solos: Enviar, Aceptar, Confirmar, OK, Guardar, Continuar. Cancelar y Cerrar se salvan. Un botón de solo ícono lleva `aria-label`.
- **Errores:** qué pasó y qué hacer ("La tarjeta venció en noviembre. Cobrá con otra."), marcando el campo culpable. Sin "Ups" ni "Algo salió mal".
- **Sin saludo:** se empieza por lo que importa ("5 llegadas hoy"). Sin texto chico sobre el titular (eyebrow). Sin signos de exclamación.
- **Caracteres:** sin §, ¶, raya larga (—), comillas curvas sueltas ni puntos suspensivos de adorno. Se escribe como se tipea.
- **Datos de una línea:** no se separan con `·` ni `|`; cada dato va en su columna o con espacio, y el que se compara (precio, importe) al borde derecho.
- **Un formato:** la misma fecha, hora e importe en toda la app (es-AR: `4 ene 2027`, `$1.250,00`). Sin inventar precisión (`$1,4 k` no pasa a `$1.400,00`). Las variaciones llevan referencia (`+12 % vs mes anterior`); si antes era 0, `+4 (nuevo)`, no `+100 %`. Solo se numeran pasos reales, no una lista de ventajas.
- **Nada inventado:** ni "9.949+ clientes felices", ni logos, ni testimonios, ni insignias de auditorías que no existen. Se muestra el producto real. Si falta un dato real, marcador visible y se pide; nunca un número verosímil.
- **Palabras de catálogo, fuera:** sin esfuerzo, sin fisuras, potencia, desbloquea, eleva, de vanguardia, revolucionario, todo en un solo lugar, experiencia integral; en inglés: seamless, effortless, unlock, supercharge, elevate, cutting-edge, game-changing, leverage. Tampoco "no es solo X, es Y", contrastes de aforismo al cierre de cada sección, tríadas forzadas, ni reaseguros bajo el botón ("sin tarjeta", "cancelá cuando quieras") si no son ciertos y decisivos.
- **Estado vacío:** solo después de terminar de cargar; dice qué va a obtener la persona y ofrece la acción, si puede agregar el dato. Una sección que no aplica se oculta, no dice "N/A".

## 2. Color, símbolos y fuentes

- **Color solo con significado** (rojo = vencido). Ningún estado depende solo del color.
- **Sin franja de color a la izquierda** de tarjetas o filas (un borde lateral de 2 px o más con color es la señal); sin grilla de fondo, salvo en un canvas, mapa o gráfico.
- **Paletas por defecto:** el índigo, violeta o azul de Tailwind (`#6366f1`, `#8b5cf6`, `#a855f7`, `#3b82f6`), y la segunda ola: página crema, títulos serif y botón terracota, o el verde esmeralda que se usa para escapar del violeta. Un neutro con leve tinte del producto, un acento en pocas zonas (menos del 5 % de la pantalla) y el resto, decisión.
- **Un solo set de íconos.** Emoji no son íconos (se ven distinto en cada equipo); nunca el ícono de chispas; sin flechas en botones (sí el chevron al final de una fila que abre algo y ↗ en un enlace externo).
- **Logos:** de una integración o marca, su logo real (del set de íconos o el archivo oficial, con nombre accesible), nunca dibujado de memoria ni solo el nombre.
- **Fotos reales:** no se dibuja una foto con SVG o CSS. Si falta, un marcador del tamaño final.
- **Punto "en vivo"** solo sobre lo que ocurre ahora (una llamada a la que se puede entrar, no una reunión del lunes). Tres filas con el mismo punto es slop.
- **Badge:** solo la excepción. Si la mitad o más de las filas llevan el mismo texto, ese texto se borra: el estado normal es el silencio.
- **Fuente por defecto sin decidir:** Inter, Geist, Roboto, Open Sans, Poppins, Space Grotesk; y, como moda nueva, Instrument Serif, Fraunces o Playfair. Valen si son las de la marca o si hay una razón escrita.

## 3. Números de tipografía, borde y movimiento

Lo que ya está en [geometria-y-detalle.md](geometria-y-detalle.md) no se repite acá.

- **Tamaños de fuente por pantalla:** 3 a 5 (de 7 para arriba, grave). **Pesos:** 400 y 500, 600 como máximo; 800–900 solo en un logotipo. Seleccionar no cambia el peso (mueve el layout).
- **Tracking** en 0 por debajo de 16 px; negativo solo desde 40 px. Títulos con `text-wrap: balance`, cuerpo con `pretty`, 16 px con interlineado 1,5–1,65 y líneas de 45–75 caracteres. Mínimos: 12 px cuerpo, 11 px funcional.
- **Espacio sobre un título** al menos el doble que debajo (el título pertenece a lo que introduce).
- **Un solo tratamiento de borde:** línea fina (texto al 6–10 % de opacidad) **o** sombra suave, no las dos en la misma tarjeta. Las filas de una tabla no llevan borde exterior ni tarjeta.
- **Movimiento:** una sola curva sin rebote (`cubic-bezier(0.22, 1, 0.36, 1)` o ease-out). Hover y presionar 120–180 ms, menús 160–220 ms, entradas 300–500 ms, escalonado de 40–60 ms con un máximo de 6 ítems. Presionar: `scale(0.97)`. Solo `transform`, `opacity` y color. Sin conteo animado de cifras al cargar ni `hover:scale` en tarjetas.
- **Gráficos:** un dato es una cifra; 2 a 5 valores, barras horizontales; más de 7 categorías, tabla; partes de un todo, barra apilada (torta solo con 5 porciones o menos y una que domina). Con menos de 4 puntos no va una línea. Sin título que nombre el tipo ("Gráfico de barras de…"), sin "pasá el mouse", sin marco, 3D ni sombra. Series nombradas al final de su línea (leyenda solo con más de 4). Un acento por gráfico y el resto en neutros. Un gráfico principal de al menos dos tercios del ancho; lo demás, de otra naturaleza.

## 4. Comportamiento

- **Un solo nivel de modal.** Crear un evento no abre "Agregar invitados" que abre "Crear grupo" que abre "¿Descartar?": se resuelve dentro del primero (un campo con sugerencias, un paso más del mismo diálogo). La acción riesgosa se revierte con Deshacer, no con "¿Seguro?".
- **Sin salto de layout.** Se reserva el tamaño final de imágenes, fuentes y lo que carga tarde (si puede no llegar, no se reserva). Hover, seleccionado y "Guardando…" no cambian borde ni ancho.
- **Carga:** un solo esqueleto con la forma final, solo si tarda más de unos 200 ms. Los datos arrancan en `null`, no en `[]`: así nunca aparece "Sin mensajes" mientras carga. Cuatro estados separados (cargando, error, vacío, listo); un error jamás se muestra como vacío.
- **Fila clicable entera:** enlace estirado (`a::after { inset: 0 }`, con los botones internos por encima), chevron al final, resaltado al pasar el mouse y una pista visible antes del hover. Un "Ver" chico no es el único acceso.
- **Toast** solo si el resultado no se ve, es reversible (con Deshacer) o falló. Nada para un interruptor que ya se movió. Un error que la persona debe resolver va en el lugar, no en un toast; si guardar falla, el control vuelve atrás y lo dice.
- **Sin fade al hacer scroll.** El contenido es visible sin JavaScript (`opacity: 0` solo bajo `.js` o con `@starting-style`). Una sola entrada al cargar.
- **Barra de desplazamiento:** `scrollbar-gutter: stable; scrollbar-width: thin; scrollbar-color: …`, sin mezclarla con `::-webkit-scrollbar`, y `color-scheme: dark` en páginas oscuras. No empuja el contenido.
- **Filtros, pestañas y orden en la URL** (sin datos privados): recargar o compartir muestra lo mismo y "Atrás" funciona.
- **Cada control según su semántica:** encendido que se aplica al instante, interruptor; encendido que se guarda con el formulario, checkbox; 2 a 4 opciones, radio o segmentado; muchas, select. Una misma función usa siempre el mismo componente.
- **Un botón primario por pantalla.** Los controles van junto a lo que cambian, no en una caja de "Acciones rápidas". Las destructivas de rutina quedan neutras hasta confirmar (una columna de "Eliminar" en rojo parece una columna de errores).
- **Tablas:** una columna absorbe el sobrante; nombre, fecha, importe y estado nunca parten la línea (se ensancha o se trunca). Filas del mismo alto, de 36 a 44 px. Un valor editable se muestra como texto y el borde aparece al pasar o enfocar.
- **Listas largas:** resumen y tope de unas 10 filas con un "Mostrar más" que funcione.
- **Una sola app:** mismo ancho de página, títulos, botones y formato de hora en todas las pantallas.
- **Táctil y teclado:** objetivo de 44 px (24 como mínimo en escritorio denso), campos de 16 px en celular para que iOS no haga zoom, `:hover` solo dentro de `@media (hover: hover)`, foco visible, etiqueta siempre visible (no solo el placeholder), sin saltar niveles de título.
- **Carga cognitiva:** hasta 4 o 5 opciones visibles por grupo; un primario y uno o dos secundarios.

## 5. Cuándo no aplicar una regla

- Franja de color: sí cuando es la clave real de un calendario o una leyenda. `blockquote` y el indicador de la pestaña activa se salvan.
- Flechas: chevron de fila navegable y ↗ de enlace externo. Emoji: dentro de contenido escrito por los usuarios.
- Degradado: el de la marca real (logo, portada aprobada). Grilla: si el producto es espacial (canvas, mapa, plano).
- Badge: cuando esa es la clave que la gente escanea todo el día (un estado de cola).
- Ilustración: bien en un estado vacío; el problema es la que reemplaza una foto.
- Mayúsculas y tracking: si la marca lo define (manda la marca), y los encabezados de columna solo si el sistema lo pide.
- Reglas más estrictas en una app que en una landing. Una pantalla ya sana no se toca por cambiar.

## 6. Proceso

1. **Antes de diseñar:** mirar 3 apps reales que resuelvan lo mismo y copiar en lo que coinciden (el total justo sobre el botón de pagar, la fila con nombre, una línea gris, importe y chevron).
2. **Orden:** datos y estados falsos, texto, decoración, color, consistencia, interacción.
3. **Dos pasadas:** la primera quita lo obvio (saludo, tarjetas de números, filtros que nadie pidió, metadatos). En la segunda, por cada resto: ¿quién actúa sobre esto acá?, ¿ya está en pantalla?, ¿es idéntico en cada fila?, ¿alguien lo extrañaría en una semana?
4. **Pruebas:** leer la pantalla en voz alta; cambiar el logo por el de la competencia (si sigue sirviendo, no dice nada de este producto); entrecerrar los ojos (los grupos se ven por espacio y hay un solo primario).
5. **Nunca se borra:** enlaces y botones (se renombran), `aria-label` y `alt`, foco, errores y recuperación, avisos irreversibles, texto legal, handlers ni analítica. Un dato afirmado que no se puede verificar no se cambia: se lista como pendiente. Un estilo que define el sistema de diseño es la marca.
6. **Pantalla sana:** si no hay nada que quitar, no se toca; se devuelven hasta 3 refinamientos.
7. **Informe:** corregido (por regla), conservado a propósito (con motivo) y sin verificar.

### Búsquedas para encontrar candidatos en el código

`border-left` · `border-l-` · `gradient` · `blur-3xl` · `Sparkles` · `animate-ping` · `text-transform: uppercase` · `tracking-wide` · `.join(' · ')` · `padStart(2` · `>Enviar<` · `>Aceptar<` · `>Submit<` · `Oops` · `Algo salió mal` · `toast` · `whileInView` · `IntersectionObserver` · `data-aos` · `fade-in` · `hover:scale` · `transition: all` · `:hover` fuera de `@media (hover: hover)`. Un resultado es un candidato, no un veredicto: se mira en contexto y se aplica la sección 5.

## Fuentes

Ideas reescritas de la serie "How to unslop your UI" (@gkurttech) y de los repositorios `una/unslop-ui`, `initeshjain/unslop-ui`, `felipebasurto/unslop-ui`, `gwevans/skills`, `andreasviner/unslop-your-ui-skill` (MIT), `pbakaus/impeccable` (Apache-2.0), `Nutlope/hallmark` (MIT), `erkamyaman/unslop-anything` (MIT), `shivam-eth/ai-slop-detector` (MIT), `febbhav/signs-of-ai-design` (CC BY-SA 4.0) y `heydamir/unslop` (CC BY 4.0, Damir Sokolovsky). Los umbrales numéricos salen de sus detectores; donde se contradicen se eligió el criterio más estricto, y ninguno se midió en este repositorio.
