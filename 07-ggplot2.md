---
titulo: "ggplot2: la gramática de los gráficos en R"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/programacion-r/07-ggplot2.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# ggplot2: la gramática de los gráficos en R

*Ernesto quiere ver a qué hora sale la gente en bici y qué le hace la lluvia al sistema. Gabriela podría dibujar cada gráfico a mano, pero en R se describe: qué datos, qué columna va a cada eje y color, con qué marca, en cuántos paneles. Este capítulo enseña ggplot2 capa por capa, con el código corriendo en la página.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/07-ggplot2.html.

## La gramática de los gráficos de Wilkinson y su versión en ggplot2

El martes, Ernesto Salas le pide a Gabriela dos gráficos para la reunión del viernes: a qué hora del día sale la gente en bici, separado entre días laborables y fines de semana, y cuánto bajan los viajes cuando llueve. Gabriela ya tiene la tabla limpia del capítulo 05. En la hoja de cálculo armaba cada gráfico con el ratón: elegir el rango, el tipo, los colores, los títulos, uno por uno. Si Ernesto pedía «lo mismo, pero solo para abonados», volvía a empezar.

En R, el paquete más usado para graficar, **ggplot2**, propone otra cosa: no se dibuja el gráfico, se **describe**. Le dices qué tabla usar, qué columna va al eje x, cuál al color, con qué marca se dibuja cada fila y en cuántos paneles se reparte. ggplot2 hace el resto. Cambiar «para todos» por «solo abonados» es cambiar una palabra.

> **Imagínalo así.** Una receta de cocina no describe el pastel terminado: dice qué ingredientes usar, en qué molde y cuánto tiempo en el horno. Si cambias el molde redondo por uno cuadrado, los ingredientes siguen siendo los mismos y nadie reescribe la receta entera. ggplot2 separa igual las decisiones de un gráfico: los datos son los ingredientes, la geometría es el molde y el tema es la decoración. Cambias una sin tocar las otras.

La idea viene de un libro. En 1999, el estadístico Leland Wilkinson publicó *The Grammar of Graphics*: todo gráfico estadístico, por distinto que parezca, se arma con las mismas piezas, como toda oración se arma con sujeto, verbo y complemento. Una torta y una barra apilada, por ejemplo, no son dos gráficos distintos: son la misma barra en dos sistemas de coordenadas. Wilkinson trabajaba entonces en el software estadístico SPSS, y su gramática se implementó primero allí.

Hadley Wickham, entonces estudiante de doctorado en la Universidad Estatal de Iowa, la llevó a R. Publicó ggplot2 en CRAN en 2007 y en 2010 el artículo *A Layered Grammar of Graphics*, que agrega a la gramática la idea de **capas** (*layers*): un gráfico es una suma de capas, cada una con sus datos, su geometría y su estadística. La «gg» del nombre es *grammar of graphics*. Hoy ggplot2 es parte del tidyverse que viste en el capítulo 05 y tiene cientos de paquetes de extensión.

La gramática por capas tiene siete piezas, y en ggplot2 cada una es una función:

- **Datos** (*data*): la tabla, en formato largo, con una fila por observación. `ggplot(viajes)`.
- **Estéticas** (*aesthetics*): qué columna va a cada propiedad visual (posición x e y, color, relleno, tamaño, forma). `aes(x = hora, fill = tipo_bici)`.
- **Geometrías** (*geoms*): la marca con que se dibuja cada fila o grupo: punto, línea, barra, caja. `geom_bar()`.
- **Estadísticas** (*stats*): el cálculo que se hace antes de dibujar, como contar o ajustar una recta. `stat_count`, `stat_smooth`.
- **Escalas** (*scales*): cómo un valor se vuelve posición, color o tamaño, y su leyenda. `scale_fill_brewer()`.
- **Facetas** (*facets*): el mismo gráfico repetido en un panel por grupo. `facet_wrap(~ tipo_dia)`.
- **Coordenadas** (*coordinates*) y **tema** (*theme*): el espacio donde se dibuja (cartesiano, polar) y todo lo que no es dato: fuentes, fondo, rejilla. `coord_polar()`, `theme_minimal()`.

