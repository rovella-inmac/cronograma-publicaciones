# Cronograma de publicaciones · Defensas Ribereñas Olmos y Zaña

Proyecto de Diego Portocarrero, Responsable de Comunicaciones del Consorcio Rovella-INMAC (CRI). Sirve para producir las láminas "Cronograma de publicaciones" del **Informe Semanal RRCC** que se presenta a ANIN (Autoridad Nacional de Infraestructura). El proyecto se nombra "Olmos y Zaña"; el consorcio se menciona después.

Trabajar siempre en español. Explicaciones breves y directas. Antes de ejecutar tareas complejas, confirmar el plan con Diego.

## Archivos de esta carpeta

| Archivo | Función |
|---|---|
| `Cronograma_publicaciones.xlsx` | Fuente de datos. Una sola hoja "Publicaciones", en lista |
| `index.html` | Herramienta: lee el Excel, dibuja el calendario mensual y exporta PNG |
| `Cronograma <Mes> <Año>.png` | Imagen exportada que va en la lámina |
| `2026_12_14_Comunicaciones_RRCC.pptx` | Sección de comunicaciones del informe: separador, Noticias de Interés, cronograma diciembre, cronograma enero, GRACIAS |

## Repositorio y web

- GitHub: https://github.com/rovella-inmac/cronograma-publicaciones (público, cuenta rovella-inmac).
- Web (GitHub Pages, rama `main`): https://rovella-inmac.github.io/cronograma-publicaciones/
- `Comunicaciones.xlsx` (tiene nombres del personal social) y la carpeta `Prueba` no se suben: están en `.gitignore`.
- Los cambios no se suben solos: subir solo cuando Diego lo pida.

## Flujo de trabajo

1. Diego llena el Excel.
2. Abre el HTML (`index.html` o la web), pulsa **Cargar Excel** y elige el mes.
3. Pulsa **Exportar imagen** para obtener el PNG.
4. En la lámina: clic derecho sobre el calendario › **Cambiar imagen**. La imagen conserva posición y tamaño.

Descartado: el vínculo OLE Excel → PowerPoint. Recortaba el rango, duplicaba la misma hoja en las dos láminas y no permitía diseño. No volver a proponerlo.

## Excel (`Cronograma_publicaciones.xlsx`)

- Hoja `Publicaciones`, fila 1 de encabezados y filtro activado. Columnas: **Fecha · Cuenca · Formato · Tema · Estado**.
- **Fecha**: texto con formato `aaaa/mm/dd` (ej. `2026/12/16`). La celda tiene formato Texto (`@`), no fecha ni "Personalizada", porque en General Excel la convierte sola a fecha. Las demás columnas van en General.
- **Cuenca** (lista desplegable): `OLMOS`, `ZAÑA`, `GENERAL`.
- **Formato** (lista desplegable): `VIDEO`, `REEL`, `IMAGEN`, `INFOGRAFÍA`, `CARRUSEL`, `FLYER`, `EFEMÉRIDES`, `FESTIVIDADES`, `COMUNICADO`, `NOTA DE PRENSA`. Solo "Video" y "Reel", sin "vertical/horizontal".
- **Estado** (lista desplegable): `Proyectado`, `En revisión`, `Publicado`. Vacío = Proyectado.
- Las validaciones son de tipo aviso: permiten escribir otros valores.
- Es un producto final: sin instrucciones, títulos ni textos de plantilla.
- Si el Excel está abierto en el PC, Windows bloquea la escritura. Pedir a Diego que lo cierre antes de reemplazarlo, y no pisar cambios suyos (comparar fecha de modificación).

## HTML (`index.html`)

Un solo archivo independiente: sin frameworks y sin comentarios en el código. Librerías por CDN (necesita internet): SheetJS `xlsx 0.18.5` y `html2canvas 1.4.1` desde cdnjs.

- **Lectura**: primera hoja del Excel. Busca la fila de encabezados con "Fecha" y "Tema", sin importar mayúsculas ni tildes.
  - Acepta fechas `aaaa/mm/dd`, `dd/mm/aaaa`, `aaaa-mm-dd` y fechas numéricas de Excel.
  - Estado: "public…" → Publicado; "envi…", "aprob…" o "revis…" → En revisión; lo demás → Proyectado.
