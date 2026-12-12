---
titulo: "Aplicaciones grandes: módulos, estado y rendimiento"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aplicaciones grandes: módulos, estado y rendimiento

*La aplicación de Gabriela ya tiene seiscientas líneas en un solo archivo y Ernesto quiere ver tres estaciones lado a lado. Este capítulo enseña a partirla en módulos con su propio espacio de nombres, a validar lo que entra, a subir y descargar archivos, a no calcular dos veces lo mismo y a ordenar el proyecto para que pueda seguir creciendo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html.

Gabriela Rondón abrió su `app.R` un lunes y tuvo que bajar hasta la línea 612 para encontrar el gráfico que quería cambiar. La aplicación de los viajes había empezado en el capítulo 10 con tres filtros y un gráfico por hora; ahora tenía también el tipo de usuario, una tabla, un mapa, la búsqueda con `debounce()` del capítulo 11 y tres pestañas. Funcionaba, pero cada cambio daba miedo.

Esa mañana Ernesto Salas, el jefe de operaciones, volvió sobre lo que había quedado pendiente en el capítulo 10, las llegadas y el balance, con un pedido que parecía fácil: «Quiero ver tres estaciones lado a lado, cada una con su selector, sus salidas, sus llegadas y su balance: Mirador, Ciudad Universitaria y Puerto Nuevo». Gabriela copió el bloque de la tarjeta tres veces. La primera funcionó; la segunda y la tercera no respondían. Las tres tenían un selector que se llamaba `"estacion"`.

Este capítulo es sobre lo que pasa cuando una aplicación Shiny crece: cómo partirla sin que las piezas choquen, cómo protegerla de lo que el usuario escribe o sube, cómo no recalcular lo que ya se calculó y cómo ordenar los archivos. El grafo reactivo del capítulo 11 sigue siendo el motor; aquí se aprende a construir encima de él sin enredarse.

## Módulos de Shiny: espacios de nombres y comunicación entre módulos

> **Imagínalo así.** En un edificio hay veinte apartamentos y en cada uno vive alguien que se llama «la familia». Si el cartero recibe una carta para «la familia», no sabe a qué puerta llevarla. Por eso cada carta lleva el número del apartamento delante: «3-B, la familia». Dentro del apartamento nadie se llama a sí mismo «3-B»; el número solo importa afuera, para que el cartero no se equivoque.

En una página web, cada elemento que Shiny conecta tiene un **identificador** (*id*), y el id tiene que ser único en toda la página. Cuando Gabriela copió la tarjeta, la página quedó con tres desplegables `estacion`: el navegador encuentra el primero y Shiny lee un solo `input$estacion`. Es la carta sin número de apartamento.

Un **módulo de Shiny** (*Shiny module*) resuelve eso. Es un par de funciones, una para la interfaz y otra para el servidor, que se escriben una vez y se llaman tantas veces como haga falta, cada vez con un id distinto. La pieza clave es el **espacio de nombres** (*namespace*): la función `NS(id)` devuelve otra función que le pega el id delante a cada nombre, con un guion. `NS("lomas")("estacion")` da `"lomas-estacion"`.

```
tarjetaUI <- function(id, opciones, inicial) {
  ns <- NS(id)                            # ns("estacion") -> "lomas-estacion"
  wellPanel(
    selectInput(ns("estacion"), "Estación", opciones, selected = inicial),
    tableOutput(ns("cifras"))
  )
}

tarjetaServer <- function(id, totales) {
  moduleServer(id, function(input, output, session) {
    fila <- reactive({
      req(input$estacion)                 # dentro del módulo, sin prefijo
      totales[totales$estacion_id == input$estacion, ]
    })
    output$cifras <- renderTable(fila())
    fila                                  # lo que el módulo devuelve
  })
}
```

Dos reglas hacen que funcione. En la interfaz, **todo id pasa por `ns()`**: si uno se escapa, ese elemento vuelve a ser compartido. En el servidor, `moduleServer(id, ...)` hace la traducción inversa: el código escribe `input$estacion` y `output$cifras`, y Shiny los busca como `lomas-estacion` y `lomas-cifras`. El módulo no sabe cuántas veces se usa ni qué id le tocó; por eso se puede reutilizar.

