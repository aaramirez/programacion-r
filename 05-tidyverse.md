---
titulo: "El tidyverse y la tubería"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/programacion-r/05-tidyverse.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El tidyverse y la tubería

*La función de limpieza de Gabriela funciona, pero se lee como una lista de corchetes. Este capítulo la reescribe como una tubería de verbos que se lee de arriba abajo, enseña a escribir funciones propias que hablen el mismo idioma y muestra qué hacer cuando los datos ya no caben en la memoria o viven en una base de datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/05-tidyverse.html.

## La filosofía del tidyverse: funciones con nombre de verbo que reciben y devuelven tablas

Cecilia Mora, la coordinadora de la flota, abre el guion `limpiar.R` del capítulo 04 para entender cómo se calcula la duración de un viaje. Ve `v[v$duracion_min >= 1 & v$duracion_min <= 720, ]` y se rinde: «¿Por qué hay una coma antes del corchete?». Gabriela Rondón le explica que la coma separa filas de columnas, pero se queda pensando. El código hace lo correcto y casi nadie fuera de ella puede leerlo. Ernesto Salas, además, quiere ahora los viajes por barrio y el efecto de la lluvia, lo que obliga a cruzar tres tablas.

El **tidyverse** es una colección de paquetes de R pensados para trabajar juntos con una misma gramática. Su idea central: cada operación con una tabla es una función con **nombre de verbo** (`filter`, `select`, `mutate`, `summarise`), que recibe una tabla como primer argumento y devuelve otra tabla. Como la salida de una es la entrada de la siguiente, se pueden encadenar.

> **Imagínalo así.** Una línea de lavado de autos. El auto entra por un extremo y pasa por estaciones con nombre claro: prelavado, jabón, cepillos, enjuague, secado. Cada estación hace una sola cosa, recibe un auto y entrega un auto, y el orden se lee en el letrero de la entrada. Si quieres agregar el encerado, pones una estación más. Nadie tiene que entender la máquina entera para saber qué le pasa al auto.

`library(tidyverse)` carga nueve paquetes núcleo: **dplyr** (transformar tablas), **tidyr** (cambiar su forma), **readr** (leer archivos de texto), **tibble** (el data frame moderno, capítulo 03), **purrr** (iterar, capítulo 04), **stringr** (texto), **forcats** (factores), **lubridate** (fechas) y **ggplot2** (gráficos, capítulo 07). Todos comparten convenciones: la tabla va primero, las columnas se nombran sin comillas y el resultado es siempre un tibble.

Debajo hay una idea sobre los datos: los **datos ordenados** (*tidy data*), donde cada variable es una columna, cada observación una fila y cada tipo de unidad una tabla. `viajes.csv` ya lo es: un viaje por fila. El método completo para limpiar, unir y explorar tablas, con sus trampas, está en el curso de [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html); aquí interesa cómo se escribe en R.

## La tubería: `%>%` de magrittr y `|>` de R base

Sin tubería, encadenar verbos obliga a anidar funciones, que se leen de adentro hacia afuera, o a crear una variable intermedia en cada paso. La **tubería** (*pipe*) resuelve las dos cosas: `x |> f(y)` significa `f(x, y)`. El valor de la izquierda entra como primer argumento de la función de la derecha.

*Diagrama: **De anidado a tubería, y la forma de la tabla en cada paso.** Arriba a la izquierda, cuatro verbos anidados: lo primero que pasa (el `filter`) está en el centro. A la derecha, los mismos verbos con `|>`, que se leen en el orden en que ocurren. Abajo, qué le hace cada verbo a la tabla: `filter` quita filas, `mutate` agrega una columna, `group_by` solo marca grupos (colores), `summarise` deja una fila por grupo y `arrange` las ordena.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/05-tidyverse.html#05-diagrama-1))

Hay dos tuberías en R, y las vas a ver las dos en código ajeno:

- **`%>%`**, del paquete **magrittr**, nació en 2014 y popularizó la idea. Es una función: se puede usar `.` para poner el valor en otro lugar (`viajes %>% lm(duracion_min ~ tipo_bici, data = .)`) y acepta llamar a una función sin paréntesis (`x %>% head`).
- **`|>`**, la tubería nativa, llegó a R base en la versión 4.1 (2021). No es una función sino una transformación del código antes de evaluarlo, así que no cuesta nada. Exige paréntesis (`x |> head()`) y, desde R 4.2, acepta el marcador `_` solo con nombre (`viajes |> lm(duracion_min ~ tipo_bici, data = _)`); desde R 4.3, también al principio de una extracción (`viajes |> _$duracion_min`).

Este curso usa `|>`: viene con R, no necesita paquetes y la documentación del tidyverse ya la usa en sus ejemplos. En RStudio y Positron, Ctrl+Shift+M (Cmd+Shift+M en macOS) escribe la tubería; en las opciones globales se elige cuál de las dos.

La tubería cambia la forma de leer un análisis: cada línea es un paso y se puede mirar el resultado de cualquiera, borrando lo que sigue. El laboratorio hace exactamente eso con la muestra de RiberaBici.

> **Laboratorio interactivo: Una tubería paso a paso: agrega un verbo y mira la tabla intermedia de los viajes**
>
> La tubería completa limpia la muestra de 496 viajes con la regla del curso y responde «¿de qué estaciones salen más viajes y cuánto duran?». Agrega verbos de a uno con el botón y pulsa cualquier línea para ver la tabla que sale de ese paso: cuántas filas y columnas tiene, qué columnas son nuevas y si está agrupada. Los cálculos se hacen en tu navegador con los datos de la muestra.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/05-tidyverse.html#05-lab-1

## Los verbos de dplyr y tidyr en R

Un puñado de verbos cubre casi todo. Los de **dplyr** que trabajan sobre filas: `filter()` se queda con las que cumplen una condición; `arrange()` las ordena (con `desc()` al revés); `distinct()` quita repetidas; `slice_head()`, `slice_max()` y compañía eligen por posición o por valor. Sobre columnas: `select()` elige o descarta; `rename()` cambia nombres; `mutate()` crea o modifica, sin cambiar el número de filas; `relocate()` las mueve. Sobre grupos: `group_by()` marca los grupos y `summarise()` resume cada uno en una fila; `count()` es el atajo de los dos para contar. Desde dplyr 1.1, muchos verbos aceptan `.by = barrio` para agrupar solo esa operación, sin dejar la tabla agrupada.

Con ellos, la función de limpieza del capítulo 04 se vuelve una tubería:

```
validos <- viajes |>
  distinct() |>
  filter(estacion_origen != "E99", !is.na(fin)) |>
  mutate(
    fin = if_else(estacion_destino == "E17" & estacion_origen != "E17" &
                    between(as_date(inicio), ymd("2026-05-04"), ymd("2026-05-17")),
                  fin + hours(1), fin),
    usuario = str_to_lower(str_trim(usuario)),
    duracion_min = as.numeric(fin - inicio, units = "mins"),
    anio_nacimiento = na_if(anio_nacimiento, 1900)
  ) |>
  filter(between(duracion_min, 1, 720))
```

Se lee casi como la regla escrita en castellano, y resuelve con lubridate la pista de E17 que dejó el capítulo 02. `between(x, a, b)` es `x >= a & x <= b`; `if_else` elige fila por fila y exige que las dos ramas tengan el mismo tipo; `na_if` cambia un valor centinela por `NA`. Hay una diferencia con la versión de R base: si la tabla viene de `readr::read_csv()`, las fechas ya llegan como fechas y los espacios sobrantes del texto ya se quitaron al leer (por eso `abonado ` con espacio no aparece entre las formas sucias del usuario).

Otra diferencia con R base es el **reciclaje estricto**: dentro de `mutate` o al armar un tibble, un vector se recicla solo si tiene largo 1 (una constante) o el largo exacto de la tabla. El reciclaje silencioso de un vector de largo 2 sobre 486 filas, que el capítulo 02 mostró como fuente de sorpresas, aquí es un error con un mensaje claro.