*Diagrama: **Un ggplot es una pila de láminas.** A la izquierda, el código que dibuja los viajes por hora, una capa por línea, unidas por el signo `+`. A la derecha, las mismas capas como láminas transparentes: los ejes y las escalas, las barras, la división en dos paneles y el título con el fondo. Superpuestas dan el gráfico de abajo. Quitar una línea del código quita una lámina; las demás no se enteran.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/07-ggplot2.html#07-diagrama-1))

Qué gráfico conviene para cada pregunta (barras para comparar, líneas para el tiempo, dispersión para relacionar) es una decisión de método que no depende del lenguaje, y está en el curso [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html). Aquí se aprende a construirlo en R.

## Datos, estéticas y geometrías

Todo gráfico de ggplot2 empieza igual: `ggplot()` con una tabla y, casi siempre, un `aes()` que dice qué columna va a cada eje. Después se suman capas con `+`. El primer gráfico de Gabriela cuenta los viajes por hora de salida:

```
ggplot(viajes, aes(x = hora)) +
  geom_bar()
```

Hay tres cosas que conviene notar. La primera: el resultado de `ggplot()` es un **objeto**, no un dibujo. Puedes guardarlo en una variable (`g <- ggplot(...)`), agregarle capas después (`g + facet_wrap(~ tipo_dia)`) y R solo lo dibuja cuando lo imprimes. La segunda: el `+` va **al final** de la línea, no al principio de la siguiente; si lo pones al principio, R cree que la expresión terminó y la capa siguiente queda suelta. La tercera: nadie escribió la altura de las barras. La calculó una estadística, como verás más adelante.

La distinción más importante del capítulo es entre **asignar** y **fijar** una propiedad. Dentro de `aes()` se asigna: `aes(color = barrio)` dice «el color depende de la columna barrio», y ggplot2 crea una escala y una leyenda. Fuera de `aes()` se fija: `geom_point(color = "steelblue")` pinta todos los puntos igual, sin leyenda. El error clásico es mezclarlas: `aes(color = "steelblue")` no pinta de azul, sino que crea una columna constante con el texto «steelblue», la colorea con el primer tono de la paleta y le hace una leyenda que dice «steelblue». El segundo laboratorio te deja provocarlo.

Las geometrías más usadas son pocas, y cada una pide ciertas estéticas:

| Geometría | Qué dibuja | Estéticas que necesita | Un uso en RiberaBici |
|---|---|---|---|
| `geom_point()` | un punto por fila | x, y | altitud de la estación contra bicis perdidas |
| `geom_line()` | una línea que une las filas en orden de x | x, y (y `group` si hay varias series) | viajes por día |
| `geom_bar()` | barras con el conteo de filas | x | viajes por hora |
| `geom_col()` | barras con una altura que ya está en los datos | x, y | salidas por estación ya resumidas |
| `geom_histogram()` | barras de una variable continua cortada en tramos | x | duración de los viajes |
| `geom_boxplot()` | caja con mediana, cuartiles y atípicos | x (grupo), y | duración por tipo de bici |
| `geom_smooth()` | una recta o curva ajustada con su banda | x, y | viajes según la lluvia |
| `geom_text()` | un rótulo por fila | x, y, label | el nombre de cada estación |

Cada capa puede tener sus propios datos y estéticas. Lo que pones en `ggplot()` lo heredan todas las capas; lo que pones dentro de `geom_point(aes(...))` vale solo para esa. Así se dibuja, por ejemplo, una nube de puntos de todas las estaciones y encima los rótulos solo de las cuatro de Las Lomas.

ggplot2 espera la tabla en **formato largo** (*long format*): si quieres una línea para las salidas y otra para las llegadas con colores distintos, no sirven dos columnas `salidas` y `llegadas`; hace falta una columna `tipo` con los valores «salidas» y «llegadas» y otra con el número. Es la tabla que deja `pivot_longer()` del capítulo 05, y es la razón por la que ggplot2 y tidyr se llevan tan bien.

> **Laboratorio interactivo: Construye un gráfico de los viajes capa por capa y mira qué agrega cada línea de código**
>
> Pulsa los botones del 1 al 7: cada uno agrega una capa al gráfico de viajes por hora (datos, estética, geometría, otra estética, escalas, facetas, tema) y la lectura explica qué cambió. Antes de cargar R ves el resultado guardado; con R cargado, ggplot2 dibuja en tu navegador y puedes editar el código: cambia `fill = tipo_bici` por `fill = usuario`, o `geom_bar()` por `geom_freqpoly(binwidth = 1)`. En «Otros ejemplos» hay estadísticas, coordenadas y extensiones.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/07-ggplot2.html#07-lab-1

