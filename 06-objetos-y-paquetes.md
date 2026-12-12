---
titulo: "Objetos, paquetes y reproducibilidad"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Objetos, paquetes y reproducibilidad

*Las funciones de Gabriela ya sirven a todo el equipo, pero viven en archivos sueltos que cada uno copia a su manera. Este capítulo explica cómo R decide qué hace `print` con cada objeto, cómo crear clases propias y cómo convertir las funciones en un paquete con documentación, pruebas y dependencias congeladas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html.

## Los tres sistemas de objetos: S3, S4 y R6

Ignacio Peña, de sistemas, quiere usar `limpiar_viajes()` en el proceso nocturno que prepara los archivos. Gabriela Rondón le manda `limpiar.R` por correo. Una semana después, Cecilia Mora le pide la misma función y Gabriela le manda la versión nueva, que ya corrige el reloj de E17 con argumentos. Ahora hay tres copias distintas en tres computadoras, nadie sabe cuál es la buena y el proceso de Ignacio usa una versión de dplyr más vieja que la de Gabriela. Hace falta ordenar dos cosas: darles a los datos de RiberaBici un comportamiento propio (que una tabla de viajes «sepa» resumirse) y empaquetar las funciones para que todos usen la misma versión.

Lo primero es un **objeto** (*object*) en el sentido de la programación orientada a objetos: un dato que trae consigo cómo se comporta. R tiene varios sistemas para eso, nacidos en épocas distintas, y conviven.

> **Imagínalo así.** Piensa en tres formas de organizar una cocina. En la primera, cada frasco lleva una etiqueta escrita a mano («azúcar») y quien cocina sabe qué hacer con cada etiqueta: es flexible y nadie revisa si el frasco de azúcar tiene sal. En la segunda, cada frasco viene de fábrica con un formulario firmado de qué puede contener, y la tapa no cierra si pones otra cosa. En la tercera, el frasco tiene botones: aprietas «servir» y el propio frasco descuenta lo que queda. Son S3, S4 y R6.

- **S3** es el sistema original, heredado de S en los años 90, y el más usado. Un objeto S3 es cualquier valor con un atributo `class`: casi siempre una lista o un data frame. No hay que declarar nada; los métodos son funciones con un nombre especial. `data.frame`, `factor`, `lm` y los tibbles son S3.
- **S4** es más formal: la clase se declara con sus campos (*slots*) y sus tipos, puede tener una regla de validez y los métodos se registran explícitamente. Bioconductor y paquetes como Matrix o DBI lo usan porque necesitan esa rigidez.
- **R6**, un paquete de CRAN, trae el estilo de Java o Python: los métodos viven **dentro** del objeto (`estacion$llega()`) y el objeto **cambia en el lugar**, en lugar de copiarse. Shiny lo usa por dentro.

*Diagrama: **Tres formas de darle comportamiento a un dato.** Cada columna es un sistema y cada fila, una pregunta: qué es el objeto, cómo se define, dónde viven los métodos, qué pasa al modificarlo, cuánto control da y dónde lo vas a encontrar. La fila «al modificar» marca la diferencia de fondo: S3 y S4 se copian, como casi todo en R; R6 se modifica en el lugar y se comparte por referencia.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-diagrama-1))

Hay otros: **RC** (*Reference Classes*, clases de referencia), el antecesor de R6 dentro de R base, y **S7**, un sistema nuevo que el R Consortium y el equipo central de R están diseñando para reemplazar a S3 y S4 con lo mejor de cada uno. Para empezar, S3 alcanza para casi todo, y es lo que este capítulo trabaja más.

Crear una clase S3 es ponerle un atributo `class` a un objeto. La costumbre es escribir un **constructor** (*constructor*), una función que valida y arma el objeto, para que nadie lo construya a mano y mal:

```
nuevo_viajes <- function(df) {
  stopifnot(is.data.frame(df), "duracion_min" %in% names(df))
  class(df) <- c("viajes", class(df))
  df
}
v <- nuevo_viajes(validos)
class(v)
```

`class(v)` es ahora `c("viajes", "data.frame")`: un vector de texto, de lo más particular a lo más general. Que `data.frame` siga en la lista hace que `v` funcione con todo lo que espera un data frame; que `viajes` vaya primero permite darle comportamiento propio.

## Funciones genéricas y métodos: por qué `print` y `summary` funcionan con todo