Para combinar tablas, dplyr tiene la familia de uniones: `left_join()`, `inner_join()`, `full_join()`, `anti_join()` y `semi_join()`. La clave se declara con `join_by()`, que admite nombres distintos a cada lado: `left_join(estaciones, by = join_by(estacion_origen == estacion_id))` le pega a cada viaje el nombre, el barrio y la altitud de su estación de salida. Así salen las salidas por barrio: Centro 17.498, Ribera 15.014, Mercado 11.350, Universidad 10.866, Las Lomas 10.013 y Puerto Nuevo 6.055.

**tidyr** cambia la forma de la tabla. `pivot_longer()` pasa columnas a filas (de «un mes por columna» a «una fila por mes») y `pivot_wider()` hace lo contrario, útil para presentar un resultado. `separate_wider_delim()` parte una columna de texto en varias; `complete()` agrega las combinaciones que faltan (una estación sin viajes una hora cualquiera aparece con cero en lugar de no aparecer), y `replace_na()` y `drop_na()` tratan los vacíos.

### Práctica (en la terminal): La limpieza y el efecto de la lluvia, con el tidyverse

Vas a leer las tres tablas con readr, limpiar los viajes con la tubería, unirlos con las estaciones y con el clima, y armar una tabla de viajes por día según el tipo de día y la lluvia. Instala el tidyverse una sola vez (tarda unos minutos: son muchos paquetes):

```
install.packages("tidyverse")
```

1. Guarda este guion como `cap05.R` en `~/bicis` y córrelo con `source("cap05.R", echo = TRUE)`:

```
library(tidyverse)
viajes <- read_csv("datos/viajes.csv", show_col_types = FALSE)
estaciones <- read_csv("datos/estaciones.csv", show_col_types = FALSE)
clima <- read_csv("datos/clima.csv", show_col_types = FALSE)
glimpse(viajes)
count(viajes, usuario, sort = TRUE)
validos <- viajes |>
  distinct() |>
  filter(estacion_origen != "E99", !is.na(fin)) |>
  mutate(
    fin = if_else(estacion_destino == "E17" & estacion_origen != "E17" &
                    between(as_date(inicio), ymd("2026-05-04"), ymd("2026-05-17")),
                  fin + hours(1), fin),
    usuario = str_to_lower(str_trim(usuario)),
    duracion_min = as.numeric(fin - inicio, units = "mins"),
    anio_nacimiento = na_if(anio_nacimiento, 1900)
  ) |>
  filter(between(duracion_min, 1, 720))
nrow(validos)
validos |>
  left_join(estaciones, by = join_by(estacion_origen == estacion_id)) |>
  count(barrio, sort = TRUE)
por_dia <- validos |>
  count(fecha = as_date(inicio), name = "viajes") |>
  left_join(clima, by = "fecha") |>
  mutate(
    dia = if_else(wday(fecha, week_start = 1) <= 5, "laborable", "fin de semana"),
    cielo = case_when(
      is.na(lluvia_mm) ~ NA,
      lluvia_mm == 0 ~ "seco",
      lluvia_mm < 5 ~ "llovizna",
      .default = "lluvia"
    ),
    cielo = fct_relevel(cielo, "seco", "llovizna", "lluvia")
  )
por_dia |>
  filter(!is.na(cielo)) |>
  summarise(viajes_por_dia = round(mean(viajes), 1), .by = c(dia, cielo)) |>
  pivot_wider(names_from = cielo, values_from = viajes_por_dia)
validos |>
  filter(wday(inicio, week_start = 1) <= 5) |>
  count(hora = hour(inicio)) |>
  slice_max(n, n = 3)
```

2. Cambia `.by = c(dia, cielo)` por `.by = dia` y borra la línea de `pivot_wider`: mira qué pierde la tabla.

