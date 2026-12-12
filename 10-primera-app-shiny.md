---
titulo: "La primera aplicación Shiny"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La primera aplicación Shiny

*Ernesto ya no quiere otro gráfico por correo: quiere mover él mismo la hora, el barrio y las fechas. Este capítulo convierte el análisis de los viajes en una aplicación web con Shiny: una interfaz que se declara, un servidor que responde, las entradas y salidas más usadas, un diseño con bslib y la misma idea en Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html.

## Qué es Shiny y qué problema resuelve

Un lunes, Ernesto Salas le escribe a Gabriela Rondón: «¿Me mandas los viajes por hora, pero solo de Las Lomas?». Gabriela cambia una línea de su guion, guarda el gráfico y se lo envía. A la media hora llega otro correo: «¿Y solo en la mañana? ¿Y si dejo afuera agosto?». Cada pregunta nueva es otro gráfico hecho a mano. El análisis está bien; lo que falla es el camino: Ernesto depende de Gabriela para cada variante de la misma pregunta.

La salida es darle a Ernesto los controles. En lugar de mandarle el resultado, Gabriela le manda una página donde él elige la hora, el barrio y las fechas, y el gráfico se rehace solo. Eso es una **aplicación web** (*web application*): un programa que se usa desde el navegador, sin instalar nada.

> **Imagínalo así.** Piensa en un restaurante. El menú es lo que el cliente ve y donde elige: no cocina nada, solo ofrece opciones. La cocina recibe el pedido, prepara el plato y lo devuelve. El mesero lleva y trae. En Shiny, el menú es la interfaz, la cocina es el servidor que corre tu código de R y el mesero es una conexión que lleva cada elección y trae cada resultado. Ernesto pide desde el menú; Gabriela solo escribió la carta y la receta una vez.

**Shiny** es un paquete de R para escribir aplicaciones web **solo con R**. Lo presentó RStudio (hoy Posit) en 2012, y su idea central es que quien analiza datos no tenga que aprender HTML, CSS ni JavaScript para publicar una herramienta. Tú describes la página con funciones de R (un deslizador, una lista, un hueco para un gráfico) y escribes el código que calcula cada resultado. Shiny traduce la descripción a HTML, abre la conexión con el navegador y decide cuándo volver a correr cada parte de tu código.

Esa última frase es la que hace a Shiny distinto de un guion. Un guion corre de arriba abajo una vez. Una aplicación Shiny queda viva, esperando, y cuando Ernesto mueve el deslizador vuelve a ejecutar solo lo que depende de ese deslizador. El capítulo 11 explica cómo lo decide; aquí basta saber que lo hace.

*Diagrama: **Dos formas de correr la misma aplicación.** Arriba, Shiny clásico: el navegador muestra la interfaz y `shiny.js`, la parte de Shiny que vive en la página, habla por una conexión abierta (WebSocket) con un proceso de R en un servidor; los datos se quedan en el servidor. Abajo, Shinylive: un sitio estático entrega los archivos y el navegador corre R compilado a WebAssembly (webR) dentro de la misma página; no hay un R en ningún servidor. El `app.R` es el mismo en los dos casos.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-diagrama-1))

Hay dos maneras de poner a correr una aplicación, y conviene distinguirlas desde el principio:

- **Shiny con servidor.** Un proceso de R corre en una máquina (tu computador mientras desarrollas; en producción, un servicio como Posit Connect, shinyapps.io o un contenedor, que verás en el capítulo 13). Cada persona que abre la página recibe una **sesión** (*session*) propia en ese proceso. Los datos nunca salen del servidor: el navegador solo recibe el gráfico ya dibujado.
- **Shinylive.** La aplicación entera, con R incluido, se descarga al navegador y corre ahí gracias a webR, el R compilado a WebAssembly que ya conoces del capítulo 01. No hace falta servidor: basta un sitio estático como GitHub Pages. A cambio, la primera carga pesa decenas de megabytes, solo funcionan los paquetes compilados para webR y **los datos viajan al navegador de cada visitante**, así que no sirve para datos confidenciales.