`summary()` funciona con un vector de números, con un factor, con un data frame y con un modelo `lm`, y en cada caso muestra algo distinto. No es una función gigante que conoce todos los tipos. Es una **función genérica** (*generic function*): su cuerpo es una sola línea, `UseMethod("summary")`, que busca un **método** (*method*) según la clase del objeto. A eso se le llama **despacho** (*dispatch*).

El despacho de S3 es casi mecánico: R toma el nombre del genérico, le pega un punto y cada elemento de `class(x)` en orden, y ejecuta la primera función que exista con ese nombre. Para `summary(v)` prueba `summary.viajes`, después `summary.data.frame` y, si nada sirve, `summary.default`. Por eso escribir un método es tan simple como escribir una función con el nombre correcto:

```
print.viajes <- function(x, ...) {
  cat("<viajes de RiberaBici>", nrow(x), "viajes del",
      format(min(x$inicio), "%d/%m/%Y"), "al", format(max(x$inicio), "%d/%m/%Y"), "\n")
  invisible(x)
}
v
```

Escribir `v` en la consola llama a `print(v)`, que despacha a tu método. Dos convenciones: los argumentos del método deben coincidir con los del genérico (`x, ...` para `print`, `object, ...` para `summary`), y `print` devuelve el objeto de forma invisible para que se pueda seguir encadenando.

*Diagrama: **Qué pasa cuando escribes `print(e)`.** Arriba, la cadena: el genérico `print` llama a `UseMethod`, que lee el vector `class(e)`. En el medio, los nombres que R prueba en orden: `print.viaje_electrico`, `print.viaje` y `print.default`; gana el primero que existe, y `NextMethod()` pasa al siguiente. Abajo, tres casos: con los dos métodos, sin el de la subclase y sin ninguno.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-diagrama-2))

La **herencia** (*inheritance*) en S3 sale gratis de ese recorrido. Un viaje en bici eléctrica puede tener clase `c("viaje_electrico", "viaje")`: si no hay un método para la subclase, R sigue de largo y usa el de `viaje`. Si lo hay y quieres sumar el comportamiento del padre en lugar de reemplazarlo, el método de la subclase termina llamando a `NextMethod()`.

> **Laboratorio interactivo: Despacho de S3: crea una clase y mira qué método elige R para `print`**
>
> Elige un objeto (un viaje, un viaje eléctrico, la tabla como tibble o un número sin clase) y una función genérica. El laboratorio muestra el vector de clases y la lista de nombres que prueba `UseMethod()`, en orden, con el que gana resaltado. Define o borra los métodos que escribirías tú y activa `NextMethod()` para ver cómo se suman. Abajo aparece lo que imprimiría R.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-lab-1

Para escribir un genérico propio basta con `ocupacion <- function(x, ...) UseMethod("ocupacion")`, y después los métodos `ocupacion.estacion`, `ocupacion.default`. `methods(summary)` lista todos los métodos que existen para un genérico (más de treinta en una sesión recién abierta, y cada paquete que cargas agrega los suyos) y `methods(class = "viajes")` lista los de una clase. El paquete sloop, del libro *Advanced R*, muestra el despacho paso a paso con `s3_dispatch(print(v))`.

El laboratorio siguiente es el mismo tema con R de verdad: S3 con herencia, un método para `summary`, una clase S4 con regla de validez y un objeto R6 que cambia.

> **Laboratorio interactivo: S3, S4 y R6 en R de verdad**
>
> Seis ejemplos que corren en tu navegador con webR: una clase S3 en tres funciones, la herencia con `NextMethod()`, un método `summary` para la tabla de viajes, una clase S4 que se niega a guardar más bicis que anclajes, una estación R6 que se llena y la diferencia entre copiar una lista y compartir un objeto R6. Antes de cargar R ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-lab-3

S4 sigue la misma idea con más ceremonia: `setClass()` declara la clase y sus campos, `new()` crea objetos y revisa la validez, `setGeneric()` crea el genérico y `setMethod()` registra cada método; los campos se leen con `@`. R6 cambia de paradigma: `R6Class()` define campos y métodos, `$new()` crea el objeto y `self` se refiere a él desde adentro. La consecuencia más importante de R6 no es la sintaxis sino la **semántica de referencia** (*reference semantics*): si haces `otra <- e06`, las dos variables apuntan al mismo objeto, y cambiar una cambia la otra. Casi todo lo demás en R se **copia al modificar** (*copy-on-modify*). Para una copia independiente de un objeto R6 está `$clone()`.

