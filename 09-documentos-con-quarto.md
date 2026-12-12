---
titulo: "Documentos y reportes con Quarto"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Documentos y reportes con Quarto

*Cada lunes, Gabriela copiaba gráficos de R a un documento, actualizaba a mano las cifras del texto y lo mandaba. Un lunes se olvidó de cambiar un número. Con Quarto, el texto, el código y los resultados viven en un mismo archivo que se regenera con un comando, y un parámetro produce un reporte por barrio sin copiar nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html.

## Programación literaria: texto, código y resultado en un mismo archivo

El lunes a las 9, Ernesto Salas leyó en el informe semanal que Las Lomas perdía «unas 30 bicis cada mañana». Cecilia Mora, que maneja el camión, sabía que eran más. Tenía razón: la cifra era de un informe viejo. Gabriela armaba el documento a mano cada semana: corría el guion en R, exportaba los gráficos como PNG, los pegaba en el procesador de texto y actualizaba los números del texto uno por uno. Esa semana cambió el gráfico, pero se olvidó de una frase.

El problema no es el descuido de Gabriela: es el método. Mientras el análisis y el documento sean dos cosas separadas unidas por copiar y pegar, tarde o temprano se desincronizan. La solución es que sean una sola cosa: un archivo que tiene el texto, el código que calcula y el lugar donde va cada resultado, y que se convierte en el documento final ejecutando el código cada vez.

> **Imagínalo así.** Piensa en una receta escrita en una libreta frente a una receta que se cocina sola. En la libreta dice «hornear 40 minutos» y al lado pegas una foto del pastel de la última vez; si cambias los ingredientes, la foto queda vieja. Un documento con código es como una receta que, cada vez que la abres, cocina el pastel de nuevo con los ingredientes de hoy y pone la foto recién sacada. No hay foto vieja posible.

La idea tiene nombre y autor. En 1984, Donald Knuth, el informático de Stanford que creó el sistema tipográfico TeX, propuso la **programación literaria** (*literate programming*): escribir los programas como textos para personas, con el código intercalado en la explicación, y que una herramienta separe el código para ejecutarlo y el texto para leerlo. En el análisis de datos la idea se volvió práctica con **Sweave** (2002), que mezclaba R con LaTeX, y sobre todo con **knitr** (2012), de Yihui Xie, que ejecuta los bloques de código de un documento y pega los resultados en su lugar. Al conjunto se le llama también **investigación reproducible** (*reproducible research*): cualquiera con el archivo y los datos obtiene el mismo documento.

Para Gabriela, la consecuencia es concreta: la frase del informe ya no dice «unas 30 bicis», sino que tiene escrito un pedacito de código, `r neto`, entre comillas invertidas, y el número se calcula cada vez que se genera el documento. Si los datos cambian, la frase cambia sola.

## De R Markdown a Quarto

En 2014, RStudio (hoy Posit) publicó **R Markdown**: documentos en **Markdown** (un formato de texto plano con marcas simples, como `**negrita**` o `## Título`) con bloques de código de R. El paquete rmarkdown llamaba a knitr para ejecutar el código y luego a **Pandoc**, el conversor universal de documentos escrito por John MacFarlane, para producir HTML, PDF o Word. Durante una década fue la manera normal de escribir reportes en R, y alrededor crecieron paquetes para libros (bookdown), sitios web (blogdown, distill), presentaciones (xaringan) y tableros (flexdashboard).

En 2022, Posit publicó **Quarto**, la siguiente generación. La diferencia de fondo es que Quarto no es un paquete de R: es un programa aparte, que se instala como cualquier aplicación y se usa desde la terminal, y que funciona igual con R, Python, Julia u Observable JS. Para el código de R usa el mismo knitr de siempre; para el de Python, Jupyter. Y lo que antes estaba repartido en muchos paquetes (documentos, libros, sitios, presentaciones, tableros) ahora es un solo sistema con una sola sintaxis.

