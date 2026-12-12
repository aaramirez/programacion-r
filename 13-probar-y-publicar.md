---
titulo: "Probar y publicar aplicaciones Shiny"
curso: "R y aplicaciones interactivas"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/programacion-r/13-probar-y-publicar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
