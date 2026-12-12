---
titulo: "Vectores, tipos y vectorización"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Vectores, tipos y vectorización

*En R no hay números sueltos: hasta el 5 es un vector de largo uno. Este capítulo presenta los cuatro tipos atómicos, cómo R convierte unos en otros sin avisar, los valores especiales (NA, NULL, NaN, Inf), las tres formas de indexar y la vectorización, la idea que hace que R se escriba distinto de casi cualquier otro lenguaje.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html.

## Los tipos atómicos: lógico, entero, doble, texto

Ernesto Salas le hace a Gabriela una pregunta simple: «¿Cuánto dura un viaje típico?». Para responderla, Gabriela necesita la duración de cada uno de los 72.283 viajes de RiberaBici: el fin menos el inicio. En una hoja de cálculo escribiría la fórmula en la primera fila y la arrastraría hacia abajo. En R escribe una sola línea, `dur <- fin - inicio`, y obtiene las 72.283 duraciones de una vez. Para entender por qué funciona así hay que empezar por la pieza más pequeña de R: el vector.

Un **vector atómico** (*atomic vector*) es una secuencia de valores **del mismo tipo**, guardados uno detrás de otro. Atómico quiere decir que cada elemento es indivisible: un número, un texto, un verdadero o falso. R tiene cuatro tipos atómicos de uso diario.

> **Imagínalo así.** Piensa en una cubeta de hielo. Cada compartimiento guarda una sola cosa, y todos guardan lo mismo: agua. Si quieres guardar jugo, usas otra cubeta. Un vector atómico es una cubeta: muchas celdas en fila, todas del mismo material. Por eso R puede tratarlas todas a la vez: sabe exactamente qué hay en cada una.

- **Lógico** (*logical*): `TRUE`, `FALSE` o `NA`. Es la respuesta a una pregunta de sí o no: ¿el viaje fue en bicicleta eléctrica?
- **Entero** (*integer*): números sin decimales, escritos con una `L` al final: `2008L`. Al leer `viajes.csv`, la columna `anio_nacimiento` llega como entera.
- **Doble** (*double*): números con decimales, guardados en coma flotante de doble precisión (8 bytes). Es el número por omisión de R: si escribes `2008`, sin `L`, R lo guarda como doble. Las duraciones en minutos son dobles.
- **Texto** (*character*): cadenas entre comillas, como `"E06"` o `"abonado"`. Los identificadores de estación son texto, aunque parezcan códigos.

Para saber el tipo de algo se usa `typeof()`. Las funciones `is.logical()`, `is.integer()`, `is.double()`, `is.character()` y `is.numeric()` responden con `TRUE` o `FALSE`; `is.numeric()` dice `TRUE` tanto para enteros como para dobles, que son los dos tipos **numéricos** (*numeric*).

*Diagrama: **Los cuatro tipos atómicos, con un ejemplo de RiberaBici.** Cada columna es un tipo, con su color (que se repite en todas las figuras del capítulo): los valores que puede guardar, una columna de los viajes que tiene ese tipo, un vector de ejemplo y la función que pregunta si algo es de ese tipo. Abajo, los dos tipos que casi no se usan en análisis y la aclaración de que un número escrito sin `L` siempre es doble.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-diagrama-1))

Los dobles tienen una trampa que conviene conocer desde el principio. Se guardan en binario, y muchos decimales no tienen representación exacta en binario, igual que 1/3 no tiene una representación exacta en decimal (0,333…). Por eso, en R, `0.1 + 0.2 == 0.3` responde `FALSE`. La diferencia es minúscula, del orden de una diez mil billonésima, pero el `==` la detecta. Para comparar dobles se usa `all.equal()`, que tolera esas diferencias: `isTRUE(all.equal(0.1 + 0.2, 0.3))` responde `TRUE`.

Una nota sobre la escritura de números: en el texto de este curso los números llevan coma decimal (18,65 minutos), como se escriben en español. En el código de R siempre se usa el punto (`18.65`), porque la coma separa argumentos: `c(18,65)` es un vector de dos números, el 18 y el 65.

## Todo es un vector: un número es un vector de largo uno

