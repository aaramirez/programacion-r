---
titulo: "R y su mundo: de S a webR"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# R y su mundo: de S a webR

*R nació en un laboratorio de estadística para conversar con los datos, y hoy corre hasta dentro de una página web. Este capítulo cuenta de dónde viene, cuándo conviene frente a Python, cómo se instala y se trabaja con él, y presenta el sistema de bicicletas públicas que acompaña todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html.

## De S en los Laboratorios Bell (1976) a R de Ihaka y Gentleman (1993)

Gabriela Rondón lleva dos años como analista de datos de RiberaBici, el sistema de bicicletas públicas de Ciudad Ribera: 24 estaciones repartidas en seis barrios, 300 bicicletas y unos 400 viajes al día. Hasta ahora trabajaba con hojas de cálculo. El lunes, Ignacio Peña, de sistemas, le mandó el archivo de viajes de marzo a agosto: 72.283 filas. La hoja de cálculo abre, pero tarda, y cada filtro se pierde cuando alguien ordena una columna. Ernesto Salas, el jefe de operaciones, quiere saber a qué hora se vacían las estaciones de Las Lomas. Gabriela decide aprender R.

R es un lenguaje de programación y, a la vez, un entorno para analizar datos de forma interactiva: escribes una instrucción, R te responde, y con esa respuesta decides la siguiente pregunta. Para entender por qué funciona así hay que ir a su abuelo.

> **Imagínalo así.** Piensa en la diferencia entre mandar una carta y hablar por teléfono. Con los lenguajes clásicos de los años 70 escribías un programa completo, lo entregabas y esperabas el resultado, como quien manda una carta y espera la respuesta días después. S propuso hablar por teléfono con los datos: preguntas algo, te contestan al instante y, con lo que oíste, haces la siguiente pregunta. R heredó esa conversación.

En 1976, en los **Laboratorios Bell** (*Bell Labs*), el centro de investigación de la telefónica estadounidense AT&T, John Chambers, Rick Becker y Allan Wilks empezaron a crear **S**, un lenguaje para estadística. Los estadísticos de Bell Labs usaban rutinas de Fortran: para cada análisis había que escribir un programa, compilarlo y correrlo. S envolvió esas rutinas en un lenguaje interactivo, con una idea que sigue viva en R: el usuario empieza explorando y, poco a poco, sin darse cuenta, termina programando. S evolucionó durante dos décadas, tuvo una versión comercial llamada **S-PLUS** y en 1998 le valió a Chambers el premio al sistema de software de la ACM, la asociación de informática más grande del mundo.

En 1992, en la Universidad de Auckland, Nueva Zelanda, dos profesores de estadística, **Ross Ihaka** y **Robert Gentleman**, empezaron a escribir un lenguaje para enseñar a sus alumnos. Lo anunciaron en 1993 y lo llamaron **R**: la letra anterior a la S y, a la vez, la inicial de sus dos nombres. Por fuera se parecía a S, y casi todo el código de S corría en R. Por dentro tomaba ideas de Scheme, un dialecto de Lisp: funciones que son valores como cualquier otro y un **alcance léxico** (*lexical scoping*) que decide qué variable usa una función según dónde se escribió, tema del capítulo 04.

En 1995, R se publicó como **software libre** (*free software*) con la licencia GPL de GNU: cualquiera puede usarlo, estudiarlo, modificarlo y redistribuirlo. En 1997 se formó el **equipo central de R** (*R Core Team*), que todavía lo mantiene, y nació CRAN, el depósito de paquetes. La versión 1.0.0 salió el 29 de febrero de 2000. A noviembre de 2026, la versión vigente es la 4.6.2.

*Diagrama: **Cincuenta años de R en una línea de tiempo.** Se lee de izquierda a derecha. La franja de arriba, en gris, es S y su versión comercial; la de abajo, en azul, es R y lo que fue creciendo a su alrededor: el depósito de paquetes CRAN, los entornos de trabajo (RStudio, Positron), las bibliotecas que cambiaron la forma de usarlo (ggplot2, Shiny, el tidyverse), los documentos (R Markdown, Quarto) y, al final, webR, que lo lleva al navegador. La flecha vertical marca el paso de S a R. Debajo de cada hito está el capítulo del curso que lo trata.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-diagrama-1))

Desde entonces, R creció en tres direcciones a la vez: en paquetes, que suman miles; en herramientas para trabajar, como RStudio (2011) y Positron (2024), y en formas de publicar, de los gráficos de ggplot2 (2007) a las aplicaciones de Shiny (2012) y los documentos de Quarto (2022). La empresa que hizo RStudio cambió su nombre a **Posit** en 2022, porque ya no trabaja solo con R: también con Python.

## CRAN, Bioconductor y la comunidad

R recién instalado ya trae mucho: estadística, gráficos, lectura de archivos, álgebra de matrices. Es el **R base** (*base R*), más un grupo de **paquetes recomendados** (*recommended packages*) que vienen con cada instalación. Pero la fuerza de R está en lo que otros escribieron.

> **Imagínalo así.** R base es una cocina equipada: estufa, horno, ollas y cuchillos. Con eso cocinas casi cualquier cosa. Un paquete es como un electrodoméstico especializado (una máquina de pasta, una freidora de aire): no lo necesitas para cocinar, pero si haces pasta todos los días te ahorra horas. CRAN es la tienda donde están todos, revisados y gratis.

Un **paquete** (*package*) es un conjunto de funciones, datos y documentación que alguien empaqueta para que otros lo instalen con una sola línea. Se instala una vez con `install.packages("dplyr")` y se carga en cada sesión con `library(dplyr)`. Hay tres fuentes principales:

- **CRAN** (*Comprehensive R Archive Network*, red completa de archivos de R): el depósito oficial, con **25.870 paquetes** a noviembre de 2026. Cada paquete pasa revisiones automáticas en varios sistemas operativos antes de publicarse, y se vuelve a revisar con cada versión nueva de R. Si un paquete deja de pasar las pruebas y su autor no lo arregla, CRAN lo archiva. Esa disciplina es la razón por la que un análisis en R de hace diez años suele seguir corriendo.
- **Bioconductor**: un depósito aparte, con más de 2.000 paquetes para biología: genómica, secuenciación, proteínas. Publica dos versiones al año sincronizadas con R. Nació en 2001 y es una de las razones por las que R domina en bioinformática.
- **GitHub y R-universe**: versiones en desarrollo, o paquetes que nunca llegaron a CRAN. Se instalan con `remotes::install_github("usuario/paquete")` o desde R-universe, que compila paquetes de GitHub como si fuera un CRAN.

*Diagrama: **De dónde viene un paquete y cómo llega a tu sesión.** A la izquierda, las tres fuentes: CRAN (con sus revisiones automáticas en Windows, macOS y Linux), Bioconductor y GitHub o R-universe. En el centro, tu equipo: `install.packages()` descarga el paquete una sola vez y lo guarda en tu **biblioteca** (*library*), una carpeta de tu disco. A la derecha, la sesión de R: `library()` carga el paquete cada vez que abres R. Abajo, en verde, los paquetes que ya vienen con R base. La diferencia entre instalar (una vez) y cargar (cada sesión) es la confusión más común de la primera semana.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-diagrama-2))

Alrededor de los depósitos hay una comunidad grande y acogedora para quien empieza: rOpenSci, que revisa paquetes científicos; R-Ladies, una red de grupos locales; la conferencia anual useR!; el proyecto semanal TidyTuesday, que publica un conjunto de datos cada semana para que la gente practique y comparta gráficos, y las vistas temáticas de CRAN (*CRAN Task Views*), que ordenan los paquetes por tema: econometría, series de tiempo, datos espaciales, aprendizaje automático.

> **Un caso real.** **Los sistemas de bicicletas reales publican sus datos.** Citi Bike, en Nueva York, publica cada mes un archivo con todos sus viajes: estación de salida y de llegada, hora, tipo de usuario. Lo mismo hacen muchos otros sistemas del mundo. Esos archivos son de los conjuntos de datos favoritos de quienes aprenden R: tienen fechas, coordenadas, horas pico y suciedad real. RiberaBici es ficticio, pero sus columnas se parecen a las de esos archivos públicos, y lo que aprendas aquí lo puedes repetir con datos reales.

## R frente a Python: para qué conviene cada uno

Gabriela tiene un colega que programa en Python y le pregunta por qué no aprende ese lenguaje, que «sirve para todo». Es una buena pregunta, y la respuesta honesta es que los dos sirven para analizar datos y que conviene saber cuándo brilla cada uno.

> **Imagínalo así.** R es como un taller de carpintería fina: cada herramienta está pensada para trabajar madera, y un carpintero ahí rinde como en ningún otro lugar. Python es un taller general: tiene carpintería, pero también herrería, electricidad y mecánica. Si tu trabajo es madera todo el día, el taller fino gana. Si un día haces muebles y al otro arreglas el motor, el general te deja hacer todo bajo el mismo techo.

|  | R | Python |
|---|---|---|
| Origen | Estadística (S, 1976; R, 1993) | Lenguaje general (1991) |
| Fuerte en | Estadística, modelos clásicos, gráficos, reportes, bioinformática | Aprendizaje automático, aprendizaje profundo, sistemas en producción, automatización |
| Tablas de datos | El `data.frame` viene en el lenguaje; dplyr y data.table | pandas, Polars (bibliotecas aparte) |
| Gráficos | ggplot2: una gramática completa | matplotlib, seaborn, Plotly |
| Aplicaciones web | Shiny | Streamlit, Dash, Shiny para Python |
| Documentos | Quarto y R Markdown, nacidos aquí | Jupyter; Quarto también |
| Quién lo usa más | Estadísticos, investigadores, epidemiología, ciencias sociales, finanzas | Ingenieros de datos y de software, equipos de IA |

En la práctica conviene R cuando el centro del trabajo es el análisis: probar un modelo estadístico, explorar con gráficos, escribir un reporte que se regenera. Conviene Python cuando el análisis es una pieza de un sistema más grande, o cuando el trabajo es entrenar redes neuronales. Muchos equipos usan los dos, y herramientas como Quarto, Positron y Apache Arrow (un formato para tablas en memoria que leen los dos lenguajes) los acercan cada año. Si te interesa el otro lado, está el curso [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html), y el método del análisis, igual para los dos lenguajes, está en [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html).

> **Laboratorio interactivo: ¿R o Python para esta tarea?**
>
> Marca las tareas que forman parte de tu trabajo. Las barras muestran hacia qué lenguaje se inclina cada una y por qué. No hay respuesta única: mira cómo cambia el resultado cuando mezclas análisis con sistemas.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-lab-3

## La consola, los guiones y los proyectos: RStudio y Positron

R se usa de tres maneras que se complementan: conversando en la consola, escribiendo guiones y ordenando todo en proyectos.

> **Imagínalo así.** La consola es una conversación en voz alta: rápida, pero lo que dices se lo lleva el viento. Un guion es la misma conversación escrita en una libreta: la puedes releer, corregir y repetir mañana. Un proyecto es la carpeta donde guardas la libreta junto con los documentos que menciona, para que todo esté en el mismo lugar cuando la vuelvas a abrir.