## Escalas, ejes y leyendas

Cada estética asignada tiene una **escala**: la regla que traduce un valor de los datos en algo que se ve. La escala de x traduce la hora 7 en una posición horizontal; la escala de `fill` traduce «eléctrica» en un color. La leyenda y los ejes son la cara visible de la escala: le dicen al lector cómo hacer la traducción inversa, del color al valor. Por eso en ggplot2 nunca se pide «una leyenda»: aparece sola cuando asignas una estética, y se configura en su escala.

> **Imagínalo así.** Una escala es como el diccionario de un mapa. El mapa dice «azul es agua, verde es bosque, cada centímetro son diez kilómetros». Sin ese diccionario, los colores y las distancias no significan nada. ggplot2 escribe el diccionario solo, a partir de los datos, y tú puedes reescribirlo con las funciones `scale_`.

Las funciones de escala tienen nombres que se leen como una frase: `scale_` + estética + tipo. `scale_x_continuous()` controla el eje x cuando es numérico (marcas, límites, rótulos); `scale_y_log10()` lo pone en escala logarítmica; `scale_fill_brewer(palette = "Dark2")` usa una paleta de ColorBrewer para categorías; `scale_color_viridis_c()` usa una paleta continua pensada para daltonismo; `scale_fill_manual(values = c(...))` pone colores a mano. Para cambiar solo los textos de ejes y leyendas no hace falta tocar la escala: `labs(x = "Hora", fill = "Bici")`.

El tipo de la columna decide el tipo de escala. Una columna de texto o factor recibe una escala **discreta**: un color distinto por categoría, sin orden. Una numérica recibe una escala **continua**: un degradado. Eso tiene consecuencias. La forma (`shape`) solo admite escalas discretas: no hay manera de que un triángulo sea «más» que un círculo, y ggplot2 se niega con un error si le das un número. El tamaño con una categoría funciona, pero ggplot2 avisa que no conviene, porque sugiere un orden que no existe. Y el tamaño es una escala de **área**: un valor doble ocupa el doble de superficie, no el doble de radio, para no exagerar las diferencias.

Si una estética usa una columna con orden propio, como los días de la semana o los meses, conviene que sea un factor con los niveles en ese orden (`forcats::fct_relevel`, del capítulo 05); si no, ggplot2 los ordena alfabéticamente y «abril» queda antes que «marzo».

> **Laboratorio interactivo: Cambia la estética asignada (color, tamaño, forma) y mira cómo cambia la lectura**
>
> Las 24 estaciones de RiberaBici: altitud en el eje x y bicis netas que gana o pierde cada mañana laborable en el eje y. Asigna `barrio`, `capacidad` o las salidas por anclaje y día al color, al tamaño o a la forma, y mira el código de ggplot2, la leyenda y lo que se lee. Provoca el error de una forma continua y el error clásico de `aes(color = "steelblue")`. Este laboratorio está hecho en JavaScript para que responda al instante; las reglas, los avisos y los errores son los de ggplot2.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/07-ggplot2.html#07-lab-2

## Facetas: muchos gráficos pequeños

Cuando Gabriela agrega `fill = usuario` al gráfico de horas, las barras apiladas se vuelven difíciles de leer: el pico de los abonados a las 7 tapa todo lo demás. La solución es separar: un panel por grupo, todos con los mismos ejes. Edward Tufte llamó a eso **pequeños múltiplos** (*small multiples*), y en ggplot2 se llaman **facetas**.

Hay dos funciones. `facet_wrap(~ barrio)` hace un panel por valor de una variable y los acomoda en filas que se doblan, como las palabras de un párrafo; `ncol` y `nrow` deciden cuántos por fila. `facet_grid(usuario ~ tipo_dia)` arma una matriz completa: las filas son una variable y las columnas otra, y cada celda es un cruce. La fórmula se lee «filas en función de columnas».