*Diagrama: **Un módulo y su espacio de nombres.** A la izquierda, en morado (el color de Shiny en el curso), las dos funciones del módulo escritas una sola vez: la interfaz usa `ns()` para cada id y el servidor escribe los nombres sin prefijo. Al centro, las tres llamadas con los ids `lomas`, `universidad` y `puerto`, y los ids que produce cada una en la página. A la derecha, el navegador: seis ids distintos y ningún choque. Abajo, la traducción que hace `moduleServer` entre `input$estacion` y `input[["lomas-estacion"]]`.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-diagrama-1))

En la aplicación, la interfaz y el servidor llaman al módulo con el **mismo** id. Si la interfaz dice `tarjetaUI("lomas", ...)` y el servidor `tarjetaServer("lomas", ...)`, quedan conectados; si los ids no coinciden, la tarjeta se dibuja pero nunca responde, y Shiny no avisa.

```
ui <- fluidPage(
  fluidRow(
    column(4, tarjetaUI("lomas", opciones, "E10")),
    column(4, tarjetaUI("universidad", opciones, "E06")),
    column(4, tarjetaUI("puerto", opciones, "E24"))
  )
)
server <- function(input, output, session) {
  tarjetaServer("lomas", totales)
  tarjetaServer("universidad", totales)
  tarjetaServer("puerto", totales)
}
```

> **Laboratorio interactivo: Un módulo reutilizado tres veces en la misma página, con su espacio de nombres a la vista**
>
> Arriba, sin cargar nada: cambia el id de una tarjeta y mira los dos ids que produce; pon dos iguales, o pasa a «Sin módulo», y mira el choque. Abajo, abre la aplicación de verdad: tres tarjetas con las cifras del período (E10 pierde 1.399 bicis; E06 gana 100), un botón que agrega una cuarta con `insertUI` y la lista de todas las entradas que ve el servidor principal, cada una con su prefijo. Con «Abrir con el editor», cambia el módulo y mira cómo cambian las tres tarjetas a la vez.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-lab-1

### Cómo se hablan los módulos

Un tablero real no es una tarjeta repetida: es un módulo de filtros, uno de mapa, uno de gráfico y uno de tabla, y los tres últimos dependen de lo que se elige en el primero. La tentación es que el mapa lea `input[["filtros-barrio"]]` directamente. Funciona, pero ata el mapa al nombre interno de otro módulo: si alguien cambia el id del filtro, el mapa deja de funcionar sin que nada lo indique.

La forma que recomienda la documentación de Shiny es más simple y más segura: **los datos bajan como argumentos y suben como valor de retorno**. El módulo de filtros devuelve una expresión reactiva; el servidor principal la recibe y se la pasa a los demás.

```
server <- function(input, output, session) {
  datos <- filtrosServer("filtros", viajes)   # devuelve reactive(...)
  mapaServer("mapa", datos)                    # se pasa sin paréntesis
  horasServer("horas", datos)
}
```

El detalle que más errores causa está en los paréntesis. Se pasa `datos`, el reactivo, y dentro del módulo se lee `datos()`. Si se pasara `datos()`, el módulo recibiría el valor de ese momento y nunca se enteraría de los cambios: el mapa quedaría congelado en la primera selección.

*Diagrama: **Comunicación entre módulos.** Arriba, el servidor principal, que llama a tres módulos (①). El de filtros devuelve el reactivo con los datos filtrados (②, la flecha morada que sube) y el servidor se lo pasa como argumento, sin paréntesis, a los módulos del mapa y de las horas (③). Los dos lo leen con paréntesis y comparten el mismo cálculo: el filtro corre una sola vez aunque lo usen dos módulos. Abajo, la regla: nada de variables globales ni de leer las entradas de otro módulo.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-diagrama-2))

Lo que se devuelve puede ser un reactivo o una lista de reactivos (`list(datos = datos, estacion = estacion)`). Lo que un módulo no debe hacer es escribir en una variable global con `<<-` para que otro la lea: el grafo reactivo no ve esa dependencia y la segunda pieza no se actualiza. Si dos módulos necesitan escribir sobre el mismo estado, el servidor principal crea un `reactiveVal()` y se lo pasa a los dos, que lo leen y lo cambian a la vista de todos.

## Interfaces dinámicas: `renderUI` e `insertUI`

Hasta aquí la interfaz era fija: se declara en `ui` y no cambia. A veces la forma de la página depende de lo que el usuario elige. Shiny ofrece tres herramientas, de la más liviana a la más poderosa:

- **Actualizar una entrada que ya existe** con las funciones `update*`: `updateSelectInput()`, `updateSliderInput()`. Cambian las opciones o el valor sin redibujar nada. Es lo primero que hay que probar: si al elegir un barrio solo deben cambiar las estaciones del segundo desplegable, basta con `updateSelectInput()`.
- **`renderUI()` con `uiOutput()`**: el servidor construye un trozo de interfaz con las mismas funciones de `ui` y lo manda a la página. Cada vez que se invalida, el trozo se reconstruye entero, y lo que el usuario había escrito o elegido adentro se pierde.
- **`insertUI()` y `removeUI()`**: agregan o quitan piezas en un lugar de la página (un selector CSS, como `"#extra"`) sin tocar lo demás. Son las que usa el botón «Agregar otra tarjeta» del laboratorio, junto con una llamada nueva a `tarjetaServer()` con un id nuevo.

Para mostrar u ocultar algo según una entrada, sin pasar por el servidor, existe `conditionalPanel()`, que evalúa una condición en JavaScript dentro del navegador.

> **En la práctica.** **El desplegable que llegaba vacío.** La primera versión del botón «Agregar otra tarjeta» insertaba la tarjeta con un selector sin opciones y le cargaba las estaciones desde el servidor con `updateSelectInput()`. La cuarta tarjeta aparecía vacía. El mensaje de actualización salía hacia el navegador antes de que el selector nuevo existiera allí, y se perdía sin error. Gabriela pasó las opciones como argumento de `tarjetaUI()`, para que la interfaz naciera completa, y el problema desapareció. La regla que anotó: lo que se inserta con `insertUI()` debe llegar armado; las funciones `update*` son para entradas que ya existen.

## Validar entradas y mostrar errores con `req()` y `validate()`

> **Imagínalo así.** Un buen portero no deja pasar a nadie sin la entrada, pero tampoco grita: si alguien todavía no la tiene, simplemente espera. Si la entrada es falsa, explica por qué no puede pasar. Shiny tiene los dos porteros: uno que espera en silencio y otro que explica.

Cuando la aplicación arranca, `input$estacion` puede ser `NULL` por un instante; si el usuario borra todos los barrios de un filtro, la tabla queda vacía; si sube un archivo con otras columnas, el código de más abajo falla con un mensaje en inglés que nadie entiende. Validar es decidir, en cada caso, qué ve el usuario.

`req()` es el portero silencioso. Si su argumento es `NULL`, `FALSE`, un texto vacío o un vector de largo cero, detiene el reactivo o la salida sin mostrar error: la salida queda en blanco y se vuelve a intentar cuando la entrada cambie. Por dentro lanza un error especial, de la clase `shiny.silent.error`, que Shiny no muestra.

`validate()` con `need()` es el portero que explica. Si la condición es falsa, la salida muestra el mensaje en gris en lugar del gráfico, y todo lo que depende de ese reactivo también:

```
datos <- reactive({
  validate(need(length(input$barrios) > 0, "Elige al menos un barrio."))
  viajes[viajes$barrio %in% input$barrios, ]
})
```

Para avisos que no reemplazan una salida (un archivo guardado, un proceso que tardará), `showNotification()` muestra un recuadro temporal en una esquina. Y si un cálculo puede fallar por causas externas, `tryCatch()` atrapa el error y lo convierte en un mensaje propio. Una regla de seguridad: en un servidor, Shiny oculta el texto de los errores de R con la opción `shiny.sanitize.errors`, para no revelar rutas ni detalles internos; si quieres que el usuario vea un mensaje concreto, lánzalo con `safeError()` o usa `validate()`.

## Subir archivos y ofrecer descargas

Ignacio Peña, de sistemas, exporta cada mes un CSV nuevo de viajes. Ernesto quiere subirlo él mismo a la aplicación, sin esperar a Gabriela, y bajarse los viajes de una estación para revisarlos en una hoja de cálculo. Shiny tiene una entrada y una salida para eso.

`fileInput("archivo", "Viajes del mes", accept = ".csv")` dibuja el botón para elegir un archivo. Cuando el usuario lo sube, `input$archivo` no es el archivo: es un data frame con una fila por archivo y las columnas `name` (el nombre original), `size`, `type` y `datapath`, la ruta temporal donde Shiny lo guardó en el servidor. Se lee desde ahí:

```
viajes_subidos <- reactive({
  req(input$archivo)
  df <- read.csv(input$archivo$datapath, na.strings = "")
  problemas <- validar_viajes(df, estaciones)
  validate(need(length(problemas) == 0, paste(problemas, collapse = "\n")))
  df
})
```