**La consola** (*console*) es donde R espera instrucciones. El símbolo `>` es el **indicador** (*prompt*), la señal de que R está listo. Escribes una expresión, pulsas Enter y R la evalúa y muestra el resultado. Si la expresión queda incompleta (falta un paréntesis), R muestra `+` y espera el resto. A esa forma de trabajar se le llama **REPL** (*read-eval-print loop*, bucle de leer, evaluar e imprimir): R lee lo que escribes, lo evalúa, imprime el resultado y vuelve a esperar. Es la conversación que inventó S.

> **Laboratorio interactivo: La primera consola de R en la página**
>
> Elige un ejemplo y mira el resultado guardado. Después pulsa «Cargar R» (se descarga una vez, unos 25 MB) y ejecuta el código en tu navegador: cambia los números, escribe tus propias expresiones y mira cómo responde R. El ejemplo de contar usuarios muestra la primera rareza de los datos de RiberaBici; el del gráfico, el primer patrón.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-lab-1

Fíjate en tres cosas del laboratorio. La primera: `<-` es la **asignación** (*assignment*), la flecha que guarda un valor con un nombre; también se puede usar `=`, pero la costumbre en R es la flecha. La segunda: el `[1]` que precede a cada resultado dice que lo que sigue es el primer elemento de un vector, porque en R hasta un número suelto es un vector (capítulo 02). La tercera: los mensajes de error están en inglés y son cortos, pero dicen exactamente qué esperaba R.

**Un guion** (*script*) es un archivo de texto con extensión `.R` que guarda las instrucciones en orden. Lo escribes en un editor, lo ejecutas línea a línea (Ctrl+Enter en RStudio y Positron) o completo con `source("archivo.R")`. La regla de oro: lo que importa va en el guion, no solo en la consola. Si mañana Ignacio manda el archivo de septiembre, corres el mismo guion y obtienes el análisis nuevo sin repetir nada a mano.

**Un proyecto** (*project*) es una carpeta que agrupa los guiones, los datos y los resultados de un trabajo. Al abrirlo, R fija esa carpeta como **directorio de trabajo** (*working directory*), el lugar desde donde lee y escribe archivos con rutas relativas como `"datos/viajes.csv"`. Así el guion funciona en tu equipo y en el de un colega, sin rutas como `C:/Users/Gabriela/Escritorio/...` que solo existen en una máquina. RStudio guarda el proyecto en un archivo `.Rproj`; Positron trata cualquier carpeta abierta como proyecto.

Para escribir R casi nadie usa la consola sola. Se usa un **entorno de desarrollo integrado** (*IDE, integrated development environment*), un programa que junta el editor, la consola, la lista de variables, los gráficos y la ayuda en una sola ventana. Hay dos muy usados, ambos gratuitos y de Posit:

- **RStudio** (2011): el entorno clásico de R, con cuatro paneles: el editor de guiones arriba a la izquierda, la consola abajo, el entorno con las variables arriba a la derecha y los archivos, gráficos y ayuda abajo. Es el que encontrarás en casi todos los tutoriales.
- **Positron** (presentado en 2024): un entorno nuevo, construido sobre Code OSS, la base abierta de Visual Studio Code. Trabaja igual de bien con R y con Python, admite las extensiones de VS Code y tiene un explorador de datos para mirar tablas grandes. Conviene si usas los dos lenguajes o si ya conoces VS Code.

Cualquiera de los dos sirve para el curso.

*Diagrama: **Consola, guion y proyecto, y dónde está cada uno en el entorno.** A la izquierda, las tres formas de trabajar, una dentro de otra: la consola (la conversación, efímera), el guion (la conversación escrita) y el proyecto (la carpeta que lo contiene todo, con `datos/`, los guiones y los resultados). A la derecha, los cuatro paneles de RStudio con los mismos colores: editor, consola, entorno y el panel de archivos, gráficos y ayuda. Positron reparte lo mismo de otra forma, con el explorador de archivos a la izquierda y las variables y los gráficos en una barra lateral. Las flechas muestran el camino habitual: pruebas en la consola, pasas lo que funciona al guion y guardas el guion en el proyecto.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-diagrama-3))

> **Laboratorio interactivo: Instalar R, RStudio o Positron, con una pestaña por sistema operativo**
>
> Elige tu sistema y tu entorno. El laboratorio arma la lista de pasos con los comandos de instalación y te dice qué deberías ver al final de cada uno. Marca cada paso cuando lo hayas hecho: la barra muestra cuánto te falta.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-lab-2

### Práctica (en la terminal): Instala R y un entorno de desarrollo

Vas a instalar R desde CRAN y RStudio o Positron (los dos son gratuitos). Elige un solo entorno: no hace falta instalar los dos. En Windows abre PowerShell; en macOS, la Terminal (con Homebrew instalado); en Linux, estos comandos son para Ubuntu o Debian.

```
# Windows (PowerShell)
winget install --id RProject.R -e
winget install --id Posit.RStudio -e
winget install --id Posit.Positron -e

# macOS (con Homebrew)
brew install --cask r-app
brew install --cask rstudio
brew install --cask positron

# Linux (Ubuntu o Debian)
sudo apt update
sudo apt install r-base r-base-dev
R --version
```