*Diagrama: **facet_wrap y facet_grid.** A la izquierda, `facet_wrap(~ barrio, ncol = 3)`: seis paneles, uno por barrio, con su cabecera arriba, acomodados en dos filas de tres. A la derecha, `facet_grid(usuario ~ tipo_dia)`: una matriz con el tipo de día en las columnas (cabeceras arriba) y el tipo de usuario en las filas (cabeceras a la derecha). En los dos casos los paneles comparten ejes, salvo que se pida lo contrario con `scales`.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/07-ggplot2.html#07-diagrama-2))

Por omisión todos los paneles comparten las escalas de x y de y, y eso es lo que permite compararlos de un vistazo: una barra más alta en un panel es de verdad más alta que en otro. Con `scales = "free_y"` cada panel tiene su propio eje vertical. Sirve cuando los grupos tienen tamaños muy distintos y lo que importa es la **forma** (dónde están los picos), no el tamaño; pero entonces hay que decirlo, porque el lector tiende a comparar alturas entre paneles. En el gráfico de Gabriela, el fin de semana tiene muchos menos viajes que los días laborables; con el eje libre se ve que su único pico cae a las 13.

### Práctica (en la terminal): El perfil por hora de RiberaBici con facetas y la lluvia con una recta

Vas a dibujar con el archivo completo dos gráficos que irán a la reunión de Ernesto: el perfil por hora en una matriz de paneles (usuario por tipo de día) y los viajes por día contra la lluvia. Necesitas R 4.5 o posterior, la carpeta `~/bicis` con `datos/viajes.csv` y `datos/clima.csv` (el generador del capítulo 01) y RStudio o Positron. Abre la consola de R en esa carpeta.

1. Instala ggplot2 y las tres extensiones del capítulo, una sola vez, desde la consola de R:

```
install.packages(c("ggplot2", "patchwork", "ggrepel", "gghighlight"))
```

2. Guarda este guion como `~/bicis/cap07.R`:

```
# cap07.R · El perfil por hora y la lluvia, con ggplot2 (capítulo 07)
library(ggplot2)

# 1. Leer y limpiar con la regla del curso (versión corta en R base)
v <- read.csv("datos/viajes.csv", na.strings = "")
v <- v[!duplicated(v) & v$estacion_origen != "E99" & !is.na(v$fin), ]
v$inicio <- as.POSIXct(v$inicio, tz = "UTC")
v$fin    <- as.POSIXct(v$fin, tz = "UTC")
e17 <- v$estacion_destino == "E17" & v$estacion_origen != "E17" &
  v$inicio >= as.POSIXct("2026-05-04", tz = "UTC") & v$inicio < as.POSIXct("2026-05-18", tz = "UTC")
v$fin[e17] <- v$fin[e17] + 3600
v$usuario <- tolower(trimws(v$usuario))
v$duracion_min <- as.numeric(difftime(v$fin, v$inicio, units = "mins"))
v <- v[v$duracion_min >= 1 & v$duracion_min <= 720, ]
cat("Viajes válidos:", nrow(v), "\n")

# 2. Columnas para graficar
v$hora     <- as.integer(format(v$inicio, "%H"))
v$tipo_dia <- ifelse(format(v$inicio, "%u") %in% c("6", "7"), "fin de semana", "laborable")
v$fecha    <- as.Date(v$inicio)

# 3. Perfil por hora: una matriz de paneles (usuario ~ tipo de día)
g1 <- ggplot(v, aes(x = hora, fill = tipo_bici)) +
  geom_bar() +
  facet_grid(usuario ~ tipo_dia, scales = "free_y") +
  scale_fill_brewer(palette = "Dark2") +
  scale_x_continuous(breaks = seq(6, 22, by = 4)) +
  labs(title = "Los abonados van y vuelven; los ocasionales pasean",
       x = "Hora de salida", y = "Viajes", fill = "Bici") +
  theme_minimal(base_size = 12)
ggsave("cap07-perfil.png", g1, width = 8, height = 5, dpi = 120)

# 4. Viajes por día contra la lluvia, con una recta por tipo de día
dia <- aggregate(viaje_id ~ fecha + tipo_dia, v, length)
names(dia)[3] <- "viajes"
clima <- read.csv("datos/clima.csv")
clima$fecha <- as.Date(clima$fecha)
dia <- merge(dia, clima, by = "fecha")
g2 <- ggplot(dia, aes(lluvia_mm, viajes, color = tipo_dia)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm", formula = y ~ x) +
  labs(title = "La lluvia se lleva casi la mitad de los viajes",
       x = "Lluvia (mm)", y = "Viajes del día", color = NULL) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "top")
ggsave("cap07-lluvia.png", g2, width = 7, height = 4.5, dpi = 120)
cat("Listo: cap07-perfil.png y cap07-lluvia.png\n")
```