Los laboratorios de este capítulo usan Shinylive porque así la aplicación corre en la página sin instalar nada. Shinylive es un servicio gratuito de Posit que corre la aplicación en tu navegador con webR; no hay servidor. Las prácticas, en cambio, corren Shiny con servidor en tu propio equipo, que es como trabajarás de verdad.

## La interfaz (`ui`) y el servidor (`server`)

Toda aplicación Shiny tiene dos partes y una línea que las une. Puede vivir en un solo archivo, `app.R`, que es la forma recomendada para empezar:

```
library(shiny)

ui <- fluidPage(
  sliderInput("hora", "Desde la hora", min = 6, max = 23, value = 7),
  plotOutput("grafico")
)

server <- function(input, output) {
  output$grafico <- renderPlot({
    v <- viajes[viajes$hora >= input$hora, ]
    hist(v$duracion_min)
  })
}

shinyApp(ui, server)
```

La **interfaz** (*user interface*, `ui`) es un objeto, no una función: describe qué se ve. `fluidPage()` arma una página, `sliderInput()` pone un deslizador y `plotOutput()` deja un hueco vacío donde irá un gráfico. Si imprimes `ui` en la consola, verás el HTML que genera: Shiny es, en esa parte, un traductor de funciones de R a etiquetas HTML.

El **servidor** (*server*) es una función con dos argumentos, `input` y `output`, que Shiny llama una vez por cada sesión. `input` es una lista de **solo lectura** con el valor actual de cada entrada: `input$hora` vale lo que marque el deslizador en ese momento. `output` es una lista donde tú **asignas**: a cada `output$nombre` le das el resultado de una función `render*()`, que contiene el código que produce esa salida. Al final, `shinyApp(ui, server)` junta las dos partes y arranca.

*Diagrama: **El id es el cable.** A la izquierda, la interfaz: un deslizador con id `"hora"` (morado) y un hueco con id `"grafico"` (rosa). A la derecha, el servidor: `output$grafico` se asigna con `renderPlot()`, y adentro se lee `input$hora`. Las flechas unen cada id de la interfaz con su nombre en el servidor. Si los dos nombres no coinciden letra por letra, no pasa nada visible: el hueco queda vacío y no hay error.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-diagrama-2))

Tres reglas evitan casi todos los tropiezos del primer día:

1. **Cada id es único** en la página y se escribe igual en los dos lados: `"hora"` en la interfaz es `input$hora` en el servidor. Un error de tipeo no avisa; el gráfico simplemente no aparece.
2. **`input` no se escribe.** `input$hora <- 9` da error. Para cambiar el valor de un control desde el servidor existen funciones como `updateSliderInput()`, que verás en el capítulo 12.
3. **Lo que no va dentro de `server` se ejecuta una sola vez** al arrancar, y lo comparten todas las sesiones. Por eso leer los datos va arriba, fuera del servidor: el archivo se lee una vez y no una por visitante.

¿Qué pasa por la red cuando alguien abre la aplicación? Primero una petición normal de una página web por **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto): el navegador pide la dirección y el servidor responde con el HTML de la interfaz y el archivo `shiny.js`. Después `shiny.js` abre un **WebSocket** (enchufe web), una conexión que queda abierta en los dos sentidos. Por ahí viajan, como mensajes cortos en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), los valores de las entradas hacia el servidor y las salidas ya calculadas hacia el navegador.

*Diagrama: **El flujo de una aplicación Shiny.** Tres participantes: Gabriela, su navegador con `shiny.js` y la sesión de R en el servidor. De ① a ④, el arranque: pedir la página por HTTP, recibir el HTML y abrir el WebSocket. De ⑤ a ⑧, el primer cálculo: el navegador manda todos los valores iniciales (morado), el servidor corre todas las salidas y devuelve el gráfico como imagen PNG y el texto (rosa). De ⑨ a ⑬, cada cambio: viaja solo el valor nuevo, se recalcula solo lo que depende de él y vuelve solo esa salida. La página nunca se recarga.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-diagrama-3))

Este diseño explica dos cosas que vas a notar enseguida. La primera: la aplicación responde rápido aunque la página no se recargue, porque por el WebSocket viaja muy poco. La segunda: si el servidor está ocupado con un cálculo largo, la página se pone gris y espera, porque cada sesión corre en un proceso de R que hace una cosa a la vez. El capítulo 12 trata ese problema con caché y tareas asíncronas.