En la mayoría de los lenguajes existe el **escalar** (*scalar*), un valor suelto, y aparte las listas o arreglos que agrupan muchos. En R no hay escalares. El número `5` es un vector de un elemento: `length(5)` responde `1` e `is.vector(5)` responde `TRUE`. Por eso la consola imprime `[1] 5`: el `[1]` dice que lo que sigue es el elemento número 1 del vector. Cuando un vector ocupa varias líneas, cada línea empieza con la posición de su primer elemento, `[1]`, `[13]`, `[25]`, para que sepas dónde estás.

> **Imagínalo así.** En una ferretería no venden un tornillo: venden una bolsa de tornillos, aunque la bolsa traiga uno solo. Todo lo que sale del mostrador viene en bolsa, y por eso todas las herramientas de la tienda están pensadas para trabajar con bolsas. R es esa ferretería: todo viene en vector, y todas sus funciones están hechas para vectores.

Hay varias formas de crear vectores:

- `c(12.8, 32.9, 16.5)` **combina** (*combine*) valores en un vector. Es la función más usada de R.
- `1:5` crea la secuencia de enteros del 1 al 5; `5:1` la crea al revés.
- `seq(0, 60, by = 15)` crea una secuencia con paso: `0 15 30 45 60`.
- `rep(c("abonado", "ocasional"), times = c(3, 2))` repite valores: tres `"abonado"` y dos `"ocasional"`.
- `numeric(10)`, `character(10)` y `logical(10)` crean vectores de largo 10 llenos de ceros, textos vacíos o `FALSE`, útiles para llenarlos después.

Un vector puede llevar **nombres** (*names*): etiquetas para cada elemento. `names(x) <- c("E04", "E10", "E22")` le pone a cada duración el nombre de su estación de origen, y al imprimir R muestra los nombres encima de los valores. Los nombres no cambian el tipo ni el largo: son un **atributo** (*attribute*), información extra pegada al vector, tema del capítulo 03.

Que todo sea un vector no es un detalle técnico: es la razón por la que las funciones de R reciben columnas enteras. `mean(dur)` calcula el promedio de 72.283 duraciones con la misma sintaxis con la que calcularía el de tres.

## Coerción implícita y explícita

Un vector atómico tiene un solo tipo. ¿Qué pasa si mezclas tipos en un `c()`? R no da error: convierte todo al tipo que puede guardar a todos. A eso se le llama **coerción** (*coercion*).

> **Imagínalo así.** Imagina un formulario donde una casilla pide la edad y alguien escribe «treinta y dos». El sistema puede rechazarlo, o puede guardar todas las edades como texto para que quepan «32» y «treinta y dos» juntos. R elige siempre lo segundo: busca el tipo más general que sirva para todos, aunque eso te cueste poder sumar después.

La **coerción implícita** sigue una escalera fija, de lo más simple a lo más general: **lógico → entero → doble → texto**. Subir nunca pierde información: un `TRUE` se puede guardar como el entero `1`, un entero como un doble, y cualquier cosa como texto. Por eso:

- `c(TRUE, 2L)` da el vector entero `1 2`.
- `c(TRUE, 2008L, 18.65)` da el vector doble `1.00 2008.00 18.65`.
- `c(18.65, "E06")` da el vector de texto `"18.65" "E06"`: ya no puedes sumar el primer elemento.

La coerción también ocurre en las operaciones. `TRUE + TRUE` vale `2`, porque la suma necesita números y el lógico sube a entero. Esto es muy útil: `sum(dur > 30)` cuenta cuántos viajes duran más de media hora, porque cada `TRUE` vale 1 y cada `FALSE` vale 0, y `mean(dur > 30)` da la proporción.

*Diagrama: **La escalera de la coerción.** A la izquierda, los cuatro tipos como peldaños, del lógico abajo al texto arriba, con un ejemplo de `c()` junto a cada salto: la coerción implícita solo sube, y R la hace sin preguntar porque no se pierde nada. A la derecha, en el recuadro, la coerción explícita con las funciones `as.*()`, que también pueden bajar: ahí sí se puede perder información (`as.integer(3.9)` corta a 3) o aparecer un `NA` (un texto con coma decimal que no se reconoce como número).* ([ver el diagrama](https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-diagrama-2))