3. Córrelo desde la consola de R, en la carpeta `~/bicis`:

```
source("cap07.R")
```

4. Abre `cap07-perfil.png` y `cap07-lluvia.png` desde la carpeta. Después cambia `scales = "free_y"` por nada (borra el argumento), vuelve a correr y compara.

**Qué observar:** la consola dice «Viajes válidos: 70796», la cifra de la regla de limpieza del curso. En el perfil, el panel de abonados en días laborables muestra los dos picos (7 y 17 h, unos 7.800 y 7.400 viajes), los ocasionales tienen un solo pico al mediodía incluso entre semana, y el fin de semana de los abonados también se concentra a las 13. Sin `free_y`, los paneles de fin de semana quedan casi planos: la escala común muestra el tamaño, la libre muestra la forma. En el gráfico de la lluvia, R avisa que quitó 3 filas: son los tres días sin dato de lluvia. Las dos rectas bajan: un día laborable seco ronda los 480 viajes y uno con lluvia fuerte, la mitad.

## Estadísticas y coordenadas

En el gráfico de horas nadie escribió cuántos viajes hubo a las 7. `geom_bar()` trae por dentro una **estadística**, `stat_count`, que antes de dibujar agrupa las filas por x y cuenta cuántas hay. El resultado es una tabla nueva, con una fila por hora y una columna `count`, y esa tabla es la que se dibuja. Toda geometría tiene una estadística asociada: `geom_point()` usa `stat_identity` (dibuja los valores tal cual), `geom_histogram()` usa `stat_bin` (corta x en tramos y cuenta), `geom_boxplot()` usa `stat_boxplot` (calcula cuartiles) y `geom_smooth()` usa `stat_smooth` (ajusta un modelo).

*Diagrama: **De la tabla a los píxeles.** Lo que hace `ggplot(v, aes(x = hora)) + geom_bar()` por dentro, de izquierda a derecha: (1) la tabla de viajes, una fila por viaje; (2) la estadística `stat_count`, que la convierte en una tabla de conteos por hora con la columna nueva `count`; (3) la geometría, que dibuja una barra por fila usando `count` como altura; (4) las escalas, que traducen cada valor a una posición o un color; (5) las coordenadas, que deciden si el espacio es cartesiano o polar. Abajo, la diferencia entre limitar en la escala y en la coordenada.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/07-ggplot2.html#07-diagrama-3))

Saber que hay una estadística en el medio explica varias cosas. Si tus datos ya vienen contados (una fila por hora con su total), `geom_bar()` volvería a contar y daría barras de altura 1: lo que corresponde es `geom_col()`, que usa los valores tal cual. Si quieres usar una columna calculada por la estadística, se nombra con `after_stat()`: `aes(y = after_stat(count / sum(count)))` dibuja proporciones en vez de conteos. Y `geom_smooth(method = "lm")` no es un adorno: es un modelo lineal ajustado por grupo, con su banda de confianza del 95 %, y conviene saber qué modelo es antes de mostrarlo.

Las **coordenadas** son el espacio donde se dibuja. `coord_cartesian()` es el de siempre; `coord_flip()` intercambia los ejes (útil para barras con nombres largos, aunque hoy basta con poner la variable categórica en y); `coord_polar()` convierte la altura en ángulo, y así una barra apilada se vuelve una torta. `coord_sf()` dibuja mapas con proyecciones geográficas, junto con el paquete sf.

Hay una diferencia sutil que confunde a casi todos al principio: hay dos maneras de «acercar» un gráfico y no hacen lo mismo. Un límite en la **escala**, como `scale_y_continuous(limits = c(0, 25))` o su atajo `ylim(0, 25)`, **borra** las filas que quedan afuera **antes** de la estadística. En una caja de duraciones eso cambia la mediana, porque se calcula sin los viajes largos, y R avisa cuántas filas quitó. Un límite en la **coordenada**, `coord_cartesian(ylim = c(0, 25))`, no toca los datos: calcula todo con las filas completas y solo acerca la cámara. Para hacer zoom, casi siempre quieres la segunda. El ejemplo «Coordenadas: recortar con la escala o con la coordenada» del primer laboratorio te deja ver las dos.