### Práctica (en la terminal): Una clase S3 para los viajes y una estación R6 que se llena

Vas a darle a la tabla de viajes válidos su propia clase con métodos `print` y `summary`, y a simular con un objeto R6 la mañana del martes 3 de marzo en E06 Ciudad Universitaria, la estación que se llena. Necesitas `limpiar.R` del capítulo 04. Instala R6 una sola vez:

```
install.packages("R6")
```

1. Guarda este guion como `cap06-objetos.R` en `~/bicis` y córrelo con `source("cap06-objetos.R", echo = TRUE)`:

```
source("limpiar.R")
validos <- limpiar_viajes(read.csv("datos/viajes.csv", na.strings = ""))
nuevo_viajes <- function(df) {
  stopifnot(is.data.frame(df), "duracion_min" %in% names(df))
  class(df) <- c("viajes", class(df))
  df
}
print.viajes <- function(x, ...) {
  cat("<viajes de RiberaBici>", nrow(x), "viajes del",
      format(min(x$inicio), "%d/%m/%Y"), "al", format(max(x$inicio), "%d/%m/%Y"), "\n")
  invisible(x)
}
summary.viajes <- function(object, ...) {
  cat("Mediana de duración:", round(median(object$duracion_min), 2), "min\n")
  print(round(prop.table(table(object$usuario)), 3))
  invisible(object)
}
v <- nuevo_viajes(validos)
v
summary(v)
class(v)
head(v)
methods(class = "viajes")

library(R6)
Estacion <- R6Class("Estacion",
  public = list(
    id = NULL, capacidad = NULL, bicis = NULL, rechazos = 0,
    initialize = function(id, capacidad, bicis) {
      self$id <- id; self$capacidad <- capacidad; self$bicis <- bicis
    },
    llega = function() {
      if (self$bicis >= self$capacidad) self$rechazos <- self$rechazos + 1
      else self$bicis <- self$bicis + 1
      invisible(self)
    },
    sale = function() {
      if (self$bicis > 0) self$bicis <- self$bicis - 1
      invisible(self)
    },
    print = function(...) {
      cat("<Estacion ", self$id, "> ", self$bicis, "/", self$capacidad,
          " bicis · llegadas rechazadas: ", self$rechazos, "\n", sep = "")
      invisible(self)
    }
  )
)
e06 <- Estacion$new("E06", capacidad = 12, bicis = 4)
dia <- validos[format(validos$inicio, "%Y-%m-%d") == "2026-03-03", ]
eventos <- rbind(
  data.frame(hora = dia$inicio[dia$estacion_origen == "E06"], tipo = "sale"),
  data.frame(hora = dia$fin[dia$estacion_destino == "E06"], tipo = "llega"))
eventos <- eventos[order(eventos$hora), ]
eventos <- eventos[format(eventos$hora, "%H") < "10", ]
for (t in eventos$tipo) if (t == "llega") e06$llega() else e06$sale()
e06
```

2. Cambia `bicis = 4` por `bicis = 0` y vuelve a correr las últimas líneas, desde `e06 <- …`.

**Qué observar:** escribir `v` ya no inunda la consola con 70.796 filas: muestra una línea con el período. `summary(v)` da la mediana de 18,65 minutos y la proporción de abonados (0,715). `head(v)` también usa tu método, porque al tomar filas de un data frame la clase se conserva: dice «6 viajes». En la simulación, con 4 bicis al abrir, antes de las 10 la estación queda en 12 de 12 y rechaza 6 llegadas: ciclistas que tuvieron que buscar otra estación. Es el problema de E06 que el tablero del capítulo 14 va a mostrar. El objeto cambió con cada llamada a `llega()` y `sale()` sin reasignarlo: eso es R6.

## Anatomía de un paquete: `DESCRIPTION`, `R/`, `man/` y `tests/`

Un **paquete** (*package*) es la forma estándar de compartir código en R. No es un formato misterioso: es una carpeta con una estructura fija que R sabe instalar, documentar y probar.

> **Imagínalo así.** Un archivo `limpiar.R` mandado por correo es una receta en una servilleta: sirve, pero no dice quién la escribió, qué versión es, qué ingredientes hay que comprar ni cómo saber si salió bien. Un paquete es el libro de cocina publicado: tiene portada con autor y edición, índice, la lista de ingredientes de cada receta, fotos de cómo debe quedar y una fe de erratas. Cualquiera lo compra y cocina lo mismo.

