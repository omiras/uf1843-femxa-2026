# Flex, diseño responsive y accesibilidad

En este ejercicio tendrás que realizar varios cambios en los archivos `index.html` y `styles.css` para mejorar la accesibilidad  y adaptar el diseño a diferentes tamaños de pantalla.

[Ver vídeo del resultado esperado](https://oscarm.tinytake.com/df/188d330/thumbnail?type=attachments&version_no=0&file_version_no=0&thumbnail_size=preview)

1. Escribe un elemento `<title>` adecuado para esta página. ¡Puedes mantener el icono del gatito!

2. Establece un atributo `alt` adecuado para el **gato número 2**.

3. Apenas se puede leer bien el texto de la cabecera. Ajusta el color de fondo para conseguir un **contraste adecuado**. Mantén el color del texto y cambia el fondo de la cabecera.

4. Crea un **contenedor flexible** en el selector `.gallery`.
5. Cuando los elementos no quepan en una misma fila, deben pasar automáticamente a la siguiente fila.
6. Los elementos del contenedor flexible deben estar siempre separados entre ellos **1rem**.
7. Alinea los elementos en el centro del **eje principal (main axis)** utilizando la propiedad CSS adecuada.

8. Cuando el viewport tenga **al menos 768 px de ancho**, establece un **ancho máximo de 400 px** (propiedad max-width) para las imágenes de **todos** los gatos. De esta manera, las imágenes pueden crecer mucho más. 

## Rúbrica de corrección

El práctico se corrige sobre **10 puntos**. Cada fila corresponde al apartado del mismo número. Se otorgan **0 puntos** en el criterio cuando falta la evidencia parcial indicada. Si el práctico tiene otro peso en la plataforma, se multiplica la nota sobre 10 por dicho peso y se divide entre 10.

| Apartado | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| 1. Título de página | 1,00 | El título de la pestaña identifica la página como una galería de gatos. | **0,50** si incluye un título relacionado, pero demasiado genérico para distinguir la página. | CE1.3 |
| 2. Texto alternativo | 1,50 | La segunda imagen tiene un texto alternativo breve y fiel a su contenido. | **0,75** si identifica que aparece un gato, pero aporta una descripción demasiado genérica. | CE1.3 |
| 3. Contraste de la cabecera | 2,00 | Se modifica el fondo y el encabezado alcanza el contraste mínimo de WCAG AA según el tamaño y grosor del texto. | **1,00** si el cambio mejora el contraste, pero queda por debajo del mínimo aplicable. | CE1.3 |
| 4. Contenedor flexible | 1,00 | `.gallery` funciona como contenedor Flexbox. | **0,50** si se intenta aplicar Flexbox a la galería, pero un error de selector o sintaxis impide activarlo. | CE1.3 |
| 5. Salto de línea | 1,00 | Las imágenes pasan a nuevas filas cuando falta espacio horizontal. | **0,50** si hay salto de fila en alguna anchura, pero falla en otras que lo necesitan, o si la regla adecuada está declarada y un error de aplicación impide que actúe. | CE1.3 |
| 6. Separación | 1,00 | Hay `1rem` de separación horizontal y vertical entre imágenes contiguas. | **0,50** si se consigue `1rem` en un solo eje o la separación es uniforme con un valor distinto. | CE1.3 |
| 7. Alineación | 1,00 | Las imágenes se centran en el eje principal de cada fila, también en la última si está incompleta. | **0,50** si se aprecia el centrado en alguna fila, pero falla en otras, o si solo se centra el contenedor. | CE1.3 |
| 8. Ancho máximo | 1,50 | Todas las imágenes tienen un ancho máximo de `400px` a partir de `768px`, incluido ese ancho, y conservan el comportamiento original por debajo. | **0,75** si aplica `400px` con otro punto de corte, sin punto de corte o solo a parte de las imágenes. | CE1.3 |
| **Total** | **10,00** | | | |

La corrección comprueba la galería por debajo de `768px`, a `768px` y en una ventana más ancha. Para el contraste se aplica una relación mínima de **3:1** en texto grande y **4,5:1** en el resto del texto, según [WCAG 2.2, criterio 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

Referencia curricular: [Real Decreto 1531/2011, anexo VIII, módulo MF0491_3](https://www.boe.es/buscar/doc.php?id=BOE-A-2011-19503), UF1843.