Por omisión, Shiny rechaza archivos de más de 5 MB. El de un mes de RiberaBici pesa alrededor de 1 MB, pero el del semestre pasa de 6 MB; el límite se sube al principio de `app.R` con `options(shiny.maxRequestSize = 30 * 1024^2)` (30 MB). Subirlo mucho es abrir la puerta a que alguien llene la memoria del servidor.

Un archivo subido es la entrada menos confiable de todas: puede tener otras columnas, otro formato de fecha, filas vacías o estaciones que no existen. La función `validar_viajes()` del laboratorio revisa eso y devuelve una lista de problemas en palabras del usuario; `validate()` los muestra.

> **Laboratorio interactivo: Validar el archivo que sube el usuario, con R de verdad**
>
> Elige un archivo de ejemplo (uno bueno, uno al que le falta una columna, uno con fechas día/mes/año, la muestra completa de RiberaBici, uno vacío) y mira qué devuelve `validar_viajes()` y qué mensaje vería el usuario. Carga R y cambia las reglas: por ejemplo, que acepte también el formato día/mes/año, o que avise si hay más de 10 viajes del taller.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-lab-3

La descarga va al revés. `downloadButton("descarga", "Descargar")` en la interfaz y `downloadHandler()` en el servidor, con dos funciones: `filename`, que devuelve el nombre del archivo, y `content`, que recibe una ruta temporal y escribe ahí el contenido. Dentro de un módulo, el id del botón también pasa por `ns()`:

```
output$descarga <- downloadHandler(
  filename = function() paste0("viajes-", input$estacion, ".csv"),
  content = function(archivo) {
    v <- validos[validos$estacion_origen == input$estacion, ]
    write.csv(v, archivo, row.names = FALSE)
  }
)
```

`content` puede escribir cualquier cosa: un CSV, un Excel con writexl, un gráfico con `ggsave()` o un reporte de Quarto generado en el momento con los filtros elegidos, como el del capítulo 09.

### Práctica (en la terminal): Tres tarjetas y una descarga en tu equipo

Vas a armar la aplicación del módulo en `~/bicis/app12`, con una carpeta `R/` que Shiny carga sola. Necesitas los datos del generador del capítulo 01 en `~/bicis/datos/` y el paquete shiny (`install.packages("shiny")`).

Guarda esto como `~/bicis/app12/R/datos.R`:

```
# R/datos.R: funciones puras para preparar los datos (Shiny carga R/ sola)
limpiar <- function(v) {
  v <- v[!duplicated(v) & v$estacion_origen != "E99" & !is.na(v$fin), ]
  v$inicio <- as.POSIXct(v$inicio, tz = "UTC")
  v$fin <- as.POSIXct(v$fin, tz = "UTC")
  reloj <- v$estacion_destino == "E17" & v$estacion_origen != "E17" &
    v$inicio >= as.POSIXct("2026-05-04", tz = "UTC") &
    v$inicio < as.POSIXct("2026-05-18", tz = "UTC")
  v$fin[reloj] <- v$fin[reloj] + 3600
  v$duracion_min <- as.numeric(difftime(v$fin, v$inicio, units = "mins"))
  v[v$duracion_min >= 1 & v$duracion_min <= 720, ]
}

totales_por_estacion <- function(validos, estaciones) {
  ids <- estaciones$estacion_id
  t <- data.frame(estacion_id = ids, barrio = estaciones$barrio,
                  salidas = as.vector(table(factor(validos$estacion_origen, ids))),
                  llegadas = as.vector(table(factor(validos$estacion_destino, ids))))
  t$balance <- t$llegadas - t$salidas
  t
}
```

Guarda esto como `~/bicis/app12/R/mod_tarjeta.R`:

```
# R/mod_tarjeta.R: el módulo de una tarjeta
tarjetaUI <- function(id, opciones, inicial) {
  ns <- NS(id)
  wellPanel(
    selectInput(ns("estacion"), "Estación", opciones, selected = inicial),
    tableOutput(ns("cifras")),
    downloadButton(ns("descarga"), "Descargar sus viajes (CSV)")
  )
}

tarjetaServer <- function(id, totales, validos) {
  moduleServer(id, function(input, output, session) {
    fila <- reactive({
      req(input$estacion)
      totales[totales$estacion_id == input$estacion, ]
    })
    output$cifras <- renderTable(fila()[, c("barrio", "salidas", "llegadas", "balance")])
    output$descarga <- downloadHandler(
      filename = function() paste0("viajes-", input$estacion, ".csv"),
      content = function(archivo) {
        v <- validos[validos$estacion_origen == input$estacion, ]
        write.csv(v, archivo, row.names = FALSE)
      }
    )
    fila
  })
}
```

