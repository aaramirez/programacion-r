# R y aplicaciones interactivas

> Programación en R, gráficos dinámicos y aplicaciones Shiny para el análisis de datos: el lenguaje, el tidyverse, ggplot2, htmlwidgets, Quarto y Shiny, con código que se ejecuta en la página con webR.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/programacion-r/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/temario.html.

## Parte 1 · El lenguaje

Las ideas propias de R: todo es un vector, las operaciones se aplican a todo a la vez y las funciones son valores.

### 01. R y su mundo: de S a webR

De dónde viene R, para qué sirve, cómo se instala y cómo se ejecuta en el navegador.

- De S en los Laboratorios Bell (1976) a R de Ihaka y Gentleman (1993)
- CRAN, Bioconductor y la comunidad
- R frente a Python: para qué conviene cada uno
- La consola, los guiones y los proyectos: RStudio y Positron
- Ayuda, documentación y viñetas
- webR: R compilado a WebAssembly, el motor de los laboratorios del curso

**Laboratorios**

- La primera consola de R en la página: escribe expresiones y mira el resultado
- Instalar R, RStudio o Positron, con una pestaña por sistema operativo

**Lo que te llevas:** R como entorno interactivo para conversar con los datos.

### 02. Vectores, tipos y vectorización

En R no hay escalares: todo es un vector, y eso cambia la forma de programar.

- Los tipos atómicos: lógico, entero, doble, texto
- Todo es un vector: un número es un vector de largo uno
- Coerción implícita y explícita
- `NA`, `NULL`, `NaN` e `Inf`
- Indexar desde 1: por posición, por nombre y por condición
- Vectorización y reciclaje

**Laboratorios**

- El reciclaje visualizado: suma dos vectores de distinto largo y mira cómo se repite el corto
- Indexación lógica: escribe una condición y mira qué elementos quedan

**Lo que te llevas:** Pensar en vectores completos en lugar de elemento por elemento.

### 03. Listas, factores, matrices y data frames

Las estructuras de R, de la lista que guarda cualquier cosa al data frame y el tibble.

- Listas: el contenedor universal
- Factores: categorías con niveles
- Matrices y arreglos
- Data frames: una lista de columnas del mismo largo
- Tibbles: el data frame del tidyverse
- Atributos y `str()`: mirar por dentro cualquier objeto
- Leer datos: `read.csv`, readr, readxl y arrow

**Laboratorios**

- Explorador de estructuras: crea un objeto y mira su árbol con `str()`
- Corchete simple, doble corchete y `$`: qué devuelve cada uno de una lista

**Lo que te llevas:** El data frame como lista de vectores: entenderlo explica casi todo R.

### 04. Funciones, entornos y programación funcional

Funciones como valores, evaluación perezosa, alcance léxico y la familia `apply`.

- Definir funciones: argumentos, valores por defecto y `...`
- Control de flujo: `if`, `for`, `while` y `switch`
- Entornos y alcance léxico
- Evaluación perezosa de los argumentos
- Funciones como valores y clausuras
- La familia `apply` y purrr: `map` en lugar de bucles
- Errores, advertencias y depuración con `browser()`

**Laboratorios**

- Visualizador de entornos: sigue una llamada y mira dónde encuentra R cada variable
- El mismo cálculo con un bucle, con `sapply` y con `purrr::map`

**Lo que te llevas:** Funciones pequeñas que se componen y se aplican a listas completas.

## Parte 2 · Programar bien en R

El tidyverse como dialecto, los objetos de R y lo que hace falta para que un análisis se pueda repetir y compartir.

### 05. El tidyverse y la tubería

dplyr y tidyr como lenguaje: verbos, la tubería `|>` y la evaluación ordenada para escribir funciones propias.

- La filosofía del tidyverse: funciones con nombre de verbo que reciben y devuelven tablas
- La tubería: `%>%` de magrittr y `|>` de R base
- Los verbos de dplyr y tidyr en R (el método de limpiar y unir está en Ciencia de datos)
- Evaluación no estándar y *tidy evaluation*: `{{ }}`, `.data` y `across()`
- Fechas con lubridate, texto con stringr y factores con forcats
- Datos grandes: data.table, arrow y duckdb
- Conectar con bases de datos: DBI y dbplyr (el SQL a fondo está en Bases de datos)

**Laboratorios**

- Una tubería paso a paso: agrega un verbo y mira la tabla intermedia de los viajes
- Escribe tu propia función con `{{ }}` y mira por qué falla sin ella
- La misma consulta en dplyr y el SQL que genera dbplyr

**Lo que te llevas:** Tuberías de verbos legibles y funciones propias con *tidy evaluation*.

### 06. Objetos, paquetes y reproducibilidad

S3, S4 y R6, escribir un paquete, probarlo y congelar sus dependencias.

- Los tres sistemas de objetos: S3, S4 y R6
- Funciones genéricas y métodos: por qué `print` y `summary` funcionan con todo
- Anatomía de un paquete: `DESCRIPTION`, `R/`, `man/` y `tests/`
- usethis, devtools y roxygen2
- Pruebas con testthat
- Entornos reproducibles con renv

**Laboratorios**

- Despacho de S3: crea una clase y mira qué método elige R para `print`
- Un paquete mínimo con una función, su documentación y su prueba, armado paso a paso

**Lo que te llevas:** Empaquetar el análisis: código con pruebas y dependencias congeladas.

## Parte 3 · Gráficos

Del gráfico estático construido por capas al gráfico que se mueve, se filtra y se publica dentro de un documento.

### 07. ggplot2: la gramática de los gráficos en R

Datos, estéticas, geometrías, escalas, facetas y temas, capa por capa.

- La gramática de los gráficos de Wilkinson y su versión en ggplot2
- Datos, estéticas y geometrías
- Escalas, ejes y leyendas
- Facetas: muchos gráficos pequeños
- Estadísticas y coordenadas
- Temas y anotaciones
- Extensiones: patchwork, ggrepel y gghighlight

**Laboratorios**

- Construye un gráfico de los viajes capa por capa y mira qué agrega cada línea de código
- Cambia la estética asignada (color, tamaño, forma) y mira cómo cambia la lectura

**Lo que te llevas:** Un gráfico como suma de capas declaradas, no como dibujo.

### 08. Gráficos dinámicos e htmlwidgets

plotly, leaflet, DT, dygraphs y gganimate: gráficos que responden al ratón y se animan.

- Qué es un htmlwidget: R que escribe JavaScript
- plotly y `ggplotly()`: un ggplot que responde al ratón
- Mapas con leaflet
- Tablas interactivas con DT y reactable
- Series de tiempo con dygraphs
- Animaciones con gganimate
- Gráficos enlazados sin servidor con crosstalk

**Laboratorios**

- Un ggplot convertido a plotly: pasa el ratón, acerca y filtra
- El mapa de estaciones de bicicletas con leaflet: cambia la capa y el color
- Dos gráficos enlazados con crosstalk: selecciona en uno y mira el otro

**Lo que te llevas:** Interactividad en el cliente con htmlwidgets, sin servidor.

### 09. Documentos y reportes con Quarto

R Markdown y Quarto: reportes, presentaciones y tableros que se regeneran con un clic.

- Programación literaria: texto, código y resultado en un mismo archivo
- De R Markdown a Quarto
- Bloques de código, opciones y salidas
- Reportes con parámetros: uno por región con el mismo archivo
- Presentaciones y tableros Quarto
- Publicar en HTML, PDF y Word

**Laboratorios**

- Un documento Quarto en vivo: cambia el parámetro de la región y mira el reporte regenerado

**Lo que te llevas:** El reporte como programa: se regenera, no se copia y pega.

## Parte 4 · Aplicaciones Shiny

Convertir un análisis en una aplicación web, entender la reactividad que la mueve y llevarla a producción.

### 10. La primera aplicación Shiny

Interfaz y servidor, entradas y salidas, y diseños con bslib.

- Qué es Shiny y qué problema resuelve
- La interfaz (`ui`) y el servidor (`server`)
- Entradas: deslizadores, listas, fechas y archivos
- Salidas: gráficos, tablas y texto
- Diseño de la página con bslib: barras laterales, tarjetas y temas
- Shiny para Python: la misma idea en otro lenguaje

**Laboratorios**

- Una aplicación de los viajes que corre en la página con Shinylive: mueve el deslizador y mira el gráfico
- Edita la interfaz y mira la aplicación recargarse al instante

**Lo que te llevas:** La aplicación como interfaz declarada más un servidor que responde.

### 11. Reactividad: el grafo que mueve a Shiny

Fuentes, conductores y observadores: qué se recalcula, cuándo y por qué.

- Programación reactiva frente a imperativa
- El grafo reactivo: fuentes, conductores y puntos finales
- `reactive()`, `observe()` y `observeEvent()`
- Invalidación y recálculo perezoso
- Controlar el tiempo: `isolate()`, `bindEvent()`, `debounce()` y `throttle()`
- Valores reactivos propios: `reactiveVal()` y `reactiveValues()`
- Errores comunes: bucles reactivos y cálculos repetidos

**Laboratorios**

- El grafo reactivo animado: cambia una entrada y mira qué nodos se invalidan y recalculan
- Con y sin `reactive()`: cuántas veces se lee el archivo de viajes

**Lo que te llevas:** Declarar dependencias y dejar que el grafo decida qué recalcular.

### 12. Aplicaciones grandes: módulos, estado y rendimiento

Módulos, validación, archivos, descargas, caché y extensiones con JavaScript.

- Módulos de Shiny: espacios de nombres y comunicación entre módulos
- Interfaces dinámicas: `renderUI` y `insertUI`
- Validar entradas y mostrar errores con `req()` y `validate()`
- Subir archivos y ofrecer descargas
- Rendimiento: perfilar, `bindCache()` y tareas asíncronas
- Extender con JavaScript y CSS
- Estructurar el proyecto: golem, rhino o un paquete

**Laboratorios**

- Un módulo reutilizado tres veces en la misma página, con su espacio de nombres a la vista
- `bindCache()` en acción: el mismo cálculo con y sin caché, con el tiempo medido

**Lo que te llevas:** Módulos con espacios de nombres para aplicaciones que crecen sin enredarse.

### 13. Probar y publicar aplicaciones Shiny

Pruebas con shinytest2, y publicar en Shinylive, shinyapps.io, Posit Connect o un contenedor.

- Pruebas del servidor con `testServer()`
- Pruebas de punta a punta con shinytest2
- Shinylive: aplicaciones estáticas en GitHub Pages
- shinyapps.io y Posit Connect
- Shiny Server y Docker
- Usuarios, acceso y secretos
- Prompts para generar una aplicación Shiny de producción: módulos, pruebas, secretos fuera del código y despliegue

**Laboratorios**

- Elige dónde publicar: responde cinco preguntas y mira la opción recomendada y su costo
- Una prueba con `testServer()` que pasa de rojo a verde

**Lo que te llevas:** Una aplicación probada y publicada con la opción que pide su uso.

### 14. Proyecto integrador: el tablero de las bicicletas

Del archivo de viajes a un tablero Shiny publicado, con todo lo del curso.

- El pedido: un tablero para planificar estaciones
- Leer y preparar los datos con el tidyverse
- Gráficos con ggplot2 y un mapa con leaflet
- La aplicación con módulos y reactividad
- Pruebas y publicación con Shinylive

**Laboratorios**

- El tablero completo corriendo en la página, con el código de cada módulo para modificar

**Lo que te llevas:** Del análisis a la herramienta: el ciclo completo en R.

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

---

# Funciones, entornos y programación funcional

*Gabriela ya copió y pegó el mismo bloque de limpieza tres veces, y cada copia quedó un poco distinta. Este capítulo convierte ese bloque en una función, explica dónde busca R cada nombre que usas y enseña a aplicar una función a una lista completa sin escribir un bucle.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html.

## Definir funciones: argumentos, valores por defecto y `...`

El primer lunes de cada mes, Ernesto Salas le pide a Gabriela Rondón lo mismo: cuántos viajes válidos hubo, cuánto duró el viaje típico y cómo se repartieron entre abonados y ocasionales. Gabriela tiene el código de los capítulos anteriores: leer `viajes.csv`, quitar duplicados, sacar el taller E99, corregir el reloj de E17, normalizar el tipo de usuario, calcular la duración y descartar los re-anclajes y las bicis olvidadas. Son quince líneas. En abril las copió en otro guion para revisar solo los abonados; en mayo, en otro para las eléctricas. En junio Ignacio Peña le avisó que el reloj de E17 se había atrasado otra vez, y Gabriela tuvo que buscar y corregir las tres copias. Se le escapó una.

Ese es el momento de escribir una **función** (*function*): darle un nombre a un bloque de código para usarlo cuantas veces quieras, con datos distintos, y corregirlo en un solo lugar.

> **Imagínalo así.** Una función es una receta escrita en una tarjeta. La receta de la salsa dice qué ingredientes recibe (tomates, sal, y un «al gusto» para el ají), qué pasos seguir y qué entrega al final. No hace falta reescribir los pasos cada vez que cocinas: tomas la tarjeta, le das los ingredientes de hoy y obtienes la salsa. Si un día descubres que convenía menos sal, corriges la tarjeta y todas las salsas futuras salen bien.

En R una función se crea con la palabra `function` y se guarda con un nombre, como cualquier otro valor:

```
duracion_min <- function(inicio, fin, unidad = "mins") {
  d <- as.numeric(difftime(fin, inicio, units = unidad))
  d[d < 0] <- NA
  round(d, 1)
}
```

Entre paréntesis van los **argumentos** (*arguments*): los ingredientes. `unidad = "mins"` es un **valor por defecto** (*default value*): si quien llama no dice nada, vale `"mins"`. Entre llaves va el **cuerpo** (*body*). La función devuelve el valor de la **última expresión** evaluada, aquí `round(d, 1)`; no hace falta escribir `return()`, que se reserva para salir antes de tiempo («si no hay datos, devuelve `NA` y no sigas»).

*Diagrama: **Una función es un valor con tres partes.** Arriba, la definición de `duracion_min` con cada parte resaltada: el nombre (en azul) es solo una asignación; los argumentos con sus valores por omisión (verde) son lo que R guarda en `formals()`; el cuerpo (morado), en `body()`. A la derecha, la tercera parte, que no se ve en el código: `environment()`, el entorno donde nació la función. Abajo a la derecha, cómo R empareja los argumentos de una llamada: primero por nombre, después por posición y al final por omisión.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html#04-diagrama-1))

Tres cosas de las funciones de R sorprenden a quien viene de otros lenguajes. La primera: una función **no tiene nombre propio**. `duracion_min` es una variable que guarda una función, igual que `limite <- 30` guarda un número. Puedes guardarla en una lista, pasarla a otra función o no darle nombre nunca.

La segunda: los argumentos se pueden dar **por nombre o por posición**, y R los empareja en este orden: primero los nombres exactos, después los nombres abreviados (un `uni = "hours"` alcanzaría para `unidad`, aunque es mala costumbre) y al final, por posición, los que quedan. Por eso `duracion_min(fin = f, inicio = i)` y `duracion_min(i, f)` dan lo mismo. La convención de la comunidad: los datos van primero y sin nombre; las opciones, después y con nombre.

La tercera es el argumento `...` (se lee «punto punto punto», en inglés *dots*): recoge cualquier cantidad de argumentos extra y los pasa a otra función sin tocarlos. Es lo que permite que `mean(x, na.rm = TRUE)` acepte opciones que solo conoce `mean`:

```
mediana_por <- function(x, grupo, ...) {
  tapply(x, grupo, median, ...)
}
mediana_por(validos$duracion_min, validos$usuario, na.rm = TRUE)
```

`na.rm = TRUE` entra por `...` y llega intacto a `median`. Con `...` también se escriben funciones como `paste()` o `c()`, que aceptan tantos valores como les des.

Para validar los argumentos al entrar, R base trae dos ayudas. `match.arg()` acepta solo valores de una lista (`unidad = c("mins", "hours")` y luego `unidad <- match.arg(unidad)`: si alguien escribe `"minutos"`, falla con un mensaje claro). `stopifnot()` revisa condiciones: `stopifnot(inherits(inicio, "POSIXct"))` se detiene si `inicio` todavía es texto.

Con esto, el bloque de quince líneas de Gabriela se vuelve una función. La guarda en su propio archivo, `limpiar.R`, para que cualquier guion la cargue con `source("limpiar.R")`:

```
# limpiar.R: la regla de los viajes válidos de RiberaBici (capítulo 04)
limpiar_viajes <- function(v, desde = "2026-05-04", hasta = "2026-05-18") {
  v <- v[!duplicated(v), ]                     # filas repetidas
  v <- v[v$estacion_origen != "E99", ]         # movimientos del taller
  v <- v[!is.na(v$fin), ]                      # bicis sin devolver
  v$inicio <- as.POSIXct(v$inicio, tz = "UTC")
  v$fin <- as.POSIXct(v$fin, tz = "UTC")
  atrasado <- v$estacion_destino == "E17" & v$estacion_origen != "E17" &
    v$inicio >= as.POSIXct(desde, tz = "UTC") & v$inicio < as.POSIXct(hasta, tz = "UTC")
  v$fin[atrasado] <- v$fin[atrasado] + 3600    # el reloj de E17
  v$usuario <- tolower(trimws(v$usuario))
  v$duracion_min <- as.numeric(difftime(v$fin, v$inicio, units = "mins"))
  v <- v[v$duracion_min >= 1 & v$duracion_min <= 720, ]
  v$anio_nacimiento[v$anio_nacimiento %in% 1900] <- NA
  v
}
```

Las fechas del reloj atrasado son argumentos con valor por defecto: si Ignacio avisa de otro atraso, se llama a la función con otras fechas y no se toca el código. Las horas se leen en UTC porque la ciudad no cambia la hora en verano: así no hay que pelear con zonas horarias.

### Práctica (en la terminal): Convierte la limpieza en una función

Vas a guardar `limpiar_viajes()` en su propio archivo y a usarla desde un guion. Necesitas la carpeta `~/bicis` con `datos/viajes.csv`, que generaste en el capítulo 01, y RStudio o Positron con esa carpeta abierta.

1. Crea un archivo nuevo, pega la función `limpiar_viajes` de arriba y guárdalo como `limpiar.R` en `~/bicis`.
2. Crea otro archivo, `cap04.R`, con este código, y córrelo con `source("cap04.R", echo = TRUE)` o línea a línea con Ctrl+Enter:

```
source("limpiar.R")
viajes <- read.csv("datos/viajes.csv", na.strings = "")
validos <- limpiar_viajes(viajes)
nrow(viajes)
nrow(validos)
median(validos$duracion_min)
table(validos$usuario)
args(limpiar_viajes)
formals(limpiar_viajes)$desde
environment(limpiar_viajes)
sin_e17 <- limpiar_viajes(viajes, hasta = "2026-05-04")
nrow(sin_e17)
```

3. Escribe `limpiar_viajes` sin paréntesis en la consola y pulsa Enter.

**Qué observar:** de 72.283 filas quedan 70.796 viajes válidos, con mediana de 18,65 minutos: 50.588 de abonados y 20.208 de ocasionales (R imprime `18.65`, con punto). `formals` muestra los valores por defecto y `environment` dice `<environment: R_GlobalEnv>`: la función nació en el entorno global. En la última llamada, `hasta` igual a `desde` deja un período vacío y la corrección de E17 no se aplica: quedan 70.531, porque las 265 duraciones negativas caen en el filtro de «menos de un minuto». Una sola línea cambió el comportamiento sin tocar la función. Y escribir el nombre sin paréntesis muestra el código: en R, una función es un valor más que puedes mirar.

## Control de flujo: `if`, `for`, `while` y `switch`

Dentro de una función, a veces hay que decidir o repetir. R tiene las estructuras de siempre, con dos detalles propios.

`if (condición) { … } else { … }` decide según **un solo** valor lógico. Si le das un vector de largo mayor que uno, R se detiene con el error *the condition has length > 1* (desde R 4.2; antes solo avisaba y usaba el primer elemento, una fuente clásica de errores silenciosos). Para decidir **elemento por elemento** se usa la versión vectorizada, `ifelse(test, si, no)`, o `dplyr::if_else()`, que además revisa los tipos:

```
etiqueta <- ifelse(validos$duracion_min > 30, "larga", "corta")
if (nrow(validos) == 0) stop("no quedó ningún viaje válido")
```

`if` también devuelve un valor, así que se puede asignar: `unidad <- if (horas) "hours" else "mins"`.

`for (x in vector) { … }` recorre un vector o una lista. Para recorrer por posición, usa `seq_along(x)` y no `1:length(x)`: si `x` está vacío, `1:length(x)` es `1:0`, que vale `c(1, 0)`, y el bucle corre dos veces sobre nada. `while (condición) { … }` repite mientras la condición sea cierta; `repeat { … }` repite hasta un `break`, y `next` salta a la vuelta siguiente.

`switch(valor, opcion1 = …, opcion2 = …)` elige entre varias ramas por un texto, más limpio que una escalera de `if`:

```
descripcion <- function(usuario) {
  switch(usuario,
    abonado = "pase anual",
    ocasional = "pase por viaje o por día",
    personal = "taller y mantenimiento",
    stop("tipo de usuario desconocido: ", usuario))
}
descripcion("ocasional")
```

La última opción, sin nombre, es la que se usa si ninguna coincide.

¿Cuándo es el bucle la herramienta correcta? Cuando **cada paso depende del anterior**. Si Cecilia quiere saber cuántas bicis quedan en E06 después de cada salida y cada llegada de la mañana, el estado de las 8:05 depende del de las 8:04: no hay operación vectorizada que lo resuelva de una vez, y un `for` que recorre los eventos en orden es lo natural (en el capítulo 06 lo vas a escribir con un objeto que cambia). Lo mismo vale para una simulación o un proceso que espera hasta que algo ocurra.

Un consejo que vale por todo el capítulo: en R, antes de escribir un bucle, pregúntate si la operación ya es vectorizada (capítulo 02). `validos$duracion_min * 60` pasa todas las duraciones a segundos sin un `for`. Y si el bucle es inevitable, **reserva el espacio antes**: un vector que crece con `x <- c(x, nuevo)` se copia completo en cada vuelta. En la práctica de más abajo vas a medir la diferencia: con 20.000 elementos, el vector que crece tarda decenas de veces más que el reservado con `numeric(n)`.

## Entornos y alcance léxico

Dentro de `limpiar_viajes` aparecen nombres que no son argumentos: `duplicated`, `as.POSIXct`, `difftime`. Y en otros ejemplos aparecerán variables que la función usa sin que nadie se las pase. ¿Dónde las busca R?

La respuesta está en los **entornos** (*environments*). Un entorno es una bolsa de nombres, cada uno con su valor, más una referencia a otro entorno, su **padre** (*parent*). Cuando R necesita el valor de un nombre, lo busca en el entorno actual; si no está, sube al padre, y así hasta encontrarlo o llegar al **entorno vacío** (*empty environment*), donde se rinde con *object not found*.

> **Imagínalo así.** Piensa en una familia que vive en varias casas, cada una con un papel pegado en la puerta que dice dónde vive la abuela. Si necesitas una escalera, la buscas primero en tu casa; si no está, vas a la casa de la dirección del papel; si tampoco, sigues el papel de esa casa. Nunca buscas en la casa del vecino que te pidió el favor: solo sigues los papeles. El último papel dice «no hay más casas», y ahí aceptas que la escalera no existe.

Lo que escribes en la consola vive en el **entorno global** (*global environment*, `R_GlobalEnv`). Debajo de él está la **ruta de búsqueda** (*search path*): un entorno por cada paquete cargado, que `search()` lista en orden, desde `package:stats` hasta `package:base`. `library(purrr)` mete un entorno nuevo justo debajo del global. Por eso `mean` funciona sin que la definas: R baja hasta `package:base` y la encuentra. Y por eso, si creas un objeto llamado `mean` en el global, lo encontrará antes y lo **tapará**. El operador `::` evita la búsqueda: `stats::sd(x)` va directo al paquete.

Cada vez que llamas a una función, R crea un entorno nuevo, el **entorno de ejecución** (*execution environment*), donde viven los argumentos y las variables que la función crea. Al terminar se descarta: por eso las variables de una función no ensucian el global. La pregunta importante es quién es su padre. En R, el padre del entorno de ejecución es el entorno donde **se escribió** la función, no el de quien la llama. Eso se llama **alcance léxico** (*lexical scoping*): basta leer el código para saber dónde se buscará cada nombre.

*Diagrama: **Dónde busca R un nombre.** De arriba hacia abajo, la cadena de entornos durante la llamada `largo(42)`: su entorno de ejecución, el global (su padre, porque ahí se escribió la función), los paquetes de la ruta de búsqueda y, al final, el entorno vacío. A la derecha, tres búsquedas: `minutos` se encuentra en la ejecución, `limite` un nivel más arriba y `mean` hasta `package:base`. Abajo, `stats::sd()` salta la cadena.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html#04-diagrama-2))

El laboratorio te deja seguir llamadas paso a paso, con los entornos a la vista. El ejemplo 2 es el que conviene mirar con calma: una función que llama a otra y define una variable con el mismo nombre que una del global.

> **Laboratorio interactivo: Visualizador de entornos: sigue una llamada y mira dónde encuentra R cada variable**
>
> Elige un ejemplo y avanza paso a paso. A la izquierda se resalta la línea que se ejecuta; a la derecha aparecen los entornos que existen en ese momento (el de arriba es donde está R) y, cuando R busca un nombre, el recuadro se ilumina en cada entorno que revisa hasta encontrarlo. En el ejemplo 2, predice el resultado antes de llegar al último paso.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html#04-lab-1

Hay una forma de escribir en un entorno que no es el actual: la **superasignación** `<<-`. En vez de crear la variable en la ejecución, sube por los padres hasta encontrar una con ese nombre y la modifica ahí; si no encuentra ninguna, la crea en el global. Úsala solo en el caso del ejemplo 4 del laboratorio (una clausura que guarda su propio estado); cualquier otro uso es un efecto secundario difícil de rastrear.

> **En la práctica.** **El error que no daba error.** El primer guion de Gabriela tenía `limite <- 30` en el global y una función `largas(v)` que contaba los viajes con `duracion_min > limite`. Meses después copió la función a otro guion donde `limite` valía 45 por otro motivo, y los números cambiaron sin ningún aviso. La función dependía de una variable que no recibía. Desde entonces, Gabriela sigue una regla: todo lo que una función usa entra por sus argumentos (`largas <- function(v, limite = 30)`), salvo otras funciones y constantes que no cambian.

## Evaluación perezosa de los argumentos

R no evalúa los argumentos al llamar a la función, sino la primera vez que el cuerpo los usa. Esto se llama **evaluación perezosa** (*lazy evaluation*), y cada argumento todavía no evaluado es una **promesa** (*promise*): una nota con la expresión y el entorno donde calcularla.

> **Imagínalo así.** En una cafetería pides un café y un sándwich «si después tengo hambre». El mesero anota los dos, pero el sándwich solo se prepara si lo llamas. Si nunca lo pides, la cocina nunca se entera, aunque te hayas equivocado al nombrar el relleno. Una promesa de R es esa nota: la expresión espera anotada hasta que alguien la necesite.

Tres consecuencias prácticas:

```
f <- function(x, y) {
  x * 2
}
f(10, stop("esto nunca se evalúa"))    # 20: y no se usó

resumen <- function(x, n = length(x)) {
  x <- x[!is.na(x)]
  c(n = n, media = mean(x))
}
resumen(c(12, NA, 18))
```

La primera llamada devuelve 20 sin error, porque `y` nunca se usó. La segunda muestra que un valor por defecto puede depender de otros argumentos, porque se evalúa **dentro** de la función. Y tiene una trampa: `n` vale 2, no 3, porque `length(x)` se calculó recién cuando `c(n = n, …)` lo pidió, después de quitar el `NA`. Si quieres fijar un argumento al entrar, usa `force(n)` en la primera línea.

La evaluación perezosa parece un detalle, pero es la base de dos cosas grandes del curso. Como la función recibe la **expresión** antes de evaluarla, puede decidir dónde evaluarla: así `dplyr::filter(viajes, duracion_min > 30)` entiende que `duracion_min` es una columna (capítulo 05). Y el grafo reactivo de Shiny (capítulo 11) usa la misma idea: no se calcula nada hasta que alguien lo pide.

## Funciones como valores y clausuras

Si una función es un valor, se puede hacer con ella todo lo que se hace con un número: guardarla en una lista, pasarla como argumento o devolverla desde otra función. A ese estilo se le llama **programación funcional** (*functional programming*), y R lo heredó de Scheme.

Pasar una función como argumento ya lo hiciste: en `tapply(x, grupo, median)`, `median` va sin paréntesis porque se entrega la función, no su resultado. Una función que se escribe donde se usa, sin nombre, es una **función anónima** (*anonymous function*): `function(x) mean(x > 30)` o, desde R 4.1, su forma corta `\(x) mean(x > 30)`.

```
resumenes <- list(mediana = median, media = mean, p90 = \(x) quantile(x, 0.9))
sapply(resumenes, \(f) f(validos$duracion_min))
```

Una lista de tres funciones, aplicadas una por una al mismo vector. Con los datos completos sale mediana 18,65, media 20,58 y percentil 90 de 35,38 minutos.

Lo contrario también vale: una función puede **devolver** otra. Se le dice **fábrica de funciones** (*function factory*):

```
crear_filtro <- function(limite) {
  function(minutos) minutos > limite
}
largo45 <- crear_filtro(45)
largo45(c(30, 50))
```

`largo45` recuerda que `limite` vale 45 aunque `crear_filtro` ya terminó. ¿Cómo? La función de adentro nació en el entorno de ejecución de `crear_filtro`; ese entorno es su padre, y como `largo45` lo sigue necesitando, R no lo descarta. Una función más el entorno que recuerda es una **clausura** (*closure*). En R, técnicamente, todas las funciones que escribes son clausuras: por eso `typeof(mean)` dice `"closure"`. El ejemplo 3 del laboratorio de entornos muestra la clausura por dentro.

R base trae tres funciones clásicas de la programación funcional: `Filter(f, x)` se queda con los elementos donde `f` da `TRUE`, `Map(f, x, y)` aplica `f` a pares de elementos y `Reduce(f, x)` combina todos los elementos de a dos (`Reduce("+", 1:4)` es `((1 + 2) + 3) + 4`). Las verás poco, porque purrr tiene versiones más consistentes, pero el patrón aparece en todas partes.

## La familia `apply` y purrr: `map` en lugar de bucles

El pedido de Ernesto vuelve con una variante: «la mediana de duración, pero mes por mes». Con un bucle hay que crear el vector, recorrer los meses con un índice y llenar cada posición. La alternativa funcional dice lo mismo en una línea: **aplica esta función a cada elemento de esta lista**.

> **Imagínalo así.** Un sello de fechar. Pones la pila de facturas al lado, tomas el sello y lo aplicas a cada una: no cuentas las facturas, no llevas un índice, no anotas en qué número vas. Solo dices «a cada una, esto». `map` es el sello: tú das la pila (la lista) y lo que hay que hacer (la función).

R base tiene la familia `apply`. `lapply(x, f)` aplica `f` a cada elemento de `x` y devuelve una lista del mismo largo; `sapply` intenta simplificar el resultado a un vector o una matriz; `vapply` exige que declares el tipo de cada resultado; `apply` recorre filas o columnas de una matriz, y `tapply` aplica por grupos. El paquete **purrr**, parte del tidyverse, tiene la misma idea con nombres que dicen qué devuelven: `map()` devuelve siempre una lista; `map_dbl()`, `map_int()`, `map_chr()` y `map_lgl()`, un vector del tipo indicado o un error; `map2()` recorre dos listas a la vez, e `imap()` pasa también el nombre o la posición de cada elemento.

*Diagrama: **La misma función, una vez por elemento.** Arriba, una lista con las tablas de marzo, abril y mayo entra a `map` con la función `nrow`; sale una lista del mismo largo y con los mismos nombres, sin índices ni vectores que crecen. Abajo, qué devuelve cada variante: a la izquierda las de R base, a la derecha las de purrr.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html#04-diagrama-3))

¿Cuál usar? `sapply` es cómoda en la consola, pero su resultado depende de los datos: si la función devuelve un número, da un vector; si devuelve dos, una matriz; si la lista viene vacía, una lista vacía. Dentro de una función que otros van a usar, prefiere `vapply` o `map_dbl`, que fallan cuando la forma no es la esperada. El laboratorio muestra los tres estilos con el mismo cálculo, incluido el caso en que `sapply` sorprende.

> **Laboratorio interactivo: El mismo cálculo con un bucle, con `sapply` y con `purrr::map`**
>
> La mediana de duración por mes de la muestra de RiberaBici, escrita de seis formas. Antes de cargar R ves el resultado guardado; pulsa «Cargar R y purrr» para ejecutar en tu navegador, edita el código y compara. Fíjate en el ejemplo 5, donde `sapply` devuelve formas distintas, y en el 6, donde `map_dbl` detiene un error que `sapply` dejaría pasar.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html#04-lab-2