## Entradas: deslizadores, listas, fechas y archivos

Una **entrada** (*input*) es un control que la persona usa y cuyo valor llega al servidor. Todas se crean con una función que termina en `Input` (o parecida) y comparten los dos primeros argumentos: el id (`inputId`) y la etiqueta que se ve (`label`). El resto depende del control.

| Función | Qué muestra | Qué recibe el servidor |
|---|---|---|
| `sliderInput()` | Deslizador; con dos valores, un rango | Un número, o dos |
| `selectInput()` | Lista desplegable; con `multiple = TRUE`, varias | Texto (un vector si son varias) |
| `radioButtons()` | Una opción entre pocas, a la vista | Texto |
| `checkboxInput()` | Una casilla de sí o no | `TRUE` o `FALSE` |
| `checkboxGroupInput()` | Varias casillas | Vector de texto, o `NULL` |
| `numericInput()`, `textInput()` | Caja para escribir | Número (o `NA` si está vacía), texto |
| `dateInput()`, `dateRangeInput()` | Calendario; con rango, dos fechas | Uno o dos objetos `Date` |
| `fileInput()` | Botón para subir un archivo | Un data frame con nombre, tamaño, tipo y ruta |
| `actionButton()` | Un botón | Cuántas veces se pulsó |

La columna de la derecha es la que más importa, porque es donde aparecen los errores. Una lista desplegable siempre devuelve **texto**, aunque sus opciones parezcan números: si las opciones son los meses `1:12`, el servidor recibe `"7"` y hay que convertirlo. Una caja numérica vacía devuelve `NA`, no cero. Una lista múltiple sin nada elegido devuelve `NULL`, y `v[v$barrio %in% NULL, ]` deja la tabla vacía sin avisar. Las fechas, en cambio, llegan ya como `Date` y se comparan directo con una columna de fechas.

> **Imagínalo así.** Las entradas son como los formularios de una oficina. Un formulario con casillas «sí» o «no» devuelve una cruz; uno con «marque todas las que correspondan» puede volver con varias o con ninguna; una línea en blanco para escribir puede volver vacía. Quien procesa el formulario tiene que saber qué forma tiene cada respuesta antes de usarla. En Shiny, quien procesa es el servidor.

Una costumbre útil es separar lo que ve la persona de lo que recibe el código. En `selectInput()` y `radioButtons()`, un vector con nombres hace las dos cosas: `choices = c("Abonados" = "abonado", "Ocasionales" = "ocasional")` muestra «Abonados» y entrega `"abonado"`, que es como está escrito en la columna `usuario` después de la limpieza. La interfaz habla como la gente y el código como los datos.

> **Laboratorio interactivo: Galería de entradas: qué recibe el servidor**
>
> Elige una entrada, úsala y mira lo que llegaría a `input$…` en el servidor, impreso como lo mostraría la consola de R. Prueba los casos que rompen aplicaciones: desmarca todas las estaciones de la lista múltiple, borra la caja numérica y pulsa el botón varias veces.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-lab-3

Dos entradas merecen una nota aparte. `fileInput()` no entrega el contenido del archivo sino un data frame con una fila por archivo y una columna `datapath`, la ruta temporal donde el servidor lo guardó; se lee con `read.csv(input$archivo$datapath)`. Y `actionButton()` no entrega «verdadero» al pulsarlo, sino un contador que sube. El número casi nunca importa: importa que cambie, y para eso existen `observeEvent()` y `bindEvent()`, que verás en el capítulo 11. Subir archivos y validar lo que llega es tema del capítulo 12.

## Salidas: gráficos, tablas y texto

Una **salida** (*output*) se declara en dos lugares que trabajan en pareja. En la interfaz, una función `*Output()` reserva el hueco; en el servidor, la función `render*()` correspondiente llena `output$id` con el código que produce el contenido.

