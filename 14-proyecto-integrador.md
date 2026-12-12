---
titulo: "Proyecto integrador: el tablero de las bicicletas"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Proyecto integrador: el tablero de las bicicletas

*Adriana Celis, de la oficina de planificación de la alcaldía, necesita decidir dónde ampliar, dónde rebalancear y dónde abrir estaciones. Este capítulo usa todo el curso para responderle: prepara los 72.283 viajes con el tidyverse, dibuja el perfil con ggplot2 y el mapa con leaflet, arma la aplicación con módulos y la publica, probada, con Shinylive.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html.

Seis meses después de recibir el primer archivo de viajes, Gabriela Rondón tiene una reunión con Adriana Celis, de la oficina de planificación urbana de la alcaldía. En el capítulo 09 Adriana había pedido un informe por barrio para las juntas vecinales; ahora trae un encargo más grande. La alcaldía va a invertir en RiberaBici el año que viene y quiere decidir con datos: «No quiero otro informe. Quiero algo que mi equipo pueda abrir antes de cada reunión y mover ellos mismos».

Este capítulo es el ciclo completo del curso, de punta a punta, sobre un solo problema. No presenta herramientas nuevas: usa las que ya conoces en el orden en que se usan en un proyecto real. Cada sección dice de qué capítulo viene cada pieza, para que puedas volver a él si algo no está claro.

## El pedido: un tablero para planificar estaciones

> **Imagínalo así.** Un buen arquitecto no empieza dibujando la casa. Empieza preguntando quién va a vivir ahí, a qué hora se levantan, dónde comen y cuántos autos tienen. Los planos salen de las respuestas. Un tablero se construye igual: primero las preguntas de quien lo va a usar, después los números que las responden y al final los gráficos.

Adriana tiene tres preguntas y una sospecha. La primera: **¿dónde ampliar?**, qué estaciones se llenan y dejan a los usuarios sin anclaje para devolver la bici. La segunda: **¿dónde rebalancear?**, qué estaciones se vacían y a qué hora, porque Cecilia Mora, la coordinadora de la flota, mueve bicis cada mañana con un camión y quiere saber cuántas llevar a cada sitio. La tercera: **¿dónde abrir?**, qué zona tiene demanda para una estación nueva. Y la sospecha: que la lluvia pesa tanto como cualquier decisión de inversión.

Cada pregunta se traduce en un **indicador** (*indicator*), una cifra que se puede calcular con los datos y que cambia si cambia la respuesta. El método de pasar de una pregunta de negocio a un indicador está en el curso de [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html); aquí se aplica.

- Para ampliar y rebalancear, el **balance por día**: llegadas menos salidas, dividido por los días que la estación estuvo abierta. Positivo, la estación se llena; negativo, se vacía. Mirado de 6 a 9 de la mañana en días laborables, cuando más se mueve el sistema.
- Para rebalancear a la hora justa, el **perfil por hora**: salidas y llegadas promedio en cada hora del día de una estación.
- Para abrir, las **salidas por anclaje y día**: cuántas veces al día se usa cada anclaje. Una estación pequeña que rinde mucho dice que la zona quiere más.

*Diagrama: **Del pedido al tablero.** A la izquierda, las tres preguntas de Adriana (en el color de las personas). Al centro, el indicador que responde cada una, con su fórmula. A la derecha, la pieza del tablero que lo muestra y el archivo del módulo que la dibuja, en morado: el color del mapa, el gráfico del perfil y el tamaño de los círculos con la tabla. Abajo, con borde punteado, los filtros de días, clima y horas, que cambian los tres indicadores a la vez y responden la cuarta pregunta, la de la lluvia.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html#14-diagrama-1))

Lo que el tablero **no** tiene importa tanto como lo que tiene. Gabriela dejó afuera la duración de los viajes, la edad de los abonados y el tipo de bici: son datos interesantes, pero no cambian ninguna de las tres decisiones. Cada pieza que no responde una pregunta le roba atención a las que sí.

## Leer y preparar los datos con el tidyverse

La primera decisión técnica es la más importante para que el tablero sea rápido: **el tablero no va a leer los viajes**. Los 72.283 viajes pesan 6 MB y hay que limpiarlos cada vez; el tablero solo necesita cuántas salidas y llegadas tuvo cada estación, en cada hora, en cada tipo de día y con cada clima. Eso es un **resumen** (*aggregate*) que se calcula una vez, en el equipo de Gabriela, y se guarda en un archivo pequeño. Es el «calcular menos» del capítulo 12.

El guion `preparar.R` hace cuatro cosas, todas con el tidyverse del capítulo 05:

1. **Limpia** con la regla del curso: sin duplicados, sin el taller E99, sin bicis no devueltas, con el reloj de E17 corregido y sin re-anclajes ni bicis olvidadas. Quedan 70.796 viajes válidos.
2. **Clasifica cada día**: laborable o fin de semana con `wday()`, y seco, llovizna o lluvia según los milímetros de `clima.csv` (los tres días sin dato quedan como «sin dato», en lugar de esconderse).
3. **Cuenta** salidas por estación de origen y llegadas por estación de destino, por tipo de día, clima y hora de salida del viaje, y las une con `full_join()`.
4. **Comprueba** que el resumen suma lo mismo que los viajes válidos antes de escribir nada, como los controles del reporte del capítulo 09.

Hay un detalle que separa una cifra correcta de una engañosa: los días. E24 Puerto Nuevo abrió el 1 de junio. Si sus salidas se dividieran por los 184 días del período, su promedio saldría a la mitad de lo real. Por eso `preparar.R` escribe también `dias.csv`, con cuántos días estuvo abierta cada estación en cada grupo de tipo de día y clima, y el tablero divide por esos días.

*Diagrama: **La preparación de los datos.** A la izquierda, los tres archivos crudos que genera el capítulo 01 (en el color de los archivos). Al centro, en verde (el tidyverse), los cuatro pasos de `preparar.R`: ① limpiar hasta 70.796 viajes, ② clasificar cada día, ③ contar salidas y llegadas por grupo y ④ los controles, en cálido, que detienen el guion si algo no cuadra. A la derecha, lo único que lee el tablero: un resumen de 2.737 filas, la tabla de días abiertos y las estaciones. Abajo, una fila del resumen como ejemplo.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html#14-diagrama-2))

> **Laboratorio interactivo: La preparación y los gráficos del tablero, con R de verdad**
>
> Cuatro pasos del proyecto, con dplyr y ggplot2 corriendo en tu navegador: la limpieza de la muestra con la regla del curso (496 filas, 486 válidas), la tabla por estación sacada del resumen completo, el efecto de la lluvia en viajes por día y el perfil por hora de una estación. En el paso 4 cambia `est` por `"E06"` y mira el perfil opuesto al de E10.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html#14-lab-2

### Práctica (en la terminal): Prepara el resumen que lee el tablero

Vas a correr `preparar.R` sobre los 72.283 viajes y a escribir los tres archivos del tablero en `~/bicis/tablero`. Necesitas `~/bicis/datos/` del capítulo 01 y el tidyverse del capítulo 05.

Crea la carpeta `~/bicis/tablero` y guarda esto como `~/bicis/tablero/preparar.R`:

```
# ~/bicis/tablero/preparar.R: de los 72.283 viajes al resumen que lee el tablero
library(tidyverse)
viajes <- read_csv("../datos/viajes.csv", show_col_types = FALSE)
estaciones <- read_csv("../datos/estaciones.csv", show_col_types = FALSE)
clima <- read_csv("../datos/clima.csv", show_col_types = FALSE)

# 1. La regla de limpieza del curso (capítulo 05)
validos <- viajes |>
  distinct() |>
  filter(estacion_origen != "E99", !is.na(fin)) |>
  mutate(
    fin = if_else(estacion_destino == "E17" & estacion_origen != "E17" &
                    between(as_date(inicio), ymd("2026-05-04"), ymd("2026-05-17")),
                  fin + hours(1), fin),
    duracion_min = as.numeric(fin - inicio, units = "mins")
  ) |>
  filter(between(duracion_min, 1, 720))

# 2. Cada día: laborable o fin de semana, y cuánto llovió
dias <- clima |>
  mutate(tipo_dia = if_else(wday(fecha, week_start = 1) <= 5, "laborable", "fin de semana"),
         lluvia = case_when(is.na(lluvia_mm) ~ "sin dato",
                            lluvia_mm == 0 ~ "seco",
                            lluvia_mm < 5 ~ "llovizna",
                            .default = "lluvia")) |>
  select(fecha, tipo_dia, lluvia)

# 3. Salidas y llegadas por estación, tipo de día, clima y hora de salida del viaje
validos <- validos |>
  mutate(fecha = as_date(inicio), hora = hour(inicio)) |>
  left_join(dias, by = "fecha")
salidas <- validos |> count(estacion_id = estacion_origen, tipo_dia, lluvia, hora, name = "salidas")
llegadas <- validos |> count(estacion_id = estacion_destino, tipo_dia, lluvia, hora, name = "llegadas")
resumen <- full_join(salidas, llegadas, by = c("estacion_id", "tipo_dia", "lluvia", "hora")) |>
  mutate(across(c(salidas, llegadas), \(x) coalesce(x, 0L))) |>
  arrange(estacion_id, tipo_dia, lluvia, hora)

# 4. Cuántos días estuvo abierta cada estación en cada grupo (E24 abrió el 1 de junio)
abierta <- estaciones |>
  select(estacion_id, inaugurada) |>
  cross_join(dias) |>
  filter(fecha >= inaugurada) |>
  count(estacion_id, tipo_dia, lluvia, name = "dias")

# 5. Controles antes de escribir: si uno falla, no se escribe nada
stopifnot(sum(resumen$salidas) == nrow(validos),
          sum(resumen$llegadas) == nrow(validos),
          n_distinct(resumen$estacion_id) == 24)
write_csv(resumen, "resumen_horas.csv")
write_csv(abierta, "dias.csv")
write_csv(estaciones, "estaciones.csv")
cat("Válidos:", nrow(validos), "· resumen_horas.csv:", nrow(resumen), "filas · dias.csv:", nrow(abierta), "filas\n")
```