Como un data frame es una lista de columnas (capítulo 03), estas funciones también lo recorren columna por columna: `sapply(viajes, class)` dice el tipo de cada columna en una línea. Para recorrer una tabla por grupos, el patrón es partir con `split()` y aplicar: `split(validos, validos$usuario)` da una lista de dos tablas, y `map(…, \(d) median(d$duracion_min))` resume cada una. Para el caso inverso, juntar muchas tablas en una (por ejemplo, un archivo por mes), `map()` lee cada una y `purrr::list_rbind()` las apila. Y cuando la función se usa por lo que hace y no por lo que devuelve (escribir un archivo, imprimir), se usa `walk()` o `iwalk()`, que devuelven la entrada sin cambios.

### Práctica (en la terminal): Un archivo por mes, ida y vuelta

Vas a partir los viajes válidos por mes, resumirlos con `map`, escribir un CSV por mes con `iwalk` y volver a juntarlos con `map` y `list_rbind`. Al final, medirás cuánto cuesta un vector que crece. Necesitas `limpiar.R` de la práctica anterior. Instala purrr una sola vez, desde la consola de R:

```
install.packages("purrr")
```

1. Guarda este guion como `cap04-meses.R` en `~/bicis` y córrelo con `source("cap04-meses.R", echo = TRUE)`:

```
library(purrr)
source("limpiar.R")
validos <- limpiar_viajes(read.csv("datos/viajes.csv", na.strings = ""))
por_mes <- split(validos, format(validos$inicio, "%Y-%m"))
map_int(por_mes, nrow)
map_dbl(por_mes, \(d) median(d$duracion_min)) |> round(2)
dir.create("meses", showWarnings = FALSE)
iwalk(por_mes, \(d, mes) write.csv(d, file.path("meses", paste0(mes, ".csv")), row.names = FALSE))
archivos <- list.files("meses", full.names = TRUE)
archivos
juntos <- archivos |> map(read.csv) |> list_rbind()
nrow(juntos)
n <- 20000
system.time({ x <- c(); for (i in 1:n) x <- c(x, i^2) })
system.time({ x <- numeric(n); for (i in 1:n) x[i] <- i^2 })
system.time(x <- vapply(1:n, \(i) i^2, numeric(1)))
system.time(x <- (1:n)^2)
```

2. Abre la carpeta `meses` en el explorador de archivos y mira los seis CSV.

**Qué observar:** junio tiene 9.897 viajes, el mes más bajo (fue el más lluvioso), y agosto 13.232, el más alto; las medianas mensuales se mueven poco, entre 18,43 y 19,08 minutos. `iwalk` pasa a la función la tabla y su nombre (`"2026-03"`), que sirve para nombrar cada archivo. Al juntar los seis vuelven los 70.796 viajes. En los tiempos (columna `elapsed`, en segundos), el vector que crece es por lejos el más lento, el reservado y `vapply` quedan en décimas, y la operación vectorizada es casi instantánea. Los números exactos dependen de tu equipo; el orden, no.

## Errores, advertencias y depuración con `browser()`

Una función bien escrita avisa cuando algo anda mal. R tiene tres señales, llamadas **condiciones** (*conditions*), de menos a más grave: un **mensaje** (*message*) informa y el código sigue; una **advertencia** (*warning*) avisa de algo raro y el código sigue (`as.numeric("doce")` da `NA` con el aviso *NAs introduced by coercion*), y un **error** (*error*) detiene la función. Las tres se emiten con `message()`, `warning()` y `stop()`.

*Diagrama: **Tres señales y quién las atiende.** Arriba, de izquierda a derecha, `message`, `warning` y `stop`, con lo que pasa con el código después de cada una. Abajo a la izquierda, un error que nace en `duracion_min` sube por la pila de llamadas (`resumir_mes`, `informe`) hasta que alguien lo atrapa. A la derecha, los dos manejadores: `tryCatch` atrapa y devuelve otro valor; `withCallingHandlers` atiende y deja seguir. Si nadie lo atiende, el error llega a la consola.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/04-funciones-y-entornos.html#04-diagrama-4))

Un error no se queda donde nace: **sube por la pila de llamadas** (*call stack*) hasta que alguien lo atrapa. Para atraparlo está `tryCatch()`:

```
r <- tryCatch(resumir_estacion(validos, "E25"),
              error = function(e) { message("Atrapado: ", conditionMessage(e)); NA })
```

Si la expresión falla, `tryCatch` la abandona y devuelve lo que diga el manejador; su argumento `finally` corre siempre, falle o no (sirve para cerrar una conexión o borrar un archivo temporal). `withCallingHandlers()` es su pariente: atiende la condición y deja que el código continúe, útil para anotar las advertencias en un registro. Y purrr tiene dos atajos para cuando aplicas una función a muchos elementos y algunos pueden fallar: `possibly(f, otherwise = NA)` devuelve `NA` en vez del error, y `safely(f)` devuelve el resultado y el error por separado.

Cuando el error es tuyo y no sabes dónde está, R ofrece herramientas de **depuración** (*debugging*):

- `traceback()`, justo después del error, muestra la pila: qué función llamó a cuál hasta llegar a la que falló.
- `browser()`, escrito dentro de una función, la detiene en esa línea y te deja en una consola **dentro de su entorno de ejecución**: puedes mirar los argumentos y las variables, ejecutar líneas y avanzar con `n` (siguiente), `c` (continuar) o `Q` (salir).
- `debugonce(f)` hace lo mismo desde el principio de `f` en la próxima llamada, sin editar el código. RStudio y Positron permiten además poner un **punto de interrupción** (*breakpoint*) con un clic al lado del número de línea.

### Práctica (en la terminal): Un error, un manejador y una sesión con el depurador

Vas a provocar un error a propósito, atraparlo de tres formas y entrar a una función con el depurador. Necesitas `limpiar.R` y purrr de las prácticas anteriores.

1. Guarda este guion como `cap04-errores.R` y córrelo con `source("cap04-errores.R", echo = TRUE)`. La última línea falla a propósito:

```
library(purrr)
source("limpiar.R")
validos <- limpiar_viajes(read.csv("datos/viajes.csv", na.strings = ""))
resumir_estacion <- function(v, estacion) {
  d <- v[v$estacion_origen == estacion, ]
  if (nrow(d) == 0) stop("no hay viajes desde ", estacion)
  c(salidas = nrow(d), mediana = median(d$duracion_min))
}
resumir_estacion(validos, "E16")
r <- tryCatch(resumir_estacion(validos, "E25"),
              error = function(e) { message("Atrapado: ", conditionMessage(e)); NA })
r
map(c("E06", "E16", "E25"), possibly(\(e) resumir_estacion(validos, e), otherwise = NA))
withCallingHandlers(as.numeric(c("12", "doce")),
                    warning = function(w) { message("Anotado: ", conditionMessage(w)); invokeRestart("muffleWarning") })
resumir_estacion(validos, "E25")
```

2. Después del error, escribe en la consola `traceback()`.
3. Escribe `debugonce(resumir_estacion)` y luego `resumir_estacion(validos, "E06")`. Ya dentro, escribe `estacion`, pulsa `n` dos veces, escribe `nrow(d)` y termina con `c`.

**Qué observar:** E16 Puente Viejo, la estación más usada, tiene 3.841 salidas con mediana de 16,13 minutos. E25 no existe: `tryCatch` convierte el error en `NA` y un mensaje; `possibly` deja seguir la lista y pone `NA` solo en el tercer elemento; `withCallingHandlers` anota el aviso y devuelve `12 NA` sin la advertencia en rojo. La última línea sí se detiene con `Error in resumir_estacion(validos, "E25") : no hay viajes desde E25`. En el depurador, la consola cambia a `Browse[1]>`: estás dentro del entorno de ejecución de la llamada, donde `estacion` vale `"E06"` y, después de dos pasos, `d` tiene las 3.190 salidas de Ciudad Universitaria.

> **Un caso real.** **El estilo funcional que llegó a R base.** Durante años, la forma corta de escribir funciones anónimas y la tubería vivían en paquetes. En mayo de 2021, R 4.1.0 incorporó a R base las dos cosas: la sintaxis `\(x)` y la tubería `|>`. El equipo central de R, que cambia el lenguaje con mucha cautela para no romper código de décadas, consideró que el estilo de funciones pequeñas encadenadas ya era la forma dominante de escribir R. Puedes leerlo en las noticias de esa versión, en el sitio de CRAN.

## La idea clave

En R, una función es un valor como cualquier otro: se guarda con un nombre, se pasa a otras funciones y se devuelve desde ellas. Cada llamada crea un entorno de ejecución cuyo padre es el lugar donde la función se escribió (alcance léxico), y R busca cada nombre subiendo por esa cadena hasta el entorno vacío. Los argumentos se evalúan solo cuando se usan, lo que permite a dplyr y a Shiny leer el código antes de ejecutarlo. Con funciones pequeñas que reciben todo lo que usan, y con `map` para aplicarlas a listas completas, el código de Gabriela dejó de copiarse: se corrige en un solo lugar y se reutiliza.

## Pruébate

### Pruébate

- **¿Qué devuelve una función de R si no tiene `return()`?**
  Respuesta: El valor de la última expresión evaluada en su cuerpo. `return()` se usa para salir antes de llegar al final.
- **Si una función usa una variable que no es argumento ni se crea adentro, ¿dónde la busca R?**
  Respuesta: En el entorno donde se escribió la función (su entorno de encierro) y, si no está, en los padres de ese entorno: el global, los paquetes de la ruta de búsqueda y `package:base`. Nunca en el entorno de quien la llamó.
- **¿Por qué `f(10, stop("error"))` puede no dar error?**
  Respuesta: Por la evaluación perezosa: si `f` nunca usa su segundo argumento, la promesa no se evalúa y el `stop` no se ejecuta.
- **¿Qué es una clausura?**
  Respuesta: Una función junto con el entorno donde fue creada, que sigue existiendo mientras la función lo necesite. Permite que una función devuelta por una fábrica recuerde los valores de la llamada que la creó.
- **¿Por qué conviene `vapply` o `map_dbl` en lugar de `sapply` dentro de una función?**
  Respuesta: Porque declaran el tipo y la forma del resultado y fallan si no se cumplen; `sapply` devuelve un vector, una matriz o una lista según los datos, y el error aparece más tarde y en otro lugar.
- **¿Qué diferencia hay entre `tryCatch` y `withCallingHandlers`?**
  Respuesta: `tryCatch` atrapa la condición y abandona la expresión, devolviendo lo que diga el manejador; `withCallingHandlers` ejecuta el manejador y deja que la expresión siga.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los entornos de un paquete y su «espacio de nombres» (*namespace*), y por qué una función de dplyr sigue funcionando aunque tapes en el global una función que ella usa?
   Pista: busca «R namespace imports environment» en el libro Advanced R.
2. ¿Qué es la memoización y cómo se podría implementar en R con una clausura?
   Pista: busca el paquete `memoise`.
3. ¿Por qué R no optimiza la recursión de cola, y qué problema causa una función recursiva muy profunda?
   Pista: busca «R expression nesting limit» y `Recall`.
4. ¿Qué es el compilador de bytes (*byte compiler*) de R y desde qué versión compila las funciones automáticamente?
   Pista: busca el paquete `compiler` y «JIT».
5. ¿Qué hace `on.exit()` y en qué se diferencia del argumento `finally` de `tryCatch`?

## Para saber más

### Para saber más