1. Instala R con la primera línea de tu sistema.
2. Instala RStudio o Positron con la línea correspondiente. En Linux, descarga el paquete `.deb` de RStudio o de Positron desde su página (enlaces en «Para saber más») e instálalo con doble clic.
3. Abre el entorno. En la consola, escribe `R.version.string` y pulsa Enter.
4. Escribe `2 + 2` y luego `sessionInfo()`.

**Qué observar:** `R.version.string` responde algo como `"R version 4.6.2 (…)"`; la versión puede ser otra, cualquier 4.5 o posterior sirve para el curso. `sessionInfo()` dice tu sistema operativo y qué paquetes están cargados: al empezar, solo los de R base (`stats`, `graphics`, `grDevices`, `utils`, `datasets`, `methods`, `base`). En Linux, la versión de `r-base` de la distribución puede estar un poco atrasada; la página de CRAN explica cómo agregar su repositorio para tener la última.

### Práctica (en la terminal): Crea la carpeta del curso y genera los datos de RiberaBici

Vas a crear la carpeta de trabajo `bicis` y a generar los tres archivos que usa el curso con un guion de R base, sin paquetes. Todo se hace en la consola de RStudio o Positron.

1. En la consola, crea la carpeta y conviértela en el directorio de trabajo (en R, `~` es tu carpeta personal; en Windows, R la toma como `Documentos`):

```
dir.create("~/bicis")
setwd("~/bicis")
getwd()
```

2. Crea un guion nuevo (en RStudio, File → New File → R Script; en Positron, File → New File → R File), pega este código y guárdalo como `generar_bicis.R` dentro de la carpeta `bicis`:

```
# generar_bicis.R
# Datos sintéticos de RiberaBici, el sistema de bicicletas públicas (ficticio)
# de Ciudad Ribera. Solo usa R base: corre igual en R local y en webR.
#
# Uso, desde la carpeta de trabajo del curso (~/bicis):
#   Rscript generar_bicis.R
# o, en la consola de R:
#   source("generar_bicis.R")
#
# Escribe tres archivos en la carpeta datos/ (y los sobrescribe cada vez):
#   estaciones.csv  24 estaciones
#   viajes.csv      los viajes del 1 de marzo al 31 de agosto de 2026
#   clima.csv       la lluvia y la temperatura de cada día
# Con la misma semilla, los datos salen idénticos en cualquier equipo.

generar_bicis <- function(semilla = 2026, carpeta = "datos") {
  set.seed(semilla)
  dir.create(carpeta, showWarnings = FALSE, recursive = TRUE)

  # ---- 1. Estaciones ---------------------------------------------------
  estaciones <- data.frame(
    estacion_id = sprintf("E%02d", 1:24),
    nombre = c("Plaza Mayor", "Catedral", "Alcaldía", "Calle Real", "Terminal Central",
               "Ciudad Universitaria", "Biblioteca", "Facultad de Ciencias", "Residencias",
               "Mirador", "Alto de las Lomas", "Las Acacias", "Colina Verde",
               "Malecón", "Parque del Río", "Puente Viejo", "Embarcadero",
               "Mercado Central", "Plaza de las Flores", "Calle del Comercio", "Barrio Obrero",
               "Muelle Norte", "Astillero", "Puerto Nuevo"),
    barrio = rep(c("Centro", "Universidad", "Las Lomas", "Ribera", "Mercado", "Puerto Nuevo"),
                 times = c(5, 4, 4, 4, 4, 3)),
    lat = c(5.3502, 5.3519, 5.3486, 5.3478, 5.3531, 5.3684, 5.3702, 5.3661, 5.3719,
            5.3571, 5.3594, 5.3547, 5.3618, 5.3384, 5.3362, 5.3405, 5.3341,
            5.3539, 5.3557, 5.3518, 5.3572, 5.3296, 5.3271, 5.3249),
    lon = c(-71.2003, -71.1987, -71.1979, -71.2021, -71.2032, -71.1874, -71.1851, -71.1843,
            -71.1889, -71.2236, -71.2268, -71.2259, -71.2231, -71.1968, -71.1990, -71.2012,
            -71.1951, -71.1803, -71.1779, -71.1786, -71.1752, -71.1792, -71.1764, -71.1801),
    capacidad = c(20, 18, 15, 15, 24, 12, 15, 12, 15, 12, 12, 12, 12,
                  20, 16, 12, 15, 18, 15, 12, 12, 15, 12, 15),
    altitud_m = c(22, 25, 21, 19, 24, 46, 48, 44, 50, 152, 178, 141, 165,
                  12, 10, 14, 9, 28, 30, 27, 33, 8, 7, 9),
    inaugurada = c(rep("2023-05-15", 21), "2025-02-01", "2025-02-01", "2026-06-01")
  )
  n_est <- nrow(estaciones)
  barrio <- estaciones$barrio

  # Atracción de cada estación según el motivo del viaje
  casa <- c(Centro = 0.5, Universidad = 0.4, `Las Lomas` = 1.6, Ribera = 0.8,
            Mercado = 1.3, `Puerto Nuevo` = 1.0)[barrio]
  casa[estaciones$estacion_id == "E09"] <- 1.5            # residencias estudiantiles
  trabajo <- c(Centro = 2.0, Universidad = 1.8, `Las Lomas` = 0.2, Ribera = 0.5,
               Mercado = 1.0, `Puerto Nuevo` = 0.6)[barrio]
  trabajo[estaciones$estacion_id == "E06"] <- 2.8         # la más pedida, con 12 anclajes
  paseo <- c(Centro = 1.2, Universidad = 0.5, `Las Lomas` = 0.6, Ribera = 2.5,
             Mercado = 0.6, `Puerto Nuevo` = 0.7)[barrio]
  paseo[estaciones$estacion_id == "E10"] <- 1.1           # el mirador atrae paseos
  cuesta <- ifelse(barrio == "Las Lomas", 0.45, 1)        # pocos suben a Las Lomas

  # ---- 2. Clima diario -------------------------------------------------
  dias <- seq(as.Date("2026-03-01"), as.Date("2026-08-31"), by = "day")
  n_dias <- length(dias)
  mes <- as.integer(format(dias, "%m"))
  p_lluvia <- c(0.12, 0.22, 0.38, 0.45, 0.36, 0.30)[mes - 2]
  llueve <- runif(n_dias) < p_lluvia
  lluvia_mm <- ifelse(llueve, round(rgamma(n_dias, shape = 1.3, rate = 0.12), 1), 0)
  temp_max <- round(31 - 1.2 * (mes >= 5) + rnorm(n_dias, 0, 1.1) - 0.08 * lluvia_mm, 1)
  clima <- data.frame(fecha = format(dias), lluvia_mm = lluvia_mm, temp_max = temp_max)

  # ---- 3. Cuántos viajes por día ---------------------------------------
  dia_semana <- as.integer(format(dias, "%u"))           # 1 = lunes ... 7 = domingo
  laboral <- dia_semana <= 5
  f_semana <- ifelse(laboral, 1, ifelse(dia_semana == 6, 0.80, 0.68))
  f_tendencia <- 1 + 0.02 * as.numeric(dias - dias[1]) / 30.4   # +2 % por mes
  f_lluvia <- ifelse(lluvia_mm >= 5, 0.55, ifelse(lluvia_mm > 0, 0.82, 1))
  f_julio <- ifelse(mes == 7, 0.93, 1)                    # vacaciones universitarias
  n_por_dia <- rpois(n_dias, 470 * f_semana * f_tendencia * f_lluvia * f_julio)
  n <- sum(n_por_dia)
  d <- rep(seq_len(n_dias), n_por_dia)                    # día de cada viaje

  # ---- 4. Quién viaja y a qué hora --------------------------------------
  p_ocasional <- ifelse(laboral[d], 0.24, 0.52) * ifelse(lluvia_mm[d] >= 5, 0.55, 1)
  ocasional <- runif(n) < p_ocasional
  componente <- sample(1:3, n, replace = TRUE, prob = c(0.38, 0.38, 0.24))
  hora <- ifelse(componente == 1, rnorm(n, 7.75, 0.8),
          ifelse(componente == 2, rnorm(n, 17.9, 0.9), runif(n, 6, 22.5)))
  libre <- ocasional | !laboral[d]
  hora[libre] <- rnorm(sum(libre), 13.5, 3)
  # El servicio abre de 6:00 a 23:59: lo que cae fuera se reparte en la primera y la última hora
  temprano <- hora < 6; hora[temprano] <- runif(sum(temprano), 6, 7)
  tarde_noche <- hora > 23.9; hora[tarde_noche] <- runif(sum(tarde_noche), 22.5, 23.9)

  manana <- !libre & hora >= 6 & hora < 10
  tarde <- !libre & hora >= 16 & hora < 20

  # ---- 5. Origen y destino ----------------------------------------------
  origen <- integer(n); destino <- integer(n)
  for (i in seq_len(n_dias)) {
    filas <- which(d == i)
    if (length(filas) == 0) next
    w_mes <- ifelse(mes[i] == 7 & barrio == "Universidad", 0.35, 1)
    abierta <- as.Date(estaciones$inaugurada) <= dias[i]
    w_e24 <- ifelse(estaciones$estacion_id == "E24", 1.4, 1)
    base <- w_mes * abierta * w_e24
    mezcla <- (casa + trabajo + paseo) / 3
    grupos <- list(
      list(f = filas[manana[filas]], o = casa, d = trabajo * cuesta),
      list(f = filas[tarde[filas]], o = trabajo, d = casa * cuesta),
      list(f = filas[ocasional[filas]], o = paseo, d = paseo * cuesta),
      list(f = filas[!manana[filas] & !tarde[filas] & !ocasional[filas]], o = mezcla, d = mezcla * cuesta)
    )
    for (g in grupos) {
      k <- length(g$f)
      if (k == 0) next
      origen[g$f] <- sample(n_est, k, replace = TRUE, prob = g$o * base)
      destino[g$f] <- sample(n_est, k, replace = TRUE, prob = g$d * base)
    }
  }
  # Ida y vuelta a la misma estación: un cuarto de los paseos
  vuelta <- ocasional & runif(n) < 0.25
  destino[vuelta] <- origen[vuelta]
  # Los demás que salieron iguales se sortean otra vez
  repetir <- !vuelta & destino == origen
  destino[repetir] <- sample(n_est, sum(repetir), replace = TRUE, prob = trabajo * cuesta)

  # ---- 6. Bicicleta y duración ------------------------------------------
  sube <- estaciones$altitud_m[destino] - estaciones$altitud_m[origen] > 60
  baja <- estaciones$altitud_m[origen] - estaciones$altitud_m[destino] > 60
  electrica <- runif(n) < ifelse(sube, 0.62, 0.22)
  bici <- ifelse(electrica, sample(221:300, n, replace = TRUE), sample(1:220, n, replace = TRUE))

  rad <- pi / 180
  la1 <- estaciones$lat[origen] * rad; la2 <- estaciones$lat[destino] * rad
  dlo <- (estaciones$lon[destino] - estaciones$lon[origen]) * rad
  km <- 6371 * 2 * asin(sqrt(sin((la2 - la1) / 2)^2 + cos(la1) * cos(la2) * sin(dlo / 2)^2))
  km <- km * 1.3                                          # las calles no van en línea recta
  velocidad <- ifelse(electrica, ifelse(sube, 14, 16), ifelse(sube, 6.5, ifelse(baja, 15, 11)))
  minutos <- km / velocidad * 60 * exp(rnorm(n, 0, 0.25)) + 1.5
  misma <- origen == destino
  minutos[misma] <- ifelse(ocasional[misma], 15 + rgamma(sum(misma), 2, 1 / 12), 8 + rexp(sum(misma), 1 / 10))

  inicio <- as.POSIXct(format(dias[d]), tz = "UTC") + round(hora * 3600)
  fin <- inicio + round(minutos * 60)

  usuario <- ifelse(ocasional, "ocasional", "abonado")
  nacimiento <- ifelse(ocasional, NA, pmin(2008, round(rnorm(n, 1991, 10))))

  viajes <- data.frame(inicio = inicio, fin = fin,
                       estacion_origen = estaciones$estacion_id[origen],
                       estacion_destino = estaciones$estacion_id[destino],
                       bici_id = sprintf("B%03d", bici),
                       tipo_bici = ifelse(electrica, "eléctrica", "mecánica"),
                       usuario = usuario, anio_nacimiento = nacimiento,
                       stringsAsFactors = FALSE)

  # ---- 7. Rarezas sembradas (para los capítulos de limpieza) -----------
  # a) Re-anclajes: la bici se saca y se vuelve a anclar en segundos
  k <- round(0.015 * n); r <- sample(n, k)
  viajes$estacion_destino[r] <- viajes$estacion_origen[r]
  viajes$fin[r] <- viajes$inicio[r] + sample(5:55, k, replace = TRUE)
  # b) Bicis olvidadas: viajes de más de 12 horas
  r <- sample(setdiff(seq_len(n), r), 40)
  viajes$fin[r] <- viajes$inicio[r] + round(runif(40, 13, 60) * 3600)
  # c) El reloj de E17 Embarcadero atrasado una hora: llegadas de viajes que empiezan del 4 al 17 de mayo
  r <- which(viajes$estacion_destino == "E17" & viajes$estacion_origen != "E17" &
             viajes$inicio >= as.POSIXct("2026-05-04", tz = "UTC") &
             viajes$inicio < as.POSIXct("2026-05-18", tz = "UTC"))
  viajes$fin[r] <- viajes$fin[r] - 3600
  # d) Bicis no devueltas: sin fin y sin destino
  r <- sample(n, 160)
  viajes$fin[r] <- NA; viajes$estacion_destino[r] <- NA
  # e) Usuario escrito de otras formas (un exportador viejo)
  r <- sample(n, round(0.02 * n))
  viajes$usuario[r] <- ifelse(viajes$usuario[r] == "abonado",
                              sample(c("Abonado", "ABONADO", "abonado "), length(r), replace = TRUE),
                              sample(c("Ocasional", "ocasional "), length(r), replace = TRUE))
  # f) Año de nacimiento centinela
  r <- sample(which(!is.na(viajes$anio_nacimiento)), 25)
  viajes$anio_nacimiento[r] <- 1900
  # g) Movimientos del taller (E99 no es una estación pública)
  r <- sample(which(viajes$usuario == "abonado"), 60)
  viajes$estacion_origen[r] <- "E99"; viajes$usuario[r] <- "personal"
  viajes$anio_nacimiento[r] <- NA
  # h) Filas duplicadas exactas (una sincronización repetida)
  viajes <- viajes[order(viajes$inicio), ]
  viajes$viaje_id <- 1000000 + seq_len(nrow(viajes))
  dup <- sort(sample(nrow(viajes), 150))
  viajes <- viajes[sort(c(seq_len(nrow(viajes)), dup)), ]
  # i) Tres días sin dato de lluvia (sensor dañado)
  clima$lluvia_mm[c(41, 97, 150)] <- NA

  # ---- 8. Escribir -------------------------------------------------------
  viajes <- viajes[, c("viaje_id", "inicio", "fin", "estacion_origen", "estacion_destino",
                       "bici_id", "tipo_bici", "usuario", "anio_nacimiento")]
  viajes$inicio <- format(viajes$inicio, "%Y-%m-%d %H:%M:%S")
  viajes$fin <- format(viajes$fin, "%Y-%m-%d %H:%M:%S")
  write.csv(estaciones, file.path(carpeta, "estaciones.csv"), row.names = FALSE,
            quote = FALSE, fileEncoding = "UTF-8")
  write.csv(viajes, file.path(carpeta, "viajes.csv"), row.names = FALSE,
            quote = FALSE, na = "", fileEncoding = "UTF-8")
  write.csv(clima, file.path(carpeta, "clima.csv"), row.names = FALSE,
            quote = FALSE, na = "", fileEncoding = "UTF-8")
  cat("Listo:", nrow(estaciones), "estaciones,", nrow(viajes), "viajes,",
      nrow(clima), "días de clima en", normalizePath(carpeta), "\n")
  invisible(viajes)
}

generar_bicis()
```