- **Barra superior** (no sale en la imagen): Cargar Excel (también por arrastrar), Limpiar datos (con confirmación; borra localStorage), nombre del archivo y conteo del mes, aviso de días cuyo texto no entra, ◀ mes ▶, Exportar imagen.
- **Navegación**: rueda del mouse sobre el calendario (abajo = siguiente), flechas ← → ↑ ↓ y botones ◀ ▶.
- **Zoom**: Ctrl + rueda acerca o aleja hacia el cursor (40 % a 400 %). Fuera de 100 % aparece un botón con el porcentaje; al pulsarlo vuelve a 100 %. No afecta la imagen exportada.
- **Memoria**: guarda en localStorage los últimos datos cargados (clave `cronograma_publicaciones_v1`).
- **Exportación**: `#cal` mide 1233 × 538 px y se exporta a escala 2.5, es decir 3082 × 1345 px. El nombre del archivo es `Cronograma <Mes> <Año>.png`.

### Diseño del calendario (imagen exportada)

- Arriba a la izquierda, barra roja + "Diciembre 2026". A la derecha, la clave de estados (○ Proyectado · ● En revisión · ● Publicado). Es la única leyenda permitida.
- Siempre 6 semanas, de lunes a domingo, encabezado `LUNES … DOMINGO`.
- Días fuera del mes en gris; sábado y domingo con un tinte muy suave. El día 1 del mes muestra solo "1"; fuera del mes, "1 ene", "1 feb", etc.
- Dentro de cada día:
  - Fila superior: número a la izquierda; estado + cuenca + formato alineados a la derecha.
  - Debajo, el tema.
  - Si hay más publicaciones, cada una tiene su propia fila de etiquetas, separada por una línea fina.
- **Las etiquetas tienen tamaño y posición fijos y nunca cambian**:
  - Punto de estado: 10 px.
  - Cuenca: 55 × 16 px, fondo navy y texto blanco. Las tres cuencas van del mismo color; se distinguen por el texto.
  - Formato: 67 × 16 px, borde y texto rojo.
  - Solo se reduce el texto del tema cuando no entra (hasta 50 %). Si un formato es más largo que su recuadro, se quita el espaciado y luego se achica su letra, no el recuadro.
- Tipografía Calibri (Carlito como respaldo). Tema 13.5 px; "SC 0X" con espacio no separable; guiones no separables.
- Estados: Proyectado = círculo gris vacío (#9AA3B2); En revisión = ámbar (#E8A317); Publicado = verde (#1E9E5A).

### Paleta ANIN

Navy `#0A2540` · rojo `#C8102E` · gris `#6B7280` · texto `#0E1A2B` · líneas `#C9CED8` · fuera de mes `#EEF0F3` · fin de semana `#F7F9FC`.

## PowerPoint

- Láminas de 13.333 × 7.5 in, línea gráfica ANIN/CRI: barra de cabecera navy con "LÁMINA N" a la izquierda, logos ANIN y Consorcio Rovella-INMAC al centro y "COMUNICACIONES" a la derecha. Título "Cronograma de publicaciones" en (0.5, 0.85) in. Línea de pie en y = 7.15 in y número de página abajo a la derecha.
- Imagen del calendario: x = 0.5 in, y = 1.62 in, ancho 12.333 in (alto 5.382 in). Margen simétrico; no toca título, pie ni bordes.
- En la lámina va solo el cronograma: sin subtítulos explicativos, sin leyenda de cuencas/formatos y sin textos tipo "aquí se llena…". Es un producto final para ANIN.
- "LÁMINA N" y el número de página son campos automáticos. En el archivo suelto de la sección muestran 2, 3, 4…; dentro del informe completo vuelven a 33, 34, 35.
- Modificar solo las láminas del cronograma, salvo que Diego pida otra cosa.

## Reglas de contenido

- La fecha del cronograma es el **día en que se diseña o produce la pieza**, no el de aprobación. Las fechas de aprobación no se ponen.
- Es un **proyectado**: toda publicación lleva día, aunque sea aproximado. Nunca dejar "sin día asignado".
- Repartir las piezas durante la semana: no juntarlas en un mismo día ni en días seguidos. Los viernes hay reunión de seguimiento, pero las reuniones no se muestran.
- No agregar festividades, efemérides ni fechas que Diego no haya indicado.
- El proceso de gaviones está pendiente de validación técnica.
- Aprobación: gerenta de relacionamiento comunitario y luego UCOM de ANIN en Lima (4–5 días).
- Números: coma para miles y punto para decimales (4,292 · 25.54 km).

## Pendientes conocidos

- Verificar en PowerPoint real (hasta ahora solo se revisó en LibreOffice) la sección completa, sobre todo "Noticias de Interés": los títulos enlazados podían cortarse y el texto central quedaba muy cerca de la línea del pie.
- La portada de la sección Comunicaciones dice "Fecha: 18 de Setiembre de 2026": confirmar con Diego si se actualiza.
- La semana del 14 al 20 de diciembre tiene muchas piezas; Diego quiere reacomodarlas más adelante.
- En el Excel original, el recojo de "En proyecto en cifras" decía 05/01/2026: probablemente es 2027.
