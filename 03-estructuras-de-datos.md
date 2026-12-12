---
titulo: "Listas, factores, matrices y data frames"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Listas, factores, matrices y data frames

*Los vectores del capítulo 02 son los ladrillos; este capítulo muestra lo que R construye con ellos: listas que guardan cualquier cosa, factores para las categorías, matrices para las tablas de números y el data frame, la tabla de R, que por dentro es una lista de vectores del mismo largo. Termina leyendo archivos con R base, readr, readxl y arrow.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html.

## Listas: el contenedor universal

Cecilia Mora, la coordinadora de la flota, le pide a Gabriela una ficha de cada estación: identificador, nombre, capacidad, coordenadas y si está abierta. Son cinco datos de tipos distintos: textos, un entero, dos números decimales y un sí o no. Un vector atómico no sirve, porque solo guarda un tipo. Para mezclar, R tiene la **lista** (*list*).

Una lista es una secuencia de componentes en la que cada componente puede ser **cualquier cosa**: un vector de cualquier tipo y largo, otra lista, una función, una tabla. Se crea con `list()`, y conviene darle nombre a cada componente:

```
e06 <- list(
  id = "E06",
  nombre = "Ciudad Universitaria",
  capacidad = 12L,
  coords = c(lat = 5.3684, lon = -71.1874),
  abierta = TRUE
)
```

> **Imagínalo así.** Una lista es un organizador de viaje con bolsillos: en uno van los documentos, en otro un cargador, en otro una bolsa con tres monedas. Cada bolsillo guarda algo distinto, y hasta puede guardar otro organizador más pequeño. Pedirle a alguien «el bolsillo de los documentos» no es lo mismo que pedirle «los documentos»: en el primer caso te pasa el bolsillo con todo y cierre; en el segundo, solo los papeles.

Esa diferencia entre el bolsillo y su contenido es la clave para sacar cosas de una lista, y es la fuente de confusión número uno de quien empieza con R. Hay tres operadores:

- **`[ ]`, el corchete simple**, devuelve **una lista** con los componentes pedidos: el bolsillo. `e06["coords"]` es una lista de un componente; `e06[c("id", "capacidad")]`, una lista de dos.
- **`[[ ]]`, el doble corchete**, devuelve **el contenido** de un solo componente: lo que hay dentro del bolsillo. `e06[["coords"]]` es el vector de dos números.
- **`$`** es un atajo de `[[ ]]` con el nombre escrito sin comillas: `e06$coords` es lo mismo que `e06[["coords"]]`.

Como `[[ ]]` y `$` devuelven el contenido, se pueden encadenar con los corchetes del capítulo 02: `e06$coords["lat"]` saca el vector de coordenadas y después su elemento `lat`.

*Diagrama: **Una lista y sus tres formas de acceso.** A la izquierda, la lista `e06` como una caja verde con cinco componentes, cada uno con el color de su tipo (texto en ámbar, entero en morado, doble en azul, lógico en rosa) y su largo. A la derecha, las tres formas de pedir: el corchete simple devuelve una lista más pequeña (la caja punteada), y el doble corchete y `$` devuelven el contenido (el vector). Abajo, cómo se encadena el acceso y dos detalles: un nombre que no existe devuelve `NULL`, y `$` completa nombres a medias.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-diagrama-1))

Dos detalles más. Pedir un componente que no existe no da error: `e06[["horario"]]` devuelve `NULL`. Y `$` completa nombres a medias: `e06$cap` encuentra `capacidad`. Es cómodo en la consola, pero en un guion puede devolver un componente que no querías; los tibbles, más adelante en este capítulo, no lo hacen.

Las listas pueden guardar listas, y así se representan datos jerárquicos como los de un archivo JSON (*JavaScript Object Notation*, notación de objetos de JavaScript), el formato en que responden casi todas las interfaces web. La información de todo el sistema puede ser una lista con una lista por estación, y para llegar a la capacidad de E10 se escribe `red$estaciones$E10$capacidad`. Muchas funciones de R devuelven listas: el resultado de un modelo estadístico, por ejemplo, es una lista con los coeficientes, los residuos y una docena de cosas más.