*Diagrama: **Qué hace `quarto render`.** De izquierda a derecha: (1) el archivo `reporte.qmd` que escribes, con el encabezado, el texto y los bloques de código; (2) el motor de cálculo, knitr si los bloques son de R o Jupyter si son de Python, que ejecuta cada bloque con los parámetros; (3) un archivo Markdown intermedio con los resultados ya pegados; (4) Pandoc, que lo convierte en el formato pedido: HTML, PDF, Word, una presentación o un tablero. Los parámetros solo cambian el paso 2 y el formato solo cambia el paso 4.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html#09-diagrama-1))

Un archivo Quarto termina en `.qmd` y tiene tres partes, cada una en su propio lenguaje. Arriba, entre dos líneas `---`, el **encabezado YAML** (*YAML header*; YAML es un formato de configuración legible, con pares `clave: valor`) dice el título, el formato de salida y los parámetros. Después viene el texto en Markdown. Y entre el texto, los **bloques de código** (*code chunks*), que se abren con tres comillas invertidas y el lenguaje entre llaves. Además, dentro del texto se puede escribir código en línea entre comillas invertidas, que se reemplaza por su resultado:

````
---
title: "Viajes por barrio"
params:
  barrio: "Las Lomas"
format: html
---

El barrio tiene `r nrow(b)` estaciones y pierde **`r abs(neto)` bicis** cada mañana.

````{r}
#| echo: false
ggplot(hl, aes(hora, viajes, color = tipo)) + geom_line()
````
````

En la página, los bloques de los ejemplos de Quarto van con cuatro comillas invertidas en vez de tres, para que no se confundan con los bloques del propio curso. Quarto y knitr aceptan tres o más; en tus archivos puedes usar tres.

*Diagrama: **Anatomía de un documento Quarto.** A la izquierda, el archivo `.qmd`: el encabezado YAML con el título, el parámetro y el formato; el texto en Markdown con código en línea; y un bloque de R con sus opciones en líneas `#|`. A la derecha, el documento que resulta: el título arriba, el YAML invisible, el texto con los números ya calculados («4 estaciones», «pierde 38,2 bicis») y el gráfico sin el código, porque el bloque dice `echo: false`.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html#09-diagrama-2))

Si ya tienes documentos de R Markdown (`.Rmd`), Quarto los renderiza casi sin cambios: entiende su encabezado y sus bloques. Para proyectos nuevos, la recomendación de Posit desde 2022 es Quarto. RStudio y Positron lo traen integrado (un botón «Render» y una vista previa que se actualiza al guardar), y el paquete de R **quarto** permite llamarlo desde la consola.

## Bloques de código, opciones y salidas

Cada bloque de código se puede configurar con **opciones** que se escriben al principio del bloque, en líneas que empiezan con `#|`. Las más usadas deciden qué parte del bloque llega al documento:

- `echo`: si se muestra el código. En un reporte para quien no programa, `echo: false`; en material de clase, `echo: true`.
- `eval`: si se ejecuta. `eval: false` muestra el código sin correrlo, útil para un ejemplo que el lector no puede ejecutar.
- `include`: si el bloque deja algún rastro. `include: false` ejecuta el código y lo esconde entero, con su resultado. Es lo que se usa para cargar paquetes y preparar los datos al principio.
- `output`: si se muestra el resultado (texto impreso, tablas y gráficos).
- `warning` y `message`: si se muestran los avisos y los mensajes de R.
- `fig-cap`, `fig-width`, `fig-height` y `fig-alt`: el pie, el tamaño y el texto alternativo de los gráficos.
- `code-fold: true`: en HTML, deja el código plegado detrás de un botón «Code».

Las opciones que valen para todo el documento van en el encabezado, bajo `execute:` (por ejemplo, `execute: echo: false` para esconder el código de todos los bloques), y un bloque puede cambiarlas para sí mismo. R Markdown escribía las opciones dentro de las llaves (`{r, echo=FALSE}`); Quarto también lo acepta, pero la forma con `#|` es la recomendada porque es igual para todos los lenguajes.