Las piezas mínimas:

- **`DESCRIPTION`**: la ficha del paquete, en texto plano. Nombre, título, versión, autores, licencia y, sobre todo, las dependencias: `Imports` (paquetes que el tuyo necesita para funcionar, se instalan con él) y `Suggests` (paquetes que solo hacen falta para probar o para los ejemplos).
- **`R/`**: los archivos de código, con **solo definiciones de funciones**. Nada de `library()`, `setwd()` ni código que se ejecute al cargar: dentro de un paquete, una función de otro paquete se llama con `dplyr::filter()`.
- **`NAMESPACE`**: qué funciones se **exportan** (las que verá quien haga `library(riberabici)`) y qué se importa de otros paquetes. No se escribe a mano.
- **`man/`**: la documentación, un archivo `.Rd` por función, que es lo que muestra `?duracion_min`. Tampoco se escribe a mano.
- **`tests/`**: las pruebas automáticas.

Opcionales: `data/` (conjuntos de datos que trae el paquete, como la muestra de viajes), `vignettes/` (guías largas en Quarto o R Markdown), `inst/` (cualquier otro archivo, como una aplicación Shiny), `LICENSE` y `NEWS.md` (qué cambió en cada versión).

*Diagrama: **La carpeta de un paquete y el ciclo de trabajo.** A la izquierda, el paquete `riberabici` con sus piezas: la ficha `DESCRIPTION`, el `NAMESPACE`, el código en `R/`, la ayuda en `man/` y las pruebas en `tests/`; con borde punteado, los archivos que se generan solos. A la derecha, el ciclo de todos los días (editar, `load_all()`, probar en la consola, `test()`), lo que se hace cada tanto (`document()` y `check()`) y el final: `install()` y `library(riberabici)` en cualquier análisis.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-diagrama-3))

## usethis, devtools y roxygen2

Nadie arma esa carpeta a mano. Tres paquetes hacen el trabajo:

- **usethis** crea y configura: `create_package()` arma el esqueleto, `use_r("limpiar")` crea un archivo de código, `use_package("dplyr")` anota una dependencia en `DESCRIPTION`, `use_mit_license()` agrega una licencia, `use_testthat()` y `use_test()` preparan las pruebas, `use_git()` y `use_github()` ponen el paquete en control de versiones.
- **devtools** construye y revisa: `load_all()` carga el paquete como si estuviera instalado, sin instalarlo (el ciclo corto de todos los días); `document()` genera la ayuda; `test()` corre las pruebas; `check()` corre **R CMD check**, la revisión completa que exige CRAN, e `install()` lo instala en tu biblioteca.
- **roxygen2** escribe la documentación a partir de comentarios especiales, `#'`, puestos justo encima de cada función. Así la documentación vive al lado del código y es difícil que se desactualice.

```
#' Duración de un viaje en minutos
#'
#' Resta la hora de inicio a la de fin. Las duraciones
#' imposibles (negativas o de más de 12 horas) quedan `NA`.
#'
#' @param inicio,fin Fechas y horas (POSIXct) del viaje.
#' @return Un vector numérico con los minutos.
#' @examples
#' t0 <- as.POSIXct("2026-03-02 08:24:37", tz = "UTC")
#' duracion_min(t0, t0 + 631)
#' @export
duracion_min <- function(inicio, fin) {
  d <- as.numeric(difftime(fin, inicio, units = "mins"))
  d[d < 0 | d > 720] <- NA
  d
}
```

Cada etiqueta tiene un papel: la primera línea es el título; `@param` describe cada argumento; `@return`, lo que devuelve; `@examples`, código que se ejecuta al revisar el paquete (si se rompe, `check()` lo avisa), y `@export` hace pública la función. `devtools::document()` convierte esos comentarios en `man/duracion_min.Rd` y en la línea `export(duracion_min)` del `NAMESPACE`.

El laboratorio arma el paquete completo paso a paso, archivo por archivo, y te deja romper la función para ver cómo reaccionan las pruebas.

> **Laboratorio interactivo: Un paquete mínimo con una función, su documentación y su prueba, armado paso a paso**
>
> Avanza por los once pasos: cada uno muestra el comando que escribes en la consola, los archivos que aparecen (en verde) o cambian (en azul) en la carpeta `riberabici` y su contenido. Pulsa cualquier archivo para verlo. En los pasos de `test()` y `check()`, marca la casilla del error para ver qué responden las pruebas cuando la función resta al revés.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-lab-2