> **Laboratorio interactivo: Corchete simple, doble corchete y `$`: qué devuelve cada uno de una lista**
>
> Pulsa cada expresión y mira qué componente de la lista `e06` se ilumina y qué devuelve: una lista más pequeña (la caja punteada), el contenido (la caja azul) o `NULL`. A la derecha está lo que imprime R, tal cual. Compara `e06[1]` con `e06[[1]]` y fíjate en qué hace `e06$cap`.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-lab-2

## Factores: categorías con niveles

En los viajes hay columnas que no son texto libre sino **categorías**: el tipo de bicicleta (mecánica o eléctrica), el tipo de usuario, el barrio. Tienen un conjunto fijo de valores posibles. Para ellas R tiene el **factor** (*factor*).

> **Imagínalo así.** Piensa en el formulario de una encuesta con casillas para marcar: «abonado», «ocasional». Quien digitaliza las respuestas no copia la palabra cada vez: anota un 1 o un 2 y guarda aparte, una sola vez, qué significa cada número. Un factor hace eso: guarda números pequeños y, en una lista aparte, las etiquetas.

Por dentro, un factor es un vector **entero** con dos atributos: `levels`, las etiquetas posibles, y `class`, que vale `"factor"`. `factor(c("abonado", "ocasional", "abonado"))` guarda los códigos `1 2 1` y los niveles `"abonado" "ocasional"`. Al imprimirlo, R muestra las etiquetas sin comillas y, debajo, la línea `Levels:`.

¿Para qué sirve, si un vector de texto ya guarda las categorías? Por tres razones:

1. **El orden**. Por omisión los niveles van en orden alfabético, pero puedes fijar otro: `factor(barrio, levels = c("Centro", "Universidad", "Las Lomas", "Ribera", "Mercado", "Puerto Nuevo"))`. Ese orden se respeta en las tablas y en los gráficos.
2. **Las categorías vacías**. Un factor recuerda los niveles aunque no aparezcan en los datos. Si en julio no hubo viajes desde E24, `table()` igual muestra E24 con un cero, en vez de omitirla.
3. **Los modelos estadísticos**. Las funciones de modelos de R saben que un factor es una variable categórica y la tratan como tal.

Un factor también desnuda la suciedad de los datos. `nlevels(factor(viajes$usuario))` responde **8**: `ABONADO`, `Abonado`, `Ocasional`, `abonado`, `abonado ` (con un espacio al final), `ocasional`, `ocasional ` y `personal`. Ocho niveles para tres categorías reales. Limpiando el texto antes de convertir, con `factor(tolower(trimws(viajes$usuario)))`, quedan tres: `abonado`, `ocasional` y `personal` (los movimientos del taller). `tolower()` pasa a minúsculas y `trimws()` quita espacios al principio y al final.

*Diagrama: **Un factor por dentro.** A la izquierda, lo que ves al imprimir un factor de cuatro usuarios: etiquetas sin comillas y la línea de niveles. En el centro, lo que guarda R: un vector entero de códigos (en morado) y, aparte, el atributo `levels` con cada etiqueta una sola vez (en ámbar). A la derecha, el tipo de usuario de RiberaBici: ocho niveles en el archivo crudo y tres después de limpiar el texto. Abajo, la trampa clásica: convertir a número un factor de años devuelve los códigos, no los años.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-diagrama-2))

Esa trampa merece un párrafo aparte. Si un factor guarda años como etiquetas, `as.numeric(f)` devuelve los **códigos** internos (1, 2, 1), no los años. Para recuperar los números hay que pasar primero por texto: `as.numeric(as.character(f))`. Hasta R 4.0, publicado en 2020, `data.frame()` y `read.csv()` convertían el texto en factor sin preguntar, y esta trampa aparecía en todas partes; desde entonces el texto se queda como texto, y los factores se crean cuando tú lo decides.