> **Laboratorio interactivo: Las opciones de un bloque: qué llega al documento**
>
> Un bloque que lee los viajes por día, calcula la correlación con la lluvia y dibuja la dispersión. Activa y desactiva `echo`, `eval`, `include`, `output`, `warning` y `code-fold`, o elige una receta, y mira a la izquierda las líneas `#|` del archivo y a la derecha lo que aparece en el documento. Este laboratorio es una simulación en JavaScript: el gráfico y la correlación (−0,65) están calculados con los datos de RiberaBici, pero no corre knitr.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html#09-lab-2

Los resultados de un bloque tienen su forma según el objeto. Lo que R imprime aparece como texto de consola, con `##` al principio de cada línea; un ggplot se guarda como imagen y se inserta; una tabla de `knitr::kable()` se convierte en una tabla del documento; y un htmlwidget del capítulo 08 se inserta vivo en un documento HTML, con su JavaScript (en un PDF o un Word no puede, porque no hay navegador).

## Reportes con parámetros: uno por región con el mismo archivo

Adriana Celis, de la oficina de planificación de la alcaldía, le pidió a Gabriela «el mismo informe, pero uno por barrio», para mandarle a cada junta vecinal el suyo. La tentación es copiar el archivo seis veces y cambiar el filtro en cada copia. Seis copias son seis lugares donde equivocarse la próxima vez que cambie algo.

Quarto tiene una respuesta mejor: los **parámetros** (*parameters*). En el encabezado se declaran con un valor por omisión:

```
params:
  barrio: "Las Lomas"
```

Dentro del documento, `params$barrio` vale lo que se pida al renderizar. El primer bloque filtra con `est[est$barrio == params$barrio, ]`, el título de la sección es el código en línea `r params$barrio` y todo lo demás se calcula sobre ese filtro. Para cambiar el valor sin tocar el archivo, se pasa en la terminal con `-P`:

```
quarto render reporte.qmd -P barrio:"Ribera" --output reporte-ribera.html
```

Con el texto condicional se puede ir un paso más allá: una frase que cambia según los datos. Este código en línea escribe la recomendación que corresponde a cada barrio:

```
`r if (neto < -20) "Hace falta rebalanceo temprano." else "El balance es moderado."`
```

Hay que usarlo con cuidado: el texto condicional se lee como una conclusión, y alguien tiene que haber decidido el umbral de 20 bicis con criterio.

> **Laboratorio interactivo: Un documento Quarto en vivo: cambia el parámetro de la región y mira el reporte regenerado**
>
> El reporte de un barrio de RiberaBici, escrito en Quarto. Elige el barrio con los botones: es lo mismo que `-P barrio:"…"` en la terminal. Antes de cargar R ves el reporte guardado de cada barrio. Con R cargado, knitr ejecuta de verdad los bloques del documento en tu navegador y el reporte se regenera en un par de segundos; puedes editar el `.qmd` (cambia el umbral de 20 bicis, agrega una frase con el código en línea `r max(b$salidas)`) y renderizar. Quarto no corre en el navegador: el paso de Markdown a HTML lo hace aquí un conversor más simple, sin su diseño.
>
> Quarto no corre en el navegador. Lo que sí corre es su primer paso: knitr ejecuta los bloques de R con el parámetro elegido. El segundo paso, que en Quarto hace Pandoc, aquí lo hace commonmark (de Markdown a HTML), sin el diseño de Quarto.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html#09-lab-1

*Diagrama: **Seis reportes con un solo archivo.** A la izquierda, `reporte.qmd` con su parámetro `barrio`. En el centro, un bucle de R que llama a `quarto::quarto_render()` una vez por barrio, con `execute_params` y un nombre de archivo distinto. A la derecha, los seis HTML que salen, cada uno con su balance de la mañana: el Centro gana 40,7 bicis y Las Lomas pierde 38,2. Si llegan los datos de septiembre, se corre el bucle otra vez.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/09-documentos-con-quarto.html#09-diagrama-3))

### Práctica (en la terminal): Instala Quarto y genera el reporte de un barrio