## Pruebas con testthat

Una **prueba unitaria** (*unit test*) es un pedazo de código que llama a una función con datos que conoces y compara el resultado con lo esperado. **testthat** es el paquete estándar para escribirlas en R. Las pruebas van en `tests/testthat/`, en archivos que empiezan por `test-`, y se agrupan con `test_that("qué se prueba", { … })`:

```
test_that("las duraciones imposibles quedan NA", {
  t0 <- as.POSIXct("2026-03-02 08:24:37", tz = "UTC")
  expect_true(is.na(duracion_min(t0, t0 - 60)))
  expect_true(is.na(duracion_min(t0, t0 + 2 * 86400)))
})
```

Cada `expect_*` es una afirmación: `expect_equal()` compara con tolerancia numérica (para no fallar por el decimal 15), `expect_identical()` exige igualdad exacta, `expect_true()`, `expect_error()` comprueba que algo **sí** falle (que `limpiar_viajes` rechace un data frame sin la columna `fin`), `expect_warning()`, `expect_snapshot()` guarda una salida impresa y avisa si cambia.

¿Qué conviene probar? Los casos que ya te mordieron. Cada rareza del archivo de RiberaBici es una prueba: una fila duplicada debe desaparecer, el taller E99 no debe contar, un viaje que llega a E17 el 10 de mayo debe sumar una hora, un re-anclaje de 30 segundos no es un viaje. Con una tabla pequeña armada a mano dentro de la prueba, cada regla queda escrita como algo que se comprueba solo, cada vez. Cuando Ignacio avise de un nuevo atraso de reloj, Gabriela cambiará la función y las pruebas le dirán en segundos si rompió otra regla.

> **En la práctica.** **La prueba que encontró el error antes que Ernesto.** Al pasar `limpiar_viajes()` al paquete, Gabriela escribió una prueba con seis viajes inventados, uno por rareza. La prueba del reloj de E17 falló: en su versión nueva comparaba `as.Date(v$inicio) <= as.Date(hasta)`, que incluye el día 18 de mayo completo, y los viajes de ese día se corregían sin estar atrasados. Eran apenas unos viajes, pero habrían movido el informe de mayo. `devtools::test()` lo marcó en rojo un viernes por la tarde; el lunes, Ernesto recibió el número correcto sin enterarse.

### Práctica (en la terminal): Arma el paquete riberabici y pruébalo

Vas a crear un paquete de verdad con `duracion_min()`, su documentación y sus pruebas, y a instalarlo para usarlo desde `~/bicis`. El paquete va en su propia carpeta, `~/riberabici`, separada del proyecto de análisis. Instala las herramientas una sola vez (en Windows, devtools puede sugerirte instalar Rtools, que se descarga de CRAN; un paquete solo con código R no lo necesita):

```
install.packages(c("devtools", "usethis", "roxygen2", "testthat"))
usethis::create_package("~/riberabici")
```

1. Se abre una ventana nueva de RStudio o Positron con el proyecto `riberabici`. En su consola, crea el archivo de código y pega en él la función `duracion_min` con sus comentarios `#'` de la sección anterior:

```
usethis::use_r("duracion")
```

2. Genera la documentación, carga el paquete y pruébalo a mano:

```
devtools::document()
devtools::load_all()
duracion_min(as.POSIXct("2026-03-02 08:24:37", tz = "UTC"), as.POSIXct("2026-03-02 08:35:08", tz = "UTC"))
?duracion_min
```

3. Prepara las pruebas y crea el archivo de prueba:

```
usethis::use_testthat()
usethis::use_test("duracion")
```

4. En el archivo `tests/testthat/test-duracion.R` que se abrió, reemplaza el ejemplo por estas pruebas y guárdalo:

```
test_that("calcula los minutos de un viaje", {
  t0 <- as.POSIXct("2026-03-02 08:24:37", tz = "UTC")
  expect_equal(duracion_min(t0, t0 + 631), 631 / 60)
})

test_that("las duraciones imposibles quedan NA", {
  t0 <- as.POSIXct("2026-03-02 08:24:37", tz = "UTC")
  expect_true(is.na(duracion_min(t0, t0 - 60)))
  expect_true(is.na(duracion_min(t0, t0 + 2 * 86400)))
})
```