1. En la consola de R, córrelo desde su carpeta:

```
setwd("~/bicis/tablero")
source("preparar.R", echo = TRUE)
```

2. Abre `resumen_horas.csv` en una hoja de cálculo y busca la fila de E10, laborable, seco, 7 h.
3. Cambia `n_distinct(resumen$estacion_id) == 24` por `== 25` y vuelve a correrlo. Después déjalo como estaba.

**Qué observar:** el guion imprime `Válidos: 70796 · resumen_horas.csv: 2737 filas · dias.csv: 168 filas`. La fila de E10 a las 7 de un día laborable seco dice 433 salidas y 23 llegadas en todo el período: la estación se vacía a esa hora. Con el control roto, `stopifnot` se detiene con un error que dice qué condición no se cumplió, y ningún archivo se reescribe: un resumen equivocado nunca llega al tablero. Los 6 MB de viajes se convirtieron en 84 KB.

## Gráficos con ggplot2 y un mapa con leaflet

Con el resumen listo, cada indicador necesita una forma visual. Gabriela eligió dos, una por pregunta principal, y una tabla para quien quiera las cifras exactas.

**El mapa** (leaflet, capítulo 08) responde «dónde». Cada estación es un círculo con dos codificaciones a la vez. El **color** es el balance por día, con una paleta **divergente** (*diverging palette*): rojo para las que se vacían, azul para las que se llenan y casi blanco cerca de cero. Es la elección correcta cuando el cero significa algo y los dos lados importan igual; por eso el dominio de la paleta es simétrico, de −límite a +límite, para que el blanco quede justo en el cero. El **tamaño** es la rotación, salidas por anclaje y día. El mapa no tiene fondo de calles: las coordenadas de Ciudad Ribera son inventadas y un fondo real mostraría campo. En su lugar, los nombres de los seis barrios flotan sobre sus estaciones.

```
pal <- colorNumeric("RdBu", domain = c(-lim, lim))
leaflet(t) |>
  addCircleMarkers(lng = ~lon, lat = ~lat, layerId = ~estacion_id,
                   radius = ~4 + 6 * salidas_anclaje_dia,
                   fillColor = ~pal(balance_dia), fillOpacity = 0.85,
                   color = "#333", weight = 1)
```

El argumento `layerId` es el puente con Shiny: cuando alguien toca un círculo, la entrada `input$mapa_marker_click` trae el `id` de esa estación. Así el mapa no solo muestra: también sirve para elegir.

**El perfil por hora** (ggplot2, capítulo 07) responde «a qué hora». Barras de salidas y llegadas, lado a lado, por hora del día, para la estación elegida. Una franja gris sombrea las horas del filtro, para que se vea qué parte del día está mirando el mapa. Con `scale_fill_brewer(palette = "Dark2")`, los dos colores se distinguen también para quien no ve bien el rojo y el verde.

```
ggplot(p, aes(hora, por_dia, fill = tipo)) +
  annotate("rect", xmin = f$horas[1] - 0.5, xmax = f$horas[2] + 0.5,
           ymin = -Inf, ymax = Inf, alpha = 0.12) +
  geom_col(position = "dodge", width = 0.8) +
  scale_fill_brewer(palette = "Dark2", name = NULL) +
  labs(x = "hora de salida del viaje", y = "viajes por día")
```

**La tabla** completa lo que los gráficos aproximan: las 24 estaciones con sus salidas, llegadas, balance y rotación, y un selector de orden propio. Es para la pregunta que siempre aparece en una reunión: «¿y cuánto exactamente?».

## La aplicación con módulos y reactividad

Con las piezas definidas, la aplicación se arma como en el capítulo 12: un módulo por pieza, funciones puras para los cálculos y un `app.R` corto que los conecta. Ninguna pieza sabe de las otras; todas se hablan a través del servidor principal.

```
server <- function(input, output, session) {
  filtros <- filtrosServer("filtros")             # devuelve un reactivo con lo elegido
  tabla <- reactive({                             # una fila por estación, ya calculada
    f <- filtros()
    resumir_estaciones(resumen, dias, estaciones, f$tipo_dia, f$lluvia, f$horas)
  })
  elegida <- mapaServer("mapa", tabla)            # devuelve la estación del último clic
  perfilServer("perfil", resumen, dias, estaciones, elegida, filtros)
  tablaServer("tabla", tabla)
}
```