Vas a instalar Quarto, escribir el reporte de un barrio de RiberaBici y generarlo para dos barrios desde la terminal. Necesitas la carpeta `~/bicis` con `datos/` (el generador del capítulo 01), R con ggplot2 (capítulo 07) y knitr y rmarkdown, que Quarto usa para correr R.

1. Instala Quarto (en Linux, descarga antes el instalador `.deb` desde quarto.org/docs/get-started y abre la terminal en la carpeta de descargas) y comprueba que encuentra R:

```
# Windows
winget install --id Posit.Quarto -e
quarto check

# macOS
brew install --cask quarto
quarto check

# Linux
sudo apt install ./quarto-*-linux-amd64.deb
quarto check
```

2. En la consola de R, instala los paquetes que usa Quarto para R:

```
install.packages(c("knitr", "rmarkdown", "quarto"))
```

3. Guarda este documento como `~/bicis/reporte.qmd` (con cuatro comillas invertidas, como está, o con tres: los dos funcionan):

````
---
title: "Viajes por barrio"
params:
  barrio: "Las Lomas"
format:
  html:
    embed-resources: true
lang: es
---

````{r}
#| include: false
library(ggplot2)
v <- read.csv("datos/viajes.csv", na.strings = "")
v <- v[!duplicated(v) & v$estacion_origen != "E99" & !is.na(v$fin), ]
v$inicio <- as.POSIXct(v$inicio, tz = "UTC")
v$fin    <- as.POSIXct(v$fin, tz = "UTC")
e17 <- v$estacion_destino == "E17" & v$estacion_origen != "E17" &
  v$inicio >= as.POSIXct("2026-05-04", tz = "UTC") & v$inicio < as.POSIXct("2026-05-18", tz = "UTC")
v$fin[e17] <- v$fin[e17] + 3600
dur <- as.numeric(difftime(v$fin, v$inicio, units = "mins"))
v <- v[dur >= 1 & dur <= 720, ]
v$hora <- as.integer(format(v$inicio, "%H"))
lab <- v[!format(v$inicio, "%u") %in% c("6", "7"), ]
dias <- length(unique(as.Date(lab$inicio)))
est <- read.csv("datos/estaciones.csv")
b <- est[est$barrio == params$barrio, ]
b$salidas <- sapply(b$estacion_id, function(e) sum(v$estacion_origen == e))
man <- lab[lab$hora >= 6 & lab$hora < 10, ]
b$neto_manana <- sapply(b$estacion_id, function(e)
  round((sum(man$estacion_destino == e, na.rm = TRUE) - sum(man$estacion_origen == e)) / dias, 1))
neto <- round(sum(b$neto_manana), 1)
````

## `r params$barrio`

El barrio tiene `r nrow(b)` estaciones y `r sum(b$capacidad)` anclajes. Entre marzo y agosto de 2026 salieron `r format(sum(b$salidas), big.mark = ".", decimal.mark = ",")` viajes de sus estaciones.

Cada mañana laborable, de 6 a 10, el barrio `r if (neto < 0) "pierde" else "gana"` en total **`r format(abs(neto), decimal.mark = ",")` bicis**. `r if (neto < -20) "Hace falta rebalanceo temprano: el camión debe subir bicis antes de las 7." else if (neto > 20) "Sus estaciones se llenan: conviene revisar la capacidad." else "El balance de la mañana es moderado."`

````{r}
#| echo: false
#| fig-width: 7
#| fig-height: 3.5
#| fig-cap: "Salidas y llegadas por hora, días laborables"
s <- table(factor(lab$hora[lab$estacion_origen %in% b$estacion_id], levels = 6:23))
l <- table(factor(lab$hora[lab$estacion_destino %in% b$estacion_id], levels = 6:23))
hl <- data.frame(hora = rep(6:23, 2), viajes = c(as.numeric(s), as.numeric(l)),
                 tipo = rep(c("salidas", "llegadas"), each = 18))
ggplot(hl, aes(hora, viajes, color = tipo)) +
  geom_line(linewidth = 1) +
  scale_color_brewer(palette = "Dark2") +
  labs(x = "Hora", y = "Viajes", color = NULL) +
  theme_minimal()