## Temas y anotaciones

El **tema** controla todo lo que no depende de los datos: la fuente, el fondo, la rejilla, dónde va la leyenda, el tamaño de los títulos. ggplot2 trae temas completos que cambian todo de una vez (`theme_gray()` es el de omisión, con su fondo gris; `theme_minimal()`, `theme_bw()`, `theme_classic()`, `theme_void()` para mapas) y la función `theme()` para ajustar piezas sueltas:

```
theme_minimal(base_size = 13) +
theme(legend.position = "top",
      panel.grid.minor = element_blank(),
      plot.title = element_text(face = "bold"))
```

Cada pieza del tema es un elemento: `element_text()` para textos, `element_line()` para líneas, `element_rect()` para fondos y `element_blank()` para borrar algo. Si una organización quiere todos sus gráficos con la misma fuente y los mismos colores, escribe su tema una vez como una función y la suma a cada gráfico; con `theme_set()` queda como tema por omisión de la sesión.

Los textos van en `labs()`: `title`, `subtitle`, `caption` (la fuente y la fecha de corte, abajo a la derecha), y el nombre de cada estética (`x`, `y`, `color`, `fill`). El título debe decir la conclusión, no la descripción: «La lluvia se lleva casi la mitad de los viajes» le ahorra trabajo a Ernesto; «Viajes y lluvia» se lo deja todo.

Las **anotaciones** agregan algo que no está en los datos. `annotate("text", x = 7, y = 8000, label = "hora pico")` pone un texto en una posición; `annotate("rect", ...)` sombrea una zona, como las vacaciones de julio; `geom_hline(yintercept = 0)` y `geom_vline()` trazan líneas de referencia, como el cero del balance de bicis. Para rotular puntos con una columna de los datos se usa `geom_text(aes(label = nombre))` o `geom_label()`, que pone el texto en un recuadro.

Para guardar el gráfico en un archivo se usa `ggsave("viajes.png", g, width = 8, height = 5, dpi = 150)`. La extensión decide el formato: `.png` para la web y las láminas, `.pdf` o `.svg` para impresión (son vectoriales y no pierden calidad al agrandarse). El ancho y el alto van en pulgadas por omisión; si los cambias, cambia también cuánto ocupa el texto en proporción, así que conviene fijarlos y no dejar que dependan del tamaño de la ventana.

> **En la práctica.** **El tema de la casa.** Después de la reunión, Ernesto pidió que todos los gráficos de RiberaBici se vieran iguales. Gabriela escribió en un archivo `tema_ribera.R` una función `theme_ribera()` que parte de `theme_minimal()`, sube el tamaño base a 13, pone la leyenda arriba y quita la rejilla menor, más una paleta fija para los seis barrios con `scale_color_manual()`. Cada guion empieza con `source("tema_ribera.R")` y `theme_set(theme_ribera())`. Cuando alguien en la alcaldía pidió otra fuente, cambió una línea y regeneró todos los gráficos. En el capítulo 06 viste cómo convertir algo así en un paquete propio.

## Extensiones: patchwork, ggrepel y gghighlight

ggplot2 está pensado para que otros paquetes agreguen geometrías, estadísticas, temas y escalas sin tocar su código. Hay más de 150 extensiones registradas en la galería oficial; tres resuelven problemas que aparecen en casi todo análisis.

**patchwork** junta varios gráficos en una sola figura con operadores: `p1 | p2` los pone lado a lado, `p1 / p2` uno sobre otro, y se combinan con paréntesis: `(p1 | p2) / p3`. `plot_layout(guides = "collect")` reúne las leyendas repetidas en una sola, y el operador `&` aplica un tema o una escala a todos los gráficos a la vez. Antes de patchwork había que recurrir a `gridExtra` o a las ventanas gráficas de R base, mucho menos cómodas.

**ggrepel** resuelve los rótulos encimados. `geom_text()` pone cada texto exactamente sobre su punto, y con 24 estaciones juntas en el Centro el resultado es ilegible. `geom_text_repel()` y `geom_label_repel()` mueven cada rótulo hasta que no choca con los demás ni con los puntos, y trazan una línea fina hasta su punto cuando lo alejan. Si no hay lugar para todos, omite algunos y avisa.