**Qué observar:** `glimpse` muestra que readr leyó `inicio` y `fin` como `<dttm>` (fecha y hora) y no como texto. El conteo crudo de `usuario` tiene seis formas, no siete: el espacio final ya se quitó al leer. Quedan 70.796 viajes válidos, igual que con R base. En la tabla final, un día laborable seco tiene en promedio 481 viajes y uno con lluvia (5 mm o más) 261, casi la mitad; los fines de semana bajan de 354 a 204. Las horas con más viajes en días laborables son las 7 (7.804), las 17 (7.389) y las 18. Una sola tubería por pregunta, y cada una se lee de arriba abajo.

## Evaluación no estándar y *tidy evaluation*: `{{ }}`, `.data` y `across()`

En `filter(viajes, duracion_min > 30)` pasa algo que no ocurre en el resto de R: `duracion_min` no existe como variable. Si lo escribes solo en la consola, R responde *object 'duracion_min' not found*. Funciona porque `filter` no evalúa su argumento de inmediato (la evaluación perezosa del capítulo 04): recibe el **código** `duracion_min > 30` y lo evalúa él, buscando los nombres primero entre las columnas de la tabla. A eso se le llama **evaluación no estándar** (*non-standard evaluation*), y la versión del tidyverse, con reglas precisas, se llama **evaluación ordenada** (*tidy evaluation*).

> **Imagínalo así.** En una reunión, alguien dice «pásame el informe». Si estás en la oficina de finanzas, entiendes el informe de finanzas que está sobre la mesa; solo si no hay ninguno ahí, piensas en otro. Las palabras son las mismas; el lugar donde se dicen decide a qué se refieren. Un verbo de dplyr pone la tabla sobre la mesa antes de escuchar tus nombres.

Esa «mesa» se llama **máscara de datos** (*data mask*): las columnas tapan a las variables del entorno con el mismo nombre. Es muy cómodo en un análisis y trae dos problemas. El primero, la ambigüedad: si la tabla tiene una columna `limite` y tu entorno una variable `limite`, gana la columna. Para no adivinar están los pronombres `.data$limite` (la columna) y `.env$limite` (la variable).

El segundo problema aparece al escribir funciones propias. Gabriela quiere una función `contar_por(df, col)` para contar viajes por cualquier columna, y escribe `df |> count(col)`. Falla: `count` busca una columna llamada literalmente `col`. La solución es **abrazar** (*embrace*) el argumento con dobles llaves: `count({{ col }})` le dice a dplyr «usa el código que escribió quien llamó a mi función». Con `contar_por(viajes, usuario)`, dentro de `count` queda `usuario`.

*Diagrama: **La máscara de datos y por qué hacen falta las llaves.** A la izquierda, cómo resuelve `filter` dos nombres: `duracion_min` lo encuentra entre las columnas de la tabla y `limite`, en el entorno. A la derecha, arriba, una función que envuelve a `count` sin llaves y el error que produce; abajo, la misma función con `{{ col }}`, que pasa el nombre de la columna que escribió quien llama.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/05-tidyverse.html#05-diagrama-2))

Otras piezas que completan la caja de herramientas:

- Cuando el nombre de la columna llega como **texto** (de un menú de Shiny, de un vector de nombres), se usa `.data[[nombre]]`: `count(df, .data[[col]])`. `{{ }}` es para código; `.data[[ ]]`, para texto.
- Para que el nombre de una columna nueva dependa de un argumento, se usa `:=` y las llaves dentro de un texto: `summarise("mediana_{{ var }}" := median({{ var }}))`.
- `across()` aplica una función a varias columnas dentro de `mutate` o `summarise`, elegidas con la sintaxis de `select` (**selección ordenada**, *tidy selection*): `summarise(across(c(duracion_min, anio_nacimiento), \(x) median(x, na.rm = TRUE)))` o `across(where(is.numeric), …)`. Dentro de una función, `across({{ cols }}, …)` pasa la selección que te dieron.
- `pick()` toma un grupo de columnas como una tabla, útil para pasarlas a una función que espera un data frame.