````

````{r}
#| echo: false
knitr::kable(b[, c("estacion_id", "nombre", "capacidad", "salidas", "neto_manana")],
             col.names = c("Id", "Estación", "Anclajes", "Salidas", "Neto mañana"),
             row.names = FALSE)
````
````

4. En la terminal, ve a la carpeta del curso y genera el reporte de Las Lomas y el de la Universidad:

```
# Windows
cd ~\Documents\bicis
quarto render reporte.qmd -P barrio:"Las Lomas" --output reporte-las-lomas.html
quarto render reporte.qmd -P barrio:"Universidad" --output reporte-universidad.html

# macOS y Linux
cd ~/bicis
quarto render reporte.qmd -P barrio:"Las Lomas" --output reporte-las-lomas.html
quarto render reporte.qmd -P barrio:"Universidad" --output reporte-universidad.html
```

5. Abre los dos HTML en el navegador y compáralos. Después cambia el umbral `-20` por `-40` en el `.qmd` y vuelve a generar el de Las Lomas.

**Qué observar:** `quarto check` debe decir que encontró R y knitr; si no, revisa que R esté instalado y en el camino del sistema. Cada `render` muestra en la terminal el avance de knitr bloque por bloque y termina con «Output created». El reporte de Las Lomas dice 4 estaciones, 48 anclajes, 10.013 viajes y «pierde en total 38,2 bicis», con la frase del rebalanceo; el de la Universidad dice que gana 24,5 y elige la frase de la capacidad. Con el umbral en −40, Las Lomas pasa a «El balance de la mañana es moderado»: la conclusión depende de un número que alguien eligió. Gracias a `embed-resources: true`, cada HTML es un solo archivo con el gráfico adentro, listo para mandar.

## Presentaciones y tableros Quarto

El mismo `.qmd` puede producir otras cosas cambiando el formato. Con `format: revealjs`, cada título de nivel 2 (`##`) se vuelve una **lámina** de una presentación web hecha con reveal.js: se proyecta desde el navegador, tiene modo orador con notas, se puede exportar a PDF, y los gráficos y widgets van adentro, vivos. Con `format: pptx` sale un PowerPoint editable, útil cuando la oficina exige ese formato, aunque con menos control del diseño.

Desde la versión 1.4 (2024), Quarto hace también **tableros** (*dashboards*) con `format: dashboard`: una página organizada en filas, columnas y tarjetas, donde cada bloque de código es un panel. Una tarjeta puede ser un número grande (con `value_box`), un gráfico de ggplot2, un mapa de leaflet o una tabla de DT. Un tablero así es **estático**: se genera una vez con los datos del momento y es una página que se publica en cualquier lado. Si los widgets usan crosstalk, el lector puede filtrar y seleccionar dentro de la página, sin servidor. Si hace falta recalcular con lo que elige el lector, el tablero puede incluir componentes de Shiny (`server: shiny`), pero entonces necesita un proceso de R detrás, como en los capítulos 10 a 14.

> **Un caso real.** **Libros y artículos que se pueden regenerar.** Buena parte de los libros abiertos de ciencia de datos en R, como «R for Data Science», «Advanced R» o el libro de ggplot2, se escriben con Quarto o con su antecesor bookdown: cada capítulo es un archivo con texto y código, y el libro entero se regenera con un comando cada vez que cambia una versión de un paquete. Si un ejemplo deja de funcionar, la construcción falla y los autores se enteran antes que los lectores. Varias revistas científicas aceptan hoy artículos escritos así, y algunos equipos de estadística pública publican sus informes periódicos con el mismo método: el informe de cada mes es el del mes anterior con datos nuevos, no un documento rehecho a mano.

## Publicar en HTML, PDF y Word

Un mismo documento puede declarar varios formatos en el encabezado y generar todos a la vez:

```
format:
  html:
    embed-resources: true
    toc: true
  docx: default
  typst: default
```