**gghighlight** aplica la regla de «gris para el contexto, color para la historia». `gghighlight(barrio == "Las Lomas")` deja en color solo las filas que cumplen la condición y pasa el resto a gris, sin que tengas que crear una columna auxiliar. Ojo con el orden: afecta a las capas que están **antes** de él en la suma, así que las líneas de referencia van después.

> **Un caso real.** **Los sistemas reales publican sus viajes.** Varios sistemas de bicicletas públicas publican sus viajes como datos abiertos: Citi Bike en Nueva York, Divvy en Chicago o Bicing en Barcelona, entre otros, con archivos mensuales de millones de filas y columnas parecidas a las de RiberaBici (estación de origen y de destino, inicio, fin, tipo de usuario). Con esos archivos, analistas y periodistas de datos han mostrado con ggplot2 y herramientas parecidas los mismos patrones de este capítulo: los dos picos de los días laborables, el pico del mediodía en fin de semana y el efecto de la lluvia y del frío. Los números cambian de ciudad en ciudad, pero la gramática del gráfico es la misma, y un guion de ggplot2 escrito para un archivo sirve para el del mes siguiente sin cambios.

### Práctica (en la terminal): Una figura con dos gráficos, rótulos que no chocan y un barrio resaltado

Vas a armar con patchwork, ggrepel y gghighlight la figura de las estaciones que Gabriela llevó a la reunión: a la izquierda, la altitud contra las bicis netas que gana o pierde cada mañana, con Las Lomas resaltado; a la derecha, las salidas por estación. Usa la tabla `v` que dejó `cap07.R` en tu sesión de R: corre antes la práctica anterior.

1. Guarda este guion como `~/bicis/cap07-ext.R`:

```
# cap07-ext.R · Las estaciones con patchwork, ggrepel y gghighlight (capítulo 07)
# Usa la tabla v que dejó cap07.R: corre antes source("cap07.R")
library(ggplot2)
library(patchwork)
library(ggrepel)
library(gghighlight)

est <- read.csv("datos/estaciones.csv")
lab <- v[v$tipo_dia == "laborable" & v$hora >= 6 & v$hora < 10, ]
dias_lab <- length(unique(lab$fecha))
sal <- table(factor(lab$estacion_origen,  levels = est$estacion_id))
lle <- table(factor(lab$estacion_destino, levels = est$estacion_id))
est$neto_manana <- round(as.numeric(lle - sal) / dias_lab, 1)
est$salidas <- as.integer(table(factor(v$estacion_origen, levels = est$estacion_id)))

p1 <- ggplot(est, aes(altitud_m, neto_manana)) +
  geom_point(aes(color = barrio), size = 3) +
  gghighlight(barrio == "Las Lomas", use_direct_label = FALSE) +
  geom_hline(yintercept = 0, color = "grey60") +
  geom_text_repel(aes(label = nombre), size = 3) +
  labs(x = "Altitud (m)", y = "Bicis netas por mañana laborable",
       title = "Las Lomas se vacía cada mañana")
p2 <- ggplot(est, aes(reorder(estacion_id, salidas), salidas)) +
  geom_col(fill = "grey50") +
  coord_flip() +
  labs(x = NULL, y = "Salidas (marzo a agosto)", title = "Uso por estación")

fig <- (p1 | p2) + plot_layout(widths = c(2, 1)) &
  theme_minimal(base_size = 11)
ggsave("cap07-estaciones.png", fig, width = 11, height = 5.5, dpi = 120)
print(est[order(est$neto_manana), c("estacion_id", "barrio", "neto_manana")][1:5, ])
```

2. Córrelo en la misma sesión de R:

```
source("cap07-ext.R")
```

3. Abre `cap07-estaciones.png`. Prueba cambiar `"Las Lomas"` por `"Universidad"` en `gghighlight` y `p1 | p2` por `p1 / p2`.