Cuando las categorías tienen un orden natural (madrugada, mañana, tarde, noche), se usa un **factor ordenado** (*ordered factor*): `factor(franja, levels = c("mañana", "tarde", "noche"), ordered = TRUE)`. Con él tienen sentido las comparaciones como `franja > "mañana"`. El paquete forcats, del tidyverse, tiene funciones para reordenar, agrupar y renombrar niveles; el capítulo 05 lo usa.

## Matrices y arreglos

Ernesto quiere saber de dónde a dónde se mueven las bicicletas. La herramienta clásica de los sistemas de transporte es la **matriz origen-destino** (*origin-destination matrix*): una tabla con una fila por lugar de salida, una columna por lugar de llegada y, en cada casilla, cuántos viajes hubo. Para eso, R tiene la **matriz** (*matrix*).

> **Imagínalo así.** Una matriz es un cartón de huevos: filas y columnas de huecos, todos iguales, todos con lo mismo. Si al cartón le quitas la forma y pones los huevos en fila, tienes un vector; si le devuelves la forma, vuelve a ser cartón. Así trata R a las matrices: un vector que recuerda cuántas filas y columnas tiene.

Una matriz es un vector atómico con un atributo más, `dim`, que dice cuántas filas y columnas tiene. Por eso todos sus elementos son del mismo tipo. Se crea con `matrix(datos, nrow = 2)`, que reparte los datos **por columnas** (primero llena la columna 1, después la 2); con `byrow = TRUE` los reparte por filas. Se indexa con dos posiciones separadas por coma, primero la fila y después la columna: `od[3, 1]` es la casilla de la fila 3 y la columna 1, `od["Las Lomas", ]` es toda la fila de Las Lomas y `od[, "Centro"]` toda la columna del Centro. Si la matriz tiene nombres de filas y columnas (`dimnames`), se usan como índices.

Las operaciones vectorizadas siguen funcionando, ahora en dos dimensiones. `rowSums(od)` suma cada fila (las salidas de cada barrio) y `colSums(od)` cada columna (las llegadas), sin bucles; `colSums(od) - rowSums(od)` es el balance de bicis de cada barrio. `t(od)` traspone la matriz y `%*%` es el producto de matrices del álgebra lineal. La función `table()` con dos vectores devuelve directamente una matriz de conteos con sus nombres: `table(origen = bo, destino = bd)`.

Un **arreglo** (*array*) generaliza la matriz a más dimensiones. La matriz origen-destino por hora del día sería un arreglo de 6 × 6 × 24: `array(datos, dim = c(6, 6, 24))`, y `od_hora[, , 8]` es la matriz de las ocho de la mañana.

> **Laboratorio interactivo: La matriz origen-destino de RiberaBici, por barrio**
>
> Elige una franja (mañana o tarde de los días laborables, el fin de semana o todo el período) y mira la matriz de 6 × 6 calculada con los viajes válidos. Cada casilla es cuántos viajes salen del barrio de la fila y llegan al de la columna; el color, cuántos son. Las dos últimas filas son `colSums` (llegadas) y el balance. Mira qué le pasa a Las Lomas en la mañana.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-lab-3

### Práctica (en la terminal): Factores y la matriz origen-destino de los viajes

Vas a convertir el tipo de usuario en factor, ver cuántos niveles tiene antes y después de limpiarlo, y armar la matriz origen-destino por barrio con `table()`. Guarda este guion como `cap03b.R` en la carpeta `bicis`:

```
# cap03b.R: factores y la matriz origen-destino
viajes <- read.csv("datos/viajes.csv", na.strings = "")
estaciones <- read.csv("datos/estaciones.csv")

# El tipo de usuario como factor: antes y después de limpiar el texto
u <- factor(viajes$usuario)
nlevels(u)
levels(u)
u2 <- factor(tolower(trimws(viajes$usuario)))
table(u2)

# De estación a barrio con un vector con nombres
barrio <- setNames(estaciones$barrio, estaciones$estacion_id)
barrio[c("E10", "E06")]
orden <- c("Centro", "Universidad", "Las Lomas", "Ribera", "Mercado", "Puerto Nuevo")
bo <- factor(barrio[viajes$estacion_origen], levels = orden)
bd <- factor(barrio[viajes$estacion_destino], levels = orden)

# La matriz origen-destino
od <- table(origen = bo, destino = bd)
od
dim(od)
colSums(od) - rowSums(od)
```

1. Córrelo con eco en la consola:

```
source("cap03b.R", echo = TRUE)
```

2. Compara `nlevels(u)` con `table(u2)`.
3. Mira cómo `barrio[c("E10", "E06")]` traduce estaciones a barrios: es indexar por nombre, del capítulo 02, usado como tabla de búsqueda.
4. En la matriz, busca la fila y la columna de Las Lomas y mira el balance.

**Qué observar:** el factor sucio tiene 8 niveles; el limpio, 3 (51.601 abonados, 20.622 ocasionales y 60 movimientos del taller, en el archivo crudo). `barrio` es un vector con nombres que funciona como diccionario: `barrio[viajes$estacion_origen]` traduce 72.283 estaciones a barrios de una vez, y la estación del taller, `E99`, queda como `NA` porque no está en la tabla. La matriz es de 6 × 6 y Las Lomas tiene un balance de unas −4.600 bicis: salen muchas más de las que llegan. Las cifras cambian un poco con los datos limpios (−4.624), porque aquí todavía están los duplicados y los re-anclajes.

## Data frames: una lista de columnas del mismo largo

Hasta aquí hay vectores (un tipo), listas (cualquier cosa) y matrices (un tipo, en dos dimensiones). Los datos de los viajes no caben en ninguno: tienen columnas de tipos distintos (identificadores enteros, fechas como texto, estaciones, años) y quieren verse como una tabla. Esa es la estructura más importante de R: el **data frame** (marco de datos), la tabla de R.

> **Imagínalo así.** Imagina varias columnas de un periódico recortadas, todas del mismo largo, y pegadas una al lado de la otra con cinta. Cada recorte es de un tema distinto, pero como tienen el mismo largo, el renglón 3 de una queda justo al lado del renglón 3 de las otras. Un data frame es eso: vectores de distinto tipo, pegados lado a lado porque tienen el mismo largo.

La definición exacta es simple y explica casi todo: **un data frame es una lista cuyos componentes son vectores del mismo largo**. Cada componente es una columna. Lleva tres atributos: `names` (los nombres de las columnas), `class` (`"data.frame"`, que hace que se imprima como tabla) y `row.names` (los nombres de las filas, por omisión 1, 2, 3…).

*Diagrama: **Un data frame es una lista de vectores columna.** La caja verde grande es la lista `viajes`; adentro, cada caja de color es un vector columna con su tipo (entero en morado, texto en ámbar) y sus primeros valores. Todos tienen largo 496, el número de filas de la muestra; el `NA` de `anio_nacimiento` es el año que falta de un ocasional. Abajo, los tres atributos que convierten esa lista en una tabla. La nota final es la consecuencia más importante: una fila no es un objeto, sino la misma posición en todas las columnas.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-diagrama-3))

De esa definición salen todas las reglas del data frame:

- **Una columna es un vector**, así que se saca como el contenido de una lista: `viajes$tipo_bici` o `viajes[["tipo_bici"]]`. Y se le aplica todo lo del capítulo 02: `mean(viajes$anio_nacimiento, na.rm = TRUE)`.
- **Las columnas pueden ser de tipos distintos**, porque es una lista; dentro de cada columna el tipo es uno solo, porque cada columna es un vector atómico.
- **Todas las columnas tienen el mismo largo**: ese largo es el número de filas, `nrow(viajes)`. `ncol(viajes)` es el número de componentes de la lista.
- **Agregar una columna es agregar un componente**: `viajes$dur <- as.numeric(fin - inicio, units = "mins")`.
- **Una fila no existe como objeto**: es la posición *i* de todas las columnas a la vez. Por eso, en R, las operaciones por columna (vectorizadas) son rápidas y las que recorren fila por fila son lentas.

Además de tratarse como lista, un data frame se indexa como una matriz, con fila y columna: `viajes[3, ]` es la fila 3 (un data frame de una fila), `viajes[, c("inicio", "fin")]` dos columnas, y `viajes[viajes$estacion_origen == "E06", ]` todas las filas de viajes que salen de E06: la indexación lógica del capítulo 02, aplicada a las filas de una tabla. Para mirar una tabla grande sin imprimirla entera están `head()`, `nrow()`, `names()`, `summary()` y `str()`, y en RStudio y Positron, `View(viajes)` la abre en un visor.

Hay una trampa heredada de S. Si pides una sola columna con la forma de matriz, `viajes[, "inicio"]`, el data frame devuelve un vector, no una tabla de una columna: R «baja una dimensión» (*drop*). Para conservar la tabla hay que escribir `viajes[, "inicio", drop = FALSE]`. Es fuente de errores en funciones que esperan siempre una tabla, y es una de las cosas que corrigen los tibbles.

> **Un caso real.** **El data frame que copió medio mundo.** Wes McKinney creó pandas, la biblioteca de tablas de Python, en 2008, cuando trabajaba en un fondo de inversión y echaba de menos en Python lo que R tenía desde S: una estructura de tabla con columnas de distinto tipo. Él mismo ha contado que el `DataFrame` de pandas se inspiró en el `data.frame` de R, hasta en el nombre. Después vinieron los DataFrames de Spark, Polars y Julia. La idea de la tabla como colección de columnas tipadas, que S formalizó a comienzos de los años 90, es hoy la base del análisis de datos en casi cualquier lenguaje. El método para trabajar con esas tablas en Python está en [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html).

## Tibbles: el data frame del tidyverse

El **tibble** es la versión moderna del data frame que usan los paquetes del tidyverse (capítulo 05). Por dentro es un data frame con una clase más, `"tbl_df"`, así que cualquier función que acepta un data frame acepta un tibble. Se crea con `tibble::tibble()`, se convierte con `as_tibble()`, y es lo que devuelven readr, readxl y dplyr.

> **Imagínalo así.** Un tibble es el mismo carro con los cinturones de seguridad que exige la ley de hoy: anda igual, cabe en los mismos estacionamientos, pero no te deja arrancar con la puerta abierta. Hace menos cosas por su cuenta y te avisa más.

Las diferencias son pocas y todas van hacia lo predecible:

- **Se imprime con cuidado**: muestra solo las primeras 10 filas y las columnas que caben en la pantalla, y debajo del nombre de cada columna su tipo abreviado (`<chr>`, `<int>`, `<dbl>`, `<dttm>` para fecha y hora). Ya no hace falta `head()` para no inundar la consola con 72.283 filas.
- **No completa nombres**: `viajes$tipo` en un tibble no encuentra `tipo_bici`; devuelve `NULL` con un aviso de columna desconocida.
- **Nunca baja una dimensión**: `viajes[, "inicio"]` sigue siendo un tibble de una columna.
- **No cambia los nombres de las columnas**: acepta nombres con espacios o tildes, que se escriben entre acentos graves: `` `año de nacimiento` ``.
- **No usa nombres de fila**: si una columna identifica las filas, es una columna más.
- **Solo recicla vectores de largo uno**: `tibble(x = 1:4, y = 1:2)` da error, en lugar del reciclaje silencioso del capítulo 02.