> **Laboratorio interactivo: Escribe tu propia función con `{{ }}` y mira por qué falla sin ella**
>
> Seis ejemplos con la muestra limpia de RiberaBici y dplyr de verdad: la función que falla sin llaves, la que funciona con ellas, dos argumentos y un nombre dinámico, `across()`, `.data[[ ]]` con nombres en texto y el choque entre una columna y una variable. Carga R y dplyr, edita el código y compara: por ejemplo, quita las llaves del ejemplo 2 y vuelve a ejecutar.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/05-tidyverse.html#05-lab-2

> **En la práctica.** **Una función, todos los informes.** Con `resumir_por <- function(df, grupo, var)` escrita con llaves, Gabriela arma en una tarde los informes que antes copiaba: por tipo de bici, por usuario, por barrio de salida y por hora. Cada uno es una línea: `resumir_por(validos, barrio, duracion_min)`. Cuando Ernesto pide «lo mismo, pero solo días de lluvia», agrega un `filter` antes de la llamada y no toca la función.

## Fechas con lubridate, texto con stringr y factores con forcats

Tres paquetes del tidyverse se ocupan de tipos de datos con reglas propias. Los tres tienen funciones con un prefijo común, lo que ayuda a encontrarlas con el autocompletado.

**lubridate** trabaja con fechas y horas. R base ya sabe hacerlo: `as.POSIXct("2026-05-04 07:15:00", tz = "UTC")` guarda una fecha y hora como segundos desde el 1 de enero de 1970, y `as.Date()` guarda días; lubridate pone encima nombres fáciles de recordar. Sus funciones para leer llevan el orden en el nombre: `ymd("2026-05-04")`, `dmy("04/05/2026")`, `ymd_hms("2026-05-04 07:15:00")`, siempre con `tz = "UTC"` por omisión. Para extraer partes: `year()`, `month()`, `day()`, `hour()`, `wday(x, week_start = 1)` (1 = lunes). Para redondear: `floor_date(inicio, "hour")` lleva cada viaje al comienzo de su hora, ideal para contar viajes por hora; `floor_date(inicio, "week")`, a su semana. Y distingue dos formas de sumar tiempo: los **periodos** (*periods*), como `months(1)`, siguen el calendario (del 31 de enero, un mes después es… no existe, y da `NA`), mientras que las **duraciones** (*durations*), como `ddays(30)`, cuentan segundos exactos. Para RiberaBici, que no cambia la hora en verano, `fin + hours(1)` corrige el reloj de E17 sin sorpresas.

**stringr** trabaja con texto, con funciones que empiezan por `str_` y el texto siempre como primer argumento: `str_to_lower()`, `str_trim()`, `str_detect(x, "^E1")` (¿empieza por E1?), `str_replace()`, `str_sub()`, `str_pad("7", 2, pad = "0")` (da `"07"`). Los patrones son **expresiones regulares** (*regular expressions*), un mini lenguaje para describir texto. Por dentro usa el paquete stringi, que maneja bien las tildes de `mecánica` y `eléctrica`.

**forcats** trabaja con factores (capítulo 03), funciones con prefijo `fct_`: `fct_relevel()` fija el orden de los niveles (en la práctica, «seco, llovizna, lluvia» en vez del orden alfabético); `fct_infreq()` los ordena por frecuencia, ideal antes de un gráfico de barras; `fct_lump_n(barrio, 3)` deja los tres más frecuentes y junta el resto en «Other»; `fct_recode()` les cambia el nombre.

## Datos grandes: data.table, arrow y duckdb

`viajes.csv` tiene 72.283 filas y 6 MB: cabe holgado en memoria. Pero un sistema de bicicletas grande genera millones de viajes al año, y ahí dplyr sobre un data frame empieza a sufrir: el archivo tarda en leerse y cada paso copia columnas. Hay tres salidas, y la buena noticia es que dos de ellas se manejan con los mismos verbos.