Cinco líneas cuentan toda la aplicación. El módulo de filtros devuelve un reactivo; `tabla` lo usa para calcular las cifras por estación, una sola vez, y se lo pasa al mapa y a la tabla. El mapa devuelve otro reactivo, la estación elegida, que es un `reactiveVal()` (capítulo 11) que empieza en E06 y cambia con cada clic gracias a un `observeEvent()`. El perfil recibe la estación y los filtros. Los cálculos viven en `R/calculos.R`, en dos funciones que no saben nada de Shiny: `resumir_estaciones()` y `perfil_horas()`.

*Diagrama: **El grafo reactivo del tablero.** A la izquierda, las fuentes: las entradas de cada módulo con su id completo (en el color del navegador). Al centro, los conductores en morado: `filtros()`, `tabla()` y `elegida()`. A la derecha, las cuatro salidas. Cambiar el clima invalida `filtros()`, luego `tabla()`, y con ella el mapa, la tabla y el perfil; un clic en el mapa solo invalida `elegida()` y el perfil; cambiar el orden de la tabla solo redibuja la tabla.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html#14-diagrama-3))

El grafo explica por qué el tablero responde rápido sin que Gabriela haya optimizado nada: cada acción recalcula solo lo que depende de ella. Si el perfil leyera los filtros a través de `tabla()`, en lugar de directamente, un clic en el mapa no costaría más, pero cada cambio de orden de la tabla redibujaría el perfil sin motivo. El grafo es el diseño.

Dos protecciones del capítulo 12 completan la aplicación. El módulo de filtros usa `validate(need())`: si alguien desmarca todos los climas, las salidas muestran «Elige al menos un tipo de clima.» en lugar de un error. Y `resumir_estaciones()` divide por `pmax(dias, 1)`, para que una estación sin días en un grupo (E24 antes de abrir, en un filtro raro) dé cero y no una división por cero.

> **Laboratorio interactivo: El tablero completo corriendo en la página, con el código de cada módulo para modificar**
>
> Arriba, los nueve archivos del proyecto: toca uno para ver qué hace. Después abre el tablero. Con el filtro de fábrica (laborables, de 6 a 9 h) mira el mapa: cuatro círculos rojos al oeste y el azul más intenso al noreste. Toca uno de los rojos y mira su perfil; cambia a fin de semana; desmarca «Seco» y mira cómo cambia todo con lluvia. Con «Abrir con el código», cambia la paleta, el orden por omisión o la estación inicial, y recarga.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html#14-lab-1

### Lo que el tablero le dice a Adriana

Con el filtro de fábrica, el tablero muestra en segundos lo que al curso le tomó trece capítulos encontrar:

- **Ampliar E06 Ciudad Universitaria.** Cada mañana laborable gana 11,0 bicis netas por día, con solo 12 anclajes: hacia las 9 está llena y los que llegan no tienen dónde dejar la bici. Las estaciones del Centro ganan entre 7,8 y 8,4, pero tienen de 15 a 24 anclajes. La alternativa a ampliarla es abrir una segunda estación cerca, en la misma Universidad.
- **Rebalancear Las Lomas antes de las 7.** Sus cuatro estaciones pierden entre 9,1 y 10,1 bicis por mañana; juntas, unas 38. Es la carga del camión de Cecilia, y el perfil de E10 Mirador dice a qué hora: las salidas se disparan a las 7 y casi no hay llegadas en toda la mañana. Como de los viajes que suben a Las Lomas el 61,2 % son en bici eléctrica, más eléctricas allí reducirían el problema desde la raíz.
- **Crecer en Puerto Nuevo.** E24 abrió en junio y ya hace 1,14 salidas por anclaje y día, por encima de la mitad de las estaciones antiguas. Con todos los días y todas las horas, en la tabla ordenada por rotación supera a las otras dos estaciones de su barrio, que llevan más de un año abiertas. Una zona nueva que encontró demanda es la mejor candidata para la próxima.

Con «Lluvia (≥ 5 mm)» como único clima, el sistema entero cae casi a la mitad, y la sospecha de Adriana queda confirmada: un día de lluvia fuerte mueve más que cualquier ampliación. Gabriela acompañó el enlace con un documento de Quarto de una página (capítulo 09) con las tres recomendaciones y una captura de cada una: el tablero es para explorar, el documento es para decidir en la reunión.

> **En la práctica.** **El número que no cuadraba.** En la reunión, alguien del equipo de Adriana comparó el tablero con una tabla que Gabriela había hecho a mano meses atrás y vio que E24 tenía balance −3,5 por mañana en el tablero y −1,8 en la tabla vieja. Los dos eran correctos: la tabla dividía por los 131 días laborables del período y el tablero, por los 66 en que E24 estuvo abierta. Gabriela escribió la definición («por día abierto») en el documento que acompaña al tablero, y la prueba de `test-calculos.R` que divide por los días ya la protegía. Cuando dos cifras correctas no coinciden, casi siempre es una definición que nadie escribió.

## Pruebas y publicación con Shinylive