En el curso se usan los dos. Las prácticas de R base usan `data.frame`; desde el capítulo 05, los tibbles que devuelven readr y dplyr.

## Atributos y `str()`: mirar por dentro cualquier objeto

Ya aparecieron varios atributos: `names` en los vectores y las listas, `levels` y `class` en los factores, `dim` en las matrices, `row.names` en los data frames. Un **atributo** (*attribute*) es información extra pegada a un objeto que no cambia sus datos pero sí cómo se comporta. `attributes(x)` los muestra todos, `attr(x, "dim")` lee uno y `attr(x, "unidad") <- "minutos"` crea uno nuevo.

> **Imagínalo así.** Los atributos son las etiquetas de una caja de mudanza: «frágil», «cocina», «este lado arriba». No cambian lo que hay adentro, pero cambian cómo la trata quien la carga. La etiqueta `class` es la más importante: le dice a R «esta caja se abre como una tabla» o «esta caja se abre como un factor».

Con eso se entiende la familia de estructuras de R con una sola idea: casi todo es un vector o una lista con atributos. Un factor es un vector entero con `levels` y `class`. Una matriz es un vector con `dim`. Un data frame es una lista con `names`, `class` y `row.names`. Una fecha es un doble con `class = "Date"` (los días desde el 1 de enero de 1970). El atributo `class` es el que decide qué hace `print()` con cada objeto, mecanismo que el capítulo 06 explica con los sistemas de objetos.

La herramienta para ver todo esto es **`str()`** (*structure*, estructura): un resumen compacto de cualquier objeto, con su clase, su tipo, su largo y los primeros valores de cada pieza. Con un data frame muestra una línea por columna; con una lista, un renglón por componente, con sangría para las listas anidadas. Es la primera función que conviene correr con cualquier objeto nuevo, antes que `print()`. `typeof()` dice el tipo de base, `class()` la clase y `length()` el largo; en el tidyverse, `dplyr::glimpse()` es una versión de `str()` pensada para tablas anchas.

> **Laboratorio interactivo: Explorador de estructuras: crea un objeto y mira su árbol con `str()`**
>
> Elige un objeto de ejemplo (un vector, una lista, un factor, una matriz, la muestra de viajes como data frame) y mira lo que imprime `str()` junto a su árbol: cada caja es una pieza, con su tipo, su clase, su largo y sus atributos. Pulsa «Cargar R» para cambiar el código y explorar tus propios objetos; la última línea es el objeto que se explora.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-lab-1

## Leer datos: `read.csv`, readr, readxl y arrow

Los datos casi nunca se escriben a mano: llegan en archivos. R lee casi cualquier formato, y para los más comunes hay una función de R base y otra de un paquete moderno.

> **Imagínalo así.** Leer un archivo es como recibir una caja de otro país: puede venir con instrucciones en otro idioma, con medidas en pulgadas o con las piezas sin rotular. La función de lectura es quien abre la caja y decide qué es cada pieza. Una buena función te dice qué decidió, para que puedas corregirla.

- **`read.csv()`**, de R base, lee archivos de texto separados por comas y devuelve un `data.frame`. No necesita instalar nada. Adivina los tipos de forma conservadora: los números quedan como números, pero las fechas quedan como texto. Las casillas vacías de texto quedan como `""`, salvo que digas `na.strings = ""`. Para archivos con punto y coma y coma decimal, los que exportan muchas hojas de cálculo en español, existe `read.csv2()`.
- **`readr::read_csv()`**, del tidyverse, devuelve un tibble, es más rápida, trata las casillas vacías como `NA`, reconoce las fechas y horas en formato ISO 8601 (`2026-03-01 06:24:08`) y te informa qué tipo eligió para cada columna. Si adivina mal, se corrige con el argumento `col_types`.
- **`readxl::read_excel()`** lee archivos de Excel (`.xlsx` y `.xls`) sin tener Excel instalado. Con `sheet` eliges la hoja y con `skip` saltas las filas de títulos que suelen tener los reportes.
- **`arrow::read_parquet()`** lee archivos Parquet, un formato binario por columnas que guarda los tipos dentro del archivo: una fecha se lee como fecha, sin adivinar, y se pueden leer solo las columnas que hacen falta. Es el formato habitual de las plataformas de datos; cómo está hecho por dentro está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