| En la interfaz | En el servidor | Qué produce |
|---|---|---|
| `plotOutput("g")` | `output$g <- renderPlot({ … })` | Un gráfico de R base o de ggplot2, enviado como imagen |
| `tableOutput("t")` | `output$t <- renderTable({ … })` | Una tabla HTML simple a partir de un data frame |
| `textOutput("x")` | `output$x <- renderText({ … })` | Texto corto dentro de la página |
| `verbatimTextOutput("p")` | `output$p <- renderPrint({ … })` | Lo que R imprimiría en la consola, en monoespaciado |
| `uiOutput("u")` | `output$u <- renderUI({ … })` | Más interfaz, armada en el servidor (capítulo 12) |

Cada `render*()` hace dos trabajos. Primero corre tu bloque de código, que puede tener muchas líneas, y se queda con el último valor. Después lo convierte en algo que el navegador entiende: `renderPlot()` abre un dispositivo gráfico del tamaño exacto del hueco, dibuja y manda un PNG; `renderTable()` convierte el data frame en HTML; `renderText()` pega el resultado como texto. Por eso dentro de `renderPlot()` se dibuja (con `barplot()` o devolviendo un ggplot) y no se guarda ningún archivo.

Los htmlwidgets del capítulo 08 traen su propia pareja: `plotly::plotlyOutput()` con `renderPlotly()`, `leaflet::leafletOutput()` con `renderLeaflet()`, `DT::DTOutput()` con `DT::renderDT()`. Se usan igual, y dentro de Shiny ganan algo que fuera no tenían: lo que la persona hace en el widget (un clic en el mapa, una fila elegida en la tabla) vuelve al servidor como una entrada más.

> **Laboratorio interactivo: Una aplicación de los viajes que corre en la página con Shinylive**
>
> La aplicación lee la muestra de 496 viajes, la limpia con la regla del curso (quedan 486) y muestra cuántos viajes hay, su duración mediana, los viajes por hora de salida y las estaciones con más salidas. Ábrela, mueve el deslizador de la hora y cambia el barrio: todo se rehace sin que la página se recargue. Debajo del botón puedes leer el código completo.
>
> Shinylive es un servicio gratuito de Posit que corre la aplicación en tu navegador con webR; no hay servidor. La app lee la muestra de 496 viajes (`viajes.csv`) y `estaciones.csv`, que viajan junto con el código.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-lab-1

Mira el código de la aplicación del laboratorio: las cuatro salidas llaman a la misma función `elegidos()`, que filtra los viajes según las tres entradas. Funciona, pero cada vez que algo cambia la tabla se filtra cuatro veces, una por salida. Con 486 viajes no se nota. Con los 72.283 del archivo completo y diez salidas, sí. El capítulo 11 resuelve justo eso con `reactive()`.

## Diseño de la página con bslib

`fluidPage()` pone los controles uno debajo del otro. Para una herramienta que Ernesto use todos los días hace falta orden: los filtros a un costado, los números grandes arriba, cada gráfico en su recuadro, colores que no parezcan de prueba. Eso lo da **bslib**, el paquete de Posit que lleva a Shiny las piezas de **Bootstrap** (el sistema de diseño web más usado para páginas que se acomodan a la pantalla) en su versión 5.

> **Imagínalo así.** Armar una página con bslib es como amoblar una casa con muebles modulares. No fabricas cada repisa: eliges un armazón (una casa con barra lateral, una con pestañas), colocas módulos estándar (tarjetas, cajas de valor, columnas) y al final pintas todo de un color. Los módulos encajan entre sí y se reacomodan solos cuando cambias de pieza, que aquí es cambiar de la pantalla grande al celular.

Las piezas que vas a usar casi siempre:

- **`page_sidebar()`**: una página con título arriba y una **barra lateral** (*sidebar*) para los controles. En el celular, la barra se pliega detrás de un botón. Para aplicaciones con varias vistas está `page_navbar()`, con una **barra de navegación** (*navbar*) y una pestaña por vista.
- **`card()`**: una **tarjeta** (*card*), un recuadro con borde que agrupa una salida y su título (`card_header()`). Puede crecer a pantalla completa con un clic si le pasas `full_screen = TRUE`.
- **`value_box()`**: una **caja de valor** (*value box*) para un número grande con su etiqueta: viajes, duración mediana, estaciones vacías.
- **`layout_columns()`**: reparte lo que contiene en columnas que se apilan cuando no caben.
- **`bs_theme()`**: el **tema** (*theme*) de toda la página. `bs_theme(primary = "#7a3fc4")` cambia el color principal; `bs_theme(bootswatch = "minty")` aplica uno de los temas listos de Bootswatch; `base_font = font_google("Inter")` cambia la fuente.