5. Corre las pruebas; después cambia en `R/duracion.R` la resta (`difftime(inicio, fin, …)`) y vuelve a correrlas. Deshaz el cambio.

```
devtools::test()
```

6. Agrega la licencia, revisa e instala:

```
usethis::use_mit_license()
devtools::check()
devtools::install()
```

7. Vuelve a la ventana del proyecto `bicis` y escribe `library(riberabici)` y `duracion_min(Sys.time(), Sys.time() + 600)`.

**Qué observar:** el viaje del paso 2 (el 1000460, de E19 a E06) dura 10,51667 minutos, y `?duracion_min` abre una página de ayuda que tú escribiste. `test()` termina en `[ FAIL 0 | WARN 0 | SKIP 0 | PASS 3 ]`; con la resta al revés fallan dos de las tres afirmaciones y cada falla dice qué esperaba y qué obtuvo. `check()` tarda más porque construye el paquete, corre el ejemplo y las pruebas y revisa la documentación: la meta es `0 errors ✔ | 0 warnings ✔ | 0 notes ✔`. Al final, una función tuya se carga con `library()` en cualquier proyecto, como dplyr.

## Entornos reproducibles con renv

El paquete resuelve qué código usan todos. Queda el otro problema de Ignacio: su proceso usa una versión de dplyr y Gabriela otra. Un análisis que hoy da 70.796 viajes puede dar otro número, o fallar, dentro de un año, cuando un paquete cambie el comportamiento de una función. Que un análisis dé el mismo resultado en otro equipo o en otro momento se llama **reproducibilidad** (*reproducibility*).

> **Imagínalo así.** Un libro de cocina dice «una taza de harina», pero la harina de este año no es igual a la del año pasado. Si una torta salió perfecta, el pastelero cuidadoso anota la marca y el lote de cada ingrediente y guarda una bolsa de cada uno. Quien quiera repetir la torta exacta compra esos mismos lotes. renv es esa libreta de lotes para los paquetes de un proyecto.

Sin renv, todos tus proyectos comparten una sola **biblioteca** (*library*) de paquetes: actualizar dplyr para uno lo actualiza para todos. **renv** le da a cada proyecto su propia biblioteca y anota en un archivo, `renv.lock`, la versión exacta y el origen de cada paquete. El ciclo tiene tres comandos:

- `renv::init()` crea la biblioteca del proyecto (en `renv/library`), instala ahí los paquetes que tu código usa y escribe el primer `renv.lock`.
- `renv::snapshot()` actualiza `renv.lock` después de instalar o actualizar paquetes; `renv::status()` avisa si la biblioteca y el archivo no coinciden.
- `renv::restore()`, en otro equipo o dentro de un año, lee `renv.lock` e instala exactamente esas versiones.

*Diagrama: **Cómo congela renv las dependencias.** A la izquierda, tu equipo: el proyecto `~/bicis` con su código y sus datos; `renv::init()` le da una biblioteca propia y `renv::snapshot()` escribe en `renv.lock` la versión exacta de cada paquete. El archivo viaja con el proyecto (por Git). A la derecha, otro equipo: `renv::restore()` instala esas mismas versiones y el guion da los mismos números. Abajo, lo que renv no congela.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/06-objetos-y-paquetes.html#06-diagrama-4))