*Diagrama: **Cuatro funciones para leer datos.** Cada fila va de un archivo (a la izquierda) a la función que lo lee (en el centro; en azul la de R base, en verde las de paquetes) y a lo que devuelve (a la derecha), con la diferencia que más importa: cómo trata las fechas y los vacíos. Abajo, una nota: todas cargan la tabla completa en memoria; para archivos más grandes están arrow y duckdb, del capítulo 05.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/03-estructuras-de-datos.html#03-diagrama-4))

También se escribe: `write.csv(viajes, "viajes_limpios.csv", row.names = FALSE)` en R base, `readr::write_csv()` en el tidyverse y `arrow::write_parquet()` para Parquet. Y para guardar cualquier objeto de R tal cual, con sus tipos y atributos, están `saveRDS(objeto, "archivo.rds")` y `readRDS("archivo.rds")`.

### Práctica (en la terminal): Lee los viajes con R base y con readr, y compara

Vas a leer el mismo archivo con `read.csv()` y con `readr::read_csv()` y a comparar qué tipo le dio cada una a cada columna. Primero instala readr (una sola vez; también se instala con el tidyverse completo):

```
install.packages("readr")
```

1. Guarda este guion como `cap03.R` en la carpeta `bicis`:

```
# cap03.R: leer los viajes de dos formas y mirarlos por dentro
library(readr)

v1 <- read.csv("datos/viajes.csv", na.strings = "")
v2 <- read_csv("datos/viajes.csv", show_col_types = FALSE)

class(v1)
class(v2)
str(v1)
v2

# El tipo de cada columna, en las dos lecturas
sapply(v1, function(col) class(col)[1])
sapply(v2, function(col) class(col)[1])

# Cuánto tarda cada una
system.time(read.csv("datos/viajes.csv", na.strings = ""))
system.time(read_csv("datos/viajes.csv", show_col_types = FALSE))

# Las estaciones de Las Lomas
estaciones <- read_csv("datos/estaciones.csv", show_col_types = FALSE)
estaciones[estaciones$barrio == "Las Lomas", c("estacion_id", "nombre", "capacidad")]
```

2. Córrelo con eco:

```
source("cap03.R", echo = TRUE)
```

3. Compara lo que imprime `str(v1)` con lo que imprime `v2`.
4. Compara las dos líneas de `sapply`: ¿qué columnas cambiaron de tipo?

**Qué observar:** `v1` es un `data.frame` y `v2` un tibble (su clase incluye `"tbl_df"` y `"data.frame"`). `str(v1)` muestra 72.283 observaciones de 9 variables, con `inicio` y `fin` como `chr`. El tibble se imprime con solo 10 filas y el tipo bajo cada columna, y ahí `inicio` y `fin` ya son `<dttm>`: readr reconoció la fecha y la hora. `viaje_id` y `anio_nacimiento` son `integer` con `read.csv` y `numeric` (doble) con readr. `sapply()` aplica una función a cada columna, una idea que el capítulo 04 desarrolla. En un equipo normal readr es varias veces más rápida, porque lee con varios hilos; los tiempos dependen de tu equipo. La última línea filtra filas con una condición y elige columnas por nombre: los dos corchetes de un data frame.