- [Advanced R: Functions](https://adv-r.hadley.nz/functions.html) · argumentos, evaluación perezosa y ..., de Hadley Wickham, en inglés
- [Advanced R: Environments](https://adv-r.hadley.nz/environments.html) · entornos, ruta de búsqueda y clausuras, en inglés
- [R for Data Science: Iteration](https://r4ds.hadley.nz/iteration.html) · iterar con el tidyverse, en inglés
- [purrr](https://purrr.tidyverse.org/) · la documentación oficial de map y sus variantes, en inglés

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

---

# Gráficos dinámicos e htmlwidgets

*Cecilia no quiere un PNG: quiere pasar el ratón por una estación y saber cuántas bicis pierde cada mañana, acercar el mapa a Las Lomas y filtrar la tabla. Los htmlwidgets hacen eso sin servidor: R escribe una página con los datos y una biblioteca de JavaScript, y el navegador hace el resto. En este capítulo los widgets se fabrican de verdad con R en la página.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html.

## Qué es un htmlwidget: R que escribe JavaScript

Cecilia Mora, la coordinadora de la flota, vio los gráficos del capítulo 07 y le hizo a Gabriela tres preguntas seguidas: «¿Cuál es esa estación que gana once bicis? ¿Puedo ver solo junio? ¿Y si quiero las estaciones de Las Lomas en un mapa?». Con un PNG, cada pregunta es un gráfico nuevo. Lo que Cecilia quiere es poder preguntarle al gráfico directamente: pasar el ratón, acercar, filtrar.

Los navegadores llevan años haciendo eso con bibliotecas de **JavaScript**, el lenguaje que corre dentro de cada página web: plotly.js para gráficos, Leaflet para mapas, DataTables para tablas. El problema es que hay que escribir JavaScript, y Gabriela escribe R. Los **htmlwidgets** resuelven eso: son paquetes de R que, por dentro, escriben la página web por ti.

> **Imagínalo así.** Piensa en una caja de muebles para armar. La fábrica no te manda el mueble armado: te manda las piezas, los tornillos y el instructivo en la misma caja, y el armado lo haces tú en tu casa. Un htmlwidget es la caja: R prepara las piezas (los datos), mete el instructivo (la biblioteca de JavaScript) y el navegador arma el gráfico al abrir la página. Una vez armado, el mueble ya no necesita a la fábrica: el gráfico responde al ratón sin R.

Un htmlwidget es un objeto de R con tres partes. Una lista llamada `x` con los datos y las opciones del gráfico. Una lista de **dependencias** (*dependencies*): los archivos de JavaScript y CSS que necesita, que vienen copiados dentro del paquete de R. Y un ancho y un alto. Cuando lo imprimes en RStudio o Positron, o lo guardas con `htmlwidgets::saveWidget()`, el paquete htmlwidgets convierte `x` a **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto que cualquier navegador entiende, y escribe una página con un `<div>` vacío, el JSON y las bibliotecas.

*Diagrama: **El viaje de un htmlwidget.** A la izquierda, en R: un ggplot pasa por `ggplotly()` y se vuelve un objeto htmlwidget con sus datos (`x`), sus dependencias y su tamaño. Al imprimirlo o guardarlo, se convierte en el archivo HTML del centro: las bibliotecas de JavaScript, un `<div>` vacío y los datos en JSON. A la derecha, en el navegador: htmlwidgets.js encuentra el `<div>`, le pasa los datos al enlace del paquete (`renderValue`), y plotly.js dibuja. Desde ahí, pasar el ratón o acercar ocurre en JavaScript, sin R.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html#08-diagrama-1))

Esa última frase es la clave del capítulo. R participa solo hasta escribir el archivo. Después, el widget es una página web autónoma: se puede mandar por correo, insertar en un documento Quarto (capítulo 09) o publicar en GitHub Pages, y funciona sin R instalado y sin servidor. La contracara es que no puede volver a preguntarle nada a R: si Cecilia quiere recalcular con otro período, el widget no puede; para eso hace falta Shiny, desde el capítulo 10.

El paquete **htmlwidgets** es el marco común: define cómo se empaquetan las dependencias y cómo se pasa el JSON, y cada paquete de widgets (plotly, leaflet, DT, dygraphs y decenas más) agrega su **enlace** (*binding*): unas líneas de JavaScript que reciben el JSON y llaman a la biblioteca. Por eso todos se usan igual desde R y todos funcionan en los mismos lugares.

*Diagrama: **Los htmlwidgets del capítulo.** Cada fila es un paquete de R, la biblioteca de JavaScript que envuelve, para qué sirve y cómo se usa con los datos de RiberaBici. La última fila es la excepción: gganimate no es un htmlwidget, porque produce un GIF o un video con R, sin JavaScript.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html#08-diagrama-3))

Una nota sobre los laboratorios de este capítulo: los widgets que vas a ver **los hace R de verdad**, en tu navegador, con webR. El paquete de R escribe la página con su JSON y sus bibliotecas (las mismas que instalarías en tu equipo) y el laboratorio la muestra en un recuadro. Antes de cargar R ves una captura fija, sin interacción. La primera carga es lenta (plotly y sus dependencias pesan unos 20 MB más), y después cada ejecución tarda un par de segundos.

## plotly y `ggplotly()`: un ggplot que responde al ratón

**plotly** es una biblioteca de gráficos interactivos de código abierto, con versiones para JavaScript, Python y R. El paquete de R tiene dos puertas de entrada. La primera es `ggplotly()`: recibe un ggplot ya hecho y lo traduce, capa por capa, a plotly.js. Es la manera más rápida de volver interactivo lo que ya sabes hacer:

```
g <- ggplot(h, aes(hora, salidas, color = tipo_dia)) + geom_line() + geom_point()
ggplotly(g)
```

El resultado trae de regalo una etiqueta al pasar el ratón (*tooltip*) con los valores de cada estética, el zoom con un rectángulo, el doble clic para volver, una leyenda en la que un clic oculta una serie y una barra de herramientas para descargar un PNG. Si quieres decidir qué dice la etiqueta, asigna la estética `text` en el ggplot (ggplot2 la ignora y avisa) y pide `ggplotly(g, tooltip = "text")`.

La traducción no es perfecta: algunas geometrías y extensiones de ggplot2 no tienen equivalente en plotly.js y se pierden o se dibujan distinto, y los temas muy personalizados no siempre sobreviven. La segunda puerta, `plot_ly()`, habla directo con plotly.js: `plot_ly(e, x = ~salidas, y = ~nombre, color = ~barrio, type = "bar")`. La virgulilla (`~`) dice «esta columna de la tabla». Es menos conocida, pero da acceso a todo lo que plotly.js sabe hacer, como gráficos 3D, ejes enlazados o animaciones con un deslizador, y se configura con `layout()`.

> **Laboratorio interactivo: Un ggplot convertido a plotly: pasa el ratón, acerca y filtra**
>
> El perfil por hora de RiberaBici con `ggplotly()`. Carga R, pasa el ratón por los puntos, arrastra un rectángulo para acercar (doble clic vuelve) y haz clic en la leyenda para ocultar una serie. Abre «Lo que escribió R» para ver las bibliotecas que copió el paquete y el comienzo del JSON. En el selector hay otros widgets con el mismo mecanismo: plotly sin ggplot2, dygraphs, DT y reactable. Todos los hace R en tu navegador; edita el código y vuelve a ejecutar.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html#08-lab-1

### Práctica (en la terminal): Guarda dos widgets y mira por dentro lo que escribió R

Vas a guardar el perfil por hora (plotly) y el mapa de estaciones (leaflet) como archivos HTML, abrirlos sin R y buscar el JSON con las herramientas de desarrollador del navegador. Usa la tabla `v` que dejó `cap07.R` del capítulo 07 en tu sesión de R, en la carpeta `~/bicis`.

1. Instala los paquetes del capítulo, una sola vez, desde la consola de R:

```
install.packages(c("plotly", "leaflet", "DT", "reactable", "dygraphs", "crosstalk", "gganimate", "gifski"))
```

2. Guarda este guion como `~/bicis/cap08.R`:

```
# cap08.R · Tres htmlwidgets de RiberaBici en archivos HTML (capítulo 08)
# Usa la tabla v que dejó cap07.R: corre antes source("cap07.R")
library(ggplot2)
library(plotly)
library(leaflet)
library(htmlwidgets)
dir.create("widgets", showWarnings = FALSE)

# 1. El perfil por hora: un ggplot convertido a plotly
h <- aggregate(viaje_id ~ hora + tipo_dia, v, length)
names(h)[3] <- "viajes"
g <- ggplot(h, aes(hora, viajes, color = tipo_dia)) +
  geom_line() + geom_point() +
  labs(x = "Hora", y = "Viajes", color = NULL) + theme_minimal()
saveWidget(ggplotly(g), "widgets/perfil.html", selfcontained = FALSE, libdir = "lib")

# 2. El mapa de estaciones, con el neto de la mañana en color
est <- read.csv("datos/estaciones.csv")
lab <- v[v$tipo_dia == "laborable" & v$hora >= 6 & v$hora < 10, ]
n_lab <- length(unique(as.Date(lab$inicio)))
est$neto_manana <- round(as.numeric(
  table(factor(lab$estacion_destino, levels = est$estacion_id)) -
  table(factor(lab$estacion_origen,  levels = est$estacion_id))) / n_lab, 1)
pal <- colorNumeric("RdBu", domain = c(-11, 11))
m <- leaflet(est) |>
  addProviderTiles("Esri.WorldGrayCanvas") |>
  addCircleMarkers(~lon, ~lat, radius = 8, color = ~pal(neto_manana),
                   fillOpacity = 0.9, stroke = FALSE,
                   label = ~paste(estacion_id, nombre, neto_manana)) |>
  addLegend(pal = pal, values = ~neto_manana, title = "Neto mañana")
saveWidget(m, "widgets/mapa.html", selfcontained = FALSE, libdir = "lib")

# 3. Cuánto pesa cada parte
cat("Archivos HTML:\n"); print(file.size(list.files("widgets", "html$", full.names = TRUE)))
cat("Bibliotecas copiadas en widgets/lib:\n"); print(list.files("widgets/lib"))
```

3. Córrelo en la consola de R:

```
source("cap08.R")
```

4. Abre `widgets/perfil.html` con doble clic: se abre en tu navegador, sin R. Pasa el ratón y acerca. Haz lo mismo con `widgets/mapa.html` (el fondo necesita internet; los círculos, no).
5. En el navegador, pulsa F12 (en macOS, Cmd+Opción+I) para abrir las herramientas de desarrollador, ve a la pestaña «Elementos» (*Elements*) y busca `application/json`.

**Qué observar:** los dos HTML pesan poco (unos 4 KB el mapa y 7 KB el perfil) porque solo llevan el `<div>` y el JSON; lo pesado está en `widgets/lib`, donde R copió plotly.js, Leaflet, jQuery, htmlwidgets y crosstalk, una carpeta por biblioteca y versión. Dentro del `<script type="application/json">` ves tus datos convertidos a texto: las horas, los viajes, las coordenadas de las 24 estaciones. Si mandas el HTML sin la carpeta `lib`, no se dibuja nada. Con `selfcontained = TRUE` R mete todo en un solo archivo, pero para eso necesita Pandoc, que viene con RStudio y con Quarto.

## Mapas con leaflet

**Leaflet** es la biblioteca de mapas interactivos más usada en la web, y el paquete **leaflet** de R la envuelve con funciones que se encadenan con la tubería. Un mapa se arma como un ggplot, por capas, solo que con `|>` en vez de `+`: `leaflet(datos)` crea el mapa, `addTiles()` o `addProviderTiles()` agregan el fondo, `addCircleMarkers()` o `addMarkers()` agregan los puntos, `addPolygons()` las áreas y `addLegend()` la leyenda.

> **Imagínalo así.** Un mapa web es como un álbum de fotos aéreas cortadas en cuadritos. Nadie descarga la foto del planeta entero: según dónde mires y cuánto acerques, el navegador pide solo los cuadritos que necesita, y al acercar pide otros con más detalle. Encima de ese álbum, Leaflet pega tus propias calcomanías: los círculos de las estaciones.

Esos cuadritos se llaman **mosaicos** (*tiles*): imágenes de 256 × 256 píxeles que un servidor de mapas entrega según el nivel de zoom y la posición. `addTiles()` usa los de OpenStreetMap, el mapa colaborativo y abierto del mundo; `addProviderTiles("Esri.WorldGrayCanvas")` usa un fondo gris claro que no compite con los datos, y la lista `providers` del paquete trae decenas más. Cada proveedor tiene sus condiciones de uso y pide que se le dé crédito, que Leaflet pone en la esquina; algunos, además, piden una clave de API (a noviembre de 2026, los fondos de CARTO, por ejemplo, muestran «API KEY REQUIRED» sin ella). Un mapa puede no tener fondo: con solo los círculos se ven las posiciones relativas, sin pedir nada a internet.

Las estéticas de leaflet se escriben con fórmulas: `radius = ~sqrt(salidas) / 6` dice «el radio sale de la columna salidas». Para el color hay funciones que construyen una paleta a partir de los datos: `colorFactor()` para categorías, `colorNumeric()` para números con un degradado continuo, `colorBin()` y `colorQuantile()` para cortarlos en tramos. La misma paleta se le pasa después a `addLegend()`, así el color del mapa y el de la leyenda coinciden.

Las coordenadas de Ciudad Ribera son inventadas y caen en una llanura poco poblada: si usas un fondo con calles, el mapa muestra campo y pueblos que no tienen nada que ver con RiberaBici. Es un buen recordatorio de que el mapa base es solo contexto; lo que importa son las capas de datos.

> **Laboratorio interactivo: El mapa de estaciones de bicicletas con leaflet: cambia la capa y el color**
>
> Las 24 estaciones de RiberaBici en un mapa de leaflet hecho por R. Los botones reescriben el código: la capa base (sin fondo, gris claro de Esri, OpenStreetMap o las dos con un selector) y la variable del color (barrio, bicis netas de la mañana o salidas por anclaje y día). Carga R para ver el mapa vivo: pasa el ratón para el nombre, haz clic para el detalle y acerca Las Lomas. Puedes editar el código a mano.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html#08-lab-2

## Tablas interactivas con DT y reactable

Una tabla de 24 estaciones no cabe cómoda en un gráfico, y a veces lo que la persona quiere es justamente eso: la tabla, para ordenarla por la columna que le importa y buscar una estación por nombre. **DT** envuelve **DataTables**, una biblioteca de JavaScript para tablas: `datatable(e)` da una tabla paginada, con orden al hacer clic en la cabecera y una caja de búsqueda. Con `filter = "top"` agrega un filtro por columna (un rango para los números, una lista para el texto), y con `options = list(...)` se le pasa cualquier opción de DataTables, como `pageLength` o `scrollX`.

**reactable** hace lo mismo con otra biblioteca, React Table, y pone el acento en el formato: cada columna se define con `colDef()`, que acepta funciones de R para dar estilo celda por celda (rojo si el balance es negativo, una barra dentro de la celda), filas que se expanden con un detalle y grupos que se pliegan. La función de estilo se evalúa en R antes de enviar la tabla, así que el navegador recibe el color ya decidido.

Las dos tienen un límite: todos los datos viajan dentro de la página. Con unos miles de filas no hay problema; con los 70.796 viajes, la página pesaría varios megabytes y tardaría en abrir. Para tablas grandes se muestra un resumen, o se usa DT dentro de Shiny en **modo servidor**, que manda solo la página de filas que se está viendo.

## Series de tiempo con dygraphs

**dygraphs** está hecho para una sola cosa: series de tiempo largas, con muchas observaciones por fecha. Recibe un objeto **xts** (*eXtensible Time Series*), una tabla cuyas filas están indexadas por fecha, y dibuja una o varias líneas con un **selector de rango** (*range selector*) abajo: una miniatura de toda la serie con dos bordes que se arrastran para elegir el período. La etiqueta sigue al ratón y muestra todos los valores de esa fecha a la vez.

Las opciones se encadenan: `dySeries()` configura cada serie (su rótulo, si va al eje derecho con `axis = "y2"`, si se dibuja en escalones); `dyRangeSelector()` agrega el selector; `dyShading()` sombrea un período, como las vacaciones de julio; `dyEvent()` marca una fecha con una línea vertical, como la apertura de E24 el 1 de junio; `dyRoller()` agrega una media móvil que el lector ajusta. En la serie diaria de RiberaBici, el selector permite mirar solo junio, el mes más lluvioso, y ver cada valle de viajes sobre un escalón de lluvia.

## Animaciones con gganimate

A veces lo que se quiere mostrar es un cambio en el tiempo y no hay nadie que vaya a interactuar: una lámina en una presentación, un mensaje en una red social. **gganimate** agrega a ggplot2 una gramática de la animación: escribes un ggplot normal y le sumas una **transición** que dice cómo cambia de un cuadro a otro. `transition_time(hora)` hace un cuadro por hora e interpola entre ellos; `transition_states()` pasa entre estados con pausas; `transition_reveal()` va dibujando una línea a medida que avanza el tiempo. En el título, `{frame_time}` se reemplaza por el valor de cada cuadro.

gganimate no es un htmlwidget: no produce JavaScript. `animate()` dibuja cada cuadro con R y los junta en un GIF (con el paquete gifski) o en un video (con av o ffmpeg). El resultado se anima solo, pero no responde al ratón. Por eso conviene pensar antes: si el lector va a explorar, widget; si va a mirar pasar, animación.

### Práctica (en la terminal): El mapa de las salidas de cada hora, animado

Vas a animar con gganimate las salidas de los días laborables estación por estación, hora por hora: el mapa del sistema que se enciende a las 7 y a las 17. Usa la tabla `v` que dejó `cap07.R` en tu sesión de R. Necesitas gganimate y gifski (los instalaste en la práctica anterior). Tarda unos segundos: dibuja 36 cuadros.

1. Guarda este guion como `~/bicis/cap08-anim.R`:

```
# cap08-anim.R · Los viajes de cada hora, animados con gganimate (capítulo 08)
# Usa la tabla v que dejó cap07.R: corre antes source("cap07.R")
library(ggplot2)
library(gganimate)

est <- read.csv("datos/estaciones.csv")
lab <- v[v$tipo_dia == "laborable", ]
s <- aggregate(viaje_id ~ estacion_origen + hora, lab, length)
names(s) <- c("estacion_id", "hora", "salidas")
s <- merge(s, est[, c("estacion_id", "lon", "lat", "barrio")])

a <- ggplot(s, aes(lon, lat, size = salidas, color = barrio)) +
  geom_point(alpha = 0.8) +
  scale_size_area(max_size = 14) +
  coord_quickmap() +
  labs(title = "Salidas en días laborables, hora: {frame_time}:00",
       x = NULL, y = NULL, size = "Salidas", color = "Barrio") +
  theme_minimal() +
  transition_time(hora)
anim_save("cap08-horas.gif", animate(a, nframes = 36, fps = 4, width = 640, height = 480))
```

2. Córrelo en la consola de R y abre `cap08-horas.gif` con cualquier visor de imágenes o con el navegador:

```
source("cap08-anim.R")
```

**Qué observar:** el título cuenta las horas; algunas salen con decimales («6.4:00»), porque `transition_time` interpola entre horas para que el movimiento sea suave (con `transition_states(hora)` saltaría de una hora a la siguiente). A las 7 se encienden los círculos de Las Lomas y de Ribera, de donde sale la gente por la mañana; a las 17 crecen los del Centro y la Universidad, de donde vuelven. Entre medio, casi todo se apaga. Es el mismo patrón de los dos picos, contado como movimiento. El GIF se puede pegar en una presentación, pero nadie puede pasar el ratón por un círculo para saber su nombre.

## Gráficos enlazados sin servidor con crosstalk

El último pedido de Cecilia es el más interesante: quiere marcar en un gráfico las estaciones que pierden bicis y verlas en el mapa. Eso es **enlazar** (*linked brushing*): una selección en un widget se refleja en otro. Lo natural sería pensar en un servidor que reciba la selección y redibuje el mapa, pero **crosstalk** lo hace sin servidor, dentro de la página.

> **Imagínalo así.** Imagina dos personas mirando la misma lista de invitados impresa, cada una desde su escritorio. Si una marca con resaltador «Mesa 4: López, Pérez, Rivas», la otra no necesita llamar a nadie para saber de quiénes se trata: basta con que le griten los apellidos. crosstalk es ese grito. Los dos widgets tienen la misma tabla, y lo único que se pasan son las claves de las filas elegidas.

La pieza central es `SharedData$new(e, key = ~estacion_id)`: envuelve la tabla y le da una **clave** (*key*) por fila. Si le pasas ese objeto, en lugar de la tabla, a varios widgets compatibles (plotly, leaflet y DT, entre otros), todos quedan conectados. Cuando el lector selecciona puntos en plotly, crosstalk.js transmite en la página «seleccionadas: E10, E11, E12, E13», y el mapa y la tabla resaltan esas claves. Los filtros (`filter_checkbox()`, `filter_slider()`, `filter_select()`) funcionan igual: ocultan filas en todos los widgets a la vez. `bscols()` los acomoda en columnas.

*Diagrama: **crosstalk y Shiny, lado a lado.** A la izquierda, crosstalk: todo vive en una página, en el navegador. Las 24 estaciones están en un `SharedData` con su clave; la dispersión de plotly y el mapa de leaflet la comparten, y crosstalk.js les transmite qué claves eligió el lector. A la derecha, Shiny: cada cambio en una entrada viaja por un canal permanente (*WebSocket*) a un proceso de R en un servidor, que recalcula y devuelve la salida. crosstalk no necesita servidor, pero solo filtra filas que ya están en la página; Shiny puede calcular cualquier cosa, pero necesita R vivo.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html#08-diagrama-2))

crosstalk tiene límites claros, y conviene decirlos antes de prometer un tablero. Solo selecciona y filtra filas que ya están en la página: no agrega, no recalcula promedios para la selección, no ajusta modelos. Todos los datos viajan en el HTML, así que sirve para cientos o unos pocos miles de filas. Y no todos los widgets lo entienden. Cuando el pedido pasa de «marcar y ver» a «calcular con lo que marqué», se necesita Shiny.

> **Laboratorio interactivo: Dos gráficos enlazados con crosstalk: selecciona en uno y mira el otro**
>
> Una dispersión de plotly (altitud contra bicis netas por mañana) y un mapa de leaflet que comparten las 24 estaciones con crosstalk. Carga R, arrastra un rectángulo en la dispersión alrededor de los puntos de arriba a la derecha y mira qué estaciones se resaltan en el mapa. En el segundo ejemplo, los filtros de barrio y capacidad mueven el mapa y una tabla de DT a la vez. Nada de esto vuelve a R: después de dibujar, todo pasa en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/08-graficos-dinamicos.html#08-lab-3

> **Un caso real.** **Los gráficos interactivos del periodismo de datos.** Los grandes diarios publican desde hace más de una década gráficos interactivos en sus artículos: mapas electorales que se acercan barrio por barrio, tablas que se ordenan, series que el lector recorre con el ratón. Muchos se hacen exactamente como en este capítulo: los datos se preparan con R o Python, se generan como una página estática con sus bibliotecas de JavaScript y se publican sin servidor de cálculo, porque una página estática aguanta millones de visitas en un día de elecciones y un servidor de R no. La regla que usan esos equipos sirve para cualquier tablero: lo que se puede calcular de antemano se calcula antes y se publica como página; el servidor se reserva para lo que de verdad depende de lo que pide el lector.

> **En la práctica.** **El HTML de los lunes.** Gabriela no le mandó a Cecilia un tablero: le mandó un archivo. Cada lunes, un guion de R prepara el resumen de la semana, arma con crosstalk el mapa, la dispersión y la tabla de estaciones, y lo guarda con `saveWidget(selfcontained = TRUE)` como `estaciones-semana.html`, de unos 4 MB. Cecilia lo abre en el celular desde el camión de rebalanceo, sin conexión a la red interna y sin R. Cuando Cecilia pidió «ver el balance de las últimas cuatro semanas, no de toda la temporada», Gabriela supo que el HTML ya no alcanzaba: eso es recalcular, y quedó anotado para el tablero Shiny.

## La idea clave

Un htmlwidget es R que escribe JavaScript: el paquete convierte los datos a JSON, los mete en una página junto con una biblioteca de JavaScript (plotly.js, Leaflet, DataTables, dygraphs) y el navegador arma el gráfico. Desde ahí, pasar el ratón, acercar, ordenar o filtrar ocurre en el cliente, sin R y sin servidor, y la página se puede mandar o publicar como cualquier archivo. crosstalk enlaza varios widgets por una clave común para que una selección en uno se vea en los demás. El límite es el mismo para todos: el widget solo conoce los datos que viajaron en la página. Cuando hay que recalcular, hace falta Shiny.

## Pruébate

### Pruébate

- **¿Qué tres partes tiene un objeto htmlwidget en R?**
  Respuesta: Los datos y opciones (`x`, una lista que se convierte a JSON), las dependencias (las bibliotecas de JavaScript y CSS que vienen con el paquete) y el tamaño (ancho y alto).
- **Mandas por correo `perfil.html`, guardado con `selfcontained = FALSE`, y tu jefe ve una página en blanco. ¿Qué pasó?**
  Respuesta: Le faltó la carpeta `lib` con las bibliotecas de JavaScript: el HTML solo tiene el `<div>` y el JSON. Hay que mandar la carpeta o guardar con `selfcontained = TRUE`, que mete todo en un archivo (necesita Pandoc).
- **¿Para qué sirve la estética `text` en un ggplot que vas a pasar por `ggplotly()`?**
  Respuesta: Para decidir qué dice la etiqueta al pasar el ratón: ggplot2 la ignora, pero `ggplotly(g, tooltip = "text")` la usa.
- **¿Qué hace `colorNumeric("RdBu", domain = c(-11, 11))` en un mapa de leaflet?**
  Respuesta: Crea una función de paleta que convierte números entre −11 y 11 en colores de rojo a azul, con el blanco en el cero. Se usa en `color = ~pal(neto_manana)` y en `addLegend()` para que el mapa y la leyenda coincidan.
- **¿Por qué crosstalk no sirve para mostrar el promedio de viajes de las estaciones que seleccionó el lector?**
  Respuesta: Porque solo selecciona y filtra filas que ya están en la página; no recalcula nada. Para un cálculo con la selección hace falta un servidor, como Shiny.
- **¿En qué se diferencia gganimate de los htmlwidgets?**
  Respuesta: gganimate dibuja cada cuadro con R y produce un GIF o un video que se anima solo; no hay JavaScript ni interacción con el ratón.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el DOM de una página web y cómo encuentra htmlwidgets.js los `<div>` que tiene que llenar?
   Pista: busca «Document Object Model querySelectorAll».
2. ¿Cómo se escribe un htmlwidget propio para una biblioteca de JavaScript que todavía no tiene paquete de R?
   Pista: busca la viñeta «Introduction to HTML Widgets» y `scaffoldWidget()`.
3. ¿Qué son las proyecciones cartográficas y por qué los mapas web usan casi todos Web Mercator (EPSG:3857)?
   Pista: busca «Web Mercator EPSG 3857 distorsión».
4. ¿Qué licencias y condiciones de uso tienen los mosaicos de OpenStreetMap y qué es su política de uso de mosaicos?
   Pista: busca «OpenStreetMap tile usage policy».
5. ¿Qué es WebGL y por qué plotly lo usa (con `toWebGL()`) cuando un gráfico tiene cientos de miles de puntos?

## Para saber más

### Para saber más

- [htmlwidgets for R](https://www.htmlwidgets.org/) · el marco común, la galería y cómo crear widgets, en inglés
- [Interactive web-based data visualization with R, plotly, and shiny](https://plotly-r.com/) · el libro abierto de Carson Sievert, autor de plotly para R, en inglés
- [Leaflet for R](https://rstudio.github.io/leaflet/) · la documentación del paquete leaflet, con mapas, capas y paletas, en inglés
- [crosstalk](https://rstudio.github.io/crosstalk/) · cómo enlazar widgets sin servidor y qué widgets son compatibles, en inglés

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

---

# Reactividad: el grafo que mueve a Shiny

*La aplicación de Gabriela filtra los viajes tres veces cada vez que Ernesto toca un control, y nadie se lo pidió. Este capítulo abre el motor de Shiny: el grafo de fuentes, conductores y puntos finales, cómo se invalida y se recalcula, cómo controlar cuándo pasa y los dos errores que más cuestan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/11-reactividad.html.

## Programación reactiva frente a imperativa

La aplicación del capítulo 10 funciona, pero Ignacio Peña, de sistemas, la abrió con los datos completos y notó algo: cada vez que movía el deslizador de la hora, la consola de R se quedaba ocupada un instante más de lo esperado. Agregó un `message()` dentro de la función `elegidos()` y lo vio: **tres** mensajes por cada movimiento. Las tres salidas llaman a `elegidos()`, y cada llamada vuelve a filtrar la tabla entera. Para entender por qué, y cómo evitarlo, hay que entender cómo piensa Shiny.

Casi todo el código que escribiste hasta ahora es **imperativo** (*imperative*): una lista de órdenes que R ejecuta en secuencia, de arriba abajo, una vez. Si en la línea 1 dices `hora <- 7` y en la línea 3 calculas un total con esa hora, cambiar después `hora <- 9` no cambia el total: queda viejo hasta que tú vuelvas a correr la línea 3. Tú eres quien lleva la cuenta de qué depende de qué.

> **Imagínalo así.** Una hoja de cálculo funciona al revés. En la celda B1 escribes una fórmula que usa A1, y desde ese momento la hoja recuerda la relación. Cambias A1 y B1 se actualiza sola; nadie le dice «recalcula». Y si C1 depende de B1, también se actualiza, en el orden correcto. No escribes **cuándo** calcular, sino **de qué depende** cada valor. La hoja hace el resto.

Eso es la **programación reactiva** (*reactive programming*): declaras relaciones entre valores, y un sistema las mantiene al día cuando algo cambia. Shiny es una hoja de cálculo para R. `input$hora` es la celda A1 que escribe la persona; `output$grafico` es la celda B1 con una fórmula que lee `input$hora`; y Shiny es el motor que recalcula.

*Diagrama: **Imperativa frente a reactiva.** A la izquierda, un guion de cinco líneas: en la línea 4 cambia la hora, pero en la 5 el total sigue calculado con la hora vieja, sin ningún error. A la derecha, una hoja de cálculo: A1 tiene la hora (morado) y B1 una fórmula que la usa (rosa); la flecha naranja muestra que cambiar A1 avisa a B1, que se recalcula sola.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/11-reactividad.html#11-diagrama-1))

Hay una diferencia importante con la hoja de cálculo: en Shiny **no declaras las dependencias a mano**. Shiny las descubre mientras corre tu código. Cuando `renderPlot()` se ejecuta y en el camino lee `input$hora`, Shiny anota «este gráfico depende de la hora». Si el código lee algo solo dentro de un `if` que esa vez no se cumplió, esa dependencia no se anota. Las dependencias son las que se usaron **en la última ejecución**, y se vuelven a descubrir cada vez.

## El grafo reactivo: fuentes, conductores y puntos finales

Las relaciones que Shiny descubre forman un **grafo** (*graph*): nodos unidos por flechas que van de lo que se lee a quien lo lee. En el grafo de Shiny hay tres tipos de nodo, y saber de cuál es cada pieza de tu código explica casi todo su comportamiento.

- **Fuentes** (*reactive sources*): valores que cambian desde afuera. Las entradas (`input$…`) son las más comunes; también los valores reactivos propios (`reactiveVal()`, más abajo) y los relojes (`invalidateLater()`). No dependen de nada dentro del grafo.
- **Conductores** (*reactive conductors*): valores intermedios que dependen de algo y de los que algo depende. Se crean con `reactive()`. Son el lugar para cualquier cálculo que comparten varias salidas: leer un archivo, filtrar, agregar, ajustar un modelo.
- **Puntos finales** (*reactive endpoints*): lo que hace algo visible fuera del grafo. Las salidas (`output$… <- render…()`) y los observadores (`observe()`). Nadie depende de ellos.

*Diagrama: **El grafo reactivo de la aplicación de viajes.** A la izquierda, cuatro fuentes (morado): el mes, la estación, la hora y el número de barras. Al centro, dos conductores (azul, con forma de cápsula): `datos()`, que lee el archivo del mes, y `filtrados()`, que filtra por estación y hora. A la derecha, tres puntos finales (rosa): el resumen del mes, el gráfico y la tabla. Sigue las flechas desde una fuente hacia la derecha: todo lo que alcanzas es lo que tendrá que recalcularse si esa fuente cambia; lo que no alcanzas queda intacto.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/11-reactividad.html#11-diagrama-2))

Con el grafo dibujado, la pregunta «¿qué se recalcula si cambia la estación?» se responde con el dedo: desde `input$estacion` se llega a `filtrados()` y de ahí al gráfico y a la tabla. `datos()` no está en el camino: el archivo **no** se vuelve a leer. El resumen del mes tampoco se toca. Y si cambia el número de barras, solo se redibuja el gráfico, con los datos filtrados que ya estaban guardados.

Ese es el problema de la aplicación del capítulo 10: `elegidos()` era una función común, no un conductor. Para Shiny no existía como nodo: cada salida leía directamente las entradas y hacía todo el trabajo por su cuenta. El grafo tenía las fuentes unidas directamente a cada punto final, sin nada en el medio que guardara el resultado.

## `reactive()`, `observe()` y `observeEvent()`

Convertir `elegidos()` en un conductor es cambiar una palabra:

```
elegidos <- reactive({
  v <- viajes[viajes$hora >= input$horas[1] & viajes$hora <= input$horas[2], ]
  if (input$barrio != "Todos") v <- v[v$barrio == input$barrio, ]
  v
})

output$n_viajes <- renderText(nrow(elegidos()))
output$por_hora <- renderPlot(barplot(table(elegidos()$hora)))
```

Se usa igual que antes, llamándolo con paréntesis: `elegidos()`. La diferencia está en lo que pasa por dentro. Una **expresión reactiva** (*reactive expression*) guarda su último resultado, como una memoria de una sola casilla, y sabe de qué entradas depende. La primera salida que la pide la calcula y la guarda; las demás reciben el valor guardado sin recalcular. Solo cuando cambia una de sus entradas se marca como vencida, y la próxima vez que alguien la pida se calcula de nuevo. Un solo filtrado por cambio, no uno por salida.

> **Imagínalo así.** Una expresión reactiva es como el pizarrón del menú del día en un restaurante. El cocinero lo escribe una vez en la mañana, y cada mesero que pasa lo lee; nadie vuelve a preguntarle a la cocina. Si el pescado se acaba, alguien tacha el pizarrón (lo **invalida**), y la próxima vez que un mesero lo necesite, se escribe de nuevo con lo que hay. Mientras nadie lo tache, se lee lo que está escrito.

Las expresiones reactivas son para **calcular valores**. Para **hacer cosas** (escribir un archivo, mostrar un aviso, cambiar otro control, registrar algo en una bitácora) están los observadores:

- **`observe({ … })`** corre su bloque al arrancar y cada vez que cambia algo de lo que leyó. No devuelve nada que otro pueda usar: existe por sus efectos. Es un punto final, como una salida invisible.
- **`observeEvent(input$guardar, { … })`** separa el disparador del trabajo: corre el bloque **solo** cuando cambia `input$guardar`, y todo lo que se lea adentro se lee sin crear dependencias. Es la forma natural de responder a un botón.

```
observeEvent(input$guardar, {
  write.csv(elegidos(), "seleccion.csv", row.names = FALSE)
  showNotification("Selección guardada")
})
```

La regla para elegir es corta: **si quieres un valor, `reactive()`; si quieres un efecto, un observador.** Usar `observe()` para calcular un valor y guardarlo en una variable funciona a medias y es el origen de muchos errores (más abajo). Y una diferencia de temperamento: las expresiones reactivas son **perezosas** (*lazy*), solo se calculan si alguien las pide; los observadores y las salidas son **ansiosos** (*eager*), corren apenas pueden.

*Diagrama: **Las funciones reactivas, lado a lado.** Una fila por función, con su papel en el grafo por color (fuente morada, conductor azul, punto final rosa): si devuelve un valor que otro pueda usar, cuándo corre y para qué sirve. Léela por columnas: las dos filas azules son las únicas perezosas y las únicas que devuelven un valor calculado; las rosas existen por lo que hacen.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/11-reactividad.html#11-diagrama-4))

> **Laboratorio interactivo: Con y sin `reactive()`: cuántas veces se lee el archivo de viajes**
>
> Una aplicación con dos mitades que muestran lo mismo: viajes, mediana e histograma del barrio elegido. La de la izquierda llama a una función común desde cada salida; la de la derecha usa dos `reactive()`: uno que lee el archivo y otro que filtra. Cada mitad cuenta cuántas veces se leyó `viajes.csv`. Cambia el barrio y mueve las barras, y mira qué contador sube.
>
> Shinylive es un servicio gratuito de Posit que corre la aplicación en tu navegador con webR; no hay servidor. La app lee la muestra de 496 viajes (`viajes.csv`) y `estaciones.csv`, que viajan junto con el código.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/11-reactividad.html#11-lab-2

### Práctica (en la terminal): Cuenta los recálculos con `message()`

Vas a medir con tus propios ojos cuántas veces se filtra la tabla en la aplicación del capítulo 10, y a ver cómo `reactive()` lo reduce a una. Necesitas `~/bicis/app-viajes` de la práctica del capítulo 10.

1. Abre `~/bicis/app-viajes/app.R` y agrega una línea al principio de la función `elegidos()`, para que deje un rastro en la consola cada vez que corre:

```
  elegidos <- function() {
    message("filtrando viajes: ", format(Sys.time(), "%H:%M:%OS2"))
    dia <- as.Date(viajes$inicio)
```

2. Corre la aplicación (`shiny::runApp("~/bicis/app-viajes")`), espera a que cargue y mueve una vez el deslizador de la hora. Cuenta los mensajes nuevos en la consola.
3. Detén la aplicación. Cambia `elegidos <- function() {` por `elegidos <- reactive({` y la llave que cierra esa función, `}`, por `})`. Nada más: las salidas ya la llaman como `elegidos()`.
4. Córrela otra vez y repite el mismo movimiento del deslizador.
5. Ahora cambia solo el barrio a «Las Lomas», y después vuelve a «Todos».

**Qué observar:** con la función común, cada movimiento deja **tres** mensajes con la misma hora: una por cada salida (la caja de viajes, la mediana y el gráfico). Con `reactive()`, deja **uno**, y las tres salidas se actualizan igual. Los milisegundos del mensaje muestran cuánto tarda un filtrado de 70.796 filas en tu equipo; multiplícalo por las salidas que tendrá el tablero del capítulo 14 y verás por qué importa.

## Invalidación y recálculo perezoso

¿Cómo sabe una expresión reactiva que su valor está vencido? Shiny no compara valores viejos y nuevos. Usa un mecanismo más simple, la **invalidación** (*invalidation*): cuando una fuente cambia, avisa a todos los que la leyeron en su última ejecución «lo que sabes ya no vale», y cada uno de ellos pasa el aviso a quienes lo leyeron a él. El aviso corre hacia adelante por las flechas del grafo, como una ola, hasta llegar a los puntos finales.

Lo importante es lo que **no** viaja con el aviso: ningún valor se calcula en esa fase. Los nodos solo quedan marcados como invalidados. Recién cuando la ola termina, Shiny entra en la segunda fase, el **vaciado** (*flush*): ejecuta los puntos finales invalidados, uno por uno. Cada salida, al correr su código, pide los valores que necesita; si un conductor está invalidado, se recalcula en ese momento y guarda el resultado; si está vigente, entrega lo que tenía. Los valores se **tiran** desde el final (*pull*), mientras que los avisos se **empujaron** desde el principio (*push*).

*Diagrama: **El ciclo de invalidación en cinco cuadros.** Una cadena de tres nodos (la hora, un conductor que filtra y el gráfico) en cinco momentos: en reposo todo está vigente; llega un valor nuevo de la hora; el aviso corre hacia adelante y deja invalidados (punteados) al conductor y al gráfico; el gráfico, que es punto final, se ejecuta; al ejecutarse pide el conductor, que se recalcula y guarda su valor. Al final todo vuelve al reposo, listo para el próximo cambio.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/11-reactividad.html#11-diagrama-3))

Esta forma de trabajar tiene tres consecuencias prácticas:

- **Cada cálculo corre a lo sumo una vez por ciclo.** Aunque varias salidas pidan el mismo conductor, se recalcula con la primera y las otras reciben el valor guardado.
- **Lo que nadie pide, no se calcula.** Un conductor que ninguna salida visible necesita puede quedar invalidado para siempre sin gastar un segundo. Por la misma razón, si una salida está en una pestaña oculta, Shiny la deja invalidada y la calcula recién cuando alguien abre la pestaña.
- **El orden lo decide el grafo, no tu archivo.** Puedes definir `output$grafico` antes o después de `filtrados <- reactive(…)`: Shiny calcula cada cosa cuando se necesita.

> **Laboratorio interactivo: El grafo reactivo animado: cambia una entrada y mira qué nodos se invalidan y recalculan**
>
> El grafo de la aplicación de viajes con sus cuatro entradas, dos conductores y tres salidas. Cambia el mes, la estación, la hora o las barras y mira la fase de invalidación (los nodos quedan punteados) y la de recálculo (los nodos que se ejecutan se encienden). Los contadores dicen cuántas veces se leyó el archivo, se filtró y se dibujó el gráfico, y cuántos cálculos se evitaron gracias al valor guardado. Activa «Paso a paso» para seguir cada aviso, oculta la tabla para ver el recálculo perezoso y marca `isolate()` para cortar una flecha.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/11-reactividad.html#11-lab-1

## Controlar el tiempo: `isolate()`, `bindEvent()`, `debounce()` y `throttle()`

A veces recalcular apenas cambia algo no es lo que quieres. Ernesto arrastra despacio el deslizador de la hora y cada paso redibuja un gráfico de un segundo. O el cálculo es un modelo que tarda diez segundos y debería correr solo cuando él pulse «Calcular». O hay una caja de búsqueda y cada letra que escribe dispara una consulta. Shiny tiene cuatro herramientas para decidir **cuándo** se recalcula, sin cambiar **qué** se calcula.

> **Imagínalo así.** Piensa en un ascensor. Sin control, partiría con la primera persona que entra y volvería por cada una que llega. `isolate()` es mirar quién está en el pasillo sin llamar el ascensor. `bindEvent()` es que solo parta cuando alguien aprieta el botón del piso. `debounce()` es esperar a que nadie más entre durante unos segundos antes de cerrar las puertas. Y `throttle()` es salir cada cierto tiempo fijo, aunque siga llegando gente.

- **`isolate(input$barras)`** lee un valor **sin crear dependencia**. El gráfico usa el número de barras actual cada vez que se dibuja por otra razón, pero mover las barras por sí solo no lo redibuja. Sirve para valores que deben leerse pero no deben disparar nada.
- **`bindEvent(reactive(...), input$calcular)`** (o con la tubería, `reactive(...) |> bindEvent(input$calcular)`) hace que una expresión, una salida o un observador dependa **solo** del evento que indicas. Todo lo demás que se lea adentro se lee aislado. Es el patrón del botón «Calcular» o «Actualizar»; existe desde Shiny 1.6 (2021) y es la alternativa recomendada al más antiguo `eventReactive()`.
- **`debounce(r, 500)`** retiene la invalidación de `r`: cada vez que `r` cambia, reinicia un temporizador de 500 milisegundos, y solo deja pasar el aviso cuando ese tiempo transcurre sin cambios. Si alguien escribe «puente» letra por letra, la búsqueda corre una vez, con la palabra completa.
- **`throttle(r, 500)`** deja pasar el primer cambio enseguida y, mientras sigan llegando, como mucho uno cada 500 milisegundos. Conviene cuando quieres ver resultados intermedios mientras algo se mueve, por ejemplo al arrastrar sobre un gráfico, pero sin saturar el servidor.

```
buscar <- reactive(input$buscar) |> debounce(500)

modelo <- reactive({
  lm(duracion_min ~ hora + usuario, data = elegidos())
}) |> bindEvent(input$calcular)
```

> **Laboratorio interactivo: `debounce()` y `throttle()` en una línea de tiempo**
>
> Escribe en la caja como si buscaras una estación, o simula una ráfaga de teclas. Cada tecla es un cambio de `input$buscar`. Las filas de abajo muestran cuándo correría una búsqueda costosa sin control, con `debounce()` y con `throttle()`. Mueve la ventana de tiempo y mira cómo cambian las cuentas.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/11-reactividad.html#11-lab-3

### Práctica (en la terminal): Mira el grafo de tu aplicación con reactlog

Vas a ver el grafo reactivo real de tu aplicación, dibujado por el paquete reactlog, y a agregar una búsqueda con `debounce()`. Necesitas `~/bicis/app-viajes` con `elegidos` ya convertido en `reactive()` (práctica anterior).

1. Instala reactlog (una vez): `install.packages("reactlog")`.
2. En `app.R`, agrega una caja de búsqueda al final de la barra lateral (después de `dateRangeInput(...)`, con una coma) y una tarjeta para la tabla después de la del gráfico:

```
    textInput("buscar", "Buscar estación")
```

```
  card(card_header("Estaciones"), tableOutput("estaciones"))
```

3. En el servidor, después de `elegidos`, agrega la búsqueda con `debounce()` y la tabla, que usa las dos cosas:

```
  buscar <- reactive(input$buscar) |> debounce(500)
  output$estaciones <- renderTable({
    message("buscando: '", buscar(), "'")
    e <- estaciones[grepl(buscar(), estaciones$nombre, ignore.case = TRUE),
                    c("estacion_id", "nombre", "barrio", "capacidad")]
    e$salidas <- as.integer(table(factor(elegidos()$estacion_origen,
                                         levels = e$estacion_id)))
    e
  })
```

4. En la consola de R, activa el registro y corre la aplicación:

```
reactlog::reactlog_enable()
shiny::runApp("~/bicis/app-viajes")
```

5. En la página, escribe «puente» rápido en la caja de búsqueda, mueve la hora y cambia el barrio. Mira la consola.
6. Con la página enfocada, pulsa Ctrl+F3 (en macOS, Cmd+F3) para abrir reactlog en una pestaña nueva. Si no abre, detén la aplicación y escribe `shiny::reactlogShow()` en la consola.
7. En reactlog, avanza paso a paso con las flechas y busca el nodo `elegidos` y el de `buscar`.

**Qué observar:** al escribir «puente» rápido aparece **un solo** mensaje «buscando: 'puente'», no seis: `debounce()` esperó a que terminaras. En reactlog ves el mismo grafo que este capítulo dibuja a mano: las entradas a la izquierda, `elegidos` en el medio con flechas hacia las cuatro salidas, y la búsqueda como una rama aparte que solo llega a la tabla. Al mover la hora, la tabla se recalcula (usa `elegidos()`) pero `buscar` no.

## Valores reactivos propios: `reactiveVal()` y `reactiveValues()`

Las entradas son fuentes que controla la persona. A veces la aplicación necesita **su propio estado**: cuántas veces se pulsó «Agregar a revisar», qué estaciones marcó Cecilia para el camión de la mañana, cuál fue la última estación en la que se hizo clic en el mapa. Ese estado tiene que ser una fuente, para que las salidas que lo leen se actualicen solas cuando cambia. Una variable común de R no sirve: Shiny no se entera de que cambió.

- **`reactiveVal(valor_inicial)`** crea una fuente con un solo valor. Se lee llamándola sin argumentos, `revisar()`, y se escribe llamándola con el valor nuevo, `revisar(c(revisar(), "E10"))`.
- **`reactiveValues(a = 1, b = 2)`** crea una lista de fuentes: se lee y se escribe con `$`, como `estado$marcadas`. Cada elemento es una fuente aparte: leer `estado$marcadas` no crea dependencia de `estado$ultima`.

```
revisar <- reactiveVal(character(0))

observeEvent(input$agregar, {
  revisar(union(revisar(), input$estacion))
})

output$lista <- renderText(paste(revisar(), collapse = ", "))
```

La escritura casi siempre va dentro de un `observeEvent()`, porque cambiar estado es un efecto. Observa que dentro del `observeEvent()` se lee `revisar()` para agregarle una estación: ahí no hay problema, porque `observeEvent()` lee aislado todo lo que no es su disparador. Ese mismo patrón dentro de un `observe()` común es el primero de los errores de la sección siguiente.

> **En la práctica.** Cecilia Mora, que coordina el camión de rebalanceo, le pidió a Gabriela un botón para armar cada noche la lista de estaciones que el camión debe llenar a primera hora. Gabriela lo resolvió con un `reactiveVal()` que guarda las estaciones marcadas, un `observeEvent()` por cada botón («Agregar», «Quitar», «Vaciar») y una salida que muestra la lista con la capacidad de cada estación. La primera lista que armó Cecilia tenía las cuatro estaciones de Las Lomas, las que se vacían antes de las 9. El estado vive en la sesión: si Cecilia cierra la pestaña, la lista se pierde. Guardarla en un archivo o una base de datos es un efecto más dentro del `observeEvent()`.

## Errores comunes: bucles reactivos y cálculos repetidos

Casi todos los problemas de reactividad caen en unos pocos patrones. Conocerlos de antemano ahorra horas frente a una aplicación que se congela o que tarda sin razón aparente.

*Diagrama: **Los dos errores que más cuestan.** A la izquierda, el bucle reactivo: un `observe()` lee `cuenta()` y la escribe; cada escritura invalida al observador, que corre de nuevo y vuelve a escribir, sin fin. Abajo, la corrección: disparar con `observeEvent()` o leer con `isolate()`. A la derecha, el cálculo repetido: tres salidas leen el archivo por separado, tres lecturas por cambio. Abajo, la corrección: un `reactive()` que lee una vez y comparte el valor guardado.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/11-reactividad.html#11-diagrama-5))

**El bucle reactivo.** Un observador que lee un valor reactivo y lo escribe se invalida a sí mismo: al escribir, avisa a quienes lo leyeron, y el primero de la lista es él mismo. Vuelve a correr, vuelve a escribir, y la sesión queda girando sin responder. La corrección es separar lo que dispara de lo que se lee: `observeEvent(input$sumar, cuenta(cuenta() + 1))`, o `cuenta(isolate(cuenta()) + 1)` si de verdad tiene que ser un `observe()`.

**El cálculo repetido.** Una función común, un `read.csv()` o un filtro copiados en cada `render*()` se ejecutan una vez por salida y por cambio. No da error ni resultados distintos: solo hace la aplicación lenta, y empeora con cada salida nueva. La corrección es subir ese trabajo a un `reactive()` compartido y, si no depende de ninguna entrada, sacarlo del servidor para que corra una sola vez al arrancar.

Otros tres tropiezos frecuentes:

- **Leer un valor reactivo fuera de un contexto reactivo.** Escribir `print(input$hora)` suelto dentro del servidor da el error «*Operation not allowed without an active reactive context*» (operación no permitida sin un contexto reactivo activo). Los valores reactivos solo se pueden leer dentro de `reactive()`, `render*()`, `observe()` o `isolate()`, que son los lugares donde Shiny puede anotar la dependencia.
- **Usar `observe()` para calcular.** Un observador que hace `v <<- filtrar(...)` guarda el valor en una variable común: las salidas que lean `v` no se enteran de que cambió. Si lo que quieres es un valor, es un `reactive()`.
- **Olvidar los paréntesis.** `elegidos` es la expresión reactiva; `elegidos()` es su valor. `nrow(elegidos)` da un error poco claro sobre un objeto de clase `reactiveExpr`.

## La idea clave

Shiny no ejecuta tu servidor de arriba abajo: mantiene un grafo de quién lee a quién, que descubre mientras corre. Las fuentes cambian, los conductores (`reactive()`) calculan y guardan, y los puntos finales (salidas y observadores) hacen algo visible. Cuando una fuente cambia, un aviso de invalidación corre hacia adelante sin calcular nada; después, los puntos finales invalidados se ejecutan y tiran de los conductores, que se recalculan solo si estaban vencidos y una sola vez. Tu trabajo es declarar bien las dependencias: valores con `reactive()`, efectos con observadores, estado con `reactiveVal()`, y el tiempo con `isolate()`, `bindEvent()`, `debounce()` y `throttle()`. El grafo decide el resto.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una función común y una expresión creada con `reactive()` cuando cuatro salidas la llaman?**
  Respuesta: La función común se ejecuta cuatro veces, una por salida. La expresión reactiva se ejecuta una vez, guarda su resultado y las otras tres salidas reciben el valor guardado, hasta que una de sus dependencias cambie.
- **En el grafo de la aplicación de viajes, ¿qué se recalcula si cambia `input$barras`?**
  Respuesta: Solo `output$grafico`, que es el único que lee las barras. Usa los datos filtrados guardados en `filtrados()`, así que no se vuelve a filtrar ni a leer el archivo.
- **¿Qué viaja por el grafo en la fase de invalidación: valores o avisos?**
  Respuesta: Solo avisos. Los nodos quedan marcados como invalidados; los valores se calculan después, cuando los puntos finales invalidados se ejecutan y los piden.
- **Tienes un modelo que tarda diez segundos y quieres que corra solo al pulsar «Calcular». ¿Qué usas?**
  Respuesta: `reactive(...) |> bindEvent(input$calcular)` (o `observeEvent()` si es un efecto): la expresión depende solo del botón y lee todo lo demás sin crear dependencias.
- **¿Por qué este código congela la aplicación: `observe({ cuenta(cuenta() + 1) })`?**
  Respuesta: Porque el observador lee `cuenta()` y la escribe: al escribirla se invalida a sí mismo, corre de nuevo y vuelve a escribir, en un bucle sin fin. Se corrige con `observeEvent()` o leyendo con `isolate(cuenta())`.
- **¿Cuándo conviene `debounce()` y cuándo `throttle()`?**
  Respuesta: `debounce()` cuando solo importa el valor final de una ráfaga, como una búsqueda mientras se escribe; `throttle()` cuando quieres resultados intermedios a un ritmo limitado mientras algo se sigue moviendo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón de diseño observador (*observer pattern*) y en qué se parece y se diferencia del grafo reactivo de Shiny?
   Pista: busca el libro de patrones de diseño de Gamma y otros (1994).
2. ¿Qué es un *glitch* en programación reactiva y por qué el orden «primero invalidar, después recalcular» lo evita?
3. ¿Para qué sirven `reactivePoll()` y `reactiveFileReader()`, y cómo se combinarían con un archivo de viajes que Ignacio actualiza cada hora?
   Pista: documentación de Shiny.
4. ¿Qué son las «señales» (*signals*) en bibliotecas de JavaScript como SolidJS, Preact o Angular, y qué tienen en común con `reactiveVal()`?
5. ¿Qué hace el argumento `priority` de `observe()` y cuándo haría falta cambiarlo?

## Para saber más

### Para saber más

- [Mastering Shiny, capítulo 3: reactividad básica](https://mastering-shiny.org/basic-reactivity.html) · lectura
- [Mastering Shiny, capítulo 14: el grafo reactivo](https://mastering-shiny.org/reactive-graph.html) · lectura
- [Reactividad: una introducción (Posit)](https://shiny.posit.co/r/articles/build/reactivity-overview/) · artículo
- [reactlog: el grafo reactivo de tu aplicación](https://rstudio.github.io/reactlog/) · documentación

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

---

# Probar y publicar aplicaciones Shiny

*Una aplicación que solo corre en el portátil de Gabriela no le sirve a nadie más. Este capítulo la prueba sin abrirla, con testServer, y de punta a punta, con shinytest2; después la publica: como sitio estático con Shinylive, en shinyapps.io o Posit Connect, o en un contenedor propio, con los usuarios, el acceso y los secretos en su lugar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html.

Cuando Gabriela le mostró la aplicación de las tres tarjetas a Ignacio Peña, de sistemas, él no miró las cifras. Preguntó dos cosas: «¿Cómo sabes que sigue funcionando después de cada cambio?» y «¿Dónde va a vivir?». La primera pregunta la incomodó: su método era abrir la aplicación, hacer clic en todo y mirar. La segunda no la había pensado: la aplicación corría en su portátil, y cuando cerraba la tapa, desaparecía.

Este capítulo contesta las dos. Primero, las pruebas automáticas: las que corren el servidor sin navegador y las que abren la aplicación y hacen clic por ti. Después, las formas de publicar, de la más simple (un sitio estático que no necesita servidor) a la más controlada (un contenedor en la infraestructura propia), y cómo se decide entre ellas. Al final, lo que ninguna publicación debe olvidar: quién entra, con qué permiso y dónde quedan las contraseñas.

## Pruebas del servidor con `testServer()`

> **Imagínalo así.** Para revisar el motor de un auto no hace falta salir a la carretera. El mecánico lo pone en un banco de pruebas, acelera con una palanca, mide la temperatura y la presión, y sabe si funciona. Salir a la carretera sirve para otras cosas: los frenos, el volante, los ruidos. Una aplicación Shiny se prueba igual, primero en el banco y después en la calle.

Una **prueba automática** (*automated test*) es código que ejecuta otro código y comprueba que el resultado es el esperado. El capítulo 06 presentó testthat para las funciones de un paquete: `expect_equal(balance(c(3, 5)), 2)`. En una aplicación Shiny, la parte difícil es la reactividad: un reactivo no se puede llamar como una función cualquiera, porque depende de entradas que en la vida real pone un usuario con el ratón.

`testServer()` es el banco de pruebas. Recibe la función del servidor de un módulo (o de la aplicación) y un bloque de código que se ejecuta **dentro** de ese servidor, sin navegador. Ahí, `session$setInputs()` hace de usuario: fija valores de entrada como si alguien hubiera elegido una estación. Después se leen los reactivos por su nombre, las salidas con `output$...` y lo que el módulo devuelve con `session$returned()`.

```
testServer(balanceServer, args = list(totales = totales), {
  session$setInputs(estacion = "E10")
  expect_equal(balance(), -1399)          # Las Lomas pierde bicis
  session$setInputs(estacion = "E06")
  expect_equal(output$texto, "E06 gana 100 bicis")
  expect_equal(session$returned(), 100)
})
```

Tres detalles. El argumento `args` pasa los datos que el módulo recibe en la aplicación real, y conviene que sean pequeños e inventados para la prueba: dos estaciones bastan para comprobar una resta. Las salidas de texto se leen tal cual; las de gráficos devuelven una lista con la imagen, que rara vez vale la pena comparar. Y `testServer()` respeta `req()`: antes de fijar la estación, leer `balance()` lanza el error silencioso de la clase `shiny.silent.error`, y eso también se puede comprobar.

*Diagrama: **La pirámide de pruebas de una aplicación Shiny.** Abajo, en rosa (el color de los paquetes y testthat), muchas pruebas de funciones puras: milisegundos cada una, una por regla de negocio. En el medio, en morado (Shiny), las pruebas del servidor con `testServer()`: fijan entradas y leen reactivos y salidas sin navegador. Arriba, pocas pruebas de punta a punta con shinytest2, que abren la aplicación en un navegador. A la derecha, qué atrapa cada nivel; el eje del centro va de lento y frágil (arriba) a rápido y estable (abajo).* ([ver el diagrama](https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html#13-diagrama-1))

La pirámide explica dónde poner el esfuerzo. Cuanto más arriba, más se parece la prueba a un usuario real, pero también es más lenta y se rompe con cambios que no importan (un botón que se movió). Por eso conviene que la mayor parte de la lógica viva en **funciones puras**, como `limpiar()` y `totales_por_estacion()` del capítulo 12: se prueban con testthat sin Shiny, en milisegundos. `testServer()` se reserva para la conexión entre entradas, reactivos y salidas, y shinytest2 para unos pocos recorridos completos.

> **Laboratorio interactivo: Una prueba con `testServer()` que pasa de rojo a verde**
>
> El módulo calcula el balance de una estación y la prueba espera −1.399 para E10 Mirador. Corre el paso 1: la prueba falla y dice qué valor vio y cuál esperaba. Corrige la resta en el código, vuelve a correr y mira el semáforo ponerse verde. El paso 3 prueba que `req()` detiene el cálculo cuando todavía no hay estación elegida.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html#13-lab-2

El laboratorio muestra el ciclo que da nombre al **desarrollo guiado por pruebas** (*test-driven development*): primero una prueba que describe lo correcto y falla (rojo), después el cambio mínimo que la hace pasar (verde). No hace falta trabajar siempre así, pero cada error que se encuentra a mano merece una prueba que lo atrape la próxima vez.

## Pruebas de punta a punta con shinytest2

`testServer()` no ve la interfaz. Si en `ui` alguien escribe `ns("estaciones")` en lugar de `ns("estacion")`, el servidor y su prueba siguen perfectos, y la aplicación real no responde. Para eso están las **pruebas de punta a punta** (*end-to-end tests*): abren la aplicación de verdad, en un navegador, y la usan.

shinytest2 lo hace con un Chrome sin ventana, que controla con el paquete chromote. Su pieza central es `AppDriver`: arranca la aplicación en segundo plano, abre el navegador, y ofrece métodos para fijar entradas (`app$set_inputs()`), hacer clic (`app$click()`), esperar a que la aplicación termine de recalcular y guardar lo que se ve.

```
test_that("cambiar la estación de la primera tarjeta cambia sus cifras", {
  app <- AppDriver$new(name = "tarjetas", height = 800, width = 1200)
  app$set_inputs(`lomas-estacion` = "E11")
  app$expect_values(output = "lomas-cifras")
  app$stop()
})
```

Aquí se usa el id **completo**, con el prefijo del módulo, porque la prueba habla con la página y no con el servidor. `expect_values()` guarda los valores de las entradas y salidas en un archivo de **instantánea** (*snapshot*) la primera vez que corre; las siguientes, compara contra ese archivo y falla si algo cambió. `expect_screenshot()` hace lo mismo con una captura, pero es frágil: una fuente distinta en otro sistema operativo ya la rompe. Lo más cómodo para empezar es `shinytest2::record_test("app12")`, que abre la aplicación con un panel lateral: haces clic, pulsas «Expect values» donde quieres comprobar algo, y escribe la prueba por ti.

Las instantáneas quedan en `tests/testthat/_snaps/` y se guardan en git junto con el código. Cuando un cambio es intencional (agregaste una columna a la tabla), `testthat::snapshot_accept()` acepta la nueva versión. Y para que nadie se olvide de correrlas, se ejecutan solas en cada cambio con un servicio de integración continua como GitHub Actions; eso está en el curso de [DevOps](https://aaramirez.github.io/devops/temario.html).

### Práctica (en la terminal): Pruebas para la aplicación de las tres tarjetas

Vas a agregar a `~/bicis/app12` (la aplicación de la práctica del capítulo 12) pruebas del servidor y una prueba de punta a punta. Necesitas `install.packages(c("testthat", "shinytest2"))` y Chrome o Edge instalado (shinytest2 los busca solo).

Guarda esto como `~/bicis/app12/tests/testthat/setup-shinytest2.R`:

```
# Carga las funciones de R/ antes de las pruebas
shinytest2::load_app_env()
```

Esto como `~/bicis/app12/tests/testthat/test-tarjeta.R`:

```
# Pruebas del servidor del módulo, sin navegador
totales <- data.frame(estacion_id = c("E06", "E10"), barrio = c("Universidad", "Las Lomas"),
                      salidas = c(3190, 2894), llegadas = c(3290, 1495))
totales$balance <- totales$llegadas - totales$salidas
validos <- data.frame(estacion_origen = c("E10", "E10", "E06"),
                      estacion_destino = c("E01", "E06", "E09"))

test_that("la tarjeta devuelve la fila de la estación elegida", {
  testServer(tarjetaServer, args = list(totales = totales, validos = validos), {
    session$setInputs(estacion = "E10")
    expect_equal(fila()$balance, -1399)
    expect_equal(session$returned()$barrio, "Las Lomas")
  })
})

test_that("la descarga trae solo los viajes de esa estación", {
  testServer(tarjetaServer, args = list(totales = totales, validos = validos), {
    session$setInputs(estacion = "E10")
    expect_equal(nrow(read.csv(output$descarga)), 2)
  })
})

test_that("limpiar quita duplicados, el taller y los re-anclajes", {
  v <- data.frame(inicio = c("2026-03-02 07:00:00", "2026-03-02 07:00:00", "2026-03-02 08:00:00", "2026-03-02 09:00:00"),
                  fin = c("2026-03-02 07:20:00", "2026-03-02 07:20:00", "2026-03-02 08:15:00", "2026-03-02 09:00:30"),
                  estacion_origen = c("E10", "E10", "E99", "E01"),
                  estacion_destino = c("E06", "E06", "E01", "E01"))
  expect_equal(nrow(limpiar(v)), 1)
})
```

Y esto como `~/bicis/app12/tests/testthat/test-app.R`:

```
# Prueba de punta a punta: abre la aplicación en un Chrome sin ventana
library(shinytest2)

test_that("cambiar la estación de la primera tarjeta cambia sus cifras", {
  app <- AppDriver$new(name = "tarjetas", height = 800, width = 1200)
  app$set_inputs(`lomas-estacion` = "E11")
  app$expect_values(output = "lomas-cifras")
  app$stop()
})
```

1. En la consola de R, corre todas las pruebas de la aplicación dos veces:

```
setwd("~/bicis")
shinytest2::test_app("app12")
shinytest2::test_app("app12")
```

2. Abre `app12/R/datos.R`, cambia `t$llegadas - t$salidas` por `t$salidas - t$llegadas` y corre las pruebas otra vez. Después déjalo como estaba.

**Qué observar:** la primera vez, las tres pruebas del servidor pasan en un segundo y la de punta a punta tarda bastante más (arranca la aplicación, lee los 72.283 viajes y abre Chrome); avisa que creó una instantánea nueva en `tests/testthat/_snaps/app/`. La segunda vez compara contra ella y pasa. Con la resta invertida, `test-tarjeta.R` sigue en verde, porque sus datos de prueba traen el balance ya calculado, pero la prueba de punta a punta falla: la tabla de E11 dice 962 en lugar de −962. Cada nivel de la pirámide atrapa errores distintos.

## Shinylive: aplicaciones estáticas en GitHub Pages

Las aplicaciones de los laboratorios de este curso no tienen servidor. Corren con **Shinylive**, que empaqueta la aplicación con webR (R compilado a WebAssembly, capítulo 01) para que el propio navegador del visitante ejecute R y Shiny. El sitio que la publica solo entrega archivos, como cualquier página web.

*Diagrama: **Dónde corre R en cada forma de publicar.** A la izquierda, Shinylive: el hosting estático (en azul) entrega una vez la página, webR y los paquetes (①), y R corre dentro de la pestaña del visitante (②, en morado), sin red después de cargar (③). A la derecha, un servidor con R: entrega el HTML (①), corre la aplicación y atiende a varias sesiones (②), guarda la base de datos y los secretos, y habla con cada navegador por un WebSocket (③). Abajo de cada lado, el costo, la ventaja y el límite.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html#13-diagrama-2))

Para convertir una aplicación en un sitio estático se usa el paquete de R shinylive:

```
shinylive::export("app12-live", "sitio")
httpuv::runStaticServer("sitio")
```

La primera línea escribe en `sitio/` un `index.html`, la aplicación con sus archivos y lo que hace falta de webR. La segunda sirve esa carpeta en una dirección local, como `http://127.0.0.1:` y un puerto libre, para probarla; abrir `index.html` con doble clic no funciona, porque el navegador no deja cargar WebAssembly desde un archivo local. Después, la carpeta se sube a cualquier hosting estático: GitHub Pages, Netlify o el servidor web de la empresa. Quarto también la incrusta dentro de un documento con la extensión `quarto-ext/shinylive`.

Las ventajas son grandes: no hay servidor que pagar ni mantener, la aplicación escala sola (cada visitante pone su propio procesador) y sigue funcionando sin conexión una vez cargada. Los límites, también:

- **Todo es público.** El código, los datos y cualquier contraseña que la aplicación lleve viajan al navegador. Cualquiera puede leerlos con las herramientas de desarrollador. Shinylive no sirve para datos privados ni secretos.
- **Solo paquetes compilados para webR.** shiny, bslib, dplyr, ggplot2, leaflet y miles más están; los que dependen de bibliotecas del sistema o de compilar código al instalarse pueden no estar.
- **No hay conexiones a bases de datos** ni a la mayoría de los servicios que exigen sockets; los datos van con la aplicación o se descargan por HTTP.
- **La primera carga pesa.** Decenas de MB y de unos segundos a un par de minutos, según los paquetes; después queda en la caché del navegador.

### Práctica (en la terminal): Publica las tres tarjetas como sitio estático

Vas a exportar la aplicación del capítulo 12 con Shinylive y servirla en tu equipo. Necesitas `install.packages(c("shinylive", "httpuv"))`. La primera exportación descarga los archivos de webR y de Shinylive (una descarga grande) y los guarda para la próxima.

1. En la consola de R, copia la aplicación con sus datos dentro (Shinylive solo empaqueta lo que está en la carpeta) y corrige la ruta de los datos:

```
setwd("~/bicis")
dir.create("app12-live")
file.copy(c("app12/app.R", "app12/R", "datos"), "app12-live", recursive = TRUE)
writeLines(gsub("../datos/", "datos/", readLines("app12-live/app.R"), fixed = TRUE), "app12-live/app.R")
shinylive::export("app12-live", "sitio")
httpuv::runStaticServer("sitio")
```

2. Abre en el navegador la dirección que imprime la última línea y espera a que cargue.
3. Abre las herramientas de desarrollador (F12), pestaña Red (*Network*), recarga y ordena por tamaño.
4. Detén el servidor con Esc en la consola. Opcional: sube la carpeta `sitio/` a un repositorio de GitHub y actívala en Settings → Pages.

**Qué observar:** la aplicación funciona igual que con `runApp()`, pero en la pestaña Red no hay un WebSocket hacia un servidor de R: aparecen `webR` y los paquetes, y entre los archivos, `app.json`, que trae dentro `app.R`, los módulos y los 6 MB de `viajes.csv`. Cualquiera que abra el sitio puede leer todo eso. La primera carga tarda varios segundos más que `runApp()`; la segunda, con la caché, mucho menos.

## shinyapps.io y Posit Connect

Cuando la aplicación necesita un servidor (datos privados, una base de datos, inicio de sesión), la forma más corta es dejar que otro lo administre. Posit, la empresa detrás de RStudio y Shiny, ofrece tres productos, todos con el mismo flujo de publicación desde R: el paquete rsconnect.

*Diagrama: **Flujo de una publicación con rsconnect.** Participantes, de izquierda a derecha: tu equipo, el paquete rsconnect, el servidor (shinyapps.io o Connect) y un usuario. ① Llamas a `deployApp()`; ② rsconnect lista los archivos y la versión exacta de cada paquete instalado; ③ sube todo con tu token por HTTPS; ④ el servidor instala la misma versión de R y de cada paquete; ⑤ responde con la URL. Más tarde, ⑥ un usuario abre la URL, ⑦ el servidor arranca R si estaba dormido y crea una sesión, y ⑧ la aplicación habla con el navegador. A la derecha, las dos fases: publicar (una vez por versión) y usar (cada visita).* ([ver el diagrama](https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html#13-diagrama-3))

```
rsconnect::setAccountInfo(name = "mi-cuenta", token = "…", secret = "…")
rsconnect::deployApp("app12", appName = "tarjetas-ribera")
```

El paso ④ explica casi todos los problemas de publicación. El servidor no tiene tus paquetes: los instala de nuevo, de CRAN o de donde rsconnect diga que vinieron. Si usaste un paquete instalado desde un repositorio raro, o una versión que ya no existe, falla ahí. Por eso conviene publicar desde un proyecto con renv (capítulo 06) y probar antes en una sesión limpia.

Los tres productos, a noviembre de 2026, según sus páginas oficiales:

| Producto | Qué es | Planes y precio de referencia |
|---|---|---|
| **shinyapps.io** | Servicio en la nube de Posit solo para Shiny | Free US$ 0 (5 aplicaciones, 25 horas activas al mes); Starter US$ 13 al mes (100 horas); Basic US$ 49 (500 horas); Standard US$ 119 (2.000 horas, con autenticación de usuarios); Professional US$ 349 (10.000 horas y dominio propio) |
| **Posit Connect Cloud** | Servicio en la nube que publica desde un repositorio de GitHub; sirve Shiny, Quarto, Streamlit y otros | Free US$ 0 (contenido público); Basic US$ 19 al mes; Enhanced US$ 59 (compartir en privado); Advanced desde US$ 249 al mes con cinco puestos; Enterprise, por cotización |
| **Posit Connect** | El producto que se instala en tus servidores (o en tu nube) | Licencia anual por cotización, con niveles según usuarios e instancias |

Una **hora activa** (*active hour*) en shinyapps.io es una hora en que la aplicación tuvo al menos una sesión abierta; si nadie la usa, se duerme a los pocos minutos y deja de contar. El plan gratuito sirve para probar y para un público pequeño; el inicio de sesión de los usuarios empieza en Standard. Posit Connect, instalado en casa, agrega lo que pide una organización: inicio de sesión con la cuenta de la empresa, permisos por grupo, reportes programados y los datos dentro de la red propia. Los precios cambian: revisa las páginas oficiales antes de decidir.

> **Laboratorio interactivo: Elige dónde publicar: responde cinco preguntas y mira la opción recomendada y su costo**
>
> Responde sobre los datos, quién usa la aplicación, cuántas horas al mes, si hay cálculos pesados o bases de datos, y si tu equipo administra servidores. Mira qué opción queda, cuánto cuesta y por qué se descartan las demás. Prueba a cambiar una sola respuesta: un secreto o una base de datos dejan fuera a Shinylive; el inicio de sesión sube el plan de shinyapps.io.
>
> Precios a noviembre de 2026, de las páginas oficiales de shinyapps.io y de Posit (por mes, en dólares; los planes anuales salen un poco más baratos). Posit Connect, el producto que se instala en tus servidores, se cotiza. Un servidor propio cuesta lo que cobre tu proveedor de nube o tu centro de datos.
>
> Se usa en la página: https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html#13-lab-1

## Shiny Server y Docker

La tercera vía es tener el servidor uno mismo. **Shiny Server** es el programa de código abierto de Posit que sirve aplicaciones Shiny en un servidor Linux: escucha en el puerto 3838 y publica cada carpeta que encuentre en `/srv/shiny-server/` como una aplicación, con su URL. Se configura en `/etc/shiny-server/shiny-server.conf`. Es gratuito, pero no trae inicio de sesión ni HTTPS: para eso se pone delante un **proxy inverso** (*reverse proxy*), como Nginx o Caddy, que recibe las conexiones, pone el certificado y, si hace falta, pide la sesión.

Hoy lo más común es empaquetar la aplicación en un **contenedor** (*container*): una imagen que trae el sistema operativo mínimo, R, los paquetes exactos y la aplicación, y que corre igual en el portátil, en el servidor de la empresa o en un servicio de contenedores de cualquier nube. El proyecto Rocker publica imágenes listas, y `rocker/shiny` ya trae R y Shiny Server:

```
FROM rocker/shiny:4.6.2
RUN install2.r --error renv
WORKDIR /srv/shiny-server/tablero
COPY renv.lock renv.lock
RUN R -e "renv::restore()"
COPY . .
EXPOSE 3838
```

El `renv.lock` del capítulo 06 hace que la imagen tenga exactamente las versiones con que se probó la aplicación, y como se copia antes que el código, Docker reutiliza la capa de los paquetes mientras el `renv.lock` no cambie: reconstruir después de tocar un módulo tarda segundos. Con `docker build -t tablero .` y `docker run -p 3838:3838 tablero`, la aplicación queda en `http://localhost:3838/tablero/`. Cómo se construyen, se versionan y se despliegan los contenedores, a fondo, está en el curso de [DevOps](https://aaramirez.github.io/devops/temario.html).

Una advertencia de escala: un proceso de R atiende a muchas sesiones, pero de a una cosa a la vez (capítulo 12). Shiny Server de código abierto corre un proceso por aplicación; si cien personas la usan a la vez, se reparten ese proceso. Posit Connect y las plataformas de contenedores pueden levantar varios procesos y repartir las sesiones entre ellos.

## Usuarios, acceso y secretos

> **Imagínalo así.** En un edificio de oficinas, el portero de la entrada revisa tu credencial y te deja pasar al piso que te corresponde. Dentro de la oficina nadie vuelve a pedirte la cédula: saben quién eres porque el portero ya lo verificó. Y la llave de la caja fuerte no está pegada en la puerta: la guarda alguien, y se entrega solo a quien la necesita.

Una aplicación publicada para un grupo de personas necesita responder tres preguntas: **quién eres** (autenticación), **qué puedes ver** (autorización) y **dónde están las contraseñas que usa la aplicación** (secretos). Lo importante es que las dos primeras casi nunca se programan dentro de la aplicación.

*Diagrama: **Usuarios, acceso y secretos.** El usuario llega a la puerta de entrada (gris): la plataforma o un proxy le pide iniciar sesión con el proveedor de identidad de la organización (①, por SAML u OpenID Connect) y decide si tiene permiso (②). Solo entonces la petición llega a la aplicación (③, en morado), que sabe quién es por `session$user` y `session$groups`. La aplicación lee la contraseña de la base de datos con `Sys.getenv()` (④) de una variable de entorno que configuró la plataforma, y se conecta con un usuario de solo lectura (⑤). Abajo a la derecha, con borde punteado, el camino que no se toma: la clave escrita en `app.R` y subida al repositorio.* ([ver el diagrama](https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html#13-diagrama-4))

- **Autenticación y autorización.** Posit Connect se conecta al directorio de la empresa con **SAML** (*Security Assertion Markup Language*) u **OpenID Connect**, los dos estándares con que una aplicación le pregunta a un proveedor de identidad quién es el usuario; shinyapps.io, desde el plan Standard, pide usuario y contraseña a una lista de invitados. Con Shiny Server o un contenedor, el inicio de sesión lo hace el proxy de delante. En todos los casos, la aplicación recibe al usuario ya verificado en `session$user` (y, en Connect, sus grupos en `session$groups`) y puede mostrar u ocultar pestañas según eso. Programar un formulario propio de usuario y contraseña dentro de Shiny es reinventar algo delicado.
- **Secretos.** Una contraseña de base de datos, una clave de API o un token **nunca** se escriben en el código. Se leen con `Sys.getenv("BD_CLAVE")`. En tu equipo, el valor vive en un archivo `.Renviron` (una línea `BD_CLAVE=...`), que R lee al arrancar y que se agrega a `.gitignore` para que nunca llegue al repositorio. En Posit Connect y Connect Cloud, las variables se cargan en el panel de configuración de la aplicación y quedan cifradas; en shinyapps.io, el `.Renviron` viaja con la publicación pero no con git; en un contenedor, se pasan al arrancar o desde el gestor de secretos de la plataforma.
- **El mínimo privilegio.** El usuario de base de datos que usa la aplicación debe poder leer las tablas que necesita y nada más. Si alguien encuentra un error en la aplicación, el daño queda acotado.

> **Un caso real.** En 2016, unos atacantes entraron a un repositorio privado de GitHub que usaban ingenieros de Uber y encontraron dentro credenciales de acceso a su almacenamiento en la nube. Con ellas descargaron datos de unos 57 millones de usuarios y conductores. La Comisión Federal de Comercio de Estados Unidos documentó el caso en 2017 y 2018. Un repositorio privado no es una caja fuerte: lo leen todos los que tienen acceso, sus copias y cualquiera que robe una cuenta. Por eso los secretos van en variables de entorno, y si uno llega a un repositorio, aunque se borre después, se considera expuesto y se cambia: el historial de git lo guarda para siempre.

## Prompts para generar una aplicación Shiny de producción

Un asistente de IA escribe en segundos una aplicación Shiny que funciona en el portátil. Lo que suele faltarle es todo lo de este capítulo y el anterior: módulos, pruebas, validación, secretos fuera del código y una forma de publicarla. La diferencia está en el pedido. Estas dos plantillas piden una aplicación de producción; cambia lo que está entre corchetes.

La primera es para generar la aplicación:

```
Actúa como desarrollador senior de R y Shiny. Escribe una aplicación para [qué hace y
para quién], con los datos de [archivo o tabla, columnas y tipos].

Estructura y código:
- Carpeta con app.R y R/: un módulo por pieza de la interfaz ([filtros, mapa, tabla…]),
  con NS() en cada id y moduleServer(); los cálculos en funciones puras en R/calculos.R,
  sin dependencias de Shiny.
- Los datos bajan a los módulos como argumentos (reactivos sin paréntesis) y suben como
  valor de retorno; nada de variables globales con <<-.
- bslib para el diseño (page_sidebar, card). Paquetes: solo [lista]; nada más.

Robustez:
- req() para entradas que pueden faltar; validate(need()) con mensajes en español para
  el usuario; si se sube un archivo, una función que valide columnas, tipos y rangos.
- bindCache() solo donde un cálculo tarde más de [1 s], con todas las entradas que
  cambian el resultado en la clave.

Seguridad:
- Ninguna contraseña, token ni URL interna en el código: Sys.getenv() con el nombre de
  cada variable, y un archivo .Renviron.ejemplo con los nombres y valores ficticios.
- Conexión a la base con un usuario de solo lectura; consultas con parámetros, nunca
  pegando texto del usuario en el SQL.

Pruebas:
- tests/testthat con pruebas de cada función de R/calculos.R, una prueba con
  testServer() por módulo (entradas fijadas con session$setInputs y salidas o valores
  devueltos comprobados) y una prueba de punta a punta con shinytest2.

Entrega: el árbol de archivos, cada archivo completo y los comandos para correr la
aplicación y las pruebas. Señala lo que supusiste y no te dije.
```

La segunda es para preparar la publicación, una vez que la aplicación existe:

```
Tengo una aplicación Shiny en la carpeta [ruta] con renv.lock. Debe publicarse en
[Posit Connect | shinyapps.io | un contenedor en [plataforma] | Shinylive].
Usuarios: [quiénes, cuántos a la vez]. Datos: [públicos | privados en [base]].

Prepara:
1. La lista de variables de entorno que necesita y dónde se configura cada una en
   esa plataforma; confirma que ninguna está en el código ni en git (.gitignore).
2. [Si es contenedor] un Dockerfile con rocker/shiny en una versión fija, renv::restore()
   antes de copiar el código, usuario sin privilegios y puerto 3838; y el comando para
   construir y probar la imagen en local.
3. [Si es Shinylive] confirma que todos los paquetes existen en webR y que no hay
   secretos ni datos privados; el comando shinylive::export y cómo subirlo a GitHub Pages.
4. Cómo se restringe el acceso a [grupo o lista] y cómo leer session$user en la app.
5. Un flujo de GitHub Actions que corra las pruebas en cada cambio y publique solo si
   pasan.
6. Una lista de comprobación previa: sesión limpia, pruebas en verde, límites de
   memoria, registro de errores, cómo volver a la versión anterior.
No inventes opciones de configuración: si no estás seguro de una, dilo.
```

Dos advertencias. Lo que el asistente entrega se revisa como el código de un colega nuevo: se corren las pruebas, se busca a mano cualquier cosa que parezca una contraseña y se comprueba que los paquetes existen. Y nunca se pega en el chat el contenido real del `.Renviron` ni datos de clientes: el asistente no necesita los valores, solo los nombres.

## La idea clave

Una aplicación está lista para otros cuando se puede cambiar sin miedo y vive en un lugar adecuado a su uso. Lo primero lo dan las pruebas: muchas de funciones puras, varias con `testServer()` y pocas de punta a punta con shinytest2. Lo segundo es una decisión con criterios claros: Shinylive si todo es público y liviano; shinyapps.io o Connect Cloud si hace falta un servidor y no quieres administrarlo; Posit Connect o un contenedor si la organización necesita su propio control. En cualquier caso, el inicio de sesión lo pone la plataforma y los secretos viven en variables de entorno, nunca en el código.

## Pruébate

### Pruébate

- **¿Qué hace `session$setInputs(estacion = "E10")` dentro de `testServer()`?**
  Respuesta: Fija el valor de la entrada como si un usuario hubiera elegido E10, sin navegador; después se leen los reactivos, las salidas y lo que devuelve el módulo.
- **En una prueba de shinytest2, ¿por qué se escribe `lomas-estacion` y no `estacion`?**
  Respuesta: Porque shinytest2 habla con la página, donde los ids llevan el prefijo del módulo; `testServer()`, en cambio, corre dentro del módulo y usa los nombres sin prefijo.
- **¿Por qué conviene que la mayoría de las pruebas sean de funciones puras?**
  Respuesta: Porque corren en milisegundos, no dependen de Shiny ni del navegador y no se rompen cuando cambia la interfaz.
- **Una aplicación consulta la base de datos de clientes con una contraseña. ¿Se puede publicar con Shinylive?**
  Respuesta: No. Con Shinylive el código y los datos viajan al navegador de cada visitante, que puede leerlos; además, webR no se conecta a la mayoría de las bases de datos.
- **¿Qué es una hora activa en shinyapps.io?**
  Respuesta: Una hora en que la aplicación tuvo al menos una sesión abierta. Los planes se distinguen por cuántas horas activas al mes incluyen.
- **¿Por qué en el Dockerfile se copia `renv.lock` y se restauran los paquetes antes de copiar el código?**
  Respuesta: Porque Docker reutiliza las capas que no cambiaron: mientras `renv.lock` sea el mismo, la capa con los paquetes no se reconstruye y cambiar el código solo rehace la última capa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un WebSocket y en qué se diferencia de una petición HTTP normal?
   Pista: busca «WebSocket protocol [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)».
2. ¿Por qué los navegadores no dejan cargar WebAssembly desde un archivo abierto con doble clic?
   Pista: busca «file:// CORS WebAssembly».
3. ¿En qué se diferencian SAML y OpenID Connect, y por qué las empresas usan uno u otro?
4. ¿Cómo funcionan los escáneres de secretos que revisan los repositorios, como el de GitHub, y qué hacen cuando encuentran una clave?
   Pista: busca «GitHub secret scanning push protection».
5. ¿Qué es la afinidad de sesión (*sticky sessions*) en un balanceador de carga y por qué la necesita Shiny cuando hay varios procesos?

## Para saber más

### Para saber más

- [Mastering Shiny: pruebas](https://mastering-shiny.org/scaling-testing.html) · el capítulo sobre testServer y la pirámide de pruebas, en inglés
- [shinytest2](https://rstudio.github.io/shinytest2/) · la documentación oficial, con la grabadora de pruebas, en inglés
- [Shinylive para R](https://posit-dev.github.io/r-shinylive/) · el paquete que exporta aplicaciones estáticas, en inglés
- [shinyapps.io: guía de usuario](https://docs.posit.co/shinyapps.io/guide/) · publicación, planes y autenticación, en inglés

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