La **coerción explícita** la pides tú, con las funciones `as.logical()`, `as.integer()`, `as.numeric()` y `as.character()`. Sirve para bajar por la escalera, y ahí está el riesgo:

- `as.integer(3.9)` devuelve `3`: corta los decimales, no redondea.
- `as.numeric("18.65")` devuelve `18.65`, pero `as.numeric("18,65")` devuelve `NA` con el aviso *NAs introduced by coercion* (se introdujeron NA por la coerción): R no reconoce la coma decimal. Es el error más común al leer datos escritos en español.
- `as.logical("sí")` devuelve `NA`: R entiende `"TRUE"`, `"true"`, `"T"` y `"F"`, y nada más.

La regla práctica: después de una conversión explícita, cuenta cuántos `NA` aparecieron. Si son más de los que había, algo no se convirtió.

> **Laboratorio interactivo: La escalera de la coerción: arma un vector y mira qué tipo sale**
>
> Agrega elementos de distintos tipos al `c()` y mira cómo R los convierte a todos al tipo más general, con la salida tal como la imprimiría. Abajo, elige una conversión explícita y mira cuándo devuelve `NA`. Prueba a agregar un texto al final de un vector de números.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-lab-3

> **Un caso real.** **Los genes que una hoja de cálculo convertía en fechas.** En 2016, un estudio publicado en la revista *Genome Biology* revisó los archivos suplementarios de miles de artículos de genética y encontró que, de los artículos que publicaban listas de genes en hojas de cálculo, alrededor de uno de cada cinco tenía nombres de genes alterados: la hoja de cálculo convertía solos nombres como SEPT2 o MARCH1 en fechas (2 de septiembre, 1 de marzo). Era una coerción implícita, sin aviso, de texto a fecha. El problema fue tan persistente que en 2020 el comité internacional que nombra los genes humanos cambió el nombre de varios de ellos (SEPT2 pasó a SEPTIN2) para que dejaran de parecer fechas. R lee esos nombres como texto y no los toca, pero la lección vale para cualquier herramienta: cada conversión de tipo que no pediste es un riesgo.

## `NA`, `NULL`, `NaN` e `Inf`

En los datos reales falta información. R tiene cuatro valores especiales para las distintas formas de «no hay un número normal aquí», y conviene no confundirlos.

> **Imagínalo así.** Piensa en la lista de asistencia de una clase. Un casillero en blanco junto al nombre de un alumno quiere decir «no sabemos si vino»: es un `NA`. Un alumno que no está en la lista no tiene casillero: es un `NULL`. Si alguien anotó «0 dividido entre 0 alumnos», el resultado no tiene sentido: es un `NaN`. Y si alguien escribió que vinieron infinitos alumnos, es un `Inf`.

- **`NA`** (*not available*, no disponible): el valor faltante. El viaje existe, pero no sabemos cuándo terminó. Cada tipo tiene su propio `NA` (`NA` es lógico; `NA_integer_`, `NA_real_` y `NA_character_` son de los otros tipos), y por eso puede vivir en cualquier vector sin cambiarle el tipo.
- **`NULL`**: la ausencia de valor, ni siquiera un casillero vacío. Tiene largo 0: `c(1, NULL, 3)` es `1 3`. Lo devuelven las funciones que no tienen nada que devolver.
- **`NaN`** (*not a number*, no es un número): el resultado de una operación sin sentido matemático, como `0/0` o `sqrt(-1)` (que además avisa *NaNs produced*).
- **`Inf`** y **`-Inf`**: infinito positivo y negativo, el resultado de `1/0` y `-1/0`. Son números válidos: `Inf > 1000000` es `TRUE`.

La regla de oro del `NA` es que **se contagia**: cualquier cálculo con un dato desconocido da un resultado desconocido. `NA + 1` es `NA`, `NA > 1` es `NA`, y `mean(c(18, NA, 20))` es `NA`. Para calcular sin los faltantes, casi todas las funciones de resumen aceptan `na.rm = TRUE` (*NA remove*, quitar los NA): `mean(c(18, NA, 20), na.rm = TRUE)` da `19`. Hay dos excepciones lógicas razonables: `NA & FALSE` es `FALSE` y `NA | TRUE` es `TRUE`, porque el resultado ya se sabe sin importar el dato que falta.