> **En la práctica.** **Una tabla de búsqueda y una matriz para Cecilia.** Con `table(origen = bo, destino = bd)`, Gabriela le muestra a Cecilia la matriz origen-destino de la mañana: cada día laborable salen de Las Lomas unas 41 bicis y llegan menos de 3. Cecilia ya lo sabía por la experiencia (cada mañana encuentra las cuatro estaciones vacías), pero ahora tiene el número y, sobre todo, el destino: dos de cada tres bajan al Centro y a la Universidad. Con eso puede planificar la ruta del camión al revés, de E06 y del Centro hacia arriba. Gabriela guarda la matriz con `saveRDS(od, "resultados/od_manana.rds")` para usarla en el tablero.

## La idea clave

R construye todas sus estructuras con dos piezas: vectores atómicos (un solo tipo) y listas (cualquier cosa), más atributos que les cambian el comportamiento. Un factor es un vector entero con niveles; una matriz, un vector con dimensiones; un data frame, una lista de vectores del mismo largo con nombres y clase. De ahí sale todo: una columna es un vector, una fila es una posición, `[ ]` devuelve la caja y `[[ ]]` o `$` el contenido. `str()` muestra esa estructura de cualquier objeto, y las funciones de lectura (R base, readr, readxl, arrow) convierten archivos en data frames o tibbles. Entender el data frame como lista de vectores explica casi todo R.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `e06["capacidad"]` y `e06[["capacidad"]]`?**
  Respuesta: El corchete simple devuelve una lista con ese componente; el doble corchete devuelve el contenido, el vector entero `12`.
- **¿Por qué `as.numeric(factor(c("1990", "2004")))` no devuelve los años?**
  Respuesta: Porque un factor guarda códigos enteros (1, 2) y los años son solo las etiquetas de sus niveles; hay que convertir primero a texto con `as.character()`.
- **¿Por qué todas las columnas de un data frame tienen que tener el mismo largo?**
  Respuesta: Porque un data frame es una lista de vectores columna, y la fila *i* es la posición *i* de todos esos vectores: si un vector fuera más corto, esa fila quedaría incompleta.
- **¿Qué atributo convierte un vector en una matriz?**
  Respuesta: `dim`, que dice cuántas filas y columnas tiene; con él, el mismo vector se indexa con `[fila, columna]`.
- **Nombra dos diferencias entre un tibble y un data frame.**
  Respuesta: El tibble se imprime con solo 10 filas y el tipo de cada columna; no completa nombres con `$`; nunca baja una dimensión al pedir una columna con `[ , ]`; solo recicla vectores de largo uno.
- **¿Qué función correrías primero ante un objeto desconocido y qué te dice?**
  Respuesta: `str()`: su clase, su tipo, su largo y los primeros valores de cada pieza, de forma compacta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el formato JSON y qué paquete de R lo convierte en listas y data frames?
   Pista: busca «jsonlite».
2. ¿Por qué R guarda las fechas como días desde el 1 de enero de 1970 y las fechas con hora como segundos desde ese momento?
   Pista: busca «Unix epoch».
3. ¿Qué es la codificación UTF-8 y por qué los acentos de un CSV a veces aparecen como «Ã©» al leerlo?
   Pista: busca «mojibake» y el argumento `encoding` de `read.csv`.
4. ¿Qué son las columnas-lista (*list-columns*) de un tibble y para qué se usan?
   Pista: busca «list-columns tidyr nest».
5. ¿Qué riesgos tiene guardar datos en `.rds` para compartirlos con otros lenguajes o conservarlos por años, y qué formatos abiertos se usan en su lugar?
   Pista: busca «R serialization format» y «Feather Parquet».

## Para saber más

### Para saber más

- [Data structures, en Advanced R](https://adv-r.hadley.nz/vectors-chap.html) · listas, atributos, factores y data frames, de Hadley Wickham, en inglés
- [Data import, en R for Data Science](https://r4ds.hadley.nz/data-import.html) · leer archivos con readr, en inglés
- [Documentación de tibble](https://tibble.tidyverse.org/) · en qué se diferencia del data frame, en inglés
- [Documentación de readxl](https://readxl.tidyverse.org/) · leer hojas de cálculo sin Excel, en inglés