*Diagrama: **Una página de bslib y el código que la arma.** A la izquierda, lo que ve Ernesto: el título arriba, la barra lateral morada con tres entradas, tres cajas de valor en fila (rosa) y dos tarjetas (azul) con el gráfico y la tabla. A la derecha, el código con el mismo color en cada función. Leído de arriba abajo, el código dibuja la página de afuera hacia adentro: cada función devuelve HTML que la de afuera envuelve.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-diagrama-4))

Un detalle que conviene saber pronto: por omisión `page_sidebar()` hace que el contenido llene el alto de la ventana y reparte ese alto entre las tarjetas. Con dos o tres tarjetas queda bien; con más, cada gráfico queda aplastado. `page_sidebar(fillable = FALSE)` devuelve el comportamiento de una página normal, que crece hacia abajo y se recorre con la rueda del ratón.

> **Laboratorio interactivo: Edita la interfaz y mira la aplicación recargarse**
>
> El editor de Shinylive con una aplicación pequeña: la tabla de estaciones de RiberaBici filtrada por barrio y por capacidad. Cambia la interfaz y pulsa ▶ (o Ctrl+Shift+Enter) para volver a correrla. Ideas: cambia el título; cambia `primary` por otro color o agrega `bootswatch = "minty"` dentro de `bs_theme()`; agrega `radioButtons()` o `checkboxInput()` a la barra lateral; envuelve la tabla en `card(full_screen = TRUE, …)`; borra una coma y lee el error.
>
> Shinylive es un servicio gratuito de Posit que corre la aplicación en tu navegador con webR; no hay servidor. La app lee la muestra de 496 viajes (`viajes.csv`) y `estaciones.csv`, que viajan junto con el código.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/10-primera-app-shiny.html#10-lab-2

### Práctica (en la terminal): Tu primera aplicación Shiny en tu equipo

Vas a correr en tu computador una versión de la aplicación con los 72.283 viajes completos, con hora, barrio y fechas. Necesitas R, RStudio o Positron y la carpeta `~/bicis` con `datos/` del capítulo 01.

1. En la consola de R, instala los dos paquetes (una sola vez): `install.packages(c("shiny", "bslib"))`.
2. Crea la carpeta `~/bicis/app-viajes` y, dentro, el archivo `limpiar.R` con la regla de limpieza del curso:

```
# ~/bicis/app-viajes/limpiar.R
limpiar <- function(v) {
  v <- v[!duplicated(v), ]                       # duplicados exactos
  v <- v[v$estacion_origen != "E99", ]           # movimientos del taller
  v <- v[!is.na(v$fin), ]                        # bicis sin devolver
  v$inicio <- as.POSIXct(v$inicio, tz = "UTC")
  v$fin <- as.POSIXct(v$fin, tz = "UTC")
  r <- v$estacion_destino == "E17" & v$estacion_origen != "E17" &
    v$inicio >= as.POSIXct("2026-05-04", tz = "UTC") &
    v$inicio < as.POSIXct("2026-05-18", tz = "UTC")
  v$fin[r] <- v$fin[r] + 3600                    # el reloj atrasado de E17
  v$usuario <- tolower(trimws(v$usuario))
  v$duracion_min <- as.numeric(difftime(v$fin, v$inicio, units = "mins"))
  v <- v[v$duracion_min >= 1 & v$duracion_min <= 720, ]
  v$anio_nacimiento[v$anio_nacimiento == 1900] <- NA
  v
}
```

3. En la misma carpeta, crea `app.R`:

```
# ~/bicis/app-viajes/app.R
library(shiny)
library(bslib)

source("limpiar.R")
estaciones <- read.csv("../datos/estaciones.csv")
viajes <- limpiar(read.csv("../datos/viajes.csv", na.strings = ""))
viajes$hora <- as.integer(format(viajes$inicio, "%H"))
viajes$barrio <- estaciones$barrio[match(viajes$estacion_origen,
                                         estaciones$estacion_id)]

ui <- page_sidebar(
  title = "Viajes de RiberaBici",
  theme = bs_theme(primary = "#7a3fc4"),
  sidebar = sidebar(
    sliderInput("horas", "Hora de salida", min = 6, max = 23,
                value = c(6, 23), step = 1),
    selectInput("barrio", "Barrio de origen",
                choices = c("Todos", sort(unique(estaciones$barrio)))),
    dateRangeInput("fechas", "Período", start = "2026-03-01",
                   end = "2026-08-31", language = "es", separator = "a")
  ),
  layout_columns(
    value_box("Viajes", textOutput("n_viajes")),
    value_box("Duración mediana", textOutput("mediana"))
  ),
  card(card_header("Viajes por hora de salida"), plotOutput("por_hora"))
)

server <- function(input, output) {
  elegidos <- function() {
    dia <- as.Date(viajes$inicio)
    v <- viajes[viajes$hora >= input$horas[1] & viajes$hora <= input$horas[2] &
                  dia >= input$fechas[1] & dia <= input$fechas[2], ]
    if (input$barrio != "Todos") v <- v[v$barrio == input$barrio, ]
    v
  }
  output$n_viajes <- renderText(format(nrow(elegidos()), big.mark = ".",
                                             decimal.mark = ","))
  output$mediana <- renderText({
    m <- median(elegidos()$duracion_min)
    paste(format(round(m, 2), decimal.mark = ","), "min")
  })
  output$por_hora <- renderPlot({
    barplot(table(factor(elegidos()$hora, levels = 6:23)),
            col = "#7a3fc4", border = NA, las = 1,
            xlab = "Hora de salida", ylab = "Viajes")
  })
}

shinyApp(ui, server)
```

4. Córrela. En RStudio o Positron, abre `app.R` y pulsa el botón «Run App» (en Positron, el triángulo de ejecutar con la opción de aplicación). Desde la consola de R sirve `shiny::runApp("~/bicis/app-viajes")`. Desde una terminal, con el mismo comando en cualquier sistema:

```
Rscript -e "shiny::runApp('~/bicis/app-viajes', launch.browser = TRUE)"
```

5. Mira la consola: dice `Listening on http://127.0.0.1:` y un número de puerto. Esa es la dirección local de tu aplicación. Ábrela en otra pestaña y mueve los controles en las dos.
6. Para detenerla, pulsa Esc en la consola (o Ctrl+C en la terminal). Recarga la página: ya no responde.

**Qué observar:** con todo el período y todos los barrios, la caja de viajes dice 70.796 y la mediana 18,65 min, las cifras de referencia del curso. Elige Las Lomas: 10.013 viajes. La hora pico de la mañana aparece entre las 7 y las 8. Mientras la aplicación corre, la consola de R queda ocupada: ese proceso de R **es** el servidor, y cada pestaña que abres es una sesión distinta dentro de él. Al detenerlo, la página se pone gris porque el WebSocket se cerró.

> **En la práctica.** Gabriela corrió la aplicación en su computador y llamó a Ernesto para mostrársela en una videollamada. A los cinco minutos él mismo había confirmado, moviendo la hora, lo que Gabriela vio en la matriz origen-destino del capítulo 03: entre las 6 y las 10 de la mañana salen muchos viajes de Las Lomas y casi ninguno llega. Le pidió la dirección para usarla él mismo, y ahí apareció el límite: `127.0.0.1` es el computador de Gabriela, y nadie más puede abrirla. Publicarla es el tema del capítulo 13. Mientras tanto, Gabriela anotó las dos cosas que Ernesto preguntó y la aplicación no respondía: las llegadas (no solo las salidas) y el balance por estación.

## Shiny para Python: la misma idea en otro lenguaje

Desde 2022 existe **Shiny para Python** (*Shiny for Python*), también de Posit. No es una traducción línea por línea sino la misma arquitectura: una interfaz declarada, un servidor que responde, el mismo WebSocket y el mismo modelo reactivo que verás en el capítulo 11. Las funciones de bslib están incluidas desde el principio con nombres casi iguales (`ui.page_sidebar`, `ui.card`, `ui.value_box`).