Por la misma razón, **nunca** se busca un faltante con `x == NA`: el resultado es `NA` en todas las posiciones, porque comparar con lo desconocido da desconocido. Se usa `is.na(x)`, que devuelve `TRUE` donde falta el dato. `is.na()` también responde `TRUE` para un `NaN`; para distinguirlos está `is.nan()`.

### Práctica (en la terminal): Las duraciones de RiberaBici como un vector

Vas a calcular la duración de los 72.283 viajes con una sola resta y a buscar lo que no cuadra. Necesitas la carpeta `bicis` con los datos del capítulo 01. Guarda este guion como `cap02.R` en la carpeta `bicis`:

```
# cap02.R: las duraciones de los viajes como vectores
viajes <- read.csv("datos/viajes.csv", na.strings = "")

inicio <- as.POSIXct(viajes$inicio, tz = "UTC")
fin <- as.POSIXct(viajes$fin, tz = "UTC")
dur <- as.numeric(fin - inicio, units = "mins")   # un vector de 72.283 duraciones

typeof(dur)
length(dur)
head(dur)
summary(dur)

# NA: los viajes sin fin
sum(is.na(dur))
mean(dur)
mean(dur, na.rm = TRUE)

# Indexar por condición: lo que no cuadra
sum(dur < 0, na.rm = TRUE)
table(viajes$estacion_destino[which(dur < 0)])
sum(dur > 12 * 60, na.rm = TRUE)

# Coerción: contar con TRUE y FALSE
mean(dur > 30, na.rm = TRUE)
```

1. Córrelo en la consola de RStudio o Positron, con la carpeta `bicis` como directorio de trabajo. `echo = TRUE` muestra cada línea junto con su resultado:

```
source("cap02.R", echo = TRUE)
```

2. Mira `summary(dur)`: el mínimo, la mediana y el máximo. ¿Alguno no tiene sentido para un viaje en bicicleta?
3. Compara `mean(dur)` con `mean(dur, na.rm = TRUE)`.
4. Mira en qué estación terminan los viajes con duración negativa.

**Qué observar:** `as.POSIXct()` convierte el texto en fecha y hora (el capítulo 05 lo trata a fondo), y la resta de dos vectores de 72.283 fechas da 72.283 diferencias sin ningún bucle. `typeof(dur)` es `"double"`. `summary()` muestra una mediana de 18,43 minutos, pero un mínimo de −56,92 y un máximo de 3.539,90 minutos (casi dos días y medio), y 160 `NA`. `mean(dur)` da `NA` porque el `NA` se contagia; con `na.rm = TRUE` da 21,30. Hay 265 duraciones negativas y **todas** terminan en E17, una pista que el capítulo 05 seguirá; 40 viajes pasan de 12 horas, y el 16,9 % de los viajes dura más de 30 minutos. Ninguno de esos números es el definitivo: antes hay que limpiar.

## Indexar desde 1: por posición, por nombre y por condición

Indexar es sacar algunos elementos de un vector. En R se hace con corchetes, `x[ ]`, y lo que pones adentro puede ser de tres clases.

> **Imagínalo así.** Piensa en una fila de casilleros de un gimnasio. Puedes pedir uno por su número («el casillero 5»), por el nombre escrito en la puerta («el de Gabriela») o con una regla («todos los que están abiertos»). Los corchetes de R entienden las tres formas de pedir.

**Por posición.** El primer elemento es el 1, no el 0 como en Python, JavaScript o C. `dur[1]` es el primero, `dur[c(2, 5)]` el segundo y el quinto, y `dur[length(dur)]` el último. Un número negativo **quita** posiciones: `dur[-4]` es todo menos el cuarto, y `dur[-(1:10)]` todo menos los diez primeros. Pedir una posición que no existe no da error: `dur[100]` en un vector de 16 elementos devuelve `NA`, y `dur[0]` devuelve un vector vacío.

