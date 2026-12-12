---
titulo: "Reactividad: el grafo que mueve a Shiny"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/programacion-r/11-reactividad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