**Qué observar:** la tabla impresa empieza por E10, E12, E11 y E13, las cuatro de Las Lomas, entre −10,1 y −9,1 bicis por mañana. En la figura, esas cuatro quedan en color abajo a la derecha (más de 140 m de altura) y las demás en gris; arriba, sola, Ciudad Universitaria gana unas 11 bicis cada mañana. ggrepel rotula las estaciones sin encimarlas y, en el Centro, donde los puntos están muy juntos, deja algunos sin nombre. En la barra de la derecha, las cuatro de Ribera (E14 a E17) son las más usadas y E24, abierta en junio, la menos.

## La idea clave

En ggplot2 un gráfico no se dibuja: se describe como una suma de capas. Los datos en formato largo, las estéticas que asignan columnas a propiedades visuales dentro de `aes()`, la geometría que elige la marca, la estadística que calcula antes de dibujar, las escalas que traducen valores y escriben las leyendas, las facetas que repiten el gráfico por grupo, las coordenadas que eligen el espacio y el tema que decide todo lo que no es dato. Cada pieza es una línea de código unida por `+`, y cambiar una no obliga a tocar las demás. Por eso el mismo guion sirve para todos los barrios, para el mes siguiente o para el tema de otra oficina.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `aes(color = barrio)` y `geom_point(color = "steelblue")`?**
  Respuesta: La primera asigna: el color depende de la columna barrio, y ggplot2 crea una escala y una leyenda. La segunda fija: todos los puntos salen del mismo color y no hay leyenda.
- **Tus datos ya traen una fila por hora con la columna `viajes`. ¿Usas `geom_bar()` o `geom_col()`? ¿Por qué?**
  Respuesta: `geom_col()`, que usa la altura que ya está en los datos (`stat_identity`). `geom_bar()` volvería a contar filas con `stat_count` y daría barras de altura 1.
- **¿Por qué `ggplot(v, aes(x = hora))` sin más capas muestra un recuadro con eje x pero sin barras?**
  Respuesta: Porque hay datos y una estética, pero ninguna geometría: ggplot2 ya puede armar la escala de x, pero no sabe con qué marca dibujar las filas.
- **Quieres acercar el eje y de una caja de duraciones hasta 25 minutos sin cambiar la mediana. ¿Qué usas?**
  Respuesta: `coord_cartesian(ylim = c(0, 25))`. Un límite en la escala (`ylim()` o `scale_y_continuous(limits = ...)`) borra las filas de afuera antes de calcular la caja y cambia la mediana.
- **¿Cuándo usarías `facet_grid()` en lugar de `facet_wrap()`?**
  Respuesta: Cuando quieres cruzar dos variables en una matriz completa, una en las filas y otra en las columnas, como el tipo de usuario por el tipo de día. `facet_wrap()` reparte los paneles de una sola variable.
- **¿Qué hace el operador `&` en patchwork?**
  Respuesta: Aplica lo que viene después (un tema, una escala) a todos los gráficos de la composición, en lugar de solo al último.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es S7 y por qué las versiones recientes de ggplot2 cambiaron su sistema de objetos interno?
   Pista: busca «ggplot2 4.0.0 S7» en el blog de tidyverse.
2. ¿Cómo se escribe una geometría o una estadística propia para ggplot2 con `ggproto`?
   Pista: busca la viñeta «Extending ggplot2».
3. ¿Qué es el paquete sf y cómo dibuja `geom_sf()` un mapa con su proyección?
   Pista: busca «simple features R geom_sf».
4. ¿Qué diferencia hay entre los dispositivos gráficos de R (png, cairo, ragg, svglite) y por qué cambian la nitidez del texto?
   Pista: busca «ragg vs png R graphics device».
5. ¿Qué método usa `geom_smooth()` cuando no le das `method` y por qué cambia según el número de filas?
   Pista: busca «geom_smooth loess gam 1000 observaciones».

## Para saber más

### Para saber más

- [ggplot2: documentación oficial](https://ggplot2.tidyverse.org/) · referencia de cada función, con ejemplos, en inglés
- [R for Data Science (2.ª ed.): Data visualization](https://r4ds.hadley.nz/data-visualize.html) · el capítulo de introducción a ggplot2 del libro abierto, en inglés
- [ggplot2: Elegant Graphics for Data Analysis (3.ª ed.)](https://ggplot2-book.org/) · el libro de Wickham, Navarro y Pedersen, abierto, en inglés
- [Galería de extensiones de ggplot2](https://exts.ggplot2.tidyverse.org/gallery/) · más de 150 paquetes que agregan geometrías, temas y escalas