Y esto como `~/bicis/app12/app.R`:

```
# app12/app.R: tres tarjetas de estación hechas con un módulo
library(shiny)

viajes <- read.csv("../datos/viajes.csv", na.strings = "")
estaciones <- read.csv("../datos/estaciones.csv")
validos <- limpiar(viajes)              # está en R/datos.R
totales <- totales_por_estacion(validos, estaciones)
opciones <- setNames(estaciones$estacion_id,
                     paste(estaciones$estacion_id, estaciones$nombre))

ui <- fluidPage(
  titlePanel("RiberaBici · tres estaciones lado a lado"),
  fluidRow(
    column(4, tarjetaUI("lomas", opciones, "E10")),
    column(4, tarjetaUI("universidad", opciones, "E06")),
    column(4, tarjetaUI("puerto", opciones, "E24"))
  )
)

server <- function(input, output, session) {
  tarjetaServer("lomas", totales, validos)
  tarjetaServer("universidad", totales, validos)
  tarjetaServer("puerto", totales, validos)
}

shinyApp(ui, server)
```

1. En la consola de R (RStudio o Positron), desde `~/bicis`, arranca la aplicación:

```
setwd("~/bicis")
shiny::runApp("app12")
```

2. Cambia la estación de la segunda tarjeta y comprueba que las otras dos no se mueven.
3. Pulsa «Descargar sus viajes (CSV)» en la primera tarjeta y abre el archivo en una hoja de cálculo.
4. Abre las herramientas de desarrollador del navegador (F12), pestaña Elementos, y busca `lomas-estacion`.

**Qué observar:** la tarjeta de E10 Mirador dice 2.894 salidas, 1.495 llegadas y balance −1.399; la de E06, balance 100; la de E24, 143, las mismas cifras de la tabla del curso. El archivo descargado se llama `viajes-E10.csv` y tiene 2.894 filas, los viajes que salieron de esa estación. En el inspector, cada selector tiene su id con prefijo (`lomas-estacion`, `universidad-estacion`, `puerto-estacion`) y el botón de descarga, `lomas-descarga`: `app.R` no hace `source()` de nada, porque Shiny carga solo lo que hay en `R/`.

## Rendimiento: perfilar, `bindCache()` y tareas asíncronas

> **Imagínalo así.** En la cocina de un restaurante, el caldo no se prepara cada vez que alguien pide una sopa: se hace en la mañana y se sirve toda la noche. Y cuando un plato tarda cuarenta minutos en el horno, el cocinero no se queda mirándolo: lo deja ahí y sigue atendiendo los otros pedidos. Shiny tiene las dos ideas: guardar lo ya calculado y no bloquear la cocina con un plato lento.

Una aplicación lenta casi nunca es lenta en todas partes: suele haber un cálculo que se lleva el 90 % del tiempo. Antes de optimizar hay que encontrarlo. **Perfilar** (*profiling*) es medir cuánto tiempo pasa R en cada función mientras la aplicación se usa. El paquete profvis lo hace con una línea, `profvis::profvis(shiny::runApp("app12"))`: usas la aplicación unos segundos, la cierras y profvis muestra un **gráfico de llamas** (*flame graph*), con una barra por función, tan ancha como el tiempo que consumió.

En la aplicación de Gabriela, profvis mostró que casi todo el tiempo de arranque estaba en `read.csv()` de los 72.283 viajes y en `limpiar()`. Las dos cosas se hacen una sola vez, cuando el proceso de R arranca, y no en cada sesión: está bien que estén fuera de `server`. Lo que sí se repetía era otra cosa.

### Guardar lo que ya se calculó: `bindCache()`

El capítulo 11 mostró que un `reactive()` recuerda su último valor y no recalcula mientras sus entradas no cambien. Pero solo recuerda **uno**: si el usuario elige Centro, después Mercado y vuelve a Centro, el cálculo de Centro se repite entero. Y cada usuario conectado tiene sus propios reactivos: diez personas mirando Centro hacen diez veces el mismo cálculo.

