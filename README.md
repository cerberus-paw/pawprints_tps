# PAWPrints — Trabajos Prácticos de PAW

Programación en Ambiente Web (11086) — Universidad Nacional de Luján.

Sitio web de la librería **PAWPrints**. Los TPs son incrementales sobre un mismo proyecto: no hay
una carpeta por entrega, hay un solo sitio que va creciendo, y cada etiqueta de Git marca el
estado con el que se entregó.

| Entrega | Tema | Etiqueta |
| --- | --- | --- |
| [TP1](#tp1--maquetado-web) | Maquetado con HTML5 | `tp1` |
| [TP2](#tp2--estilos) | Identidad visual y CSS | `Tp2`, y la [reentrega](#reentrega) en `tp2-reentrega` |
| [TP3](#tp3--programación-backend-1) | Backend en PHP con MVC | `TP3-v3.0.0` |
| [TP4](#tp4--programación-frontend) | Componentes propios en JavaScript | `tp4` |
| [TP5](#tp5--programación-backend-2) | Base de datos, Twig y seguridad | `tp5` |

## Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| [`pawprints/frontend/`](pawprints/frontend/) | Raíz pública del sitio: front controller, [`css/`](pawprints/frontend/css/), [`js/`](pawprints/frontend/js/), [`img/`](pawprints/frontend/img/) y las maquetas del TP2 |
| [`pawprints/backend/`](pawprints/backend/) | El backend en PHP, fuera de la raíz pública ([arquitectura](#1-arquitectura)) |
| [`pawprints/backend/db/`](pawprints/backend/db/) | El SQL que crea la base y carga el catálogo ([TP5](#1-catálogo-en-una-base-de-datos-relacional)) |
| [`pawprints/backend/views/`](pawprints/backend/views/) | Las plantillas de Twig ([TP5](#4-vistas-en-twig)) |
| [`pawprints/backend/bin/`](pawprints/backend/bin/) | Scripts de línea de comandos: el alta del personal |
| `pawprints/backend/vendor/`, `pawprints/backend/cache/` | Lo que instala Composer y las plantillas compiladas: no se versionan |
| [`diseño/`](diseño/) | [SiteMap](diseño/SiteMap/), [wireframes](diseño/Wireframes/) y logo de la identidad corporativa |
| [`autores.txt`](autores.txt) | Nombre, apellido y legajo de cada integrante |
| [`VERSION`](VERSION) | Versión del proyecto, con versionado semántico |

Las cinco maquetas del TP2: [inicio](pawprints/frontend/index.html) · [catálogo](pawprints/frontend/catalogo.html) ·
[detalle de libro](pawprints/frontend/detalle-libro.html) · [reserva](pawprints/frontend/reserva.html) ·
[sobre nosotros](pawprints/frontend/sobre-nosotros.html).

## Cómo levantar el sitio

Requisitos:

| Software | Versión | Para qué |
| --- | --- | --- |
| PHP | 8.3 o superior, con `pdo_mysql` | El sitio y su servidor web incorporado (`php -S`) |
| MySQL | 8.4 | El catálogo, las reservas y el personal |
| [Composer](https://getcomposer.org/) | 2 | Instala Twig y arma el autoload de las clases |
| Git | cualquiera | Bajar el repositorio |

La guía se probó en un **Ubuntu 26.04 recién instalado** (PHP 8.5.4, MySQL 8.4.13, Composer
2.9.5, Twig 3.30.0) y en CachyOS (PHP 8.5.12, MySQL 8.4.11, Composer 2.11.2). Los comandos son para Ubuntu o Debian; en
otro sistema, sólo cambia la instalación del paso 1.

**1. Instalar lo necesario:**

```bash
sudo apt-get update
sudo apt-get install -y git php-cli php-mysql composer mysql-server
```

**2. Bajar el repositorio e instalar las dependencias:**

```bash
git clone https://github.com/cerberus-paw/pawprints_tps.git
cd pawprints_tps
composer install --working-dir=pawprints/backend
```

**3. Crear la base y cargar el catálogo.** [`esquema.sql`](pawprints/backend/db/esquema.sql) crea la
base `pawprints`, su usuario y las tablas, y [`libros.sql`](pawprints/backend/db/libros.sql) carga
los 30 libros. Se corren como root de MySQL, que en Ubuntu entra con `sudo` y sin contraseña:

```bash
sudo mysql < pawprints/backend/db/esquema.sql
sudo mysql < pawprints/backend/db/libros.sql
```

Si el root de MySQL tiene contraseña (en otros sistemas), es `mysql -u root -p < …`. Los dos
scripts no suponen nada de la máquina y se pueden volver a correr sin perder datos.

**4. Copiar la configuración:**

```bash
cp pawprints/backend/config/config.example.ini pawprints/backend/config/config.ini
```

El ejemplo ya tiene el usuario y la clave de la base que crea `esquema.sql`: para probar el sitio
no hace falta cambiar nada.

**5. Crear un usuario del personal**, para ver los pedidos y cargar libros. Pide el usuario, el
nombre y la contraseña (de al menos 8 caracteres), sin mostrarla:

```bash
php pawprints/backend/bin/crear-personal.php
```

**6. Levantar el sitio:**

```bash
php -S localhost:8080 -t pawprints/frontend
```

Abrir <http://localhost:8080/>. El personal ingresa en <http://localhost:8080/personal/ingresar>.
Para detener el servidor, `Ctrl+C`.

El único archivo de configuración es `pawprints/backend/config/config.ini`:

| Clave | Para qué | Valor para trabajar en una máquina propia |
| --- | --- | --- |
| `db.*` | Servidor, puerto, base, usuario y clave de MySQL | Los del ejemplo, que son los que crea `esquema.sql` |
| `app.entorno` | Cuánto detalle de un error ve el cliente, y si se guardan las plantillas compiladas | El ejemplo trae `"produccion"`. Con `"desarrollo"` la página de error agrega el detalle y un cambio en una plantilla se ve al recargar |
| `correo.transporte` | Qué se hace con cada correo | `"archivo"`, que viene por defecto: los guarda como `.eml` en `pawprints/backend/logs/correos/` en lugar de mandarlos |
| `correo.reservas` | A quién le llega el aviso de cada reserva | Cualquier dirección |
| `smtp.*` | Servidor, usuario y contraseña, sólo con `transporte = "smtp"` | Vacío |
| `open_library.*` | Las direcciones de la API de Open Library | Las del ejemplo (si faltan, se usan esas mismas) |

Si el puerto 8080 está ocupado, se usa otro en el mismo comando (`php -S localhost:8090 …`). Si
MySQL no está en `127.0.0.1:3306`, se cambian `db.servidor` y `db.puerto`.
El log (`pawprints/backend/logs/app.log`), los correos, las plantillas compiladas
(`pawprints/backend/cache/`) y las tapas que se cargan en <http://localhost:8080/libros/nuevo>
(`pawprints/frontend/img/tapas/`) quedan en la carpeta del repositorio: con `php -S` no hace falta
dar permisos a nada. Tampoco hay que tocar la configuración de PHP: la tapa acepta hasta 2 MB, que
es el `upload_max_filesize` que trae por defecto.

Para verificar que las rutas responden lo que corresponde (con el servidor andando):

```bash
for r in / /sobre-nosotros /catalogo "/catalogo?q=baez" /catalogo/csv /catalogo/json /libros/1 \
         /reserva /personal/ingresar /personal/pedidos /libros/nuevo /libros/9999 /xyz; do
  printf '%-22s %s\n' "$r" "$(curl -s -o /dev/null -w '%{http_code}' "http://localhost:8080$r")"
done
```

Las nueve primeras responden `200`; `/personal/pedidos` y `/libros/nuevo`, `303`, porque llevan al
ingreso del personal; y las dos últimas, `404`. Para ver una reserva de punta a punta, completar
el formulario en <http://localhost:8080/reserva>: el aviso al personal y la confirmación quedan
como dos `.eml` en `pawprints/backend/logs/correos/`, y la reserva aparece en
<http://localhost:8080/personal/pedidos> después de ingresar.

Para publicarlo en un servidor, ver el [punto 7 del TP3](#7-publicación) y la
[publicación del TP5](#publicación-1), que agrega MySQL y Composer.

## TP1 — Maquetado web

### 1. SiteMap

> Realizar un SiteMap del Sitio, planteando la jerarquía de las secciones y las páginas.

En [`diseño/SiteMap/SiteMap-PAWPrints.png`](diseño/SiteMap/SiteMap-PAWPrints.png). Tres secciones
cuelgan de la raíz (Inicio, Catálogo, Acerca de nosotros); Promociones depende de Inicio, y Libro
de Catálogo, con Reserva colgando de Libro. El contacto no es una página: es un bloque transversal
del footer.

### 2. Wireframes

> Diseñar wireframes low-fi en Figma para representar las pantallas principales del sitio web.

Los cinco están en [`diseño/Wireframes/`](diseño/Wireframes/), uno por pantalla. Las cinco
comparten encabezado y pie, que se maquetaron una vez y se replicaron idénticos.

### 3. Maquetado del sitio

> Maquetar el sitio web usando solo HTML5, siguiendo las pautas de los wireframes.

Las cinco páginas se maquetaron **sin una línea de CSS ni de JavaScript**: no había `<style>`,
`<link rel="stylesheet">`, atributos `style=`, `<script>` ni manejadores `on*`. Los estilos
llegaron recién en el TP2, y lo único que se agregó entonces al maquetado fueron los `<link>`.

Como no hay servidor hasta el TP3 no existen los `include`, así que encabezado y pie se repiten en
cada archivo. Se mantienen idénticos byte a byte, y lo único que cambia es el `aria-current="page"`
que marca la sección activa.

### 4. Elementos semánticos de HTML5

> Demostrar la correcta utilización de los elementos semánticos de HTML5. Refleje en cada sección los tags HTML que mejor consideren que se adaptan al contenido de la página a mostrar.

| Elemento | Por qué |
| --- | --- |
| `<header>` `<main>` `<footer>` | Landmarks del documento, hijos directos de `<body>` |
| `<nav>` | Los dos menús, cada uno con su `aria-label` porque al haber dos no se distinguirían |
| `<aside>` | El carrito: complementario y repetido, por eso queda fuera de `<main>` |
| `<search>` | Agrupa el buscador. Aporta el rol por sí solo, así que el `<form>` no lleva `role="search"` |
| `<article>` | Fichas de libro, eventos y promociones: se sostienen fuera de contexto |
| `<section>` | Agrupaciones temáticas, siempre con encabezado |
| `<figure>` / `<figcaption>` | Imágenes con su descripción |
| `<address>` | Datos de contacto del sitio, en el pie |
| `<time datetime>` | Fechas de eventos y fundación, en ISO 8601 |
| `<data value>` | Precios: valor numérico sin perder el formato legible |
| `<dl>` `<dt>` `<dd>` | Pilares de la empresa: pares nombre–descripción |
| `<abbr>` `<small>` `<strong>` | Asterisco de campo obligatorio, letra chica legal, destaque real |

`aria-current="page"` marca el ítem activo: es el equivalente semántico del resaltado del
wireframe, y el CSS del TP2 se cuelga de ese atributo. Todas las imágenes llevan `alt`, cada
`<input>` su `<label>`, y los encabezados no saltan niveles.

### 5. Formulario de reserva

> Crear un formulario de reserva de libro para demostrar el uso adecuado de los formularios HTML, utilizando los tags y atributos que considere que mejor se adapten al tipo de dato del campo, para facilitar la validación.

En [`pawprints/reserva.html`](pawprints/frontend/reserva.html), con los campos agrupados en tres
`<fieldset>`.

| Campo | Tipo | Validación |
| --- | --- | --- |
| Nombre | `text` | `required`, `maxlength="100"` |
| Correo | `email` | `required`, formato, `maxlength="254"` |
| Teléfono | `tel` | `required`, `pattern`, `maxlength="20"` |
| Libro | `<select>` | `required`, lista cerrada del catálogo |
| Cantidad | `number` | `required`, `min="1"`, `max="5"` |
| Comentarios | `<textarea>` | Opcional, `maxlength="500"` |

Los tipos se eligieron para que **la validación la haga el navegador sin JavaScript**. El libro se
elige con un `<select>` y no con texto libre, para garantizar un identificador conocido y evitar
errores de tipeo; la primera opción es un `<option value="" disabled selected>` que guía sin ser un
valor válido. El `<form>` usa `method="post"` porque transmite datos personales que no deben quedar
en la URL ni en el historial. Como indica el enunciado, **no se implementa el procesamiento de la
reserva**.

### Funcionalidades del sitio

| Funcionalidad pedida | Dónde |
| --- | --- |
| Presentación de la librería y sus servicios | [`index.html`](pawprints/frontend/index.html) |
| Tienda en línea y tienda física | [`index.html`](pawprints/frontend/index.html): un enlace de acción por canal |
| Lista de libros con nombre, autor, imagen, precio y descripción | [`catalogo.html`](pawprints/frontend/catalogo.html) |
| Cada libro como tarjeta con opción de ver más | [`catalogo.html`](pawprints/frontend/catalogo.html) |
| Descripción completa, autor y botón de compra o reserva | [`detalle-libro.html`](pawprints/frontend/detalle-libro.html) |
| Formulario de reserva | [`reserva.html`](pawprints/frontend/reserva.html) |
| Promociones, eventos y novedades destacados | [`index.html`](pawprints/frontend/index.html) |
| Historia, misión y servicios a la comunidad | [`sobre-nosotros.html`](pawprints/frontend/sobre-nosotros.html) |
| Dirección, teléfono, correo y redes | Pie de las cinco páginas |

### Decisiones tomadas

- **Carrito.** El wireframe muestra un contador en "2". Se resolvió como enlace de fragmento
  `#carrito` a un `<aside>` de la misma página. El contador se eliminó: afirmaba un estado que el
  sitio no puede tener sin cliente ni servidor. El panel queda vacío hasta el TP3.
- **Carrusel.** Las recomendaciones son un carrusel en el wireframe; necesita JavaScript, así que
  se maquetaron como lista. El comportamiento llega en el TP4, que pide implementarlo.
- **Íconos.** Lupa, carrito y redes van como texto: sin CSS un ícono no se interpreta, y el texto
  es lo accesible.
- **Redes sociales.** Las cuentas no existen, así que se listan sin `href`, para no dejar enlaces
  rotos contra dominios reales.
- **Imágenes.** Viven en [`pawprints/img/`](pawprints/frontend/img/), guardadas en el repositorio y
  referenciadas con rutas relativas para no depender de servicios externos. En el TP1 eran
  marcadores generados; hoy son fotografías de Wikimedia Commons, con su autor y su licencia en
  [`img/CREDITOS.md`](pawprints/frontend/img/CREDITOS.md). Las seis portadas se compusieron sobre esas
  fotos con la tipografía del sitio. Todas son provisorias, hasta que existan fotos de la
  librería.
- **Foto del autor.** Salvador Baez es un personaje inventado, así que la ficha muestra su
  escritorio y no un retrato: una cara real le atribuiría una identidad que no es la suya.

## TP2 — Estilos

> Tomando de base las maquetaciones presentadas, el ejercicio consiste en agregar el contenido CSS necesario para lograr que el maquetado se vea tal como se diseñaron los Wireframes. En caso de ser necesario, ajustar las características de los mismos para que se adapten al manual de identidad corporativa. Tener en cuenta, asimismo, generar el código necesario para que las pantallas se adapten a las versiones mobile, desktop y de impresión.

Se eligió la **Opción Violeta** del manual de identidad
([`diseño/PAWPrints OpcionVioleta.svg`](diseño/PAWPrints%20OpcionVioleta.svg)): violeta `#5C068C`
sobre blanco, con una escala derivada de ese color para hovers, fondos y bordes. El ícono va
arriba a la izquierda en las cinco páginas, recortado de ese mismo archivo a
[`img/pawprints-icono.svg`](pawprints/frontend/img/pawprints-icono.svg).

Del maquetado del TP1 solo se tocaron dos cosas: los `<link>` del `<head>` y una clase en `<body>`
que identifica la página. Todo lo demás se estila con selectores estructurales y semánticos
(`header > p:first-child`, `nav a[aria-current="page"]`, `:nth-of-type`), sin ensuciar el HTML con
clases de presentación.

| Hoja | Alcance |
| --- | --- |
| [`css/base.css`](pawprints/frontend/css/base.css) | Reset, tipografías y variables globales en `:root` |
| [`css/componentes.css`](pawprints/frontend/css/componentes.css) | Lo compartido: header, nav, buscador, carrito, footer y botones |
| [`css/inicio.css`](pawprints/frontend/css/inicio.css) | Hero, libros recomendados, promociones y eventos |
| [`css/sobre-nosotros.css`](pawprints/frontend/css/sobre-nosotros.css) | Hero full-bleed, historia, servicios y ubicación |
| [`css/catalogo.css`](pawprints/frontend/css/catalogo.css) | Buscador, barra de filtros, tarjetas de libro y paginado |
| [`css/detalle-libro.css`](pawprints/frontend/css/detalle-libro.css) | Ficha del libro, reseña del autor y recomendaciones |
| [`css/reserva.css`](pawprints/frontend/css/reserva.css) | Formulario y tarjeta de resumen del libro |
| [`css/print.css`](pawprints/frontend/css/print.css) | Versión de impresión, común a todas las páginas |

**Desktop y mobile.** Tres puntos de corte — 1024 px (el sitio pasa a una columna), 768 px
(tablet y teléfono: el menú se vuelve deslizable y el buscador baja de fila) y 480 px (ajustes
finos de las tarjetas).

**Impresión.** [`print.css`](pawprints/frontend/css/print.css) se carga con `media="print"`: pasa la paleta
a blanco y negro, fija `@page` en A4, evita cortar tarjetas entre hojas, oculta buscador, carrito y
mapas, y expande los enlaces con su URL entre paréntesis.

### Reentrega

La corrección del TP2 marcó dos cosas, que quedaron arregladas en la 5.1.2 (etiqueta
`tp2-reentrega`):

- **Tipografía.** Los títulos estaban en EB Garamond, que el manual no admite. La Opción Violeta pide
  **Argentum Sans** y acepta **Montserrat** como equivalente. Argentum Sans no está en Google Fonts,
  así que el sitio carga Montserrat, sólo con los pesos del manual (Light, Regular, Medium,
  Semibold y Bold), y la deja como primera opción por si Argentum Sans está instalada
  ([`base.css`](pawprints/frontend/css/base.css)). Los encabezados van en Semibold, el peso
  principal del manual, y los títulos grandes en Bold. Las tapas de los libros también llevaban
  el título y «PAWPrints» en Garamond: se recompusieron las 30 en Montserrat con
  [`componer-tapas.py`](diseño/tapas/componer-tapas.py).
- **`autores.txt`.** En la etiqueta `Tp2` todavía decía «Trabajo Práctico Nº 1». Como el repositorio
  es uno solo para los cinco TPs, el de la raíz ya no nombra un TP: dice «PAWPrints — Trabajos
  Prácticos» y lista a los cuatro integrantes.

La etiqueta `Tp2` queda donde estaba, con lo que se entregó en su momento; la reentrega es una
etiqueta nueva y no mueve las anteriores.


## TP3 — Programación Backend 1

### 1. Arquitectura

> Defina e implemente una arquitectura preliminar para su aplicación web. Tenga en cuenta que algunas de las problemáticas comunes de las aplicaciones como:
>
> - análisis de la peticiones HTTP;
> - mapeo de URLs en funcionalidades de la aplicación;
> - generación de las respuestas HTTP;
> - generación de registros;
> - persistencia;
> - configuración;
> - generación de diferentes representaciones de la información (documentos HTML, PDF, imágenes, archivos XML, etc.)
>
> Para cada una de ellas, defina a qué módulo de su arquitectura se corresponden. Para tomar ideas, puede valerse de las Recomendaciones de Estándares de PHP definidas por el PHP Framework Interop Group.

PHP con patrón MVC y un **front controller**: todos los pedidos entran por un único script y
recorren el núcleo hasta el controlador de la página. El sitio está dividido en dos carpetas:

- [`pawprints/frontend/`](pawprints/frontend/) es la **raíz pública** del servidor: lo que el
  navegador recibe tal cual (CSS, imágenes y las maquetas del TP2) y el front controller,
  [`index.php`](pawprints/frontend/index.php).
- [`pawprints/backend/`](pawprints/backend/) queda **fuera** de la raíz pública, así que el
  código, las plantillas, la configuración y los logs no se pueden pedir por URL.

```text
pawprints/backend/
├── bootstrap.php      autoload PSR-4: PawPrints\ → src/
├── routes.php         la tabla de rutas del sitio
├── config/            config.example.ini, que se copia a config.ini
├── logs/              app.log
├── data/              los datos del TP3, en JSON
├── views/             plantillas de Twig: la base, parciales, macros y correos/
└── src/
    ├── App.php        el recorrido de cada pedido
    ├── Core/          lo transversal: no sabe nada de libros
    ├── Controllers/   uno por página
    └── Models/        entidades y repositorios
```

Cada pedido hace el mismo recorrido, en [`App::handle()`](pawprints/backend/src/App.php):
`Request` → `Router` → controlador (que usa los modelos y una vista) → `Response`, y una línea
en el log.

| Problemática | Módulo | Qué resuelve |
| --- | --- | --- |
| Análisis de las peticiones HTTP | [`Core/Request`](pawprints/backend/src/Core/Request.php) | Método, ruta, query (GET) y campos del formulario (POST). Los controladores no leen `$_GET`, `$_POST` ni `$_SERVER` |
| Mapeo de URLs | [`Core/Router`](pawprints/backend/src/Core/Router.php) y [`routes.php`](pawprints/backend/routes.php) | Método + ruta → controlador, con parámetros en la ruta (`/libros/{id}`). 404 si la ruta no existe y 405 con `Allow` si existe con otro método |
| Generación de las respuestas HTTP | [`Core/Response`](pawprints/backend/src/Core/Response.php) | Estado, cabeceras y cuerpo: HTML, texto, redirección o descarga. El controlador la devuelve en lugar de hacer `echo` y `header()` |
| Generación de registros | [`Core/Logger`](pawprints/backend/src/Core/Logger.php) | `logs/app.log` con los niveles y métodos de PSR-3: una línea por pedido y el detalle de cada error |
| Persistencia | [`Core/JsonRepository`](https://github.com/cerberus-paw/pawprints_tps/blob/TP3/pawprints/backend/src/Core/JsonRepository.php) y [`Models/`](pawprints/backend/src/Models/) | Cada repositorio lee su archivo de `data/`. En el TP5 pasa a PDO detrás de los mismos métodos |
| Configuración | [`Core/Config`](pawprints/backend/src/Core/Config.php) y [`config.example.ini`](pawprints/backend/config/config.example.ini) | Entorno, zona horaria, log y correo de las reservas, en un `.ini` que no se versiona |
| Representaciones de la información | [`Core/View`](pawprints/backend/src/Core/View.php) con [`views/`](pawprints/backend/views/), y [`Core/Csv`](pawprints/backend/src/Core/Csv.php) | HTML con plantillas PHP (Template View) y CSV para el catálogo. Un PDF o un XML serían otra clase al lado: el controlador elige la representación |

#### Decisiones

- **Sin dependencias de terceros.** En la clase práctica se pidió trabajar con lo mínimo, así
  que el autoload ([`bootstrap.php`](pawprints/backend/bootstrap.php)) y el logger están hechos a
  mano. Siguen PSR-4 y la interfaz de PSR-3: cuando el TP5 sume Composer para Twig, su autoload y
  Monolog los reemplazan sin tocar el resto.
- **URLs.** Lo que identifica un recurso va en la ruta (`/libros/3`); la búsqueda, los filtros y
  el paginado, en la query (`/catalogo?q=borges&pagina=2`), porque son la misma página vista de
  otra forma.
- **Errores.** Un controlador que no encuentra lo que le piden lanza `HttpException::notFound()`.
  Todos los errores terminan en [`App::errorResponse()`](pawprints/backend/src/App.php), que arma
  la página de error y deja el detalle en el log ([punto 6](#6-errores)).
- **Maquetas.** Las cinco páginas `.html` del TP2 siguen en `frontend/` como el maquetado que se
  entregó entonces, pero ya ninguna ruta las usa: las cinco pantallas se sirven desde su
  controlador. El `MaquetaController` provisorio se borró junto con sus rutas.

Requiere PHP 8.1 o superior. Los pasos para levantarlo están en [Cómo levantar el
sitio](#cómo-levantar-el-sitio). El ejemplo de `config.ini` viene con `entorno = "produccion"`: para
ver el detalle de los errores mientras se trabaja, cambiarlo a `"desarrollo"`.

### 4. Catálogo

| Ruta | Qué hace |
| --- | --- |
| `GET /catalogo` | El listado. La búsqueda, los filtros, el orden y la página van en la query |
| `GET /catalogo/csv` | El mismo listado, con los mismos filtros y sin paginar, para abrir en una planilla |
| `GET /libros/{id}` | La ficha del libro, con el botón que lleva a `/reserva?libro={id}` |

[`CatalogoController`](pawprints/backend/src/Controllers/CatalogoController.php) atiende las tres.
[`Models/LibroRepository`](pawprints/backend/src/Models/LibroRepository.php) resuelve la búsqueda,
los filtros y el orden sobre [`data/libros.json`](https://github.com/cerberus-paw/pawprints_tps/blob/TP3/pawprints/backend/data/libros.json), y
[`Models/AutorRepository`](pawprints/backend/src/Models/AutorRepository.php) trae la reseña del
autor para la ficha. Las vistas son [`catalogo`](pawprints/backend/views/catalogo.html.twig) y
[`libro`](pawprints/backend/views/libro.html.twig).

**Qué se puede pedir.** Todo viaja en la query, así que cualquier vista del catálogo es un enlace
que se puede compartir, y los formularios de la página conservan en campos ocultos lo que no
cambian:

| Control | Parámetro | Qué hace |
| --- | --- | --- |
| Buscador | `q` | Texto libre sobre título, autor, género e ISBN. Sin tildes y sin distinguir mayúsculas (`ficcion` encuentra «Ficción»); el ISBN se encuentra con guiones o sin ellos |
| Categorías | `genero` | Un género exacto, con la cantidad de libros al lado |
| Formato | `formato` | Tapa dura, tapa blanda o digital |
| Rango de precio | `precio_desde`, `precio_hasta` | Montos en pesos, inclusivos. Vacío es «sin límite»; si el mínimo supera al máximo, el filtro no se aplica |
| Ordenar por | `orden` | `recomendados` (el orden del catálogo), y `titulo`, `autor` o `precio` con `-asc` o `-desc` |
| Libros por página | `por_pagina` | `4` (la de por defecto), `8`, `12` o `24`. Cualquier otro valor cae en la de por defecto. Desde el TP5 son `6`, `12` y `24` ([por qué](#revisión-de-las-vistas)) |
| Paginado | `pagina` | Desde 1. Cuántas hay depende de `por_pagina` |

**Lo que no existe.** Un libro cuyo id no está en el catálogo, un id que no es un número y una
página del catálogo más allá de la última responden `404` con
[`HttpException::notFound()`](pawprints/backend/src/Core/HttpException.php). Una búsqueda sin
resultados, en cambio, responde `200`: la página existe y lo que hay para decir es que no se
encontró nada, con un enlace para volver al catálogo completo.

#### Decisiones

- **Una opción por filtro.** El wireframe mostraba casillas, pero
  [`Core/Request`](pawprints/backend/src/Core/Request.php) descarta los parámetros que llegan como
  arreglo (`?genero[]=…`), así que los filtros son botones de radio: una opción por filtro, más la
  de «todas». Filtrar por varios géneros a la vez queda para cuando haya base de datos.
- **Una página que no existe es un 404; una búsqueda vacía, no.** Un `?pagina=7` escrito a mano o
  un enlace viejo no tienen que parecer un catálogo que se quedó sin libros.
- **La cantidad por página es una lista cerrada, y un valor cualquiera no es un error.** `4`, `8`,
  `12` o `24`; cualquier otra cosa cae en la de por defecto, igual que un orden desconocido, porque
  cuántos registros se ven es una forma de mirar el listado y no otro recurso. Que la lista sea
  cerrada evita además que un `?por_pagina=` escrito a mano se traiga el catálogo entero en un solo
  pedido. Cambiarla vuelve a la página 1: con otra cantidad por página, la página 3 de antes ya no
  es la misma.
- **El CSV es otra ruta y no un parámetro.** `/catalogo/csv` identifica a la otra representación
  del mismo recurso, igual que `/libros/{id}` identifica a un libro; la query sigue siendo para
  filtrar. Se descarga con la búsqueda y los filtros puestos, pero sin paginar: en una planilla las
  páginas no significan nada. Lo arma [`Core/Csv`](pawprints/backend/src/Core/Csv.php) y viaja con
  `Content-Disposition`, con la marca de orden de bytes que necesita Excel para las tildes.
- **Sin punto en la ruta del CSV.** `/catalogo.csv` sería más natural, pero el servidor de
  desarrollo de PHP (`php -S`) trata cualquier ruta con extensión como un archivo estático y
  responde `404` sin llegar al front controller.
- **El repositorio devuelve el libro completo.**
  [`CatalogoDeLibros`](pawprints/backend/src/Models/CatalogoDeLibros.php) —la interfaz de la que
  depende la reserva— declara `id`, `titulo`, `autor` y `precio`; el repositorio devuelve además
  género, ISBN, formato, stock y descripción. La reserva usa las cuatro que necesita y el catálogo,
  el resto.
- **Sin `mb_*` ni `iconv`.** Sacar las tildes para comparar se hace con `strtr`, para no depender
  de extensiones que el hosting del punto 7 puede no tener instaladas.
- **Cuatro libros por página.** El catálogo tiene los seis libros del maquetado, así que con cuatro
  por página el paginado se ve y se puede probar. Es una constante del repositorio
  (`LibroRepository::POR_PAGINA`).
- **Los autores, aparte.** La reseña del autor vive en
  [`data/autores.json`](pawprints/backend/data/autores.json) y no en cada libro, porque un autor
  escribe varios libros y su reseña es una sola. El que todavía no tiene foto muestra sólo el texto.

### 5. Reserva
| Ruta | Qué hace |
| --- | --- |
| `GET /reserva` | El formulario. Con `?libro=3` llega con ese libro elegido: es a donde apunta el botón del detalle |
| `POST /reserva` | Valida, manda los correos y redirige con `303` a la confirmación. Si hay errores, vuelve al formulario con `422` |
| `GET /reserva/confirmacion` | La página de reserva recibida |

[`ReservaController`](pawprints/backend/src/Controllers/ReservaController.php) recibe el
formulario; [`Models/Reserva`](pawprints/backend/src/Models/Reserva.php) lo valida, y sólo existe
si es válida; las vistas [`reserva`](pawprints/backend/views/reserva.html.twig) y
[`correos/`](pawprints/backend/views/correos/) generan la página y el texto de cada correo.

**Validaciones.** El navegador valida primero con los atributos del TP1 (por eso se sacó el
`novalidate` de la maqueta), y el servidor vuelve a validar todo, porque lo del navegador se
saltea mandando el POST a mano:

| Campo | En el servidor |
| --- | --- |
| Nombre | Obligatorio, hasta 100 caracteres. Los espacios y saltos de línea se juntan en uno |
| Correo | Obligatorio, hasta 254 caracteres, `FILTER_VALIDATE_EMAIL` |
| Teléfono | Obligatorio, el mismo `pattern` del HTML y de 7 a 15 dígitos |
| Libro | Un id que exista en el catálogo: el desplegable se puede reemplazar a mano |
| Cantidad | Entero de 1 a 5 |
| Comentarios | Opcional, hasta 500 caracteres |

Además, ningún campo admite UTF-8 mal formado ni caracteres de control. Un error se muestra al
lado de su campo (`aria-invalid` y `aria-describedby`, así el lector de pantalla lo lee al
enfocarlo) y en un resumen arriba, con lo que la persona ya había escrito.

**Los correos.** Van dos, en texto plano. Al personal (`correo.reservas`), con `Reply-To` del
cliente, para que responder le escriba directo. Al cliente, una confirmación con `Reply-To` del
personal. La reserva no se guarda en ningún lado, así que si el aviso al personal no sale la
reserva se perdería: el cliente vuelve al formulario, con sus datos, y un aviso para que pruebe
de nuevo (`503`). Si falla sólo la confirmación, la reserva sigue adelante y queda en el log.

El envío está en [`Core/Mailer`](pawprints/backend/src/Core/Mailer.php), con dos transportes que
se eligen en `config.ini`:

- `transporte = "archivo"`, para desarrollo: [`FileMailer`](pawprints/backend/src/Core/FileMailer.php)
  guarda cada correo como `.eml` en `backend/logs/correos/`, que se abre con cualquier cliente de
  correo. No hace falta ninguna cuenta para probar la reserva.
- `transporte = "smtp"`, para el sitio publicado: [`SmtpMailer`](pawprints/backend/src/Core/SmtpMailer.php),
  un cliente SMTP con STARTTLS y `AUTH LOGIN`, con los datos de la sección `[smtp]`. Con Gmail:
  `smtp.gmail.com`, puerto 587, `"tls"`, y una [contraseña de aplicación](https://myaccount.google.com/apppasswords).

#### Decisiones

- **SMTP a mano y no `mail()`.** `mail()` depende de que el servidor tenga `sendmail`
  configurado, y la mayoría de los hostings no lo tiene. PHPMailer resolvería lo mismo, pero el
  TP3 va sin dependencias de terceros.
- **Inyección de cabeceras.** El nombre y el correo del cliente van en las cabeceras `To` y
  `Reply-To`: con un salto de línea adentro podrían agregar un `Bcc` a cualquiera. La validación
  no los deja pasar, y [`Email`](pawprints/backend/src/Core/Email.php) rechaza igual cualquier
  cabecera que tenga uno.
- **Abuso del formulario.** Como el sitio le manda un correo a la dirección que se escriba, el
  formulario podría usarse para mandarle correos a terceros. Por eso la confirmación no repite
  los comentarios, y un campo oculto hace de trampa para bots: si llega completo, la reserva se
  descarta sin avisarle al bot.
- **Datos personales.** El log registra el libro y la cantidad de cada reserva, pero no el nombre,
  el correo ni el teléfono.
- **Catálogo.** La reserva depende de
  [`CatalogoDeLibros`](pawprints/backend/src/Models/CatalogoDeLibros.php), una interfaz con
  `todos()` y `porId()` que implementa el repositorio de libros del punto 4.

### 6. Errores

Todo error del sitio termina en la misma página, con el menú y el pie en su lugar, y con el estado
HTTP que corresponde:

| Estado | Cuándo | Qué dice |
| --- | --- | --- |
| `404` | Una ruta que no existe, un libro o una página del catálogo inexistentes | «Página no encontrada», con el mensaje de quien lanzó el error («No encontramos ese libro») |
| `405` | La ruta existe, pero con otro método (un `POST /catalogo`). Lleva la cabecera `Allow` | «Ese pedido no se puede hacer acá» |
| `500` | Cualquier error nuestro | «Algo se rompió de nuestro lado», con una referencia para encontrarlo en el log |

[`App::errorResponse()`](pawprints/backend/src/App.php) es el único lugar por donde salen: elige
el estado, registra lo que haya que investigar y arma la página con la vista
[`error`](pawprints/backend/views/error.html.twig) y
[`css/error.css`](pawprints/frontend/css/error.css). Los mensajes de cada estado están en
`App::MENSAJES`, y una [`HttpException`](pawprints/backend/src/Core/HttpException.php) puede traer
el suyo, más preciso.

**Lo que el cliente no ve.** Con `app.entorno = "produccion"` en
[`config.ini`](pawprints/backend/config/config.example.ini), la página de error no tiene más que el
estado, el mensaje y la referencia: ni la clase de la excepción, ni el archivo, ni la línea, ni la
traza, ni una ruta del servidor. Todo eso va a `logs/app.log`, que está fuera de la raíz pública y
no se puede pedir por URL. Con `app.entorno = "desarrollo"`, la misma página agrega el detalle
abajo, para no tener que ir a buscar el log en cada vuelta. Cualquier otro valor, o la clave
ausente, cuenta como producción: el detalle sólo aparece si se lo pide explícitamente.

**Lo que PHP no manda por ese camino.**
[`Core/ErrorHandler`](pawprints/backend/src/Core/ErrorHandler.php) se registra antes de que la
aplicación arranque y tapa los tres agujeros que quedaban:

| | Antes | Ahora |
| --- | --- | --- |
| Un aviso (`Undefined array key`, una división por cero) | Se imprimía en medio del HTML con la ruta del archivo | Se convierte en `ErrorException` y sale como cualquier otro error, por la página de error |
| Una excepción fuera del pedido (falta `config.ini`) | El error de PHP, en pantalla | Al log, y un `500` genérico |
| Un fatal (memoria agotada, un `require` que no existe) | Lo imprimía PHP y terminaba | Al log, y un `500` en texto plano |

#### Decisiones

- **`display_errors` apagado siempre, en los dos entornos.** Cuánto se muestra lo decide la página
  de error, que sabe escapar lo que imprime y dónde ponerlo; un aviso impreso por PHP sale en
  cualquier parte del HTML. De paso, el manejo de errores no depende del `php.ini` del servidor
  donde se publique, que es el punto 7. Por lo mismo se fuerza `zend.exception_ignore_args`: la
  traza no lleva los argumentos de cada llamada, que podrían ser los datos de una reserva.
- **En producción el detalle no se oculta: no se genera.** Esconderlo con CSS lo deja igual en el
  código fuente, a un «ver código» de distancia.
- **Una referencia de seis dígitos.** La misma que se le muestra a la persona queda en la entrada
  del log, así se puede encontrar el error del que vino a hablar sin pedirle que explique nada. No
  dice nada por sí sola, y por eso puede mostrarse.
- **Un `4xx` no se registra aparte.** Es parte del uso normal del sitio —un enlace viejo, una
  dirección escrita a mano— y ya queda en la línea que `App::handle()` escribe por cada pedido. Un
  `5xx` sí, con la traza.
- **El fatal responde en texto plano.** Cuando se llega al manejador de apagado, puede haber sido
  justamente la vista, el autoload o el logger lo que falló: ese `500` no usa nada del núcleo, para
  no fallar mientras se responde un error. Antes descarta los búferes abiertos, así no sale media
  página pegada al mensaje.
- **El `@` se respeta.**
  [`Config`](pawprints/backend/src/Core/Config.php) y
  [`Logger`](pawprints/backend/src/Core/Logger.php) lo usan a propósito para encargarse ellos del
  `.ini` mal escrito o del log sin permisos, así que un aviso silenciado no se convierte en
  excepción.
- **Lo que un controlador imprima por su cuenta** (un `var_dump` olvidado) se muestra en desarrollo
  y se descarta en producción: nadie revisó qué tiene adentro.

### 7. Publicación

> Publique su aplicación web de forma que sea accesible a través de Internet.

**<https://3-23-199-91.sslip.io>**, con HTTPS (certificado de Let's Encrypt) y la versión `3.0.0`.
`sslip.io` es un DNS público que resuelve `3-23-199-91.sslip.io` a la IP `3.23.199.91`, la IP fija
(Elastic IP) del servidor, así que el sitio tiene nombre sin registrar un dominio.

| | |
| --- | --- |
| Servidor | Instancia EC2 de AWS (`t3.micro`, 1 GB, región `us-east-2`), con IP elástica |
| Sistema operativo | Ubuntu 26.04.1 LTS |
| Software | Apache 2.4 con `mod_php`, PHP 8.5, Git y Certbot (los paquetes de Ubuntu) |
| Red | Security group con el 22 (SSH), el 80 y el 443; el 80 redirige a HTTPS |
| Sistema | SSH sólo con clave, `fail2ban` en el SSH y actualizaciones de seguridad automáticas |

Comandos que se corrieron en el servidor, como `ubuntu`:

```bash
sudo apt-get update
sudo apt-get install -y apache2 libapache2-mod-php php-cli git certbot python3-certbot-apache fail2ban unattended-upgrades

sudo git clone --branch TP3 https://github.com/mnomico/paw_tps.git /var/www/pawprints
cd /var/www/pawprints
sudo cp pawprints/backend/config/config.example.ini pawprints/backend/config/config.ini
sudo chown -R www-data:www-data pawprints/backend/logs
```

Archivos de configuración que se modificaron:

| Archivo | Cambio |
| --- | --- |
| `pawprints/backend/config/config.ini` | Copia del ejemplo, que ya trae `entorno = "produccion"`. Para el correo, `transporte = "smtp"` y, en `[smtp]`, `usuario` y `clave` (una contraseña de aplicación de Gmail); `[correo] remitente` tiene que ser esa misma cuenta |
| `/etc/apache2/sites-available/pawprints.conf` | El sitio, que reemplaza al de Apache por defecto (`a2dissite 000-default`, `a2ensite pawprints`) |
| `/etc/php/8.5/apache2/conf.d/99-pawprints.ini` | `pcre.jit=0` |
| `/etc/apache2/conf-available/seguridad-pawprints.conf` | `ServerTokens Prod` y `ServerSignature Off`, para que Apache no diga su versión |

El sitio de Apache, con `frontend/` como raíz pública (el backend, la configuración y los logs
quedan afuera) y el front controller atendiendo todo lo que no sea un archivo:

```apache
<VirtualHost *:80>
    ServerName 3-23-199-91.sslip.io
    DocumentRoot /var/www/pawprints/pawprints/frontend
    <Directory /var/www/pawprints/pawprints/frontend>
        Require all granted
        Options -Indexes
        FallbackResource /index.php
    </Directory>
</VirtualHost>
```

`pcre.jit=0` es necesario en este sistema: Apache corre con la escritura y la ejecución de memoria
separadas, y el JIT de las expresiones regulares no puede reservar memoria ejecutable. Sin esa
línea, PHP avisa, el manejador de errores del [punto 6](#6-errores) lo convierte en excepción y
todas las rutas dan `500`.

HTTPS y el redireccionamiento desde el puerto 80 los configura Certbot, que además renueva el
certificado solo:

```bash
sudo a2dissite 000-default && sudo a2ensite pawprints && sudo a2enmod headers
sudo certbot --apache -d 3-23-199-91.sslip.io --redirect
```

En el sitio con HTTPS se agregan las cabeceras `Strict-Transport-Security` y
`X-Content-Type-Options: nosniff`.

Para actualizar el sitio con una versión nueva:

```bash
cd /var/www/pawprints && sudo git pull --ff-only
```

Cómo se comprobó que anda (desde otra máquina):

```bash
curl -sI http://3-23-199-91.sslip.io/               # 301 a https
for r in / /sobre-nosotros /catalogo "/catalogo?q=baez" /catalogo/csv /libros/1 /reserva; do
  printf '%-22s %s\n' "$r" "$(curl -s -o /dev/null -w '%{http_code}' "https://3-23-199-91.sslip.io$r")"
done                                                 # todas 200
curl -s -o /dev/null -w '%{http_code}\n' https://3-23-199-91.sslip.io/libros/9999   # 404
curl -s -o /dev/null -w '%{http_code}\n' https://3-23-199-91.sslip.io/backend/config/config.ini   # 404
```

## TP4 — Programación Frontend

### JavaScript del sitio

Todo el JavaScript es propio, sin librerías de terceros, y está en
[`pawprints/frontend/js/`](pawprints/frontend/js/), dentro de la raíz pública:

- [`js/componentes/`](pawprints/frontend/js/componentes/): los componentes reutilizables, uno por
  archivo. Cada uno es un módulo ES que exporta una clase y recibe el elemento sobre el que
  trabaja; no sale a buscar nada por su cuenta en el documento.
- [`js/paginas/`](pawprints/frontend/js/paginas/): un archivo por página, que importa los
  componentes y los inicializa sobre sus elementos.

Cada controlador dice qué script necesita su página con `extraJs`, igual que hace con las hojas de
estilo en `extraCss`, y la [plantilla base](pawprints/backend/views/base.html.twig) lo carga con
`<script type="module">`. Por ejemplo, el inicio:

```php
'extraCss' => ['inicio.css', 'carrusel.css'],
'extraJs' => ['paginas/inicio.js'],
```

```js
import { Carrusel } from '../componentes/carrusel.js';

new Carrusel(document.querySelector('.page-inicio .carrusel'));
```

No hay JavaScript dentro de las vistas: ni `<script>` con código ni atributos como `onclick`.

#### Decisiones

- **Mejora progresiva.** El HTML que arma el servidor funciona solo y el JavaScript lo mejora. Si
  el script falla, tarda o está desactivado, la página se sigue viendo y usando como en el TP3: el
  inicio muestra la primera foto en lugar del carrusel.
- **Módulos ES.** Cada archivo declara lo que importa, así que no hay variables globales ni un
  orden de carga que respetar. Además se ejecutan diferidos: pueden ir en el `<head>` sin frenar el
  dibujo de la página.

### 1. Carrusel

> Implementar una librería que permita convertir un listado de imágenes en slides (diapositivas) de imágenes de tipo "carousel". Debe cumplir con las reglas del Diseño Responsivo y deberá contar con diferentes efectos de transición en el pasaje de imágenes (3 como mínimo). Además, se debe mostrar una barra de progreso que muestre el avance (porcentual) de la descarga de las imágenes de tal manera que cuando llegue al 100% empiece a animarse la muestra de imágenes. Las diapositivas deben poder pasarse por thumbs, por botones, por swipe y presionando las teclas de las flechas.
>
> Solo recibirá como parámetro el contenedor de las imágenes y debe permitir trabajar dentro del contenedor y ocupando todo el viewport redimensionando las imágenes para tal fin.

La librería es [`carrusel.js`](pawprints/frontend/js/componentes/carrusel.js), con sus estilos en
[`carrusel.css`](pawprints/frontend/css/carrusel.css). En el [inicio](pawprints/backend/views/inicio.html.twig)
ocupa el recuadro «Imagen del lugar» del wireframe, con fotos de la librería.

Se usa con `new Carrusel(contenedor)`, donde el contenedor tiene las `<img>`:

```html
<div class="carrusel" data-transicion="fundido" data-elegir-transicion aria-label="Fotos de la librería">
  <img src="/img/local.jpg" alt="…">
  <img src="/img/clientes.jpg" alt="…">
</div>
```

| Pide el enunciado | Cómo se resolvió |
| --- | --- |
| Sólo recibe el contenedor | Las opciones se leen de los atributos del contenedor: `data-transicion`, `data-intervalo` (milisegundos entre foto y foto, 5000 por defecto) y `data-elegir-transicion` |
| Tres transiciones | `fundido`, `deslizar` y `zoom`. Cada una es una clase de CSS; el JS sólo marca qué foto entra y cuál sale. Con `data-elegir-transicion`, un desplegable «Efecto» las cambia en vivo |
| Barra de progreso | Un `<progress>` tapa la foto y muestra el porcentaje de imágenes descargadas, con los eventos `load` y `error` de cada una. Al llegar al 100 % desaparece y arranca el pase automático |
| Thumbs | Una miniatura por foto; la actual se marca con `aria-current` |
| Botones | Anterior y siguiente sobre la foto |
| Swipe | Pointer Events: un arrastre horizontal de más de 50 px, con el dedo o con el mouse, cambia de foto |
| Flechas del teclado | ← y → con el foco en el carrusel |
| Dentro del contenedor o en todo el viewport | Dentro del contenedor, la foto lo llena (`object-fit: cover`). El botón ⤢ lo pasa a pantalla completa y ahí la foto se achica para entrar entera (`object-fit: contain`) |
| Responsivo | En el celular el carrusel va arriba del texto, en 16:9, con las miniaturas en su propia fila |

#### Decisiones

- **Las fotos vienen en el HTML.** El componente no las agrega: las toma del contenedor y arma
  alrededor lo que necesita. Sin JavaScript se ve la primera foto.
- **Las flechas del teclado sólo con el foco en el carrusel.** Si el carrusel las escuchara en toda
  la página, se las sacaría al scroll y a los campos de texto.
- **Pausa.** El pase automático se detiene mientras el mouse o el foco están sobre el carrusel,
  cuando la pestaña no se ve y con el botón ❚❚. Quien tiene activado «reducir movimiento» en su
  sistema ve las fotos sin animación y sin pase automático.
- **Pantalla completa sin la Fullscreen API.** El iPhone no deja poner un elemento a pantalla
  completa. Ahí el carrusel se fija al viewport con CSS, y `Esc` o el botón ✕ lo cierran.
- **Accesibilidad.** Los botones tienen nombre para los lectores de pantalla, que anuncian la foto
  elegida a mano, pero no cada pase automático.

### 2. Formulario de libros nuevos

> Se pide implementar todas las validaciones y devoluciones en línea que correspondan al formulario de carga de "libros nuevos", logrando uniformar la experiencia de usuario en todos los navegadores.

El sitio no tenía formulario de libros nuevos, así que se creó: **`/libros/nuevo`**, enlazado desde
el pie de página. Lo atienden [`LibroNuevoController`](pawprints/backend/src/Controllers/LibroNuevoController.php),
la [vista](pawprints/backend/views/libro-nuevo.html.twig) y el modelo
[`LibroNuevo`](pawprints/backend/src/Models/LibroNuevo.php). La validación en línea es el componente
[`validador.js`](pawprints/frontend/js/componentes/validador.js), y [la página](pawprints/frontend/js/paginas/libro-nuevo.js)
le agrega la regla del ISBN.

| Campo | Regla |
| --- | --- |
| Título | Obligatorio, hasta 150 caracteres |
| Autor | Obligatorio, hasta 100 caracteres |
| Género y formato | Obligatorios, uno de los que ya tiene el catálogo |
| ISBN | Obligatorio: 978 o 979 y diez números más, con guiones o espacios opcionales, con el dígito verificador correcto y sin repetir uno del catálogo |
| Precio | Obligatorio, entero entre 1 y 1.000.000 |
| Stock | Obligatorio, entero entre 0 y 9.999 |
| Resumen | Obligatorio, hasta 300 caracteres |
| Descripción | Opcional, hasta 2000 caracteres |

Cómo se comporta:

- Cada campo se valida **al salir de él**, y desde ahí **en cada cambio**: el mensaje aparece al
  lado del campo y desaparece en cuanto se corrige. Antes de que el usuario pase por un campo, no
  se lo marca.
- **Al enviar** se validan todos. Si hay errores, el formulario no se envía, arriba se listan los
  errores con enlaces a cada campo y el foco va al primero que falla.
- El **servidor vuelve a validar todo** con las mismas reglas, más las que necesitan conocer el
  catálogo: que el género y el formato existan y que el ISBN no esté repetido. Sus errores se
  muestran de la misma forma.
- Si todo está bien, la respuesta muestra la ficha con los datos cargados.

#### Decisiones

- **Mensajes propios, no los del navegador.** Los globos nativos cambian de un navegador a otro en
  el texto, el idioma y el aspecto. Con JavaScript el formulario pasa a `novalidate` y los mensajes
  son de la página. Las reglas igual salen de los atributos de HTML (`required`, `maxlength`, `min`,
  `max`, `step`, `pattern`), que el navegador evalúa con la Constraint Validation API.
- **Los mismos mensajes en el navegador y en el servidor.** Están una sola vez, en
  `LibroNuevo::MENSAJES`. La vista los pasa a los atributos `data-error-*` de cada campo y de ahí
  los toma `validador.js`. El usuario lee lo mismo lo detecte quien lo detecte.
- **Sin JavaScript también se valida.** El `novalidate` lo pone el script: sin él, el formulario
  conserva la validación del navegador y la del servidor.
- **Accesibilidad.** Cada mensaje está enlazado a su campo con `aria-describedby`, junto con la ayuda
  que ya tuviera, y el campo con error lleva `aria-invalid`. El resumen tiene `role="alert"`, así el
  lector de pantalla lo anuncia. El error no se marca sólo con color: siempre va el texto.
- **Al apretar «Cargar libro» no se valida el campo que pierde el foco.** Si su mensaje apareciera en
  ese momento, correría el botón hacia abajo y el clic se perdería. El envío lo valida igual, junto
  con todos los demás.
- **Todavía no se guarda.** El catálogo es [`libros.json`](https://github.com/cerberus-paw/pawprints_tps/blob/tp4/pawprints/backend/data/libros.json), que
  está versionado: agregarle libros desde el sitio modificaría el repositorio en cada prueba. Se
  guarda cuando el TP5 traiga la base de datos. Por eso la respuesta es directa y no redirige a
  otra página: reenviarla no duplica nada.
- **La tapa** se carga con el componente de arrastrar y soltar de la consigna 3.

### 3. Tapas con arrastrar y soltar

> Generar un componente que permita cargar, vía Drag and Drop, archivos de imagen de las tapas de los libros.

La tapa del [formulario de libros nuevos](#2-formulario-de-libros-nuevos) se carga con el
componente [`zona-arrastre.js`](pawprints/frontend/js/componentes/zona-arrastre.js), con sus
estilos en [`libro-nuevo.css`](pawprints/frontend/css/libro-nuevo.css). Se usa con
`new ZonaArrastre(contenedor)`, donde el contenedor tiene un `<input type="file">` común:

```html
<div class="campo campo-tapa" data-zona-arrastre>
  <label for="tapa">Tapa del libro</label>
  <input type="file" id="tapa" name="tapa" accept="image/jpeg,image/png,image/webp">
</div>
```

| Qué hace | Cómo |
| --- | --- |
| Arrastrar y soltar | Escucha `dragenter`, `dragover`, `dragleave` y `drop` sobre la zona. El `preventDefault()` de `dragover` evita que el navegador abra la imagen. Mientras se arrastra, la zona se resalta |
| Clic y teclado | Un clic, `Enter` o la barra espaciadora abren el selector de archivos del sistema |
| Tipo y tamaño | Sólo JPG, PNG o WebP, hasta 2 MB. Si no, el error aparece en línea, igual que los de [`validador.js`](pawprints/frontend/js/componentes/validador.js), y el archivo no se toma |
| Vista previa | La tapa se ve antes de enviar, con su nombre y su peso (`URL.createObjectURL`), y el botón «Quitar tapa» la descarta |
| Envío | El archivo soltado se pasa al `<input>` con `DataTransfer` (`input.files = dt.files`), así viaja en el envío normal del formulario, que es `multipart/form-data` |

En el servidor, [`Request`](pawprints/backend/src/Core/Request.php) suma `$_FILES` y
[`LibroNuevo::validarTapa()`](pawprints/backend/src/Models/LibroNuevo.php) vuelve a controlar el
tamaño y el tipo, este último con el contenido real del archivo (`finfo`) y no con lo que dice el
navegador. Si pasa, [`LibroNuevoController`](pawprints/backend/src/Controllers/LibroNuevoController.php)
la guarda en [`frontend/img/tapas/`](pawprints/frontend/img/tapas/) con un nombre aleatorio, y la
ficha de la respuesta la muestra.

#### Decisiones

- **El componente no conoce el formulario de libros.** Sólo necesita el contenedor con el input,
  así que se puede reusar en cualquier otro formulario. Los tipos, el tamaño y los mensajes se
  pueden cambiar con atributos `data-*`.
- **Sin JavaScript queda el input común.** El componente lo oculta visualmente pero no lo
  reemplaza: sin el script se elige la tapa con el botón del navegador y el servidor la controla
  igual.
- **2 MB de máximo**, que es el `upload_max_filesize` que trae PHP por defecto: no hace falta
  tocar la configuración de PHP para que ande.
- **Un solo archivo.** Si se sueltan varios, toma el primero y avisa.
- **Al volver con errores hay que elegir la tapa de nuevo.** Si otro campo tiene un error, el
  navegador no conserva el archivo elegido en la página que devuelve el servidor, y la zona lo avisa.
- **Las tapas subidas no se versionan.** La carpeta viene en el repositorio con un `.gitkeep`, y
  Git ignora lo que tiene adentro.

### 4. Filtros del catálogo

> Implementar un componente que agregue funcionalidades de filtros a las búsquedas de libros que permitan ordenar los datos por varios criterios (en forma ascendente y descendente), buscar por rango de precio y que agregue la capacidad de paginar el contenido según la cantidad de elementos que desea ver el usuario (Paginado tradicional y / o scroll infinito). En esta primera etapa se cargarán todos los datos sin procesar desde el backend (la cantidad esperada es manejable de esta manera), y las funcionalidades serán 100% implementadas en JS.
>
> Nota: Prestar principal atención a los detalles de usabilidad en la versión Mobile.

El [catálogo](pawprints/backend/views/catalogo.html.twig) trae todos los libros una sola vez desde
**`/catalogo/json`** y, desde ahí, busca, filtra, ordena y pagina en el navegador, sin recargar la
página. Lo hace el componente [`filtros-catalogo.js`](pawprints/frontend/js/componentes/filtros-catalogo.js),
que inicializa [la página](pawprints/frontend/js/paginas/catalogo.js) con `new FiltrosCatalogo(main)`.
La ruta la atiende [`CatalogoController`](pawprints/backend/src/Controllers/CatalogoController.php)
con `Response::json()`, y [`libros.json`](https://github.com/cerberus-paw/pawprints_tps/blob/tp4/pawprints/backend/data/libros.json) pasó de 6 a 30 libros
para que el paginado y los filtros se vean.

| Pide el enunciado | Cómo se resolvió |
| --- | --- |
| Ordenar | Por título, autor y precio, ascendente y descendente, más «Recomendados», el orden del archivo |
| Filtrar por precio | Campos «Desde» y «Hasta», en pesos e inclusivos. Si el mínimo supera al máximo, se avisa en línea y no se aplica |
| Paginar | Tradicional, con números, «Anterior» y «Siguiente», y 4, 8, 12 o 24 libros por página a elección |
| Usabilidad en el celular | En 900 px o menos, los filtros se pliegan detrás de un botón «Filtros» y los controles miden 44 × 44 px como mínimo |

Además, la búsqueda, el género y el formato del TP3 también filtran sin recargar.

Cómo se comporta:

- Los botones de opción y los desplegables se aplican apenas cambian. La búsqueda y los precios,
  cuando se deja de escribir (300 ms); `Enter` aplica al instante.
- Cada cambio vuelve a la página 1, salvo que sea un cambio de página, y vuelve a dibujar las
  tarjetas, el texto «Mostrando X–Y de Z» y el paginado.
- La vista queda en la URL (`history.replaceState`) con los mismos parámetros que entiende el
  servidor, así recargar o compartir el link muestra lo mismo. El link de descarga del CSV también
  se actualiza.

#### Decisiones

- **Sin JavaScript, el catálogo sigue andando en el servidor.** El servidor entiende los mismos
  órdenes y el mismo rango de precio, así que la página que imprime es la misma que dibuja el JS.
  El componente toma el control recién cuando llega el JSON: si el pedido falla, la página sigue
  recargando como en el TP3.
- **Las tarjetas salen de un `<template>`** que imprime la vista, con la misma estructura que las
  del servidor, así no se duplican los estilos. Se completan con `textContent`, nunca con
  `innerHTML` con datos.
- **Sólo paginado tradicional.** El enunciado deja el scroll infinito como alternativa («y/o»), y
  la posición de un scroll infinito no entra bien en la URL.
- **`replaceState` y no `pushState`.** El botón Atrás vuelve a la página anterior, no recorre cada
  filtro que se probó.
- **Accesibilidad.** El texto de resultados está en una región `aria-live`, así el lector de
  pantalla anuncia cuántos libros quedaron. Al cambiar de página, el foco pasa al encabezado
  «Resultados».

### 5. Últimas búsquedas

> Continuando el ejercicio de la búsqueda en el catálogo de libros de la práctica anterior, agregue la posibilidad de recordar las últimas 5 búsquedas realizadas por el usuario. Para ello, utilice la API de Local Storage. Si la cantidad de consultas es mayor a 5, debe eliminarse la más antigua.

El componente [`historial-busquedas.js`](pawprints/frontend/js/componentes/historial-busquedas.js),
con sus estilos en [`componentes.css`](pawprints/frontend/css/componentes.css), se engancha a los dos
buscadores del sitio: el del encabezado y el del catálogo. Como el del encabezado está en todas las
páginas, la [plantilla base](pawprints/backend/views/base.html.twig) lo carga siempre.

- Al enviar una búsqueda, antes de que el navegador cambie de página, se guarda en Local Storage
  bajo la clave `pawprints.busquedas`, como un arreglo JSON.
- Se guardan **las últimas 5**: con una sexta se descarta la más vieja.
- Al entrar en el buscador aparece debajo «Búsquedas recientes», con un link a cada una. Elegir
  una repite la búsqueda. Se recorre con las flechas ↑ y ↓, `Esc` la cierra y «Borrar historial»
  la vacía.

#### Decisiones

- **Una búsqueda repetida no se duplica**, sin importar mayúsculas y minúsculas: pasa a ser la más
  reciente. Las búsquedas vacías no se guardan.
- **Si el navegador no deja usar Local Storage**, como algunas ventanas privadas, el buscador sigue
  andando, sin historial.
- **Cada búsqueda reciente es un link** a `/catalogo?q=…`: se puede abrir en otra pestaña y anda
  igual que buscar a mano.
- **Sin el autocompletado del navegador.** El buscador lleva `autocomplete="off"` para que la lista
  nativa no tape la propia.

### Publicación

El TP4 está en la misma dirección que el TP3, **<https://3-23-199-91.sslip.io>**, y en el mismo
servidor, armado como dice el [punto 7 del TP3](#7-publicación). Para pasar a esta versión se
corrió, como `ubuntu`:

```bash
cd /var/www/pawprints
sudo git remote set-url origin https://github.com/cerberus-paw/pawprints_tps.git
sudo git pull --ff-only origin main
```

El repositorio cambió de dirección: la anterior redirige, pero el servidor queda apuntando a la
actual. `config.ini` no se tocó, porque el ejemplo tiene las mismas claves que en el TP3.

Las tapas que se suben desde el formulario de libros nuevos se guardan en
`pawprints/frontend/img/tapas/`, que tiene que poder escribir Apache:

```bash
sudo chown www-data:www-data pawprints/frontend/img/tapas
```

La carpeta viene en el repositorio, con un `.gitkeep`, y Git ignora lo que tiene adentro, así que
actualizar el sitio no pisa ni borra las tapas subidas. Los límites de PHP quedan como vienen:
`upload_max_filesize` es `2M`, justo el máximo que acepta la tapa, y `post_max_size` es `8M`.

Archivos de configuración que se modificaron:

| Archivo | Cambio |
| --- | --- |
| `/etc/apache2/sites-available/pawprints.conf` y `pawprints-le-ssl.conf` | `DirectoryIndex index.php` dentro del `<Directory>` |

```apache
    <Directory /var/www/pawprints/pawprints/frontend>
        Require all granted
        Options -Indexes
        DirectoryIndex index.php
        FallbackResource /index.php
    </Directory>
```

```bash
sudo apache2ctl configtest && sudo systemctl reload apache2
```

En `frontend/` siguen las maquetas del TP2, entre ellas `index.html`, y Apache, para `/`, prefiere
`index.html` antes que `index.php`. Sin esa línea, el inicio publicado era la maqueta y no la
página del MVC con el carrusel. En desarrollo no pasa porque el servidor de PHP prueba primero
`index.php`.

Para actualizar el sitio con una versión nueva sigue alcanzando con
`cd /var/www/pawprints && sudo git pull --ff-only`. Apache sirve los módulos con
`Content-Type: text/javascript`, que es lo que necesita el navegador para ejecutarlos.

Cómo se comprobó que anda (desde otra máquina):

```bash
U=https://3-23-199-91.sslip.io
curl -sI http://3-23-199-91.sslip.io/ | head -1                       # 301 a https
for r in / /sobre-nosotros /catalogo "/catalogo?q=baez" /catalogo/csv /catalogo/json /libros/1 \
         /libros/nuevo /reserva; do
  printf '%-18s %s\n' "$r" "$(curl -s -o /dev/null -w '%{http_code}' "$U$r")"
done                                                                  # todas 200
curl -s -o /dev/null -w '%{http_code}\n' $U/libros/9999                # 404
curl -s -o /dev/null -w '%{http_code}\n' $U/backend/config/config.ini  # 404
curl -s $U/ | grep -c 'class="carrusel"'                              # 1: el inicio es el del MVC
curl -s -o /dev/null -w '%{content_type}\n' $U/js/paginas/inicio.js   # text/javascript
```

Y en el servidor, después de cargar un libro con tapa desde el sitio:

```bash
ls -l /var/www/pawprints/pawprints/frontend/img/tapas/   # la tapa, con dueño www-data
```

## TP5 — Programación Backend 2

El TP5 le agrega al sitio una base de datos relacional (MySQL 8.4), pasa las vistas a Twig, protege
el sitio contra la inyección SQL y el XSS, completa la carga de libros con la API de Open Library y
marca cada página con microdata. Está publicado en <https://3-23-199-91.sslip.io> (ver
[Publicación](#publicación-1)) y se instala como dice [Cómo levantar el sitio](#cómo-levantar-el-sitio).

Antes de cerrarlo se le sumaron dos cosas que no pide ninguna consigna, en la versión 5.1.0: el
[carrito](#carrito), que hasta entonces era un botón que no hacía nada, y una
[revisión de las vistas](#revisión-de-las-vistas) en escritorio y celular.

Lo que se agregó al backend:

| Ruta | Contenido |
| --- | --- |
| [`backend/composer.json`](pawprints/backend/composer.json) | Twig 3 y el autoload PSR-4 de las clases propias (`PawPrints\` → `src/`) |
| [`backend/db/`](pawprints/backend/db/) | [`esquema.sql`](pawprints/backend/db/esquema.sql) (base, usuario, tablas y permisos) y [`libros.sql`](pawprints/backend/db/libros.sql) (los 30 libros) |
| [`backend/bin/crear-personal.php`](pawprints/backend/bin/crear-personal.php) | Alta de una persona del personal, por línea de comandos |
| [`backend/views/`](pawprints/backend/views/) | Las plantillas de Twig |
| `backend/cache/` | Las plantillas compiladas, sólo en producción (no se versiona) |
| `backend/vendor/` | Lo que instala Composer (no se versiona) |

### 1. Catálogo en una base de datos relacional

> Modifique su aplicación para que el listado y la búsqueda de libros sea realizado sobre una base de datos relacional. Tenga en cuenta que la misma esté disponible en el servicio donde desplegó su aplicación en el trabajo práctico 3 o en algún otro servicio donde pueda desplegarla.

El catálogo pasó de `libros.json` a la tabla `libros` de MySQL 8.4. La búsqueda, los filtros, el
orden y el paginado los resuelve la consulta, y PHP sólo recibe los libros de la página que se
muestra.

- [`esquema.sql`](pawprints/backend/db/esquema.sql) crea la base (`utf8mb4_0900_ai_ci`, que no
  distingue tildes ni mayúsculas: buscar «ficcion» encuentra «Ficción»), el usuario del sitio y las
  tablas `libros`, `reservas` (con sus libros en `reserva_libros`, desde el [carrito](#carrito)) y
  `personal`. Se puede correr en una máquina sin nada y volver a
  correr sin perder datos (`IF NOT EXISTS`). [`libros.sql`](pawprints/backend/db/libros.sql) carga
  los 30 libros del catálogo.
- [`Database`](pawprints/backend/src/Core/Database.php) abre una sola conexión PDO por pedido, y
  recién cuando algo la usa, con los datos de la sección `[db]` de `config.ini`.
- [`LibroRepository`](pawprints/backend/src/Models/LibroRepository.php) arma un único `WHERE` con
  la búsqueda (título, autor, género e ISBN, con y sin guiones), el género, el formato y el rango
  de precio, y lo usan la lista (con `LIMIT` y `OFFSET`) y el total (`COUNT(*)`). El orden sale de
  una lista cerrada y el `id` desempata.
- El CSV, el JSON del catálogo, la ficha, los recomendados y los libros nuevos salen de la misma
  tabla. Los controladores y las vistas no cambiaron: el repositorio devuelve los mismos datos que
  devolvía con el JSON.

#### Decisiones

- **MySQL 8.4**, que es el que trae Ubuntu 26.04 en sus repositorios: en el servidor se instala
  con `apt` sin agregar nada.
- **El ISBN único es una columna generada sólo con los números** (`isbn_digitos`): «978-987-1234-56-1»
  y «9789871234561» son el mismo libro y no pueden estar dos veces.
- **Un libro sin tapa queda con la imagen en `NULL`**, que dice que no tiene, y se lee como
  `sin-tapa.svg`: las vistas siempre reciben un archivo para mostrar.
- La base está **en el mismo servidor** que el sitio, escuchando sólo en `127.0.0.1` (ver
  [Publicación](#publicación-1)).

### 2. Reservas guardadas

> Modifique su aplicación para que, además de enviarse un correo electrónico al personal, se persista la reserva en el sistema.

Cada reserva se guarda en la tabla `reservas` (y sus libros en `reserva_libros`: desde el
[carrito](#carrito) una reserva puede tener varios) **antes** de mandar los correos, con
[`ReservaRepository`](pawprints/backend/src/Models/ReservaRepository.php). El orden en
[`ReservaController::enviar`](pawprints/backend/src/Controllers/ReservaController.php) es: validar
→ guardar → aviso al personal → marcar que el aviso salió → confirmación al cliente.

- Los dos correos dicen el número de la reserva («Nueva reserva #12: …»).
- Si no se puede guardar, no sale ningún correo (el personal no recibe el aviso de una reserva que
  no existe) y el cliente ve que no se pudo.
- Si se guardó pero el aviso al personal no sale, la reserva queda con `aviso_enviado` en 0 y el
  cliente igual ve la confirmación: el personal la encuentra en su listado, resaltada como «Sin
  enviar». Cambia la decisión del TP3, donde la reserva se perdía si el correo no salía.
- La fecha la pone la base, en la zona horaria de `app.zona_horaria`.

### 3. Listado de pedidos para el personal

> Implementa un listado de pedidos que sea accesible solo por el personal de la empresa.

El listado está en `/personal/pedidos`
([`PersonalController::pedidos`](pawprints/backend/src/Controllers/PersonalController.php),
[`pedidos.html.twig`](pawprints/backend/views/personal/pedidos.html.twig)): una tabla paginada con
el número, la fecha, los libros con su cantidad y su precio, el total, los datos del cliente, los
comentarios y si salió el aviso, de la más nueva a la más vieja.

Para entrar hace falta un **usuario del personal**:

- No hay registro público: los pedidos tienen los datos de los clientes. Cada usuario se da de alta
  en el servidor con [`bin/crear-personal.php`](pawprints/backend/bin/crear-personal.php), que pide
  el usuario, el nombre y la contraseña (sin mostrarla), y guarda sólo el hash de `password_hash()`.
- El ingreso está en `/personal/ingresar`. Un error dice «Usuario o contraseña incorrectos», sin
  decir cuál de los dos, y un usuario que no existe tarda lo mismo que uno que sí.
- La sesión ([`Sesion`](pawprints/backend/src/Core/Sesion.php)) se abre sólo para el personal. Su
  cookie es `HttpOnly`, `SameSite=Lax` y `Secure` con HTTPS, y el id se regenera al ingresar.
- Las páginas del personal (los pedidos y la carga de libros) llaman a
  [`Controller::exigirPersonal()`](pawprints/backend/src/Core/Controller.php) al empezar: sin
  sesión, llevan al ingreso y después vuelven a la misma página. Salen con
  `Cache-Control: no-store`, para que después de salir «atrás» no las muestre.
- Ingresar, salir y cargar un libro son formularios con un token CSRF.
- Con la sesión iniciada, el menú muestra «Pedidos», «Cargar libro» y «Salir».

### 4. Vistas en Twig

> Migrar todas las vistas al motor de Templates Twig. En los casos que sea adecuado, utilizar la herencia y composición de la librería para mejorar la reutilización de vistas.

Todas las vistas, incluidos los correos, son plantillas de Twig en
[`backend/views/`](pawprints/backend/views/); no queda ninguna vista en PHP. Twig se instala con
Composer y lo usa [`View`](pawprints/backend/src/Core/View.php), que es la única clase que lo
conoce: los controladores siguen llamando a `render('catalogo', [...])`.

- **Herencia.** [`base.html.twig`](pawprints/backend/views/base.html.twig) tiene el `<head>`, el menú
  y el pie, con bloques para el contenido, el título, la descripción, el CSS y el JS de cada
  página. Cada página la extiende y sólo escribe su `contenido`. Los correos extienden
  [`correos/base.txt.twig`](pawprints/backend/views/correos/base.txt.twig), que pone la firma.
- **Composición con `include`.** El menú, el pie, el paginado (que usan el catálogo y los pedidos)
  y la tarjeta de libro (que usan el catálogo, los recomendados de la ficha y el `<template>` que
  completa el JS del catálogo) están en [`partials/`](pawprints/backend/views/partials/). Se incluyen
  sin el contexto de la página cuando no lo necesitan, para que no dependan de sus variables.
- **Macros.** [`campos.html.twig`](pawprints/backend/views/macros/campos.html.twig) arma los
  atributos de accesibilidad y validación de cada campo de los formularios, el mensaje de error y
  las opciones de un desplegable; [`microdata.html.twig`](pawprints/backend/views/macros/microdata.html.twig),
  la microdata de la consigna 8.
- **Filtros propios**: `pesos` (`$16.500`) y `slug`.
- **Datos para todas las vistas** (`View::compartir`): quién del personal ingresó, para el menú, y
  los datos de la tienda.
- En producción Twig guarda las plantillas compiladas en `backend/cache/`; en desarrollo no, así un
  cambio se ve al recargar.

#### Decisiones

- **El escape automático de Twig depende de la extensión** (estrategia `name`): todo lo que se
  imprime en un `.html.twig` sale escapado para HTML, que es la base de la protección contra el XSS
  de la consigna 6. Los correos son `.txt.twig` y no se escapan: van como `text/plain`, y un `&`
  que escribió el cliente tiene que llegar como `&` y no como `&amp;`.
- **La portada no usa la tarjeta de libro compartida**: `inicio.css` se cuelga de la estructura de
  la portada del TP2, distinta de la del catálogo.

### 5. Inyección SQL

> ¿Qué es un ataque de inyección SQL? ¿Cómo puede evitarse? Realice las modificaciones necesarias en su aplicación para protegerse de dichos ataques.

#### Qué es

Una inyección SQL pasa cuando la aplicación arma una consulta **pegando en el texto del SQL** algo
que escribió el usuario. Si ese dato trae comillas o palabras de SQL, deja de ser un dato y pasa a
ser parte de la consulta: el atacante la reescribe y la base ejecuta lo que él quiere, con los
permisos del sitio.

Por ejemplo, si el buscador del catálogo armara la consulta así:

```php
$sql = "SELECT id, titulo, autor FROM libros WHERE titulo LIKE '%{$q}%'";
```

buscar `%' UNION SELECT id, usuario, clave_hash FROM personal -- ` la convierte en

```sql
SELECT id, titulo, autor FROM libros WHERE titulo LIKE '%%'
UNION SELECT id, usuario, clave_hash FROM personal -- %'
```

y el listado del catálogo mostraría los usuarios del personal y los hashes de sus contraseñas. El
`--` comenta lo que sobra de la consulta original. Con la misma idea se puede:

- **Leer cualquier tabla**: las reservas, con el nombre, el correo y el teléfono de cada cliente.
- **Saltear el ingreso**: si el ingreso buscara `WHERE usuario = '{$usuario}'`, el usuario
  `x' UNION SELECT 1, 'admin', 'Admin', '<un hash conocido>' -- ` hace que la base devuelva una
  persona inventada con una contraseña que el atacante conoce.
- **Cambiar o borrar datos**, o la base entera, si el usuario de la base tiene permiso.
- **Averiguar la estructura** de la base con los mensajes de error, si la página los muestra.

#### Cómo se evita

1. **Consultas preparadas.** La consulta va al servidor con marcadores (`?` o `:nombre`) y los
   datos van aparte. La base ya analizó el SQL antes de ver los datos, así que un dato nunca se
   interpreta como SQL: `' OR '1'='1` se busca como texto, letra por letra.
2. **Listas cerradas para lo que no puede ser un parámetro.** Un nombre de columna o un `ASC`/`DESC`
   no se pueden pasar como parámetro. Para eso, el dato del usuario sólo elige una opción de una
   lista escrita en el código, y lo que va al SQL es la opción, nunca el dato. Los números (como el
   `LIMIT`) se validan como enteros y van como parámetros de tipo entero.
3. **Permisos mínimos.** El usuario con el que se conecta el sitio sólo puede hacer lo que el sitio
   necesita. Si algo se escapara, el daño queda acotado a eso.
4. **No mostrar los errores de la base.** Un mensaje de MySQL en la pantalla le cuenta al atacante
   cómo es la consulta y qué tablas hay.

No sirve **filtrar la entrada** (sacar comillas o palabras como `DROP` y `OR`): siempre hay otra
forma de escribir lo mismo, y rompe búsquedas legítimas, como un libro con «O'Connor» en el título.

#### En PAWPrints

- **Todas las consultas son preparadas**, y los datos del pedido van siempre como parámetros: la
  búsqueda, los filtros y el paginado en
  [`LibroRepository`](pawprints/backend/src/Models/LibroRepository.php), la reserva y el listado de
  pedidos en [`ReservaRepository`](pawprints/backend/src/Models/ReservaRepository.php), y el
  ingreso en [`PersonalRepository`](pawprints/backend/src/Models/PersonalRepository.php). En la
  búsqueda, además, el `%` y el `_` se escapan, así buscar `%` no trae el catálogo entero.
- **Preparadas de verdad**: [`Database`](pawprints/backend/src/Core/Database.php) desactiva la
  emulación de PDO (`PDO::ATTR_EMULATE_PREPARES => false`), así la consulta y los datos viajan por
  separado hasta MySQL, y no es PDO el que los junta en un texto.
- **Listas cerradas**: el orden del catálogo (`?orden=precio-desc`) sale de un `match` con las
  opciones del desplegable, y cualquier otro valor deja el orden por defecto. La cantidad por
  página es una de `LibroRepository::CANTIDADES`, y la página, un entero validado.
- **Permisos mínimos** en [`esquema.sql`](pawprints/backend/db/esquema.sql): el usuario `pawprints`
  sólo puede leer e insertar libros, y leer, insertar y actualizar reservas y personal. No puede
  borrar filas (el sitio nunca borra nada), ni crear, cambiar o borrar tablas, ni dar permisos. Las
  tablas las crea `root`, sólo al instalar.
- **Los errores no se muestran**: si una consulta falla, la persona ve la página de error genérica
  y el detalle queda en el log ([consigna 6 del TP3](#6-errores)).

#### Pruebas

Cada carga se probó contra el sitio con la base MySQL 8.4 local. En ninguna cambió el resultado de
la consulta, salió un error de la base ni se demoró la respuesta, y al final las tres tablas
seguían ahí.

| Dónde | Entrada | Qué pasó |
| --- | --- | --- |
| Buscador del catálogo | `' OR '1'='1` | 0 libros: se buscó ese texto |
| Buscador del catálogo | `%' UNION SELECT usuario, clave_hash FROM personal -- ` | 0 libros, y ningún usuario ni hash en la página |
| Buscador del catálogo | `'; DROP TABLE libros; -- ` | 0 libros; la tabla sigue |
| Buscador del catálogo | `baez' AND SLEEP(5) -- ` | 0 libros, respuesta en 27 ms: el `SLEEP` no se ejecutó |
| CSV y JSON del catálogo | `?q=' OR '1'='1` | 0 filas y una lista vacía |
| Orden | `?orden=titulo;DROP` y `?orden=titulo-asc, (SELECT SLEEP(5))` | El orden por defecto, como un orden desconocido |
| Libros por página | `?por_pagina=1;DROP TABLE libros` | La cantidad por defecto (6) |
| Página | `?pagina=1 OR 1` | 404: no es un número de página |
| Filtro de género | `?genero=' OR '1'='1` | 0 libros: no hay un género con ese nombre |
| Filtro de precio | `?precio_desde=0 OR 1=1` | Sin límite de precio, como un monto inválido |
| Ficha del libro | `/libros/1 OR 1=1` y `/libros/1'` | 404 |
| Reserva | `?libro=1 OR 1=1` | El formulario sin ningún libro elegido |
| Reserva | `libro_id=1 OR 1=1` | 422: «Ese libro no está en el catálogo» |
| Reserva | Nombre `Robert'); DROP TABLE reservas; --` y comentarios `'); DELETE FROM reservas; --` | Se guardó la reserva con esos textos tal cual; las demás siguen |
| Ingreso del personal | Usuario `admin' -- ` o `prueba' -- ` con cualquier contraseña | 422: «Usuario o contraseña incorrectos» |
| Ingreso del personal | Usuario y contraseña `' OR '1'='1` | 422 |
| Ingreso del personal | Usuario `x' UNION SELECT 1, 'admin', 'Admin', '<hash de una clave conocida>' -- ` y esa clave | 422: no entra |
| Carga de libros | Título `Robert'); DROP TABLE libros; --`, autor `O'Connor` y resumen `' OR 1=1 --` | Se guardó el libro con esos textos tal cual |
| Usuario `pawprints` en la consola de MySQL | `DROP TABLE libros`, `DELETE FROM reservas`, `UPDATE libros …`, `CREATE TABLE …`, `GRANT …` | «command denied» en todos |

### 6. XSS

> ¿Qué implica un ataque XSS? ¿Cómo puede evitarse? Realice las modificaciones necesarias en su aplicación para protegerse de dichos ataques.

#### Qué implica

En un ataque XSS (*cross-site scripting*) el atacante consigue que **su JavaScript se ejecute en
el navegador de otra persona, dentro del sitio**. Pasa cuando la página muestra un dato sin
escaparlo: si el dato trae `<script>` o un atributo como `onerror=`, el navegador no lo ve como
texto sino como parte de la página, y lo ejecuta.

Ese script corre con todo lo que el sitio puede hacer en ese navegador. En PAWPrints, si la víctima
es alguien del personal, podría:

- **Robarle la sesión**, leyendo la cookie y mandándosela al atacante, que entra como él.
- **Leer lo que ve**: los nombres, correos y teléfonos de los clientes en el listado de pedidos.
- **Hacer cosas en su nombre**: cargar un libro, o enviar cualquier formulario, porque el script
  puede leer el token CSRF de la página.
- **Cambiar la página**: un formulario falso de «volvé a ingresar» que le pide la contraseña.

Hay tres tipos, según de dónde sale el script:

| Tipo | Cómo llega | Ejemplo en PAWPrints |
| --- | --- | --- |
| **Reflejado** | Va en el pedido (la URL o un formulario) y la respuesta lo devuelve en la página. El atacante le pasa a la víctima un enlace armado | El buscador del catálogo repite lo que se buscó en el campo de búsqueda: `/catalogo?q="><script>…</script>` cerraría el `value` y agregaría el script |
| **Almacenado** | Se guarda en la base y se muestra a todos los que ven esa página, sin que hagan nada raro | Los comentarios de una reserva los escribe cualquiera y los lee el personal en `/personal/pedidos`: un `<script>` en un comentario se ejecutaría con la sesión del personal |
| **Basado en el DOM** | No pasa por el servidor: el propio JavaScript de la página toma un dato y lo mete en el HTML | Las búsquedas recientes se guardan en `localStorage` y el JS las vuelve a mostrar debajo del buscador. Si las escribiera con `innerHTML`, una búsqueda con `<img src=x onerror=…>` se ejecutaría cada vez que se abre el historial |

#### Cómo se evita

1. **Escapar al mostrar, según el contexto.** Lo que viene del usuario se escribe como texto:
   `<` pasa a `&lt;`, `"` a `&quot;`, etc. El contexto importa: no es lo mismo el texto de un
   párrafo, un atributo, una URL o el interior de un `<script>`. Se escapa al mostrar y no al
   guardar, porque el mismo dato sale en lugares distintos (una página, un correo, un CSV).
2. **En el JavaScript, `textContent` y no `innerHTML`.** `textContent` nunca interpreta HTML.
3. **Content-Security-Policy.** Una cabecera que le dice al navegador de dónde puede cargar scripts,
   estilos e imágenes. Sin `'unsafe-inline'`, un `<script>` o un `onerror=` que se haya colado en
   el HTML no se ejecuta. Es la segunda barrera, por si falla la primera.
4. **Cookies `HttpOnly`.** El JavaScript no puede leerlas, así que un XSS no se lleva la sesión.

#### En PAWPrints

- **Twig escapa todo por defecto.** [`View`](pawprints/backend/src/Core/View.php) usa
  `autoescape` por extensión: en cada `.html.twig`, todo lo que se imprime con `{{ }}` sale
  escapado para HTML. No hay ningún `|raw` en las vistas, y los datos van siempre en texto o en
  atributos entre comillas, nunca dentro de un `<script>`. Los `href` empiezan con una ruta fija
  (`/libros/…`) o con `mailto:`/`tel:`, así que un dato no puede volverlos un `javascript:`.
  Los correos son texto plano (`.txt.twig`) y no se escapan, porque no se muestran como HTML.
- **Los comentarios de las reservas** se ven en
  [`personal/pedidos.html.twig`](pawprints/backend/views/personal/pedidos.html.twig) como texto,
  con `|nl2br` *después* del escape para conservar los saltos de línea.
- **El JavaScript no usa `innerHTML`.** Las tarjetas y el paginado del
  [catálogo](pawprints/frontend/js/componentes/filtros-catalogo.js), las
  [búsquedas recientes](pawprints/frontend/js/componentes/historial-busquedas.js) y los mensajes
  del [validador](pawprints/frontend/js/componentes/validador.js) se escriben con `textContent`, y
  la [zona de arrastre](pawprints/frontend/js/componentes/zona-arrastre.js), que era el único
  `innerHTML`, se arma con `createElement`.
- **Content-Security-Policy** en todas las respuestas, también en las de error
  ([`App`](pawprints/backend/src/App.php)): sólo scripts del propio sitio, ninguno en línea, ni
  estilos en línea, y `frame-ancestors 'none'` para que nadie muestre el sitio dentro de un
  `iframe`. Va con `X-Content-Type-Options: nosniff`, para que el navegador no interprete como
  página un JSON o un CSV que traiga HTML adentro.
- **La cookie de sesión del personal es `HttpOnly`** (y `SameSite=Lax`, y `Secure` con HTTPS), en
  [`Sesion`](pawprints/backend/src/Core/Sesion.php).
- **El CSV** del catálogo le antepone un apóstrofo a las celdas que empiezan con `=`, `+`, `-` o
  `@` ([`Csv`](pawprints/backend/src/Core/Csv.php)): es el mismo problema en otro contexto, una
  planilla que tomaría un título como fórmula.

#### Pruebas

Se probaron en Chrome, con el sitio y la base MySQL locales. Para saber si algo se ejecutaba, la
prueba registraba cualquier `alert()` y cualquier violación de la CSP: no hubo ninguno de los dos.
En todos los casos la carga se ve escrita, tal cual.

| Tipo | Dónde | Entrada | Qué pasó |
| --- | --- | --- | --- |
| Reflejado | Buscador del catálogo | `/catalogo?q="><script>alert(1)</script>` | Aparece escrito en el campo de búsqueda |
| Reflejado | Reserva con errores | Nombre `"><script>alert(8)</script>` y un correo inválido | Vuelve escrito en el campo, con el error del correo |
| Reflejado | Ingreso del personal | Usuario `"><script>alert(10)</script>` | Vuelve escrito en el campo |
| Reflejado | Ingreso del personal | `?volver=javascript:alert(9)` | Después de ingresar va a los pedidos, no a esa dirección |
| Almacenado | Listado de pedidos | Una reserva con el nombre `<img src=x onerror=alert(4)>` y los comentarios `<script>alert(5)</script>` y `"><svg onload=alert(6)>` | Se leen como texto en la tabla; no hay ningún `img`, `script` ni `svg` dentro |
| Almacenado | Carga de libros | Título `<svg onload=alert(11)>Libro XSS` y autor `"><script>alert(12)</script>` | Se ven escritos en la confirmación, en la ficha, en la tarjeta que arma el servidor y en la que arma el JS del catálogo |
| Almacenado | CSV del catálogo | Títulos que empiezan con `=HYPERLINK(…)`, `+`, `-` o `@` | Salen con un apóstrofo adelante: la planilla los muestra como texto |
| DOM | Búsquedas recientes | Buscar `<img src=x onerror=alert(2)>` y volver a abrir el historial | Aparece escrito en la lista, sin ningún `img` |
| DOM | Catálogo filtrado en el navegador | Escribir `<img src=x onerror=alert(3)>` en el buscador | «Mostrando 0 libros» |
| DOM | Zona de arrastre | Una tapa llamada `<img src=x onerror=alert(7)>.jpg` | El nombre del archivo se ve escrito en la vista previa |
| Sesión | Consola, con la sesión del personal iniciada | `document.cookie` | Vacío: la cookie es `HttpOnly` |
| CSP | Catálogo, desde la consola | Agregar un `<script>` y un `<img onerror>` a la página | No se ejecutan: la CSP los bloquea (sin la cabecera, los dos se ejecutan) |

### 7. Autorrelleno con Open Library

> Generar la conexión a la API de Open Library (https://openlibrary.org/developers/api) para precargar los datos del libro nuevo, de tal manera que se “autorellene” el formulario de carga de libro implementando en el trabajo anterior con los datos conseguidos a través de la API. Adicionalmente, al momento de persistir un libro, si desde el formulario no se especificó una imagen de su tapa, debe recuperarse una desde la API.

En el formulario de libros nuevos (`/libros/nuevo`), al escribir un ISBN válido y salir del campo,
o con el botón «Buscar datos», se completan el **título**, el **autor** y la **descripción** con los
datos de Open Library, y se muestra su **tapa** en la zona de arrastre. Al guardar un libro sin
tapa, el servidor descarga la de Open Library.

- [`OpenLibrary`](pawprints/backend/src/Models/OpenLibrary.php) es el cliente de la API:
  `buscarPorIsbn()` usa `/api/books?bibkeys=ISBN:…&jscmd=data` (título, subtítulo, autores y tapa)
  y busca la descripción en la edición o en la obra; `tapa()` baja
  `covers.openlibrary.org/b/isbn/<isbn>-L.jpg?default=false`. Espera hasta 5 segundos y nunca corta
  el pedido: si Open Library no responde, queda en el log y se sigue a mano.
- La ruta `GET /libros/isbn/{isbn}`
  ([`LibroNuevoController::isbn`](pawprints/backend/src/Controllers/LibroNuevoController.php)),
  sólo para el personal, devuelve esos datos en JSON: 200, 404 si Open Library no tiene el ISBN,
  503 si no respondió y 400 si el ISBN no es válido. También dice si ya está en el catálogo.
- [`autorrelleno-isbn.js`](pawprints/frontend/js/componentes/autorrelleno-isbn.js), un componente
  sin librerías como los del TP4, hace el pedido, completa **sólo los campos vacíos** (no pisa lo
  que ya se escribió), revalida los campos y avisa el resultado en una región `role="status"`.
- Al guardar sin tapa,
  [`LibroNuevoController::cargar`](pawprints/backend/src/Controllers/LibroNuevoController.php) le pide
  la tapa a `OpenLibrary`, la valida como una subida (tipo real con `finfo`, JPG, PNG o WebP, hasta
  2 MB) y la guarda en `frontend/img/tapas/` con un nombre generado. Si no tiene, el libro queda
  sin tapa y se ve `sin-tapa.svg`.

#### Decisiones

- **El navegador no le habla a Open Library: pasa por nuestro backend.** Así la CSP de la consigna
  6 no tiene que abrir `connect-src` a otro dominio, y el mismo cliente sirve para buscar la tapa
  al guardar. La vista previa sí carga la imagen de `covers.openlibrary.org`, que la CSP permite.
- **La tapa se descarga y se guarda, no se enlaza**: el catálogo no depende de que Open Library
  esté en línea.
- **Funciona sin JavaScript**: el botón y los avisos los agrega el JS, y la tapa la busca el
  servidor al guardar, así que sin JS se completa a mano como en el TP4 y la tapa llega igual.
- **No se completan el precio, el stock, el género ni el formato**: Open Library no tiene precio
  ni stock, y sus temas («Juvenile fiction», «Foxes») no coinciden con nuestros géneros.
- Lo que llega se **recorta a los largos máximos** del formulario y sin caracteres de control,
  para que pase la misma validación que lo escrito a mano. Si el libro tiene subtítulo y entra, va
  con el título.

#### Pruebas

| Caso | Qué pasa |
| --- | --- |
| ISBN `9780140328721` con el título vacío | Se completan *Fantastic Mr. Fox*, Roald Dahl y la descripción, y aparece la tapa |
| El mismo ISBN con un título ya escrito | El título no cambia; se completan el autor y la descripción |
| ISBN `978-987-1234-56-1` (válido, Open Library no lo tiene, ya está en el catálogo) | Avisa las dos cosas y se carga a mano |
| ISBN con el dígito verificador mal | Pide un ISBN válido, sin consultar al servidor |
| Open Library caído (URL de prueba en `config.ini`) | 503: «Open Library no responde en este momento» |
| Guardar `9780140328721` sin tapa, con JavaScript apagado | La tapa de Open Library queda en `img/tapas/` y se ve en la ficha |
| Guardar un ISBN sin tapa en Open Library | El libro queda con la tapa por defecto |

### 8. Microdata

> Implementar las funcionalidades necesarias para que cada página tenga la microdata que corresponda.

Las páginas públicas marcan con microdata de [schema.org](https://schema.org/) lo que muestran.
Cada dato visible lleva su `itemprop` en el mismo elemento que lo muestra; lo que el buscador
necesita y la página no escribe (la moneda, la disponibilidad o el horario en formato
`Mo-Sa 09:00-20:00`) va en `<meta>` y `<link>`, y lo agregan las macros de
[`macros/microdata.html.twig`](pawprints/backend/views/macros/microdata.html.twig), así un libro se
marca igual en todos lados.

| Página | Qué se marca | Dónde |
| --- | --- | --- |
| Ficha del libro (`/libros/{id}`) | `Book` con `name`, `author` (`Person`), `isbn`, `genre`, `bookFormat`, `image`, `description` y `offers` (`Offer` con `price`, `priceCurrency` = `ARS` y `availability` `InStock` u `OutOfStock` según el stock). Una `BreadcrumbList` (Inicio › Catálogo › libro) y los recomendados como `ItemList` | [`libro.html.twig`](pawprints/backend/views/libro.html.twig) |
| Catálogo (`/catalogo`) | `ItemList` con un `ListItem` por libro de la página, con su `position` (en la página 2, el primero es el 5), y en cada uno un `Book` con su `Offer` | [`catalogo.html.twig`](pawprints/backend/views/catalogo.html.twig), [`tarjeta-libro.html.twig`](pawprints/backend/views/partials/tarjeta-libro.html.twig) |
| Portada (`/`) | `ItemList` de las recomendaciones del librero y la tienda como `BookStore` (`name`, `description`, `address` con `PostalAddress`, `telephone`, `email`, `openingHours`, `image`) | [`inicio.html.twig`](pawprints/backend/views/inicio.html.twig), [`pie.html.twig`](pawprints/backend/views/partials/pie.html.twig) |
| Sobre nosotros (`/sobre-nosotros`) | La tienda como `BookStore` | [`pie.html.twig`](pawprints/backend/views/partials/pie.html.twig) |
| Reserva, páginas del personal y de error | Nada | — |

Los datos de la tienda están en un solo lugar,
[`Models/Tienda.php`](pawprints/backend/src/Models/Tienda.php): de ahí los toman el pie, «Sobre
nosotros», la confirmación de la reserva, el correo al cliente y la microdata.

#### a. ¿Toda la microdata es estática?

> ¿Toda la microdata es estática?

No. La de la **tienda** sí es fija: el nombre, la dirección, el teléfono y el horario no cambian
de un pedido a otro, y salen de una constante. Pero la de los **libros** se arma en cada pedido con
lo que hay en la base: el título, el precio, la tapa y sobre todo la disponibilidad, que pasa de
`InStock` a `OutOfStock` cuando el stock llega a 0. También depende del pedido qué libros forman la
`ItemList` del catálogo y en qué posición está cada uno, según la búsqueda, los filtros, el orden y
la página. Por eso la microdata no puede escribirse a mano en el HTML: la generan las mismas
plantillas de Twig que muestran los datos, y así nunca dice algo distinto de lo que se ve. Por la
misma razón, las recomendaciones de la portada, que hasta el TP4 estaban escritas a mano con sus
precios copiados, ahora salen de la base.

#### b. ¿Cómo decidimos en qué página es importante la microdata de ciertos objetos?

> ¿Cómo decidimos en qué página es importante la microdata de ciertos objetos? Por ejemplo, ¿En todos los sitios pondremos la microdata de la/s sucursal/es? En los listados de libros, ¿Que tipo de objetos son? ¿Son libros, son publicidades, que son?

Cada página marca **de qué se trata**, que es lo que un buscador puede usar para mostrarla en sus
resultados. La pregunta para cada objeto es si la página es la respuesta a una búsqueda sobre él.

- **La sucursal no va en todas las páginas.** El pie muestra la dirección en todas, pero la tienda
  se marca sólo en la portada y en «Sobre nosotros», que son las páginas que hablan de la librería:
  la que tiene que aparecer si alguien busca «librería en Mercedes». En el catálogo o en una ficha
  lo principal es el libro; repetir la misma tienda en todas las páginas no le agrega nada al
  buscador y le resta claridad a lo que la página sí es. Si hubiera varias sucursales, cada una se
  marcaría una vez, en la página que la presenta.
- **En los listados, cada resultado es un libro**, no una publicidad ni un producto genérico: es
  lo que la librería vende, con su precio y su disponibilidad. Por eso cada tarjeta es un `Book`
  (más específico que `Product`) con su `Offer`, dentro de una `ItemList` que dice el orden. No hay
  publicidad en el sitio; si la hubiera, no se marcaría como un libro del catálogo.
- **La ficha es el libro** con su oferta: la página más importante para el buscador, y la única
  que tiene todos los datos (ISBN, formato, descripción completa). Lleva además la miga de pan,
  que el buscador muestra en lugar de la URL.
- **Las páginas que no se buscan no se marcan**: la reserva, las del personal (piden ingresar) y
  las de error no tienen nada que mostrar en un resultado de búsqueda.

#### Decisiones

- **Microdata y no JSON-LD**, porque es lo que pide la consigna. Tiene una ventaja: el dato marcado
  es el mismo que se ve, así que no puede quedar desactualizado respecto de la página.
- **El precio va en un `<meta>`** y no en el `<data value="15800">` que lo muestra. Según HTML, el
  `itemprop` de un `<data>` toma su `value`, pero el validador de schema.org lee el texto
  («$15.800»), que no es un precio.
- **El `itemprop="name"` va en un `<span>` dentro del enlace**: puesto en un `<a>`, la microdata
  toma el `href` y no el texto. Lo mismo con el teléfono y el correo del pie.
- **La tarjeta vacía del `<template>` del catálogo no lleva microdata**: el contenido de un
  `<template>` no es parte de la página, y los buscadores leen el listado que imprime el servidor
  para cada URL, que es el mismo que arma el JS al filtrar.
- **La miga de pan es visible**, no sólo microdata: los buscadores piden que lo marcado sea lo que
  se ve, y además ayuda a volver al catálogo.

#### Pruebas

- El catálogo (páginas 1 y 2), una búsqueda sin resultados, una ficha y la portada con sus
  recomendaciones pasan el [validador de schema.org](https://validator.schema.org/) sin errores ni
  avisos.
- La tienda (`BookStore`, en la portada y en «Sobre nosotros») se agregó después, cuando el
  validador ya no aceptaba más pedidos desde nuestra conexión. Se revisó leyendo la microdata de
  las cuatro páginas con [extruct](https://github.com/scrapinghub/extruct) y comparándola con el
  vocabulario de schema.org (que cada tipo exista, que admita cada propiedad y que los valores de
  enumeraciones existan): sin errores.
- Con el stock de un libro en 0, su ficha cambia `availability` a `OutOfStock`.

### Carrito

El carrito estaba en el maquetado desde el TP1 (el enlace «Carrito» del encabezado, el panel
«Carrito de compras» del pie y el «Agregar al carrito» de la ficha), pero no hacía nada: el panel
decía siempre que estaba vacío. Ninguna consigna lo pide; se implementó antes de cerrar el TP5
para que el sitio no tuviera un botón muerto.

PAWPrints no cobra en línea: se reserva y se paga al retirar en la tienda (TP3). Por eso el carrito
**termina en una reserva con todos sus libros**, la misma de las consignas 2 y 3, que le llega al
personal por correo y en su listado.

| Dónde | Qué hace |
| --- | --- |
| Ficha y tarjetas del catálogo y de las recomendaciones | «Agregar al carrito» suma un ejemplar. Sin stock no aparece |
| Encabezado | «Carrito (3)»: cuántos ejemplares hay. Abre el panel |
| Panel lateral, en todas las páginas | Se abre desde la derecha (pantalla completa en el celular) con el botón del encabezado, al agregar un libro o con `#carrito` en la dirección. Cada libro con su tapa, − y + para la cantidad, el subtotal y «Quitar»; el total, «Reservar estos libros» y «Vaciar carrito». Se cierra con ×, Esc o tocando afuera |
| [`/reserva?libros[1]=3&libros[11]=1`](pawprints/backend/src/Controllers/ReservaController.php) | El formulario de reserva con un renglón por libro; con JavaScript se agregan y se quitan renglones y el resumen del costado se actualiza |
| Confirmación | Los libros reservados salen del carrito |

Archivos:
[`carrito.js`](pawprints/frontend/js/componentes/carrito.js) (el carrito y su panel),
[`renglones-reserva.js`](pawprints/frontend/js/componentes/renglones-reserva.js) (los renglones del
formulario), [`macros/carrito.html.twig`](pawprints/backend/views/macros/carrito.html.twig) (el
botón), [`Reserva`](pawprints/backend/src/Models/Reserva.php) y
[`ReservaRepository`](pawprints/backend/src/Models/ReservaRepository.php) (la reserva con varios
libros) y la tabla `reserva_libros` de [`esquema.sql`](pawprints/backend/db/esquema.sql).

#### Decisiones

- **El carrito vive en el navegador, en Local Storage** (`pawprints.carrito`), como el historial de
  búsquedas del TP4. Guardarlo en el servidor pedía abrir una sesión a cada visitante, y la sesión
  del sitio se abre sólo para el personal (consigna 3). Así sobrevive a recargar y a cerrar el
  navegador, se comparte entre pestañas, y lo que se lee se valida: un JSON roto no rompe la página.
- **Componentes propios**, como pide el TP4 para el JavaScript: sin librerías. Todo el HTML del
  panel se arma con `createElement` y `textContent`, nunca con `innerHTML` (consigna 6).
- **«Agregar al carrito» es un enlace a `/reserva?libro=N`.** Sin JavaScript reserva ese libro
  solo, como antes; con JavaScript, `carrito.js` toma el clic y lo agrega con los datos que trae
  el enlace en sus `data-*`, sin pedirle nada al servidor. El listener está en el documento, así
  también anda en las tarjetas que redibuja el filtro del catálogo (`/catalogo/json` suma el stock
  para eso).
- **Una reserva, varios libros.** `reservas` guarda al cliente y `reserva_libros` un renglón por
  libro, con su cantidad y **el precio de ese momento**: es el que el correo le informó al cliente,
  y no cambia si después cambia el del libro. Se guarda en una transacción, así no queda una
  reserva a medias.
- **Los mismos topes en el navegador y en el servidor**: hasta 10 libros distintos y 5 ejemplares
  de cada uno, o lo que quede en stock. El servidor vuelve a validar todo; además rechaza el mismo
  libro en dos renglones (el tope no se esquiva partiéndolo) y un libro sin stock.
- **El carrito pasa a la reserva por la dirección**, `/reserva?libros[3]=2&libros[7]=1`: el
  formulario lo arma el servidor, con los precios del catálogo y no los que guardó el carrito.
- **La base se migra sola.** Una base de antes del carrito tiene el libro en `reservas`;
  `esquema.sql` pasa cada reserva a `reserva_libros` y recién después borra las columnas viejas.
  MySQL no tiene `DROP COLUMN IF EXISTS`: se consulta `information_schema` y se arma el SQL con
  `PREPARE`, así el script se sigue pudiendo correr las veces que haga falta.
- **Un panel lateral, y sin JavaScript al pie.** Desde el TP1 el carrito era un `<aside>` al pie y
  «Carrito» un enlace a `#carrito`, porque sin JavaScript no había otra forma de mostrarlo. Al pie
  quedaba lejos: tocar «Carrito» llevaba hasta el fondo y al agregar un libro no se veía nada.
  `carrito.js` mueve el `<aside>` a un `<dialog>` modal que se abre con `showModal()`: el navegador
  oscurece y deja inerte el resto, retiene el foco adentro y lo cierra con Esc; el código sólo
  devuelve el foco a donde estaba. Sin JavaScript sigue el `<aside>` al pie.
- **Vacío invita a ir al catálogo.** «El carrito está vacío.» era el texto del maquetado, y vacío
  el carrito nuevo no se distinguía del de antes.
- **Los errores de cada renglón van con el id de su control** (`libro-0`, `cantidad-1`): el
  resumen de errores enlaza al campo y las macros de siempre lo marcan con `aria-invalid`.

#### Pruebas

- El panel: `/#carrito` lo abre vacío; agregar lo abre con el aviso; se cierra con Esc, con × y
  tocando afuera, y el foco vuelve al botón que lo abrió; la barra espaciadora en «Carrito» lo
  abre; con Tab el foco no sale del panel; en el celular ocupa toda la pantalla; sin JavaScript no
  hay panel y el carrito queda al pie.
- En Chrome, a 1366 y a 390 px: dos ejemplares desde la ficha, El Último Faro (stock 1) desde una
  tarjeta filtrada por «faro», que avisa al pedir el segundo, recargar, «Reservar estos libros»,
  enviar, y el carrito vacío en la confirmación; en la base, una reserva con sus dos renglones.
- El formulario con `?libro=3`, con `?libros[3]=2&libros[7]=1` y vacío, y por POST: sin libro, el
  mismo libro dos veces, más que el stock, 6 ejemplares, un id que no existe, 11 libros y
  `libro_id` como texto suelto. Cada uno con su mensaje y un `422`.
- `esquema.sql` sobre una base con reservas de antes (las pasa y borra las columnas), una segunda
  vez (no cambia nada) y en una base vacía.

### Revisión de las vistas

Antes de cerrar el TP5 se recorrieron todas las páginas en escritorio (1366 px) y en un celular
(390 px), con y sin sesión del personal, buscando errores de consola, desbordes horizontales y
lo que se ve mal. Lo que se corrigió:

- **Libros por página: 6, 12 o 24.** Eran 4, 8, 12 y 24, de cuando el catálogo tenía seis libros
  (TP3). La grilla tiene 1, 2 o 3 columnas según el ancho, y con 4 por página el cuarto libro
  quedaba solo en su fila. Los múltiplos de 6 llenan las tres grillas (y 12 y 24, también una de
  4). Están en `LibroRepository::CANTIDADES` y en `filtros-catalogo.js`.
- **Los eventos de la portada se calculan.** Tenían las fechas escritas a mano («Jueves 18 de
  septiembre»), vencidas y con el día de la semana mal (el 18/09/2026 fue viernes). Como las
  actividades se repiten con una regla fija (el club de lectura, el último jueves de cada mes; el
  taller, el primer sábado), [`Agenda`](pawprints/backend/src/Models/Agenda.php) calcula el próximo
  encuentro de cada una y la portada nunca anuncia algo que ya pasó. Los nombres de los días y los
  meses van en la clase para no depender de la extensión `intl` ni del locale del servidor.
- **«Ver sección» de la promoción lleva a la ficción.** Apuntaba a `/catalogo?categoria=ficcion`,
  un parámetro que no existe, y mostraba el catálogo entero; ahora es `?genero=Ficción`.
- **Sin textos de relleno en «Sobre nosotros».** La historia, los pilares («Pilar 1 / Descripción
  del Pilar 1…») y las indicaciones para llegar tenían el texto provisorio del maquetado.
- **Una tapa propia para cada libro.** Había seis tapas, con el título impreso, para 30 libros: del
  7 en adelante cada libro mostraba la de otro («Ángeles de Papel» salía con la de «El Laberinto
  de los Vientos»). Las 24 que faltaban se compusieron con
  [`diseño/tapas/componer-tapas.py`](diseño/tapas/componer-tapas.py), con el mismo diseño que las
  seis originales y un fondo ilustrado según el género (créditos en
  [`img/CREDITOS.md`](pawprints/frontend/img/CREDITOS.md)). `libros.sql` termina con un `UPDATE`
  que corrige una base ya cargada: cambia sólo las que siguen con una tapa prestada, así que no
  pisa la que se haya subido desde el sitio.

### Publicación

El TP5 está en la misma dirección que el TP3 y el TP4, **<https://3-23-199-91.sslip.io>**, en el
mismo servidor (EC2 `t3.micro` con Ubuntu 26.04.1, Apache y PHP 8.5.4). Lo nuevo es la base de
datos, que va en el mismo servidor, y las dependencias de Composer. Se corrió, como `ubuntu`:

**1. Memoria de intercambio.** El `t3.micro` tiene 1 GB para Apache y MySQL juntos, y no traía
swap:

```bash
sudo fallocate -l 1G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**2. MySQL, la extensión de PDO y Composer**, de los repositorios de Ubuntu (MySQL 8.4.13,
php8.5-mysql 8.5.4, Composer 2.9.5):

```bash
sudo apt-get update
sudo apt-get install -y mysql-server php8.5-mysql composer
```

**3. Configuración de MySQL.** Un archivo nuevo, `/etc/mysql/mysql.conf.d/pawprints.cnf`:

```ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
performance_schema = OFF
innodb_buffer_pool_size = 128M
```

La base escucha sólo en `127.0.0.1`: el sitio está en el mismo servidor y el puerto 3306 no queda
expuesto (Ubuntu ya trae ese valor; se deja escrito para que no dependa de eso). Las otras dos
líneas bajan la memoria que usa MySQL, pensada para servidores más grandes: el catálogo entra
entero en 128 MB.

```bash
sudo systemctl restart mysql
```

**4. Código, dependencias y caché de las plantillas:**

```bash
cd /var/www/pawprints
sudo git pull --ff-only
cd pawprints/backend
sudo COMPOSER_ALLOW_SUPERUSER=1 composer install --no-dev --optimize-autoloader
sudo mkdir -p cache && sudo chown www-data:www-data cache
```

`--no-dev` deja afuera lo que sólo se usa para programar, y `--optimize-autoloader` arma el mapa
de clases una vez en lugar de buscarlas en cada pedido. En producción Twig guarda las plantillas
compiladas en `backend/cache/`, que tiene que poder escribir Apache.

**5. La base.** `esquema.sql` y `libros.sql` se corren como `root` de MySQL, que en Ubuntu entra
con el usuario del sistema (`sudo mysql`, sin contraseña). Después se le cambia la contraseña al
usuario `pawprints`, que en `esquema.sql` es la de desarrollo:

```bash
sudo mysql < db/esquema.sql
sudo mysql < db/libros.sql
sudo mysql -e "ALTER USER 'pawprints'@'localhost' IDENTIFIED BY '<clave nueva>';
               ALTER USER 'pawprints'@'127.0.0.1' IDENTIFIED BY '<clave nueva>';"
```

y en `backend/config/config.ini` se agregó la sección `[db]` con esa clave, que sólo está en el
servidor:

```ini
[db]
servidor = "127.0.0.1"
puerto = 3306
base = "pawprints"
usuario = "pawprints"
clave = "<clave nueva>"
```

La sección `[open_library]` no hace falta: sin ella se usan las direcciones de Open Library.

**6. El personal.** Un usuario por integrante, cada uno con su contraseña, que se le pasó por
privado:

```bash
sudo php bin/crear-personal.php
```

Apache no cambió: el `X-Content-Type-Options: nosniff` de los archivos estáticos ya estaba en el
sitio de HTTPS desde el TP3. Los correos siguen guardándose como archivo
(`correo.transporte = "archivo"`), igual que en el TP3 y el TP4, porque el grupo no tiene una
cuenta de correo para el sitio; para mandarlos de verdad alcanza con completar `[smtp]` y pasar a
`"smtp"`.

Para actualizar el sitio con una versión nueva:

```bash
cd /var/www/pawprints && sudo git pull --ff-only
cd pawprints/backend && sudo COMPOSER_ALLOW_SUPERUSER=1 composer install --no-dev --optimize-autoloader
sudo mysql < db/esquema.sql   # si cambió la base: se puede volver a correr
sudo mysql < db/libros.sql    # si cambió el catálogo: no pisa lo cargado desde el sitio
```

`esquema.sql` vuelve a darle al usuario `pawprints` los permisos de cada tabla, pero no le cambia
la contraseña (`CREATE USER IF NOT EXISTS`). Las plantillas compiladas no hace falta borrarlas:
Twig vuelve a compilar la que cambió.

La 5.1.0 (el [carrito](#carrito) y la [revisión de las vistas](#revisión-de-las-vistas)) se publicó
así, con los dos scripts: `esquema.sql` migró las reservas a `reserva_libros` y `libros.sql` le dio
su tapa a los libros 7 a 30. La 5.1.1 (el carrito como panel lateral) no cambió la base: alcanzó con el
`git pull`.

Cómo se comprobó que anda:

```bash
U=https://3-23-199-91.sslip.io
for r in / /catalogo "/catalogo?q=cosmos" /libros/3 /sobre-nosotros /reserva /personal/ingresar \
         /catalogo/json; do
  printf '%-20s %s\n' "$r" "$(curl -s -o /dev/null -w '%{http_code}' "$U$r")"
done                                                       # todas 200
curl -s -o /dev/null -w '%{http_code}\n' $U/personal/pedidos # 303: pide ingresar
timeout 5 bash -c '</dev/tcp/3.23.199.91/3306' || echo "3306 cerrado"
```

Y en Chrome, en la dirección pública y también a 390 px de ancho: una reserva que aparece en el
listado de pedidos, el ingreso del personal, el autorrelleno con el ISBN `9780140328721` y la carga
de ese libro sin tapa, que guardó la de Open Library en `frontend/img/tapas/`. Lo que cargó la
prueba se borró después.

## Entorno de desarrollo

| Componente | Versión |
| --- | --- |
| Sistema operativo | CachyOS (Arch Linux), kernel 7.3.3 |
| Navegadores | Mozilla Firefox 160.0 y Google Chrome 157 |
| Servidor de pruebas | PHP 8.5.12 (`php -S`) |
| Base de datos | MySQL 8.4.11 (en un contenedor de Docker) |
| Dependencias | Composer 2.11.2 · Twig 3.30.0 |
| Control de versiones | Git 2.56.1 |
| Wireframes · SiteMap | Figma · Whimsical |

El sitio se sirve con PHP (el servidor incorporado en desarrollo, Apache en el servidor publicado)
y funciona en cualquier navegador moderno. Las maquetas del TP2 siguen siendo HTML y CSS estáticos.