> **Imagínalo así.** Para saber cuántas personas de cada barrio hay en un estadio no las metes a todas en tu oficina para contarlas. O las cuentas tú muy rápido en la puerta (data.table), o pides la planilla de entradas y lees solo la columna del barrio (arrow), o le pides el conteo al encargado del estadio, que tiene sus propios contadores (una base de datos). En los dos últimos casos, a tu oficina llega una hoja con seis números.

- **data.table** es un paquete de R con su propia sintaxis compacta, `DT[i, j, by]`: filtra con `i`, calcula con `j` y agrupa con `by`. `dt[usuario == "abonado", .N, by = estacion_origen]` cuenta salidas de abonados por estación. Es de los motores en memoria más rápidos que existen, modifica las columnas en el lugar (`:=`) sin copiar la tabla, y `fread()` lee CSV grandes en segundos. Si prefieres los verbos de dplyr, el paquete dtplyr los traduce a data.table.
- **arrow** lee y escribe archivos **Parquet**, un formato por columnas, comprimido y con tipos. `open_dataset("viajes_parquet/")` apunta a una carpeta de archivos sin cargarlos, los verbos de dplyr se ejecutan sobre ella y solo se leen las columnas y filas que la consulta necesita. Sirve para datos más grandes que la memoria.
- **duckdb** es una base de datos analítica que vive dentro del proceso de R, sin servidor que instalar. Lee CSV y Parquet directamente, habla SQL y, con dbplyr, también los verbos de dplyr.

*Diagrama: **El mismo código de dplyr, cuatro lugares donde se calcula.** Arriba, una consulta de dplyr que termina en `collect()`. Debajo, cuatro motores: en memoria (dplyr y data.table), sobre archivos Parquet (arrow), en una base dentro del proceso (duckdb) y en un servidor de base de datos (DBI y dbplyr). Abajo, qué llega a R: en el primer caso, todas las filas desde el principio; en los otros tres, solo el resultado, y solo al pedir `collect()`.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/05-tidyverse.html#05-diagrama-3))

La idea que comparten arrow, duckdb y las bases de datos es la **evaluación diferida** (*lazy evaluation*, la misma pereza del capítulo 04, ahora con tablas): los verbos no calculan, arman una consulta. Nada se ejecuta hasta que pides el resultado con `collect()`, y entonces el motor hace el trabajo y a R llegan solo las filas finales. Con 72.283 viajes, contar salidas por estación devuelve 24 filas; con 72 millones, también.

> **Un caso real.** **Datos abiertos de bicicletas públicas.** Varios sistemas reales publican cada viaje como datos abiertos. Citi Bike, el sistema de Nueva York, ofrece en su página de datos del sistema archivos CSV comprimidos con los viajes de cada mes, con columnas muy parecidas a las de RiberaBici: inicio, fin, estaciones, tipo de bici y tipo de usuario. Un año completo suma decenas de millones de filas, más de lo que se maneja con comodidad como data frame en un portátil. Es el caso típico para convertir los CSV a Parquet una vez y consultarlos después con arrow o duckdb.

## Conectar con bases de datos: DBI y dbplyr

En muchas organizaciones los datos no llegan como CSV: viven en una base de datos. R se conecta a ellas con **DBI** (*Database Interface*, interfaz de bases de datos), un paquete que define las mismas funciones para todos los motores, y un paquete **controlador** (*driver*) por motor: RSQLite, RPostgres, odbc (para SQL Server y casi cualquier otro), duckdb.

```
library(DBI)
con <- dbConnect(RSQLite::SQLite(), "bicis.sqlite")
dbWriteTable(con, "viajes", validos)
dbGetQuery(con, "SELECT usuario, COUNT(*) AS n FROM viajes GROUP BY usuario")
dbDisconnect(con)
```

`dbConnect` abre la conexión, `dbGetQuery` manda SQL y devuelve un data frame, `dbWriteTable` sube una tabla, `dbListTables` lista las que hay y `dbDisconnect` cierra. Contra un servidor real, el usuario y la contraseña **nunca** van en el código: se leen de variables de entorno (`Sys.getenv("BD_CLAVE")`, con el archivo `.Renviron`) o de un gestor de secretos como el paquete keyring.