Cada formato tiene sus condiciones. **HTML** es el más completo: admite widgets interactivos, código plegable y tablas que se ordenan; con `embed-resources: true` sale un solo archivo autónomo que se manda por correo. **Word** (`docx`) sirve cuando alguien va a seguir editando el texto; los gráficos entran como imágenes y los widgets no funcionan. Se le puede dar una plantilla con los estilos de la organización (`reference-doc`). **PDF** necesita un motor de composición: Quarto puede usar LaTeX, con una distribución mínima que se instala con `quarto install tinytex`, o **Typst**, un sistema más nuevo y rápido que viene incluido con Quarto (`format: typst`). Los widgets tampoco funcionan en PDF.

Para publicar en la web hay varias salidas. `quarto publish` sube el resultado a servicios como Quarto Pub (gratuito y público), GitHub Pages, Netlify o Posit Connect. Un **proyecto** Quarto (una carpeta con un archivo `_quarto.yml`) convierte muchos `.qmd` en un sitio web o un libro con índice, búsqueda y navegación. Y como un HTML de Quarto es una página estática, también se puede copiar a cualquier servidor web, sin R ni Quarto instalados.

Una advertencia práctica antes de automatizar: el reporte es tan reproducible como su entorno. Si el bucle de los lunes corre en otro equipo con otra versión de ggplot2, el gráfico puede cambiar; para eso está renv, del capítulo 06, que congela las versiones de los paquetes junto al proyecto.

### Práctica (en la terminal): Los seis reportes de un golpe, y el mismo reporte en Word

Vas a generar desde R un reporte por barrio con un bucle, y el de Las Lomas también en Word. Usa el `reporte.qmd` de la práctica anterior, en `~/bicis`, y el paquete quarto de R. Tarda alrededor de un minuto: cada reporte lee y limpia los 72.283 viajes.

1. Guarda este guion como `~/bicis/cap09-todos.R`:

```
# cap09-todos.R · Un reporte por barrio con el mismo archivo (capítulo 09)
library(quarto)
barrios <- c("Centro", "Universidad", "Las Lomas", "Ribera", "Mercado", "Puerto Nuevo")
for (b in barrios) {
  archivo <- paste0("reporte-", gsub(" ", "-", tolower(b)), ".html")
  quarto_render("reporte.qmd", execute_params = list(barrio = b), output_file = archivo)
}
print(list.files(pattern = "^reporte-.*html$"))
```

2. Córrelo desde la consola de R, en la carpeta `~/bicis`:

```
source("cap09-todos.R")
```

3. En la terminal, genera el de Las Lomas en Word:

```
# Windows
cd ~\Documents\bicis
quarto render reporte.qmd -P barrio:"Las Lomas" --to docx --output reporte-las-lomas.docx

# macOS y Linux
cd ~/bicis
quarto render reporte.qmd -P barrio:"Las Lomas" --to docx --output reporte-las-lomas.docx
```

4. Abre dos de los HTML y el `.docx` y compáralos.

**Qué observar:** la lista final tiene los seis archivos, de `reporte-centro.html` a `reporte-universidad.html`. Cada uno tiene su título, sus cifras, su frase y su gráfico: el Centro gana 40,7 bicis por mañana y Las Lomas pierde 38,2, como en la figura de los seis reportes. Nadie copió ni pegó nada; si cambias el texto del `.qmd`, el próximo bucle actualiza los seis. El Word tiene el mismo texto y el gráfico como imagen, y la tabla queda editable: es el formato para quien va a seguir escribiendo sobre el reporte. Si en lugar de `docx` pruebas `typst`, sale un PDF sin instalar nada más.

> **En la práctica.** **El lunes sin copiar y pegar.** Gabriela dejó de escribir el informe semanal. Ahora es un `informe-semanal.qmd` con un parámetro `semana`, y cada lunes a las 7 una tarea programada del servidor de RiberaBici corre `quarto render` con la semana que terminó y deja el HTML en una carpeta compartida. El informe para la alcaldía es otro `.qmd` con el parámetro `barrio`, que sale en seis versiones cada mes. Lo que cambió no fue solo el tiempo ahorrado: cuando Ernesto pregunta «¿de dónde sale este número?», Gabriela abre el `.qmd` y le muestra la línea de código que lo calcula.