3. Córrelo desde la consola y mira lo que generó:

```
source("generar_bicis.R")
list.files("datos")
viajes <- read.csv("datos/viajes.csv")
nrow(viajes)
head(viajes)
```

4. En RStudio, convierte la carpeta en proyecto: File → New Project → Existing Directory → elige `bicis`. En Positron, File → Open Folder → `bicis`. Cierra y vuelve a abrir: el directorio de trabajo ya es `bicis`, sin `setwd()`.

**Qué observar:** el guion tarda unos segundos e imprime `Listo: 24 estaciones, 72283 viajes, 184 días de clima`, con la ruta de tu carpeta. Con la misma semilla (2026) obtienes exactamente las mismas filas que el resto del curso. La primera fila de `viajes.csv` es el viaje `1000001`, del 1 de marzo de 2026 a las 6 de la mañana, y las columnas `inicio` y `fin` son texto, no fechas: convertirlas es tarea de los capítulos siguientes. El archivo trae rarezas a propósito (filas repetidas, viajes sin fin, horas que no cuadran) que el curso irá encontrando. Si cambias la semilla, cambian las filas, pero no las historias que esconden.

## Ayuda, documentación y viñetas

R trae toda su documentación adentro. No hace falta salir a buscar en internet para saber qué hace una función: la ayuda está a un signo de interrogación.