Adriana necesita abrir el tablero sin instalar nada, y los datos son agregados y públicos: no hay viajes individuales, nombres ni contraseñas. Es el caso ideal para **Shinylive** (capítulo 13): un sitio estático que corre en el navegador, sin servidor que pagar ni mantener. Si mañana la alcaldía pidiera cruzarlo con datos privados de usuarios, el asistente del laboratorio 13-1 llevaría a Posit Connect o a un contenedor; el código de la aplicación sería el mismo.

Antes de publicar, las pruebas. Siguiendo la pirámide del capítulo 13, la mayoría prueba las funciones puras con datos inventados y pequeños, cuyos resultados se pueden contar a mano: dos estaciones, tres filas, y el balance de E01 tiene que dar exactamente (2 − 14) / 4. Dos pruebas de `testServer()` comprueban los módulos que deciden algo: que los filtros traduzcan «Todos» a los dos tipos de día, y que el mapa devuelva E06 al empezar y la estación del clic después. El mapa y el gráfico en sí no se comparan píxel a píxel: lo que importa es que reciban las cifras correctas.

*Diagrama: **El ciclo completo en R.** Arriba, el curso en cinco tramos con sus colores: el lenguaje (01-04), el tidyverse (05), funciones puras y pruebas (06), gráficos y documentos (07-09) y Shiny (10-13). Abajo, dónde quedó cada uno en el proyecto: la indexación con condiciones en `R/calculos.R`, la limpieza y los conteos en `preparar.R`, las pruebas en `tests/testthat/`, el perfil y el mapa en sus módulos, y la aplicación publicada en `sitio-tablero/`. La flecha punteada es el mes siguiente: datos nuevos, `preparar.R`, pruebas, exportar, y el ciclo vuelve a empezar.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/14-proyecto-integrador.html#14-diagrama-4))

### Práctica (en la terminal): Arma el tablero, pruébalo y publícalo con Shinylive

Vas a escribir la aplicación en `~/bicis/tablero` (donde ya están los tres CSV de la práctica anterior), correr sus pruebas y exportarla como sitio estático. Necesitas `install.packages(c("shiny", "bslib", "leaflet", "ggplot2", "testthat", "shinytest2", "shinylive", "httpuv"))`, si no los tienes de capítulos anteriores. Si prefieres no copiar, en el laboratorio de arriba, «Abrir con el código», están los mismos archivos.

Guarda esto como `~/bicis/tablero/app.R`:

```
# app.R: el tablero para planificar estaciones de RiberaBici
# Shiny carga solo los módulos y funciones de la carpeta R/
library(shiny)
library(bslib)
library(leaflet)
library(ggplot2)

resumen <- read.csv("resumen_horas.csv")
dias <- read.csv("dias.csv")
estaciones <- read.csv("estaciones.csv")

ui <- page_sidebar(
  title = "RiberaBici · planificar estaciones",
  sidebar = sidebar(filtrosUI("filtros"), width = 270),
  layout_columns(
    col_widths = c(7, 5),
    card(card_header("Balance por día: llegadas − salidas"), mapaUI("mapa"),
         full_screen = TRUE),
    card(card_header("Perfil por hora de la estación elegida"), perfilUI("perfil"))
  ),
  card(card_header("Estaciones"), tablaUI("tabla"))
)

server <- function(input, output, session) {
  filtros <- filtrosServer("filtros")
  tabla <- reactive({
    f <- filtros()
    resumir_estaciones(resumen, dias, estaciones, f$tipo_dia, f$lluvia, f$horas)
  })
  elegida <- mapaServer("mapa", tabla)
  perfilServer("perfil", resumen, dias, estaciones, elegida, filtros)
  tablaServer("tabla", tabla)
}

shinyApp(ui, server)
```

Esto como `~/bicis/tablero/R/calculos.R`:

```
# Funciones puras: no saben nada de Shiny y se prueban con testthat

# Una fila por estación con salidas, llegadas y balance por día abierto
resumir_estaciones <- function(resumen, dias, estaciones, tipo_dia, lluvia, horas) {
  r <- resumen[resumen$tipo_dia %in% tipo_dia & resumen$lluvia %in% lluvia &
               resumen$hora >= horas[1] & resumen$hora <= horas[2], ]
  d <- dias[dias$tipo_dia %in% tipo_dia & dias$lluvia %in% lluvia, ]
  t <- estaciones[, c("estacion_id", "nombre", "barrio", "lat", "lon", "capacidad")]
  t$dias <- as.numeric(tapply(d$dias, factor(d$estacion_id, t$estacion_id), sum))
  t$salidas <- as.numeric(tapply(r$salidas, factor(r$estacion_id, t$estacion_id), sum))
  t$llegadas <- as.numeric(tapply(r$llegadas, factor(r$estacion_id, t$estacion_id), sum))
  t[is.na(t)] <- 0
  t$balance_dia <- round((t$llegadas - t$salidas) / pmax(t$dias, 1), 1)
  t$salidas_anclaje_dia <- round(t$salidas / t$capacidad / pmax(t$dias, 1), 2)
  t[order(t$balance_dia), ]
}

# Salidas y llegadas promedio por hora de una estación
perfil_horas <- function(resumen, dias, estacion, tipo_dia, lluvia) {
  r <- resumen[resumen$estacion_id == estacion & resumen$tipo_dia %in% tipo_dia &
               resumen$lluvia %in% lluvia, ]
  n <- sum(dias$dias[dias$estacion_id == estacion & dias$tipo_dia %in% tipo_dia &
                     dias$lluvia %in% lluvia])
  h <- 6:23
  data.frame(
    hora = rep(h, 2),
    tipo = rep(c("salidas", "llegadas"), each = length(h)),
    por_dia = c(tapply(r$salidas, factor(r$hora, h), sum),
                tapply(r$llegadas, factor(r$hora, h), sum)) / max(n, 1)
  ) |> transform(por_dia = ifelse(is.na(por_dia), 0, por_dia))
}
```