**Por nombre.** Si el vector tiene nombres, `x["E10"]` saca el elemento con ese nombre, y el resultado conserva el nombre.

**Por condición.** Es la más poderosa. Adentro de los corchetes va un vector lógico del mismo largo, y R se queda con los elementos donde hay `TRUE`. Como las comparaciones son vectorizadas, `dur > 20` produce ese vector lógico de una vez, y `dur[dur > 20]` devuelve las duraciones de más de 20 minutos. A ese vector de `TRUE` y `FALSE` se le llama **máscara** (*mask*). Las condiciones se combinan con `&` (y), `|` (o) y `!` (no), y `%in%` pregunta si cada elemento está en una lista: `destino %in% c("E10", "E11", "E12", "E13")` marca los viajes que terminan en Las Lomas.

Dos funciones completan el juego. `which(dur > 30)` devuelve las **posiciones** donde la condición es `TRUE` (e ignora los `NA`), y `sum(dur > 30, na.rm = TRUE)` cuenta cuántas son.

*Diagrama: **Cuatro formas de indexar el mismo vector.** Arriba, `dur` con seis duraciones, cada una con su nombre (la estación de origen) y su posición entre corchetes; la última es `NA`, con borde punteado. Cada fila muestra una forma de indexar, qué casillas elige (en azul, las demás atenuadas) y lo que imprime R a la derecha. En la última fila, la de la condición, se ve la máscara: `TRUE` donde se cumple y `NA` donde no se sabe. Ese `NA` pasa al resultado: la condición no puede decir si un dato faltante es mayor que 20.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-diagrama-3))

Fíjate en esa última fila. Un `NA` en la máscara produce un `NA` en el resultado, porque R no puede decidir si ese elemento se queda. Si quieres solo los que cumplen con seguridad, combina la condición con `!is.na(dur)` o usa `which()`.

> **Laboratorio interactivo: Indexación lógica: escribe una condición y mira qué elementos quedan**
>
> Dieciséis viajes de la muestra de RiberaBici, guardados en cinco vectores del mismo largo: `dur`, `usuario`, `tipo`, `origen` y `destino`. Elige una condición de ejemplo y mira la máscara (TRUE, FALSE o NA) bajo cada viaje y lo que devuelve `dur[…]`. Pulsa «Cargar R» para escribir tus propias condiciones, por ejemplo `tipo == "eléctrica" | dur > 60`.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-lab-2

> **En la práctica.** **Una pregunta con corchetes.** Gabriela encontró 265 duraciones negativas. Con una sola línea (las posiciones de `which(dur < 0)` usadas como índice de la columna de destino, y `table()` para contarlas) vio que todas terminan en E17 Embarcadero, y con otra, aplicando `range()` a sus fechas de inicio, que todas son de la primera quincena de mayo. Le escribe a Ignacio, de sistemas, y la respuesta llega en diez minutos: «El reloj del anclaje de E17 se atrasó una hora el 4 de mayo y lo corregimos el 18». No hay que borrar esos viajes: hay que sumarles una hora al fin. Sin indexación lógica, encontrarlos habría tomado una tarde de filtros en la hoja de cálculo.

## Vectorización y reciclaje

Una operación **vectorizada** (*vectorized*) se aplica a todos los elementos de un vector sin que escribas un bucle. `dur * 60` multiplica las 72.283 duraciones; `dur > 20` compara las 72.283; `sqrt(x)`, `log(x)`, `round(x, 1)` y `paste("E", 1:24)` trabajan elemento por elemento y devuelven un vector del mismo largo. Casi todo R base está escrito así.

> **Imagínalo así.** Un sello de goma imprime una fecha en un papel por golpe. Una imprenta imprime la misma fecha en mil hojas de una pasada. En los dos casos el resultado es igual, pero con la imprenta no repites el gesto mil veces. Un bucle es el sello; una operación vectorizada es la imprenta.

La vectorización tiene dos ventajas. La primera es de lectura: `minutos <- segundos / 60` dice exactamente lo que hace, sin la maquinaria de un bucle (un contador, un vector vacío que se va llenando, un índice). La segunda es de velocidad: un bucle en R hace un trámite en cada vuelta (averiguar qué tipo tiene el elemento, buscar la operación, guardar el resultado), mientras que la operación vectorizada entrega el vector completo a una función escrita en C que lo recorre de corrido. En vectores grandes, la diferencia es de decenas a cientos de veces.