> **Imagínalo así.** Cada función de R viene con su manual de instrucciones pegado en la caja, como un electrodoméstico: para qué sirve, qué botones tiene, qué hace cada uno y un ejemplo de uso. Las viñetas son otra cosa: son las recetas del libro de cocina del paquete, donde se combinan varias funciones para hacer algo completo.

- `?mean` o `help(mean)` abre la **página de ayuda** (*help page*) de una función. Todas siguen el mismo orden: descripción, uso (*Usage*), argumentos (*Arguments*), detalles, valor que devuelve (*Value*), referencias y ejemplos. Lo más útil suele estar en *Usage* y en *Examples*.
- `??histogram` o `help.search("csv")` busca en todas las páginas de ayuda instaladas cuando no sabes el nombre de la función.
- `example(mean)` corre los ejemplos del final de la página de ayuda.
- `args(read.csv)` muestra solo los argumentos y sus valores por omisión, sin abrir la página.
- `vignette("nombre")` abre una **viñeta** (*vignette*), un tutorial largo escrito por los autores del paquete. `vignette(package = "grid")` lista las de un paquete y `browseVignettes()` las abre todas en el navegador.

Fuera de R, cada paquete tiene su página en CRAN, con el manual en PDF, sus viñetas y su registro de cambios. Muchos paquetes modernos tienen además un sitio web con ejemplos. Para preguntas más amplias están los libros gratuitos en línea («R for Data Science», «Advanced R», «Mastering Shiny») y los foros de la comunidad. Si preguntas en un foro, la costumbre es incluir un **ejemplo reproducible** (*reprex, reproducible example*): el código mínimo, con datos pequeños, que cualquiera puede copiar y pegar para ver el mismo problema. Muchas veces, armar el ejemplo mínimo resuelve el problema antes de preguntar.

Los asistentes de IA responden bien preguntas de R, porque hay muchísimo código de R público. Úsalos como a un colega con prisa: pide la explicación además del código, y verifica con la ayuda de R lo que te digan sobre argumentos y valores por omisión, porque a veces inventan argumentos que no existen.

### Práctica (en la terminal): Pregúntale a R por sus propias funciones

Vas a usar la ayuda que trae R. Sirve en RStudio, en Positron o en la consola de R sola.

```
?read.csv
args(read.csv)
example(table)
help.search("histogram")
vignette(package = "grid")
help(package = "stats")
```

1. En la página de `read.csv`, busca en *Arguments* qué hace `na.strings` y cuál es su valor por omisión.
2. Mira lo que imprime `example(table)`: corre los ejemplos uno por uno.
3. Con `help.search`, encuentra la función de R base que dibuja histogramas.
4. Abre una de las viñetas de `grid` con `vignette("grid")`.

**Qué observar:** `na.strings` vale `"NA"` por omisión: `read.csv` convierte en `NA` (valor faltante) solo las casillas que dicen literalmente `NA`. En `viajes.csv` los faltantes vienen como casillas vacías, y por eso el capítulo 03 los leerá con `na.strings = ""`. `help.search` encuentra `graphics::hist`, la misma función del laboratorio de la consola. En RStudio y Positron la ayuda se abre en un panel; en la consola sola, como texto (sal con `q`).

## webR: R compilado a WebAssembly, el motor de los laboratorios del curso

El laboratorio de la consola no llama a ningún servidor: R corre dentro de tu navegador. Lo hace con **webR**, un proyecto de Posit que publicó su primera versión en 2023.

> **Imagínalo así.** Imagina que, en vez de llamar a un traductor por teléfono cada vez que lees algo en otro idioma, el traductor viene a vivir a tu casa. La primera vez tarda en llegar con sus maletas (la descarga), pero después te traduce al instante, sin llamadas y sin que nadie más escuche. Así funciona webR: el intérprete de R viaja una vez a tu navegador y desde ahí responde sin servidor.

R está escrito sobre todo en C y Fortran, lenguajes que se compilan a código de máquina para un procesador concreto. Los navegadores no ejecutan ese código, pero sí entienden **WebAssembly** (*Wasm*), un formato binario estándar que corre dentro de la página casi a la velocidad del código nativo, con las mismas protecciones que el resto de la web. webR toma el código fuente de R y lo compila a WebAssembly con **Emscripten**, un compilador que traduce C y C++ a ese formato. El resultado es un R completo, la versión 4.6 en la que corren los laboratorios, que se descarga como cualquier otro archivo.

