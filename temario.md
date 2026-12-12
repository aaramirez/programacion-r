---
titulo: "Tabla de contenido"
curso: "R y aplicaciones interactivas"
url: https://aaramirez.github.io/programacion-r/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