`bindCache()` agrega una **caché** (*cache*), una memoria de resultados anteriores. Se le dicen las entradas que forman la **clave** (*cache key*); antes de ejecutar el reactivo, Shiny calcula una huella de esa clave y la busca. Si está, devuelve el resultado guardado sin ejecutar nada; si no, ejecuta, guarda y devuelve.

```
intervalo <- reactive({
  mediana_bootstrap(viajes$duracion_min[viajes$barrio == input$barrio])
}) |> bindCache(input$barrio)
```

*Diagrama: **Cómo decide `bindCache()`.** De izquierda a derecha: las entradas que van en `bindCache(...)` forman la clave; ① Shiny calcula su huella; ② la busca en la caché. Si está (en verde), ③ devuelve el resultado en milisegundos sin ejecutar el cálculo. Si no está, ③ ejecuta el cálculo, que tarda segundos, y ④ guarda la pareja huella-resultado para la próxima. Abajo a la izquierda, dónde vive la caché: en la aplicación, compartida por todas las sesiones, o en cada sesión. Abajo a la derecha, el riesgo de una clave incompleta.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-diagrama-3))

Por omisión la caché es de la **aplicación**: la comparten todas las sesiones de ese proceso de R, así que el segundo usuario que mira Centro recibe el resultado del primero. Vive en memoria con el paquete cachem y un límite de 200 MB; cuando se llena, descarta lo que hace más tiempo no se usa. Con `bindCache(..., cache = "session")` cada usuario tiene la suya, y con `cachem::cache_disk()` sobrevive a un reinicio. `renderPlot()` también acepta `bindCache()`, y entonces guarda la imagen ya dibujada; Shiny agrega el tamaño del gráfico a la clave por su cuenta.

La regla de oro: **en la clave va todo lo que cambia el resultado**. Si el cálculo usa `input$barrio` e `input$mes` y la clave solo lleva el barrio, la caché devolverá el resultado de otro mes con toda tranquilidad. Y si el resultado depende de un archivo que cambia cada noche, la fecha del archivo tiene que ir en la clave.

> **Laboratorio interactivo: `bindCache()` en acción: el mismo cálculo con y sin caché, con el tiempo medido**
>
> Arriba, un recorrido guardado: tres peticiones sin caché, tres con caché y tres con «pedir otra vez». Mira cuáles se calculan y cuáles salen de la caché. Después abre la aplicación de verdad: cambia de barrio, vuelve a uno anterior, cambia el modo y pulsa «Pedir otra vez lo mismo». La tabla mide cada petición y dice si el cálculo corrió.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-lab-2

### No bloquear la cocina: tareas asíncronas

R ejecuta una cosa a la vez. Una aplicación Shiny en un servidor suele ser **un solo proceso de R** que atiende a todos los usuarios conectados: si uno pide un cálculo de veinte segundos, los demás esperan esos veinte segundos aunque solo quieran mover un deslizador. La caché no ayuda con la primera vez.

La salida es la **programación asíncrona** (*asynchronous programming*): mandar el cálculo lento a otro proceso de R y seguir atendiendo. Desde Shiny 1.8.1, la forma recomendada es `ExtendedTask`: se crea con una función que devuelve una **promesa** (*promise*), un valor que todavía no existe pero existirá; el cálculo corre en segundo plano con mirai o future, y cuando termina, las salidas que leen `tarea$result()` se actualizan.

```
tarea <- ExtendedTask$new(function(barrio) {
  mirai::mirai(simular_rebalanceo(barrio), simular_rebalanceo = simular_rebalanceo,
               barrio = barrio)
}) |> bslib::bind_task_button("simular")

observeEvent(input$simular, tarea$invoke(input$barrio))
output$resultado <- renderTable(tarea$result())
```

El botón `bslib::input_task_button("simular", ...)` se desactiva mientras la tarea corre, para que nadie la lance diez veces. Antes de llegar aquí conviene agotar lo barato: calcular una vez fuera de `server`, guardar en caché y, sobre todo, **calcular menos**. El tablero del capítulo 14 no lee los 70.796 viajes: lee un resumen de 2.737 filas preparado antes, y por eso puede correr hasta en el navegador.

### Práctica (en la terminal): Perfila la aplicación con profvis

Vas a medir dónde pasa el tiempo la aplicación de la práctica anterior. Necesitas `install.packages("profvis")`.

1. En la consola de R, desde `~/bicis`, arranca la aplicación dentro de profvis:

```
setwd("~/bicis")
profvis::profvis(shiny::runApp("app12"))
```

2. Cambia la estación de cada tarjeta dos o tres veces y pulsa una descarga.
3. Cierra la pestaña de la aplicación y detén R con Esc (o el botón rojo de la consola). profvis abre su resultado.
4. En la pestaña «Flame Graph», busca las barras más anchas y pasa el ratón por encima.

**Qué observar:** la barra más ancha es la de `read.csv` y `limpiar`, al principio, antes de que se abra la página: es el costo de arranque, que se paga una vez por proceso. Los cambios de estación casi no aparecen, porque solo filtran una tabla de 24 filas. La descarga se ve como una barra de `write.csv`. Si alguna vez una barra de dentro de `server` domina, ahí es donde valen la pena `bindCache()` o un cálculo previo. Los tiempos exactos dependen de tu equipo.

## Extender con JavaScript y CSS

Shiny genera HTML, CSS y JavaScript por ti, pero no te encierra. Todo lo que la página necesite y Shiny no traiga se puede agregar, y hay tres niveles.

El primero es la **apariencia**. bslib, que el capítulo 10 usó para el diseño, cambia el tema completo con `bs_theme(primary = "#5b3d8a", base_font = font_google("Inter"))`, y como Bootstrap está escrito en Sass, los colores se propagan a botones, enlaces y tarjetas. Para un detalle propio, un archivo `www/estilos.css` en la carpeta de la aplicación se sirve en la raíz de la página y se enlaza con `tags$head(tags$link(rel = "stylesheet", href = "estilos.css"))`.

El segundo es **mandar mensajes entre el navegador y R**. Desde JavaScript, `Shiny.setInputValue("tecla", valor)` crea o cambia una entrada que el servidor lee como `input$tecla`, aunque no haya ningún control en la interfaz. En sentido contrario, el servidor llama `session$sendCustomMessage("avisar", list(texto = "Listo"))` y una función de JavaScript registrada con `Shiny.addCustomMessageHandler("avisar", ...)` la recibe:

```
tags$script(HTML("
  document.addEventListener('keydown', e => {
    if (e.key === 'r' && e.altKey) Shiny.setInputValue('atajo_reiniciar', Date.now());
  });
"))
```

Con eso, Alt+R reinicia los filtros: el servidor solo tiene un `observeEvent(input$atajo_reiniciar, ...)`. `Date.now()` asegura que el valor cambie en cada pulsación; si se mandara siempre `TRUE`, Shiny no vería un cambio y el evento no se dispararía.