Esto como `~/bicis/tablero/R/mod_filtros.R`:

```
# Módulo de filtros: devuelve un reactivo con lo que eligió el usuario
filtrosUI <- function(id) {
  ns <- NS(id)
  tagList(
    radioButtons(ns("tipo_dia"), "Días",
                 c("Laborables" = "laborable", "Fin de semana" = "fin de semana",
                   "Todos" = "todos")),
    checkboxGroupInput(ns("lluvia"), "Clima del día",
                       c("Seco" = "seco", "Llovizna (< 5 mm)" = "llovizna",
                         "Lluvia (≥ 5 mm)" = "lluvia", "Sin dato" = "sin dato"),
                       selected = c("seco", "llovizna", "lluvia", "sin dato")),
    sliderInput(ns("horas"), "Horas de salida", min = 6, max = 23,
                value = c(6, 9), step = 1, ticks = FALSE),
    helpText("De 6 a 9 h en laborables se ve el problema de la mañana:",
             "Las Lomas se vacía y la Universidad se llena.")
  )
}

filtrosServer <- function(id) {
  moduleServer(id, function(input, output, session) {
    reactive({
      validate(need(length(input$lluvia) > 0, "Elige al menos un tipo de clima."))
      tipo <- if (input$tipo_dia == "todos") c("laborable", "fin de semana") else input$tipo_dia
      list(tipo_dia = tipo, lluvia = input$lluvia, horas = input$horas)
    })
  })
}
```

Esto como `~/bicis/tablero/R/mod_mapa.R`:

```
# Módulo del mapa: dibuja las estaciones y devuelve la que se elige con un clic
mapaUI <- function(id) {
  leafletOutput(NS(id, "mapa"), height = 380)
}

mapaServer <- function(id, tabla) {
  moduleServer(id, function(input, output, session) {
    output$mapa <- renderLeaflet({
      t <- tabla()
      lim <- max(abs(t$balance_dia), 1)
      pal <- colorNumeric("RdBu", domain = c(-lim, lim))
      barrios <- aggregate(cbind(lat, lon) ~ barrio, t, mean)
      # Sin mapa base: la ciudad es ficticia y sus coordenadas caen en el campo
      leaflet(t) |>
        addLabelOnlyMarkers(data = barrios, lng = ~lon, lat = ~lat, label = ~barrio,
                            labelOptions = labelOptions(noHide = TRUE, textOnly = TRUE,
                                                        direction = "top", offset = c(0, -14))) |>
        addCircleMarkers(
          lng = ~lon, lat = ~lat, layerId = ~estacion_id,
          radius = ~4 + 6 * salidas_anclaje_dia,
          color = "#333", weight = 1, fillOpacity = 0.85,
          fillColor = ~pal(balance_dia),
          label = ~paste0(estacion_id, " ", nombre, ": ", balance_dia, " bicis por día")
        ) |>
        addLegend("bottomright", pal = pal, values = c(-lim, lim),
                  title = "Balance<br>por día", opacity = 0.9)
    })
    elegida <- reactiveVal("E06")
    observeEvent(input$mapa_marker_click, elegida(input$mapa_marker_click$id))
    elegida
  })
}
```

Esto como `~/bicis/tablero/R/mod_perfil.R`:

```
# Módulo del perfil por hora: recibe la estación elegida y los filtros
perfilUI <- function(id) {
  ns <- NS(id)
  tagList(textOutput(ns("titulo")), plotOutput(ns("grafico"), height = 300))
}

perfilServer <- function(id, resumen, dias, estaciones, estacion, filtros) {
  moduleServer(id, function(input, output, session) {
    output$titulo <- renderText({
      e <- estaciones[estaciones$estacion_id == estacion(), ]
      paste0(e$estacion_id, " ", e$nombre, " (", e$barrio, ", ", e$capacidad, " anclajes)")
    })
    output$grafico <- renderPlot({
      f <- filtros()
      p <- perfil_horas(resumen, dias, estacion(), f$tipo_dia, f$lluvia)
      ggplot(p, aes(hora, por_dia, fill = tipo)) +
        annotate("rect", xmin = f$horas[1] - 0.5, xmax = f$horas[2] + 0.5,
                 ymin = -Inf, ymax = Inf, alpha = 0.12) +
        geom_col(position = "dodge", width = 0.8) +
        scale_fill_brewer(palette = "Dark2", name = NULL) +
        labs(x = "hora de salida del viaje", y = "viajes por día") +
        theme_minimal(base_size = 13) + theme(legend.position = "top")
    })
  })
}
```

Esto como `~/bicis/tablero/R/mod_tabla.R`:

```
# Módulo de la tabla: las estaciones con las cifras del filtro, en el orden que se elija
tablaUI <- function(id) {
  ns <- NS(id)
  tagList(
    selectInput(ns("orden"), "Ordenar por",
                c("Balance por día (de más vacía a más llena)" = "balance_dia",
                  "Salidas por anclaje y día (de mayor a menor)" = "salidas_anclaje_dia",
                  "Salidas (de mayor a menor)" = "salidas"),
                selectize = FALSE),
    tableOutput(ns("tabla"))
  )
}

tablaServer <- function(id, tabla) {
  moduleServer(id, function(input, output, session) {
    output$tabla <- renderTable({
      t <- tabla()
      t <- if (input$orden == "balance_dia") t[order(t$balance_dia), ]
           else t[order(-t[[input$orden]]), ]
      t <- t[, c("estacion_id", "nombre", "barrio", "capacidad", "salidas",
                 "llegadas", "balance_dia", "salidas_anclaje_dia")]
      t$salidas <- as.integer(t$salidas)
      t$llegadas <- as.integer(t$llegadas)
      t$balance_dia <- sprintf("%.1f", t$balance_dia)
      t$salidas_anclaje_dia <- sprintf("%.2f", t$salidas_anclaje_dia)
      names(t) <- c("Id", "Estación", "Barrio", "Anclajes", "Salidas", "Llegadas",
                    "Balance por día", "Salidas por anclaje y día")
      t
    }, striped = TRUE, align = "lllrrrrr")
  })
}
```

Las pruebas, en `~/bicis/tablero/tests/testthat/`. Primero `setup-shinytest2.R`, con la línea `shinytest2::load_app_env()` como en el capítulo 13. Después `test-calculos.R`:

```
# Funciones puras: datos inventados y pequeños, resultados que se cuentan a mano
resumen <- data.frame(estacion_id = c("E01", "E01", "E02"), tipo_dia = "laborable",
                      lluvia = c("seco", "lluvia", "seco"), hora = c(7, 7, 8),
                      salidas = c(10, 4, 1), llegadas = c(2, 0, 9))
dias <- data.frame(estacion_id = c("E01", "E01", "E02", "E02"), tipo_dia = "laborable",
                   lluvia = c("seco", "lluvia", "seco", "lluvia"), dias = c(3, 1, 3, 1))
estaciones <- data.frame(estacion_id = c("E01", "E02"), nombre = c("Uno", "Dos"),
                         barrio = "Centro", lat = 0, lon = 0, capacidad = c(10, 4))

test_that("el balance por día es llegadas menos salidas, sobre los días abiertos", {
  t <- resumir_estaciones(resumen, dias, estaciones, "laborable", c("seco", "lluvia"), c(6, 9))
  expect_equal(t$balance_dia[t$estacion_id == "E01"], (2 - 14) / 4)
  expect_equal(t$balance_dia[t$estacion_id == "E02"], 2)
  expect_equal(t$estacion_id[1], "E01")               # la que más se vacía va primero
})

test_that("el filtro de clima cambia las cifras y los días", {
  t <- resumir_estaciones(resumen, dias, estaciones, "laborable", "seco", c(6, 9))
  expect_equal(t$salidas[t$estacion_id == "E01"], 10)
  expect_equal(t$dias[t$estacion_id == "E01"], 3)
})
```

Y `test-modulos.R`:

```
# Módulos: entradas fijadas sin navegador
test_that("los filtros traducen «Todos» a los dos tipos de día", {
  testServer(filtrosServer, {
    session$setInputs(tipo_dia = "todos", lluvia = "seco", horas = c(6, 9))
    expect_equal(session$returned()$tipo_dia, c("laborable", "fin de semana"))
  })
})

test_that("el mapa devuelve E06 al empezar y la estación del clic después", {
  tabla <- reactiveVal(data.frame())
  testServer(mapaServer, args = list(tabla = tabla), {
    expect_equal(session$returned(), "E06")
    session$setInputs(mapa_marker_click = list(id = "E10"))
    expect_equal(session$returned(), "E10")
  })
})
```

1. En la consola de R, corre las pruebas, mira el tablero y exporta el sitio:

```
setwd("~/bicis")
shinytest2::test_app("tablero")
shiny::runApp("tablero")
shinylive::export("tablero", "sitio-tablero")
httpuv::runStaticServer("sitio-tablero")
```

2. Con `runApp`, toca los círculos rojos del oeste y el azul más intenso del noreste, y cambia los filtros como en el laboratorio. Detén la aplicación con Esc antes de exportar.
3. Abre la dirección que imprime `runStaticServer` y compara: es el mismo tablero, ahora sin R en tu equipo detrás.
4. Opcional: sube `sitio-tablero/` a un repositorio de GitHub y actívalo en Settings → Pages. Ese enlace es el que recibe Adriana.

**Qué observar:** las pruebas pasan (cinco comprobaciones de los cálculos y tres de los módulos). Con el filtro de fábrica, la tabla empieza por E10 Mirador (−10,1), E12, E11 y E13, y termina en E06 (+11,0); el mapa tiene cuatro círculos rojos al oeste y el azul más intenso al noreste. `export` copia a `sitio-tablero/` los archivos de la aplicación, incluidos los tres CSV, y lo que hace falta de webR; al abrirlo desde `runStaticServer`, la primera carga tarda bastante más que `runApp`, porque el navegador descarga R, Shiny, leaflet y ggplot2. La próxima vez que lleguen datos nuevos, el ciclo es corto: `preparar.R`, `test_app`, `export`, subir.

## La idea clave

Un análisis se vuelve una herramienta cuando alguien que no programa puede usarlo para decidir. El camino en R tiene siempre las mismas estaciones: preguntas convertidas en indicadores; datos preparados una vez, con controles, y resumidos a lo que la herramienta necesita; gráficos elegidos por la pregunta que responden; una aplicación de módulos pequeños conectados por un grafo reactivo; pruebas en cada nivel; y una publicación que corresponde al uso. Lo aprendido en cada capítulo del curso tiene un lugar concreto en ese camino.

## Pruébate

### Pruébate

- **¿Por qué el tablero lee `resumen_horas.csv` y no los 72.283 viajes?**
  Respuesta: Porque solo necesita conteos por estación, tipo de día, clima y hora: un resumen de 2.737 filas (84 KB) que se calcula una vez carga y responde mucho más rápido, y por eso puede correr hasta en el navegador con Shinylive.
- **¿Para qué sirve `dias.csv`?**
  Respuesta: Para dividir por los días que cada estación estuvo abierta en cada grupo. Sin él, E24, que abrió en junio, saldría con promedios por día a la mitad de los reales.
- **¿Por qué el mapa usa una paleta divergente con un dominio simétrico?**
  Respuesta: Porque el balance tiene un cero con significado y dos lados igual de importantes (se vacía, se llena); el dominio simétrico deja el color neutro justo en el cero.
- **¿Qué hace `layerId = ~estacion_id` en el mapa?**
  Respuesta: Le da un id a cada círculo, para que al tocarlo `input$mapa_marker_click$id` traiga la estación; así el mapa también sirve para elegir.
- **¿Qué se recalcula cuando alguien toca un círculo del mapa?**
  Respuesta: Solo el valor reactivo `elegida()` y las dos salidas del perfil; los filtros, `tabla()`, el mapa y la tabla no se tocan.
- **¿Por qué Shinylive es una buena opción para este tablero y no lo sería si usara viajes individuales con datos de los abonados?**
  Respuesta: Porque con Shinylive los datos viajan al navegador de cada visitante; un resumen agregado y público puede viajar, datos personales no.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo eligen las ciudades con sistemas de bicicletas públicas dónde poner una estación nueva, y qué datos usan además de los viajes?
   Pista: busca «bike share station siting» y los datos abiertos de sistemas reales como Citi Bike o Bicing.
2. ¿Qué son las paletas de ColorBrewer, quién las diseñó y cómo se comprueba que una paleta se lee bien con daltonismo?
3. ¿Cómo resuelven los sistemas reales el rebalanceo de bicicletas, como problema de optimización de rutas?
   Pista: busca «bike sharing rebalancing problem vehicle routing».
4. ¿Qué es un cubo OLAP y en qué se parece al resumen por estación, tipo de día, clima y hora que lee el tablero?
5. ¿Cómo se mide si un tablero se usa de verdad después de publicarlo, sin espiar a los usuarios?

## Para saber más

### Para saber más

- [Mastering Shiny](https://mastering-shiny.org/) · el libro completo de Hadley Wickham sobre Shiny, gratuito en línea, en inglés
- [R for Data Science, 2.ª edición](https://r4ds.hadley.nz/) · el libro de referencia del tidyverse, gratuito en línea, en inglés
- [Leaflet para R](https://rstudio.github.io/leaflet/) · la documentación oficial, con capas, paletas y eventos en Shiny, en inglés
- [Shinylive para R](https://posit-dev.github.io/r-shinylive/) · exportar aplicaciones como sitios estáticos, en inglés