**dbplyr** es el puente con dplyr: `tbl(con, "viajes")` da una tabla perezosa, los verbos se traducen a SQL y `show_query()` muestra la traducción. Así, quien sabe dplyr puede consultar una base sin escribir SQL, y quien sabe SQL puede revisar exactamente qué se envía. dbplyr conoce los dialectos: el mismo código produce `LIMIT 5` en PostgreSQL y `TOP 5` en SQL Server. El SQL a fondo, con índices, transacciones y planes de ejecución, está en el curso de [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

> **Laboratorio interactivo: La misma consulta en dplyr y el SQL que genera dbplyr**
>
> Con dbplyr y una conexión simulada (sin base de datos real), mira el SQL que se enviaría para contar las salidas de abonados por estación, compáralo con el resultado de dplyr en memoria, cambia de motor (PostgreSQL y SQL Server) y descubre qué pasa con una función que dbplyr no sabe traducir.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/05-tidyverse.html#05-lab-3

Una regla práctica para trabajar con bases grandes: **filtra y resume en la base, trae a R solo lo necesario**. Un `collect()` demasiado temprano baja la tabla entera por la red. Y si una función de R no tiene traducción (una tuya, o una estadística compleja), haz la parte pesada en la base, `collect()` el resultado ya chico y termina en R.

### Práctica (en la terminal): Tres motores para la misma pregunta: data.table, duckdb y SQLite con dbplyr

Vas a contar las salidas por estación con data.table, con duckdb leyendo el CSV directamente y con una base SQLite consultada desde dplyr. Necesitas `limpiar.R` del capítulo 04. Instala los paquetes una sola vez desde la consola de R:

```
install.packages(c("data.table", "duckdb", "DBI", "RSQLite", "dbplyr"))
```

1. Guarda este guion como `cap05-motores.R` y córrelo con `source("cap05-motores.R", echo = TRUE)`:

```
library(data.table)
dt <- fread("datos/viajes.csv")
dt <- unique(dt)[estacion_origen != "E99" & !is.na(fin)]
dt[, usuario := tolower(trimws(usuario))]
dt[, .N, by = estacion_origen][order(-N)][1:3]
dt[, .(viajes = .N, electricas = mean(tipo_bici == "eléctrica")), by = usuario]

library(DBI)
con <- dbConnect(duckdb::duckdb())
dbGetQuery(con, "
  SELECT estacion_origen, COUNT(*) AS salidas
  FROM read_csv_auto('datos/viajes.csv')
  WHERE estacion_origen <> 'E99'
  GROUP BY estacion_origen
  ORDER BY salidas DESC
  LIMIT 3")
dbDisconnect(con, shutdown = TRUE)

library(dplyr, warn.conflicts = FALSE)
library(dbplyr, warn.conflicts = FALSE)
source("limpiar.R")
validos <- limpiar_viajes(read.csv("datos/viajes.csv", na.strings = ""))
sq <- dbConnect(RSQLite::SQLite(), "bicis.sqlite")
dbWriteTable(sq, "viajes", validos, overwrite = TRUE)
dbListTables(sq)
consulta <- tbl(sq, "viajes") |>
  filter(usuario == "abonado") |>
  count(estacion_origen, sort = TRUE) |>
  head(3)
show_query(consulta)
collect(consulta)
dbDisconnect(sq)
```

2. Abre la carpeta `~/bicis`: aparece el archivo `bicis.sqlite`, la base de datos entera en un solo archivo.

**Qué observar:** data.table y duckdb cuentan sobre datos limpiados solo en parte (data.table sin duplicados, sin taller y sin viajes abiertos; duckdb solo sin taller), así que sus cifras salen algo más altas que las de los viajes válidos: E16 Puente Viejo, E17 y E14, las tres de la Ribera, encabezan las salidas. duckdb leyó el CSV con SQL sin pasar por un data frame (puede avisar dónde guarda sus extensiones: es solo informativo). En la última parte, `show_query` muestra el `SELECT … WHERE … GROUP BY … ORDER BY … LIMIT 3` que dbplyr armó, y solo `collect` trae las tres filas a R. Sorpresa: entre los abonados mandan E09 Residencias (2.891 salidas), E06 Ciudad Universitaria (2.817) y E03 Alcaldía (2.651). La Ribera es de paseos; quien tiene pase anual va a estudiar y a trabajar.

## La idea clave

El tidyverse convierte el análisis en una sucesión de verbos que reciben y devuelven tablas, encadenados con la tubería `|>` en el orden en que ocurren. Los verbos leen los nombres de las columnas como si fueran variables gracias a la evaluación ordenada; para escribir funciones propias que hablen ese idioma, se abrazan los argumentos con `{{ }}` o se usa `.data[[ ]]` cuando el nombre llega como texto. Y el mismo código de dplyr se puede ejecutar en memoria, sobre archivos Parquet con arrow, en duckdb o en una base de datos con dbplyr, que lo traduce a SQL y trae a R solo el resultado.

## Pruébate

### Pruébate

- **¿Qué significa `x |> f(y)`?**
  Respuesta: Es lo mismo que `f(x, y)`: el valor de la izquierda entra como primer argumento de la función de la derecha.
- **¿En qué se diferencian `group_by() |> summarise()` y `mutate()` con `.by`?**
  Respuesta: `summarise` deja una fila por grupo; `mutate` conserva todas las filas y calcula el valor por grupo en cada una. Con `.by` la agrupación vale solo para ese verbo y la tabla no queda agrupada.
- **¿Por qué falla `contar_por <- function(df, col) count(df, col)` y cómo se arregla?**
  Respuesta: Porque `count` busca una columna llamada literalmente `col`. Se arregla con `count(df, {{ col }})`, que pasa el código que escribió quien llamó a la función.
- **Una tabla tiene una columna `limite` y tu entorno una variable `limite`. ¿Cuál usa `filter(df, x > limite)`?**
  Respuesta: La columna, porque la máscara de datos busca primero en la tabla. Para usar la variable, `.env$limite`.
- **¿Qué hace `collect()` en una consulta de dbplyr o arrow?**
  Respuesta: Ejecuta la consulta en el motor (la base de datos o los archivos) y trae el resultado a R como un tibble. Antes de `collect()`, la consulta solo está armada.
- **¿Qué diferencia hay entre `hours(1)` y `dhours(1)` en lubridate?**
  Respuesta: `hours(1)` es un periodo que sigue el calendario y el reloj; `dhours(1)` es una duración de 3.600 segundos exactos. Solo difieren cuando hay cambios de hora o fechas que no existen.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *quosure* y por qué rlang lo necesita para que `{{ }}` funcione dentro de funciones anidadas?
   Pista: busca «rlang quosure» en la documentación de rlang.
2. ¿Cómo guarda Parquet los datos por columnas y por grupos de filas, y por qué eso permite leer solo una parte del archivo?
   Pista: busca «Parquet row groups column chunks».
3. ¿Qué es la «indexación por clave» (`setkey`) de data.table y cómo acelera una búsqueda?
   Pista: busca «data.table keys binary search».
4. ¿Qué es ODBC y por qué un mismo paquete de R puede hablar con SQL Server, Oracle o Snowflake?
5. ¿Qué es duckplyr y en qué se diferencia de usar dbplyr con duckdb?
   Pista: busca «duckplyr tidyverse».

## Para saber más

### Para saber más

- [R for Data Science: Data transformation](https://r4ds.hadley.nz/data-transform.html) · los verbos de dplyr con ejemplos, en inglés
- [Data masking](https://rlang.r-lib.org/reference/topic-data-mask.html) · la evaluación ordenada explicada por rlang, en inglés
- [dbplyr](https://dbplyr.tidyverse.org/) · dplyr contra bases de datos y sus traducciones a SQL, en inglés