Cambian tres cosas de forma, todas propias de Python. Las entradas se leen **llamándolas**: `input.horas()` en lugar de `input$horas`. Las salidas no se asignan a una lista: se escribe una función con el nombre del id y se la marca con un **decorador** (*decorator*), una línea con `@` arriba de la función, como `@render.plot`. Y el gráfico lo dibuja matplotlib (u otra biblioteca de Python) en lugar de R.

```
# R
output$n_viajes <- renderText(nrow(elegidos()))

# Python
@render.text
def n_viajes():
    return len(elegidos())
```

Hay además un modo abreviado, **Shiny Express**, donde la interfaz y el servidor se mezclan en un solo guion. Es cómodo para prototipos; para aplicaciones que crecen, la forma con `App(app_ui, server)` se parece más a la de R y se ordena mejor. ¿Cuál conviene? Si el análisis ya está en R (modelos, gráficos de ggplot2, paquetes de CRAN), Shiny para R; si el equipo y sus bibliotecas viven en Python, Shiny para Python, sin cambiar de modelo mental. El lenguaje en sí está en [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html).

### Práctica (en la terminal): La misma aplicación en Shiny para Python

Vas a correr la aplicación de los viajes escrita en Python, con un deslizador de horas, una caja de valor y el gráfico por hora. Necesitas Python 3.10 o posterior y la carpeta `~/bicis/datos` del capítulo 01.

1. Crea la carpeta `~/bicis/app-py`, entra en ella desde una terminal y crea un entorno virtual con los paquetes:

```
# Windows
cd $HOME\Documents\bicis\app-py
python -m venv .venv
.venv\Scripts\activate
pip install shiny pandas matplotlib

# macOS y Linux
cd ~/bicis/app-py
python3 -m venv .venv
source .venv/bin/activate
pip install shiny pandas matplotlib
```

2. Guarda este `app.py` en la carpeta:

```
# ~/bicis/app-py/app.py: la misma idea en Shiny para Python
import pandas as pd
import matplotlib.pyplot as plt
from shiny import App, render, ui

viajes = pd.read_csv("../datos/viajes.csv", parse_dates=["inicio", "fin"])
viajes = viajes.drop_duplicates()
viajes = viajes[(viajes["estacion_origen"] != "E99") & viajes["fin"].notna()].copy()
reloj = ((viajes["estacion_destino"] == "E17") & (viajes["estacion_origen"] != "E17")
         & viajes["inicio"].between("2026-05-04", "2026-05-17 23:59:59"))
viajes.loc[reloj, "fin"] += pd.Timedelta(hours=1)
viajes["duracion_min"] = (viajes["fin"] - viajes["inicio"]).dt.total_seconds() / 60
viajes = viajes[viajes["duracion_min"].between(1, 720)]
viajes["hora"] = viajes["inicio"].dt.hour

app_ui = ui.page_sidebar(
    ui.sidebar(
        ui.input_slider("horas", "Hora de salida", min=6, max=23, value=(6, 23)),
    ),
    ui.value_box("Viajes", ui.output_text("n_viajes")),
    ui.card(ui.card_header("Viajes por hora de salida"), ui.output_plot("por_hora")),
    title="Viajes de RiberaBici (Python)",
)

def server(input, output, session):
    def elegidos():
        desde, hasta = input.horas()
        return viajes[viajes["hora"].between(desde, hasta)]

    @render.text
    def n_viajes():
        return f"{len(elegidos()):,}".replace(",", ".")

    @render.plot
    def por_hora():
        conteo = elegidos()["hora"].value_counts().sort_index()
        fig, ax = plt.subplots()
        ax.bar(conteo.index, conteo.values, color="#7a3fc4")
        ax.set_xlabel("Hora de salida")
        ax.set_ylabel("Viajes")
        return fig

app = App(app_ui, server)
```

3. Córrela con recarga automática y abre la dirección que imprime (por omisión, `http://127.0.0.1:8000`):

```
shiny run --reload app.py
```

4. Con la aplicación abierta, cambia el título en `app.py` y guarda: la página se recarga sola. Detén el servidor con Ctrl+C.