`renv.lock` es texto (JSON) y va al control de versiones junto con el código; la carpeta `renv/library` no, porque se reconstruye. renv tiene límites que conviene conocer: congela los paquetes de R, pero no la versión de R misma, ni el sistema operativo, ni las bibliotecas del sistema que algunos paquetes necesitan (por ejemplo, las de mapas o las de cifrado). Para esa capa están los contenedores, que se ven en el curso de [DevOps](https://aaramirez.github.io/devops/temario.html), y herramientas como rig, que instala y alterna varias versiones de R en un mismo equipo.

### Práctica (en la terminal): Congela las dependencias del proyecto bicis

Vas a darle a `~/bicis` su propia biblioteca con renv, mirar el archivo `renv.lock` y simular la llegada a un equipo nuevo. Abre el proyecto `bicis` en RStudio o Positron. La primera vez renv instala en el proyecto los paquetes que encuentra en tus guiones, así que puede tardar varios minutos.

```
install.packages("renv")
renv::init()
renv::status()
```

1. Abre en el explorador el archivo `renv.lock` de la carpeta `bicis` y busca `"dplyr"`.
2. Instala un paquete nuevo en el proyecto, úsalo en un guion y actualiza el archivo:

```
install.packages("janitor")
renv::status()
renv::snapshot()
```

3. Borra la carpeta `renv/library` con el proyecto cerrado, vuelve a abrirlo y restaura:

```
renv::restore()
```

**Qué observar:** después de `init()`, la carpeta tiene `renv.lock`, una carpeta `renv/` y un archivo `.Rprofile` que activa la biblioteca del proyecto cada vez que lo abres. En `renv.lock`, cada paquete aparece con su `"Version"` y su `"Repository"` (CRAN). Al instalar janitor, `status()` avisa que la biblioteca y el archivo no coinciden hasta que haces `snapshot()` (renv solo anota los paquetes que tus guiones usan: si janitor no aparece en ningún `library()`, te lo dirá). Tras borrar la biblioteca, `restore()` reinstala exactamente las versiones anotadas: es lo que haría Ignacio en el servidor del proceso nocturno.

## La idea clave

En R, un objeto se comporta según su clase. Con S3, la clase es un vector de texto y los métodos son funciones con nombre `generico.clase`: `UseMethod()` recorre el vector y ejecuta el primero que existe, lo que explica por qué `print` y `summary` funcionan con todo y cómo se hereda. S4 agrega declaración y validez; R6, objetos que cambian en el lugar. Para compartir el código, un paquete pone las funciones en `R/`, la documentación en comentarios roxygen2 y las reglas en pruebas de testthat, y devtools y usethis hacen el trabajo pesado. renv cierra el círculo: anota la versión exacta de cada paquete para que el análisis dé lo mismo en otro equipo y dentro de un año.

## Pruébate

### Pruébate

- **¿Qué hace `UseMethod("print")` cuando `class(x)` es `c("viaje_electrico", "viaje")`?**
  Respuesta: Busca en orden `print.viaje_electrico`, `print.viaje` y `print.default`, y ejecuta la primera función que existe.
- **¿Para qué sirve `NextMethod()`?**
  Respuesta: Para que un método, después de hacer su parte, llame al método siguiente de la cadena de clases. Así una subclase agrega comportamiento sin reescribir el de su clase madre.
- **Haces `otra <- e06`, donde `e06` es un objeto R6, y después `otra$llega()`. ¿Cambia `e06`? ¿Y si fuera una lista?**
  Respuesta: Con R6 sí cambia, porque las dos variables apuntan al mismo objeto (semántica de referencia). Con una lista no, porque R copia al modificar.
- **¿Qué diferencia hay entre `Imports` y `Suggests` en `DESCRIPTION`?**
  Respuesta: `Imports` son paquetes que el tuyo necesita para funcionar y se instalan con él; `Suggests` son paquetes que solo hacen falta para las pruebas, los ejemplos o las viñetas.
- **¿Por qué no se edita a mano `NAMESPACE` ni `man/`?**
  Respuesta: Porque los genera `devtools::document()` a partir de los comentarios roxygen2; si se editan a mano, la próxima vez que se documente el cambio se pierde.
- **¿Qué guarda `renv.lock` y qué no resuelve renv?**
  Respuesta: Guarda la versión exacta y el origen de cada paquete del proyecto. No congela la versión de R, el sistema operativo ni las bibliotecas del sistema; para eso hacen falta contenedores u otras herramientas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se declaran las propiedades y los métodos en S7, y qué paquetes conocidos ya lo usan?
   Pista: busca «S7 R Consortium object oriented».
2. ¿Qué es el despacho múltiple de S4 y por qué S3 no lo tiene?
   Pista: busca «S4 multiple dispatch signature».
3. ¿Qué revisa CRAN además de R CMD check antes de aceptar un paquete, y qué es una «dependencia inversa»?
   Pista: busca «CRAN repository policy» y «revdepcheck».
4. ¿Qué es la integración continua y cómo correr `check()` en cada cambio con GitHub Actions?
   Pista: busca «r-lib actions check-standard».
5. ¿Qué son los servidores de paquetes con fecha (como las instantáneas de Posit Package Manager) y cómo complementan a renv?

## Para saber más

### Para saber más

- [R Packages (2.ª ed.)](https://r-pkgs.org/) · el libro gratuito de Wickham y Bryan sobre cómo escribir paquetes, en inglés
- [renv](https://rstudio.github.io/renv/) · introducción y referencia, en inglés