*Diagrama: **El mismo cálculo, elemento por elemento y de una vez.** A la izquierda, un bucle `for` que divide cada duración entre 60: cada vuelta repite el trámite del intérprete de R (qué es el elemento, qué operación toca, dónde se guarda), 72.283 veces. A la derecha, la versión vectorizada, `s / 60`: una sola llamada a código compilado que recorre la memoria de corrido y revisa el tipo una vez. Abajo, el resultado de la práctica del capítulo: los dos dan exactamente lo mismo, pero el bucle es mucho más lento.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-diagrama-4))

¿Qué pasa si operas dos vectores de distinto largo? R aplica el **reciclaje** (*recycling*): repite el vector corto hasta alcanzar el largo del largo. `c(10, 20, 30, 40) + c(1, 2)` da `11 22 31 42`: el `c(1, 2)` se usó dos veces. Es lo que pasa, sin que lo notes, cada vez que operas un vector con un solo número: en `dur * 60`, el 60 es un vector de largo uno que se recicla 72.283 veces.

Si el largo mayor no es múltiplo del menor, R calcula igual, pero avisa: `c(10, 20, 30) + c(1, 2)` da `11 22 31` con el aviso *longer object length is not a multiple of shorter object length* (el largo del objeto mayor no es múltiplo del menor). Ese aviso casi siempre señala un error: dos columnas que deberían tener el mismo largo y no lo tienen. Los paquetes del tidyverse (capítulo 05) son más estrictos: solo reciclan vectores de largo uno y, en otro caso, dan error.

> **Laboratorio interactivo: El reciclaje visualizado: suma dos vectores de distinto largo y mira cómo se repite el corto**
>
> Mueve los deslizadores para cambiar el largo de `a` y de `b`, y elige la operación. Las casillas punteadas son las copias recicladas del vector corto. Pulsa «Recorrer par por par» para ver qué elemento se opera con cuál. Prueba un largo que no divida al otro y mira el aviso de R.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/02-vectores-y-tipos.html#02-lab-1

Para las decisiones elemento por elemento, R tiene `ifelse(condicion, si, no)`, que también es vectorizada: `ifelse(dur > 20, "largo", "corto")` etiqueta cada viaje sin bucle. Los bucles no están prohibidos en R, y el capítulo 04 los trata con cuidado: son la herramienta correcta cuando cada paso depende del anterior, o cuando cada vuelta hace algo grande, como leer un archivo. Pero para operar sobre los elementos de un vector, la forma de R es pensar en el vector completo.

### Práctica (en la terminal): El mismo cálculo con un bucle y vectorizado

Vas a medir cuánto tarda pasar 72.283 duraciones de segundos a minutos con un bucle y con una división, y a ver el reciclaje con sus propios ojos. Guarda este guion como `cap02b.R` en la carpeta `bicis`:

```
# cap02b.R: el mismo cálculo con un bucle y vectorizado
viajes <- read.csv("datos/viajes.csv", na.strings = "")
segundos <- as.numeric(as.POSIXct(viajes$fin, tz = "UTC") - as.POSIXct(viajes$inicio, tz = "UTC"), units = "secs")

con_bucle <- function(s) {
  m <- numeric(length(s))
  for (i in seq_along(s)) m[i] <- s[i] / 60
  m
}
system.time(for (k in 1:20) a <- con_bucle(segundos))
system.time(for (k in 1:20) b <- segundos / 60)
identical(a, b)

# Reciclaje: un vector corto se repite
c(10, 20, 30, 40) + c(1, 2)
c(10, 20, 30) + c(1, 2)
```

1. Córrelo con eco:

```
source("cap02b.R", echo = TRUE)
```

2. Compara la columna `elapsed` (tiempo transcurrido, en segundos) de los dos `system.time()`.
3. Mira el resultado de `identical(a, b)`.
4. Mira las dos sumas del final y el aviso de la segunda.