*Diagrama: **Qué pasa cuando pulsas «Cargar R» y «Ejecutar».** Cuatro participantes de izquierda a derecha: tu página, el servidor de webR (que solo entrega archivos), un **trabajador** (*Web Worker*, un hilo aparte del navegador donde corre R para no congelar la página) y el sistema de archivos virtual en memoria. El tiempo corre hacia abajo: ① la página pide el módulo de webR; ② llegan R compilado a WebAssembly y sus bibliotecas (una sola vez; el navegador lo guarda); ③ R arranca en el trabajador; ④ la página escribe la muestra de viajes en el disco virtual; ⑤ tu código viaja como texto al trabajador; ⑥ R lo evalúa, lee el archivo y devuelve el texto impreso y los gráficos como imágenes. Del paso ⑤ en adelante no sale nada de tu equipo.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/01-r-y-su-mundo.html#01-diagrama-4))

Lo que webR puede hacer: casi todo R base, la mayoría de los paquetes populares (dplyr, ggplot2, tidyr y cientos más están compilados para WebAssembly en un depósito propio, y se instalan con la misma idea que `install.packages`) y gráficos completos. También es la base de **Shinylive**, que corre aplicaciones Shiny en el navegador sin servidor, como verás desde el capítulo 10.

Lo que no puede hacer, o hace distinto: no instala paquetes que no estén compilados para WebAssembly; no abre conexiones de red cualquiera, así que no se conecta a una base de datos de la empresa; vive en la memoria de la pestaña, así que lo que guardas en su disco desaparece al cerrarla, y la primera carga tarda unos segundos. Por eso el curso combina las dos cosas: los laboratorios para probar al instante y las prácticas en tu R local para trabajar de verdad.

> **En la práctica.** **Gabriela le muestra a Ernesto su primer resultado.** Con el archivo de viajes en la carpeta `bicis` y tres líneas de R, Gabriela le enseña a Ernesto el histograma de la hora de inicio: dos picos, a las 7 y a las 17. «Eso ya lo sabíamos», dice Ernesto, «pero ¿en qué estaciones?». Gabriela no tiene la respuesta todavía, pero sí el camino: un guion que lee el archivo y que, capítulo a capítulo, irá respondiendo preguntas como esa hasta convertirse en un tablero. La conversación con los datos empezó.

## La idea clave

R viene de S, un lenguaje que en 1976 cambió el «escribe un programa y espera» por una conversación con los datos, y que Ihaka y Gentleman rehicieron como software libre a partir de 1993. Su fuerza está en la estadística, los gráficos y los reportes, y en un ecosistema de paquetes revisados (CRAN, Bioconductor) que crece desde hace tres décadas. Se trabaja conversando en la consola, guardando lo que sirve en guiones y ordenando todo en proyectos, con RStudio o Positron, y la ayuda está siempre a un `?` de distancia. Con webR, ese mismo R corre en el navegador: es el motor de los laboratorios del curso.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre instalar un paquete y cargarlo?**
  Respuesta: Se instala una sola vez con `install.packages()`, que lo descarga a tu biblioteca en el disco; se carga en cada sesión con `library()`, que lo deja disponible en esa sesión de R.
- **¿Por qué un guion es mejor que escribir todo en la consola?**
  Respuesta: Porque el guion guarda las instrucciones en orden y se puede repetir, corregir y compartir; lo escrito en la consola se pierde y no se puede volver a correr igual con datos nuevos.
- **¿Para qué sirve un proyecto de RStudio o una carpeta abierta en Positron?**
  Respuesta: Para fijar el directorio de trabajo en la carpeta del análisis, así las rutas relativas como `"datos/viajes.csv"` funcionan en cualquier equipo.
- **¿Qué significa el `+` que a veces aparece en la consola en lugar del `>`?**
  Respuesta: Que la expresión quedó incompleta (por ejemplo, falta cerrar un paréntesis) y R espera el resto antes de evaluarla.
- **¿Qué le permite a webR correr R dentro del navegador?**
  Respuesta: Que el código de R, escrito en C y Fortran, se compila a WebAssembly con Emscripten, un formato que el navegador ejecuta; R corre en un trabajador aparte, con un sistema de archivos virtual en memoria.
- **Un colega quiere entrenar una red neuronal para un sistema en producción y otro quiere probar varios modelos estadísticos y escribir un reporte. ¿Qué lenguaje le sugerirías a cada uno?**
  Respuesta: Python al primero, por su ecosistema de aprendizaje profundo y de sistemas; R al segundo, por su fuerza en estadística, gráficos y reportes. Los dos pueden hacer ambas cosas, pero cada uno brilla en una.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué obliga y qué permite la licencia GPL con la que se publica R, y en qué se diferencia de licencias como MIT o Apache?
   Pista: busca «copyleft».
2. ¿Qué son BLAS y LAPACK, y por qué cambiar la versión que usa R puede acelerar mucho los cálculos con matrices?
   Pista: busca «OpenBLAS R».
3. ¿Qué son las cabeceras COOP y COEP de un sitio web y por qué webR funciona más rápido cuando el sitio las envía?
   Pista: busca «SharedArrayBuffer cross-origin isolation».
4. ¿Qué son la Fundación R (*R Foundation*) y el R Consortium, y quién financia el desarrollo de R?
5. ¿Por qué CRAN tiene «espejos» (*mirrors*) en muchos países y qué cambia si eliges uno u otro?
   Pista: busca «CRAN mirrors cloud».

## Para saber más

### Para saber más

- [What is R?](https://www.r-project.org/about.html) · la página oficial del proyecto R, con su historia, en inglés
- [R for Data Science (2.ª ed.)](https://r4ds.hadley.nz/) · el libro gratuito de Wickham, Çetinkaya-Rundel y Grolemund, en inglés
- [Documentación de webR](https://docs.r-wasm.org/webr/latest/) · cómo funciona y qué paquetes trae, en inglés