**Qué observar:** la caja de viajes marca 70.796, igual que la aplicación de R, porque la limpieza es la misma regla escrita con pandas. Compara los dos archivos: `ui.page_sidebar` frente a `page_sidebar`, `input.horas()` frente a `input$horas`, `@render.text` frente a `output$n_viajes <- renderText()`. La forma cambia; la arquitectura (interfaz, servidor, ids que los unen) es idéntica.

## La idea clave

Una aplicación Shiny son dos declaraciones y un cable. La interfaz dice qué se ve: entradas con un id y huecos de salida con otro. El servidor dice cómo se calcula cada salida a partir de `input`. El id une las dos partes, y Shiny se encarga de la red: un WebSocket que lleva cada cambio y trae cada resultado, sin recargar la página. Con bslib la página toma forma de herramienta (barra lateral, tarjetas, cajas de valor, un tema), y la misma idea existe en Python. Lo que todavía no sabes es **cómo decide Shiny qué volver a calcular**: eso es la reactividad, el capítulo siguiente.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `ui` y `server` en una aplicación Shiny?**
  Respuesta: `ui` es un objeto que describe la página (se convierte en HTML una vez); `server` es una función que Shiny llama una vez por sesión y que contiene el código que calcula cada salida a partir de `input`.
- **Escribiste `plotOutput("grafico")` en la interfaz y `output$grafica <- renderPlot(...)` en el servidor. ¿Qué pasa?**
  Respuesta: El hueco del gráfico queda vacío y no aparece ningún error: los ids no coinciden, así que Shiny no sabe que esa salida va en ese hueco.
- **¿Por qué conviene leer el archivo de viajes fuera de la función `server`?**
  Respuesta: Porque lo que está fuera se ejecuta una sola vez al arrancar y lo comparten todas las sesiones; dentro del servidor, se leería una vez por cada persona que abra la aplicación.
- **Una `selectInput()` tiene como opciones los números del 1 al 12. ¿Qué tipo de valor recibe el servidor?**
  Respuesta: Texto, por ejemplo `"7"`. Las listas desplegables siempre devuelven texto; hay que convertirlo con `as.integer()` antes de comparar con una columna numérica.
- **¿Qué viaja por el WebSocket cuando la persona mueve un deslizador?**
  Respuesta: Solo el valor nuevo de esa entrada, como un mensaje JSON corto. De vuelta viajan solo las salidas que dependen de ella, ya calculadas (un gráfico como imagen, un texto).
- **¿En qué caso no conviene publicar con Shinylive?**
  Respuesta: Cuando los datos son confidenciales o muy grandes: con Shinylive la aplicación y sus datos se descargan al navegador de cada visitante. También si necesita paquetes que no existen para webR o conectarse a una base de datos interna.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué se diferencia un WebSocket de una petición HTTP normal, y qué es el «apretón de manos» (*handshake*) con que empieza?
   Pista: busca «WebSocket upgrade header» y el [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455).
2. ¿Qué es httpuv y qué trabajo hace por debajo de Shiny?
   Pista: busca el paquete en CRAN y quién lo mantiene.
3. ¿Qué son los puntos de quiebre (*breakpoints*) de Bootstrap y a qué ancho se pliega la barra lateral de `page_sidebar()`?
   Pista: documentación de Bootstrap 5, «Breakpoints».
4. ¿Por qué una aplicación en Shinylive no puede leer libremente una dirección web de otro sitio? Investiga qué es CORS.
   Pista: «Cross-Origin Resource Sharing».
5. ¿Cómo se escriben en JSON un número, un texto, una lista y un objeto con nombres? Compáralo con una lista de R.
   Pista: json.org.

## Para saber más

### Para saber más

- [Mastering Shiny, capítulo 1: tu primera aplicación](https://mastering-shiny.org/basic-app.html) · lectura
- [Primeros pasos con Shiny para R (Posit)](https://shiny.posit.co/r/getstarted/) · guía
- [bslib: diseños, tarjetas y temas](https://rstudio.github.io/bslib/) · documentación
- [Shiny para Python](https://shiny.posit.co/py/) · documentación