**Qué observar:** cada `system.time()` repite el cálculo 20 veces para que el tiempo se pueda medir. El bucle tarda décimas de segundo en un equipo normal (en webR, el R del navegador, tardó más de 5 segundos) y la división, unas pocas milésimas: decenas o cientos de veces menos, según el equipo. `identical(a, b)` es `TRUE`: el resultado es exactamente el mismo, incluidos los 160 `NA`. La primera suma da `11 22 31 42` sin aviso; la segunda da `11 22 31` y avisa que 3 no es múltiplo de 2.

## La idea clave

En R todo es un vector: una secuencia de valores del mismo tipo (lógico, entero, doble o texto), y hasta un número suelto es un vector de largo uno. Cuando mezclas tipos, R sube por la escalera lógico → entero → doble → texto sin avisar; cuando conviertes tú con `as.*()`, cuenta los `NA`. Los faltantes (`NA`) se contagian y se buscan con `is.na()`. Los corchetes eligen por posición (desde 1), por nombre o por condición, y las operaciones se aplican al vector completo, reciclando el corto. Pensar en vectores completos, y no elemento por elemento, es la primera costumbre de quien programa bien en R.

## Pruébate

### Pruébate

- **¿Qué tipo tiene el vector `c(1L, 2.5, TRUE)` y por qué?**
  Respuesta: Doble (*double*): R sube al tipo más general que puede guardar a todos; el `TRUE` pasa a 1 y el entero 1 a 1,0.
- **¿Por qué `mean(dur)` devuelve `NA` si falta una sola duración, y cómo se evita?**
  Respuesta: Porque el `NA` se contagia: un promedio con un valor desconocido es desconocido. Se evita con `mean(dur, na.rm = TRUE)`.
- **¿Qué devuelve `dur[-1]`? ¿Y `dur[0]`?**
  Respuesta: `dur[-1]` devuelve todos los elementos menos el primero; `dur[0]` devuelve un vector vacío del mismo tipo.
- **¿Por qué no sirve `x == NA` para encontrar los faltantes?**
  Respuesta: Porque comparar con un valor desconocido da desconocido: devuelve `NA` en todas las posiciones. Se usa `is.na(x)`.
- **¿Qué calcula `sum(dur > 30, na.rm = TRUE)`?**
  Respuesta: Cuántos viajes duran más de 30 minutos: la comparación da `TRUE` o `FALSE` y, al sumar, cada `TRUE` vale 1.
- **¿Qué resultado da `1:6 * c(1, 10)` y por qué no hay aviso?**
  Respuesta: `1 20 3 40 5 60`: el vector corto se recicla tres veces, y como 6 es múltiplo de 2, R no avisa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma IEEE 754 y cuántos dígitos decimales exactos puede guardar un doble?
   Pista: busca «doble precisión IEEE 754 dígitos significativos».
2. ¿Cuál es el entero más grande que R puede guardar como `integer` y qué pasa si una suma lo supera?
   Pista: prueba `.Machine$integer.max` en tu consola.
3. ¿Qué son los vectores de tipo complejo (*complex*) y crudo (*raw*), y en qué tipo de trabajo se usan?
4. ¿Qué es ALTREP y por qué en R moderno `x <- 1:1e9` se crea al instante, sin ocupar los gigabytes que ocuparían mil millones de números?
   Pista: busca «ALTREP R alternative representation».
5. ¿Por qué R, MATLAB, Julia y Fortran cuentan desde 1, mientras que C, Python y JavaScript cuentan desde 0?

## Para saber más

### Para saber más

- [Vectors, en Advanced R](https://adv-r.hadley.nz/vectors-chap.html) · los vectores atómicos a fondo, de Hadley Wickham, en inglés
- [Logical vectors, en R for Data Science](https://r4ds.hadley.nz/logicals.html) · comparaciones, NA y lógica booleana, en inglés
- [An Introduction to R](https://cran.r-project.org/doc/manuals/r-release/R-intro.html) · el manual oficial de R, capítulos 2 y 3, en inglés
- [Gene name errors are widespread in the scientific literature](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-1044-7) · el estudio de 2016 sobre los genes convertidos en fechas, en inglés