## La idea clave

Un reporte hecho con copiar y pegar se desincroniza; uno escrito con Quarto se regenera. El archivo `.qmd` tiene un encabezado YAML con el formato y los parámetros, texto en Markdown con código en línea y bloques de código con opciones que deciden qué llega al documento. `quarto render` ejecuta el código con knitr (o Jupyter) y le pasa el resultado a Pandoc, que produce HTML, PDF, Word, presentaciones o tableros desde el mismo archivo. Los parámetros convierten un reporte en muchos: el mismo `.qmd` con otro barrio es otro informe, sin copias. El reporte deja de ser un documento que se edita y pasa a ser un programa que se ejecuta.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `include: false` y `echo: false` en un bloque?**
  Respuesta: `echo: false` esconde el código pero muestra el resultado; `include: false` ejecuta el código y no deja ningún rastro en el documento, ni código ni resultado. Las variables que crea sí quedan para los bloques siguientes.
- **¿Qué hace knitr y qué hace Pandoc cuando ejecutas `quarto render` sobre un documento con R?**
  Respuesta: knitr ejecuta los bloques de R y deja un Markdown con los resultados pegados; Pandoc convierte ese Markdown en el formato final (HTML, PDF, Word, láminas).
- **¿Cómo generas el reporte de Ribera sin modificar `reporte.qmd`, que tiene `barrio: "Las Lomas"` por omisión?**
  Respuesta: Pasando el parámetro al renderizar: `quarto render reporte.qmd -P barrio:"Ribera"`, o desde R con `quarto_render("reporte.qmd", execute_params = list(barrio = "Ribera"))`.
- **Un reporte tiene un mapa de leaflet. ¿En qué formato conviene publicarlo y por qué?**
  Respuesta: En HTML: es el único donde el widget funciona, porque necesita un navegador con JavaScript. En PDF o Word no hay navegador.
- **¿Qué ventaja tiene `embed-resources: true` en un HTML de Quarto?**
  Respuesta: Mete las imágenes, los estilos y el JavaScript dentro del mismo archivo, así el HTML se puede mandar por correo o copiar sin carpetas adicionales.
- **¿Por qué Quarto puede renderizar documentos con Python además de R?**
  Respuesta: Porque es un programa aparte, no un paquete de R: para los bloques de R usa knitr y para los de Python, Jupyter, y en los dos casos el resultado pasa por Pandoc.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un kernel de Jupyter y cómo decide Quarto si un documento usa knitr o Jupyter?
   Pista: busca «Quarto engine knitr jupyter» en la documentación.
2. ¿Qué es la caché de knitr (`cache: true`) y en qué casos puede devolver un resultado viejo?
   Pista: busca «knitr cache dependson invalidación».
3. ¿Qué son los filtros Lua de Pandoc y para qué los usan las extensiones de Quarto?
   Pista: busca «Pandoc Lua filters» y «Quarto extensions».
4. ¿Qué son las referencias cruzadas de Quarto (`@fig-`, `@tbl-`) y cómo numeran figuras y tablas solas?
5. ¿Qué es Observable JS y cómo permite Quarto agregar controles interactivos a un documento sin servidor?
   Pista: busca «Quarto OJS cells».

## Para saber más

### Para saber más

- [Quarto: Get Started](https://quarto.org/docs/get-started/) · instalación y primeros pasos con R, Python y otros lenguajes, en inglés
- [Quarto: Parameters](https://quarto.org/docs/computations/parameters.html) · reportes con parámetros con knitr y con Jupyter, en inglés
- [R for Data Science (2.ª ed.): Quarto](https://r4ds.hadley.nz/quarto.html) · el capítulo del libro abierto sobre documentos con R, en inglés
- [Quarto: Dashboards](https://quarto.org/docs/dashboards/) · tableros con filas, tarjetas y widgets, en inglés