El tercero es **envolver una biblioteca de JavaScript entera** como un htmlwidget, que es como existen leaflet o plotly (capítulo 08). Es más trabajo, y casi siempre ya existe un paquete que lo hizo. El JavaScript en sí está en el curso de [JavaScript](https://aaramirez.github.io/javascript/temario.html).

## Estructurar el proyecto: golem, rhino o un paquete

Con módulos, funciones de datos, estilos y pruebas, un solo `app.R` ya no alcanza. Hay tres formas comunes de ordenar el proyecto, y en las tres la idea de fondo es la misma.

*Diagrama: **Tres formas de estructurar una aplicación que crece.** A la izquierda, una carpeta con `app.R` y una subcarpeta `R/` con los módulos y las funciones, que Shiny carga sola desde la versión 1.5. Al centro, un paquete de R armado con golem: `DESCRIPTION`, los módulos como `mod_*.R`, las funciones como `fct_*.R`, y la aplicación se instala y se corre con `run_app()`. A la derecha, un proyecto rhino, con `app/view` para los módulos, `app/logic` para lo que no es Shiny, `box::use()` en lugar de `library()`, Sass y pruebas de punta a punta. Abajo, cuándo conviene cada una.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/12-aplicaciones-grandes.html#12-diagrama-4))

- **Carpeta con `R/`.** Es la estructura de la práctica: `app.R` arriba y en `R/` un archivo por módulo y otro con las funciones puras. No exige nada más que Shiny y sirve para la mayoría de las aplicaciones de un equipo pequeño. Se combina bien con renv (capítulo 06) para congelar las versiones de los paquetes.
- **Un paquete de R con golem.** golem, de la empresa ThinkR, arma la aplicación como un paquete: tiene `DESCRIPTION` con sus dependencias, documentación con roxygen2, pruebas con testthat y se verifica con `R CMD check`. `golem::add_module(name = "mapa")` crea el archivo del módulo con su esqueleto. Vale la pena si ya sabes hacer paquetes (capítulo 06) y la aplicación va a vivir años.
- **rhino.** De la empresa Appsilon, organiza el proyecto con el paquete box, que importa funciones con `box::use(app/logic/calculos[resumir])` en lugar de cargar paquetes enteros, y trae Sass, JavaScript con su propio empaquetador, linters y pruebas de punta a punta. Está pensado para equipos grandes, con gente que también escribe frontend.

En las tres se repite lo que hizo Gabriela al partir sus seiscientas líneas: **los módulos se ocupan de la interfaz y de la reactividad; los cálculos viven en funciones puras que no saben nada de Shiny**. Esa separación es la que permite probar la aplicación sin abrirla, que es el tema del capítulo 13.

## La idea clave

Una aplicación Shiny crece sin enredarse cuando se parte en módulos: pares de funciones de interfaz y servidor que se escriben una vez y se usan muchas, cada una con su propio espacio de nombres. Los datos bajan como argumentos y suben como valores de retorno; lo que entra se valida con `req()` y `validate()`; lo que cuesta se mide antes de optimizarlo y, si se repite, se guarda con `bindCache()`. El resto es orden: módulos para la interfaz y funciones puras para los cálculos.

## Pruébate

### Pruébate

- **¿Por qué falló la tarjeta copiada tres veces?**
  Respuesta: Porque los tres desplegables tenían el mismo id, `estacion`. Un id debe ser único en la página; el navegador y Shiny solo atienden a uno de ellos.
- **¿Qué hace `NS("puerto")("cifras")`?**
  Respuesta: Devuelve `"puerto-cifras"`: le pega el id del módulo delante del nombre, con un guion.
- **Dentro de `moduleServer()`, ¿se escribe `input$estacion` o `input[["lomas-estacion"]]`?**
  Respuesta: `input$estacion`. `moduleServer` traduce los nombres al espacio de nombres del módulo; por eso el mismo código sirve para cualquier id.
- **Un módulo de filtros devuelve `datos <- reactive(...)`. ¿Por qué el servidor se lo pasa al mapa como `datos` y no como `datos()`?**
  Respuesta: Porque `datos()` es el valor de ese instante: el mapa nunca se enteraría de los cambios. Pasando el reactivo, el mapa lo lee con paréntesis y queda conectado al grafo.
- **¿Qué diferencia hay entre `req()` y `validate(need())`?**
  Respuesta: `req()` detiene la salida en silencio (queda en blanco hasta que la entrada exista); `validate(need())` la detiene y muestra un mensaje que explica qué falta.
- **Un reactivo usa `input$barrio` e `input$mes`, pero tiene `bindCache(input$barrio)`. ¿Qué pasa al cambiar de mes?**
  Respuesta: La caché devuelve el resultado guardado para ese barrio, que es el de otro mes. Todo lo que cambia el resultado tiene que ir en la clave.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula Shiny la huella de la clave de `bindCache()` y qué pasa si la clave incluye un objeto muy grande?
   Pista: busca «rlang hash» y la documentación de `bindCache`.
2. ¿Por qué se dice que invalidar una caché es uno de los dos problemas difíciles de la informática, y qué estrategias usan las cachés de los navegadores?
   Pista: busca la frase de Phil Karlton sobre «cache invalidation» y la cabecera HTTP `Cache-Control`.
3. ¿En qué se diferencian mirai y future como motores de procesos en segundo plano para R?
4. ¿Qué son los *shadow DOM* y los *web components*, y por qué complican a veces envolver una biblioteca de JavaScript en Shiny?
5. ¿Qué hace exactamente `R CMD check` y qué tipo de errores encuentra en un paquete hecho con golem?
   Pista: busca el capítulo «R CMD check» del libro «R Packages».

## Para saber más

### Para saber más

- [Mastering Shiny: módulos](https://mastering-shiny.org/scaling-modules.html) · el capítulo de Hadley Wickham sobre módulos y su comunicación, en inglés
- [Shiny: caché con bindCache](https://shiny.posit.co/r/articles/improve/caching/) · el artículo oficial, con la clave, el alcance y la caché en disco, en inglés
- [Engineering Production-Grade Shiny Apps](https://engineering-shiny.org/) · el libro de los autores de golem sobre aplicaciones grandes, en inglés
- [rhino](https://appsilon.github.io/rhino/) · la documentación oficial del marco de Appsilon, en inglés
