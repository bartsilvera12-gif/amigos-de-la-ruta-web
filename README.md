# Amigos de la Ruta — sitio web

Esqueleto del sitio institucional/tienda de ADR. Es un sitio **estático**: no hay build,
no hay framework, no hay dependencias que instalar.

```
index.html     el sitio completo (export .dc.html de DesignCode)
support.js     runtime dc-runtime que interpreta los tags <x-dc>. Generado, no editar a mano.
anim.css       animaciones (keyframes, reveals, hovers)
anim.js        dispara los reveals al entrar en viewport
assets/        imágenes propias del sitio (emblema ADR)
fuentes/       material de referencia — NO se publica (ver .vercelignore):
               manual de identidad visual, proyecto integral y capturas
```

## Ver el sitio localmente

Hay que servirlo por HTTP — abrir `index.html` con doble clic no alcanza, porque las
rutas internas son absolutas (`/support.js`, `/assets/...`):

```bash
python -m http.server 8000
```

Y entrar a http://localhost:8000

## Dónde vive

**amigosderuta.com, en Hostinger**, desplegado por git. El sitio es estático: lo que hay
en el repo es lo que se sirve.

Vercel quedó de los primeros pasos y sirve como preview, pero **el dominio real es el de
Hostinger** y es a donde apuntan los metadatos. Las URL absolutas están en tres archivos:
el `<head>` de `index.html` (canonical, og:url, og:image, twitter:image), `robots.txt` y
`sitemap.xml`. Si el dominio cambia, hay que tocar esos tres.

**El material interno ya no vive en este repo.** `fuentes/` tenía el manual de marca, el
pliego funcional y las capturas de referencia, y en Hostinger quedaban descargables desde
el dominio: `.vercelignore` los tapaba en Vercel, pero Hostinger no lee ese archivo. Como
este repo ES la raíz web, se quitaron. Siguen en el historial de git:

```bash
git show f0bd25e^:fuentes/Manual_de_Identidad_Visual_ADR_12_paginas.pdf > manual.pdf
```

`.htaccess` igual bloquea `/fuentes/`, `.git` y los archivos de config, como segunda
barrera por si algo vuelve a caer ahí. No guardar material interno en este repo: lo que
está acá se publica.

Pendiente de decidir: www contra sin www. Las dos responden y hoy no redirigen; el
canonical ya le dice a Google cuál es la buena. Si quieren el redirect, va en el mismo
`.htaccess`.

## Animaciones

Viven en `anim.css` y `anim.js`, **fuera** del export, para que reemplazar `index.html` no
se las lleve puestas. El markup sólo aporta atributos `data-*`:

| Atributo | Qué hace |
| --- | --- |
| `data-reveal` | Aparece al entrar en viewport. Variantes: `up` (default), `down`, `left`, `right`, `zoom`, `fade`, `clip`. |
| `data-stagger` | En un contenedor: sus hijos entran escalonados, uno detrás de otro. |
| `data-card` | Tarjeta que levanta al pasar el mouse y hace zoom a su imagen. |
| `data-zoom` | La "imagen" de una tarjeta cuando es un `background-image` y no un `<img>`. |
| `data-shine` | Barrido de luz sobre el botón al pasar el mouse. |
| `data-underline` | Subrayado que crece de izquierda a derecha. |
| `data-kenburns` | Zoom lento y continuo sobre una foto de fondo. |
| `data-float`, `data-bob`, `data-halo`, `data-drift` | Movimientos de ambiente en bucle. |
| `data-bar` | Barra de progreso que crece al entrar en viewport. |

Dos cosas a no romper:

- **Nada queda invisible si falla el JS.** El estado inicial oculto de `data-reveal` sólo
  aplica bajo `html.adr-js`, clase que pone `anim.js`. Sin JS, con `prefers-reduced-motion`,
  o si el script explota, el contenido se ve igual.
- **El watchdog mira si el mecanismo está vivo, no el reloj.** A los 6 s (y a los 15 s)
  revela todo *sólo si no hubo ni un reveal*, señal de que el observer no arranca. Un
  elemento al que todavía no scrollearon tiene que seguir escondido por horas si hace
  falta: revelar por tiempo mataba las animaciones en cualquier visita larga. También
  se revela de entrada si `window.innerHeight` es 0 (pestaña oculta), porque ahí
  IntersectionObserver no dispara nunca.
- **No pongas animaciones con `transform` sobre elementos cuyo `transform` sea un binding
  del export** (el botón flotante de WhatsApp, el track del carrusel): el estilo inline gana
  y se pelean. En esos casos va `data-shine`, que no usa transform sobre el elemento.

Los hovers globales enganchan por `[style*="cursor: pointer"]`, porque el export define todo
con estilos inline y no deja clases a las que agarrarse. React serializa el inline
normalizado, así que el selector es estable.

## Estructura del sitio

| URL | Vista |
| --- | --- |
| `#/` | Inicio — hero, próximos viajes, detalle del viaje destacado, reserva y teaser de tienda |
| `#/nosotros` | Quiénes somos |
| `#/viajes` | Listado de viajes con filtros |
| `#/viajes/<slug>` | Detalle de un viaje: itinerario, incluye/no incluye, salidas, paquetes y reserva |
| `#/motos` | Las motos: estilos de la flota |
| `#/galeria` | Galería |
| `#/tienda` | Tienda |
| `#/tienda/<sku>` | Ficha de producto |
| `#/faq` | Preguntas frecuentes |

Las rutas van en el hash porque el sitio es un único `index.html` servido estático.
Son enlazables y el botón Atrás funciona. Toda la traducción entre URL y estado está en
`urlDeEstado()` / `rutaDesdeUrl()`: cuando el catálogo salga del ERP y cada evento tenga
su propia página, se cambia ahí y nada más.

## Cada viaje es dueño de su contenido

El pliego lo pide explícito: *"No programar campos exclusivos para Route 66, Daytona,
Alaska o Sturgis"*. Antes el itinerario, las inclusiones, las salidas y los paquetes eran
constantes globales con el contenido de Route 66, así que "Ver detalle" de cualquier viaje
mostraba Route 66. Ahora cada entrada de `EVENTS` trae lo suyo:

```js
{ slug, name, img, foto, resumen, specs,
  itinerario: [...], incluye: {es,pt}, noIncluye: {es,pt},
  salidas: [...], paquetes: [...] }
```

**Sólo Route 66 tiene el contenido cargado.** Los demás viajes llevan itinerario e
inclusiones vacíos a propósito — la vista oculta lo que está vacío y muestra un aviso de
"se publica próximamente" en vez de pestañas en blanco. No se inventó contenido de viajes
que la empresa vende de verdad: eso lo carga ADR (o, más adelante, el ERP).

La sección de detalle es **un solo markup** que sirve al inicio (viaje destacado) y a
`#/viajes/<slug>`. No hay dos copias que mantener sincronizadas.

## Imágenes que dependen de datos

Van siempre como `background-image:url({{ ... }})` sobre un `div`, nunca como
`<img src="{{ ... }}">`. El parser del navegador ve el `src` antes de que el runtime lo
resuelva y pide la plantilla literal como si fuera una ruta: un 404 por carga. El export
original ya hacía esto por la misma razón.

## Documentos legales (dLocal Go)

La pasarela exige, visibles y accesibles: términos y condiciones (porque se venden
servicios), política de envíos y devoluciones (porque se venden productos), datos legales
de la empresa y datos de contacto reales. Están en `#/terminos`, `#/envios` y
`#/privacidad`, enlazados desde el pie en las tres vistas.

Los tres salen de `DOCS_LEGALES` y comparten un mismo markup: cambia el contenido, no la
página. El contenido **no es genérico**: describe cómo opera ADR de verdad —seña,
cuotas hasta 45 días antes, medios de pago y monedas, qué incluye y qué no, requisitos de
licencia y documentación, entrega del kit en el check-in, envíos a los tres países y
retiro en el viaje.

### Cláusulas provisorias

Seis párrafos llevan `provisorio: true`. Son condiciones que ADR todavía no había
definido y que dLocal exige publicadas, así que se completaron con lo **estándar del
rubro** —no con números al azar— para que, si salen así, sean defendibles y justas con el
cliente. Se ven como política normal, sin recuadro, porque un "a completar" en pantalla
hace que la revisión rebote.

```bash
grep -n 'provisorio: true' index.html
```

Lo que hay que confirmar con ADR:

| Documento | Cláusula provisoria |
| --- | --- |
| Términos | Escala de cancelación: +90 días devuelve todo menos la seña (queda a favor 12 meses); 89–45 retiene la seña; 44–30 retiene 50%; −30 sin devolución |
| Términos | Reembolsos en 30 días hábiles por el mismo medio; cesión del lugar hasta 30 días antes, una vez y sin costo |
| Envíos | Paraguay Gs 35.000 / Gs 50.000 interior, 2–5 días; Brasil y Argentina USD 25, 7–15 días |
| Envíos | Envío gratis desde USD 120; impuestos de importación a cargo del comprador |
| Envíos | Cambio de talle dentro de 15 días; el flete lo paga el comprador salvo error nuestro |
| Envíos | Falla reportada en 7 días con fotos; reembolso en 10 días hábiles; flete de devolución a nuestro cargo |

Cuando ADR las confirme, se corrige el texto y se saca el flag. El plan es que terminen
administrándose desde el ERP, como ya pasa con el contacto.

### Datos legales

`LEGAL` tiene la razón social, el RUC y la dirección fiscal, y se muestran en el pie y al
final de cada documento. Tienen que coincidir con lo registrado en la cuenta de dLocal Go.

El **timbrado electrónico no va en el sitio**: es un dato de facturación, se configura en
el ERP y además vence. dLocal no lo pide acá.

## Qué hay que completar antes de salir a producción

Todo junto, arriba del `<script>` de la lógica en `index.html`, salvo los ids de medición:

| Dónde | Qué falta |
| --- | --- |
| `WHATSAPP` | Número real de ADR. Hoy `595981000000`, el de relleno. Lo usan el botón flotante, el teléfono de contacto y el envío de la reserva. |
| `TELEFONO_VISIBLE` | El mismo número, como se muestra en pantalla. |
| `REDES` | URLs de Instagram, Facebook, YouTube y TikTok. Las vacías no se muestran (en vez de quedar como enlaces muertos). |
| `analytics.js` → `IDS` | GA4, GTM y Meta Pixel. Vacíos = no se carga ningún script de terceros ni se setea una sola cookie. |

## Medición

`analytics.js` deja el cableado listo y apagado. El sitio llama a `window.adrTrack(evento, datos)`,
que es un no-op silencioso mientras no haya ids. Los eventos son los que pide el pliego:

- `visita` — sale sola del page view de cada plataforma.
- `inicio_inscripcion` — primera interacción real con el formulario de reserva (una sola vez por sesión; ver la sección no cuenta).
- `reserva` — "Reservar mi lugar" con los datos válidos, con viaje, paquete y total.
- `compra` — cuando Bancard aprueba un pago con tarjeta (seña o pedido), en la pantalla de resultado.

## WhatsApp contextual

El mensaje precargado dice desde dónde consulta la persona, como pide el pliego:

| Dónde está | Mensaje |
| --- | --- |
| Inicio | el viaje que muestra el carrusel en ese momento ("...por el viaje Route 66") |
| Viajes / Tienda / FAQ | la sección |
| Detalle de producto | el producto y su SKU |

El detalle de producto manda sobre la vista, porque es lo más específico que la persona tiene abierto.

## Idiomas

Tres: **español, portugués e inglés**. `IDIOMAS` arriba del script maneja el selector;
agregar un cuarto es sumarlo a esa lista y a `COPY`.

Todo texto traducible es un objeto `{ es, pt, en }` — tanto las ~136 claves de `COPY`
como los textos de los datos (eventos, itinerario, paquetes, productos, FAQ, motos,
hotel). `pick()` cae a español si falta una clave, así que un idioma incompleto degrada
en vez de romper; hoy los tres están completos.

Al tocar textos, **cuidado con las listas paralelas**: el medio de pago estaba definido
dos veces (una para dibujar, otra para armar el mensaje de WhatsApp) y la segunda quedó
sin traducir, así que el pedido en inglés decía "Tarjeta". Ahora sale todo de
`MEDIOS_PAGO`.

## Nosotros

Contenido **real**, aportado por ADR: la comunidad la lideran Rafa y Jackie, y los
encuentros internacionales van en `ENCUENTROS` (4º Gramado 2025, 5º Foz 2026, 6º Caldas
Novas del 16 al 19 de septiembre de 2027). La tarjeta del próximo encuentro se resalta
sola: sale de `estado: "proximo"`, no de un estilo escrito a mano. Al sumar la 7ª edición,
basta cambiar ese campo.

Las fotos son propias (`assets/`), no stock. Dos cosas a saber de ellas:

- La selfie del portal de Gramado venía **espejada** (cámara frontal): el cartel se leía al
  revés. Se guardó volteada horizontalmente.
- La imagen del póster del 4º encuentro (`encuentro-gramado-2025.webp`) está en el repo
  pero no se usa en la página: lleva el título quemado encima y chocaba con el texto del
  hero. Se usa la versión limpia de la misma foto.
- **Cada foto declara su punto de interés** (`pos`), no se confía en `center`. Las fotos
  van en contenedores anchos con `background-size: cover`, así que una vertical recortada
  al centro pierde las cabezas — fue justo lo que pasó con la de Rafa y Jackie en ruta.
  Al cambiar una foto, ajustar su `pos`: el porcentaje es qué parte del alto queda
  centrada en el recorte (12% ≈ parte superior, 60% ≈ parte inferior).

La estructura sigue a maxingpy.com/nosotros: kicker, título en pregunta, prosa corta y una
fila de tarjetas de datos.

## Las motos

`MOTOS`, arriba del script. Cada tarjeta lleva el **estilo** como título y los modelos
listados aparte, a propósito: la foto ilustra el estilo, no afirma que esa unidad
concreta sea la de ADR. Las fotos actuales son de stock, verificadas una por una antes
de etiquetarlas (Harley Electra Glide, Honda Gold Wing, Harley Softail, BMW R 1250 GS
Adventure). **Reemplazarlas por las de la flota propia.**

## El hotel del viaje

Es un campo `hotel` por evento — hoy sólo Route 66 lo tiene; un viaje sin hotel cargado
no muestra la sección. Lleva categoría, descripción, servicios y fotos.

**Falta el nombre del hotel y sus fotos reales.** `hotel.nombre` está vacío a propósito:
no se inventa el hotel de un viaje que se vende de verdad. Mientras esté vacío, la ficha
muestra la categoría y avisa que el hotel se confirma con el itinerario, y las imágenes
son de referencia.

## Monedas de cobro

El pliego pide soporte inicial para **USD, BRL y PYG**. Los precios del catálogo están en
dólares: esa es la moneda base (`MONEDA_BASE`). Lo que se elige en el formulario es en qué
moneda se **cobra**, y el resumen convierte total, saldo y seña.

Las cotizaciones viven en `COTIZACIONES`, en `index.html`:

```js
const COTIZACIONES = {
  fecha: "07/10/2026",
  USD: { tasa: 1,    simbolo: "USD", decimales: 0, locale: "de-DE" },
  BRL: { tasa: 5.06, simbolo: "R$",  decimales: 2, locale: "pt-BR" },
  PYG: { tasa: 6048, simbolo: "Gs",  decimales: 0, locale: "de-DE" }
};
```

**Hay que mantenerlas al día.** Son de referencia, no una cotización en firme. Por eso el
objeto lleva `fecha` y el sitio la muestra en pantalla junto a la tasa usada: una
cotización vieja se nota, en vez de pasar por buena. Cuando el ERP esté conectado, salen
de ahí.

Cada moneda trae su `locale` y sus `decimales` porque no se escriben igual: el guaraní no
lleva decimales, el real usa coma. El dólar va sin decimales para que el resumen se lea
igual que los precios del catálogo (`USD 7.900`).

Alcanza a **todo el sitio**: el resumen de la reserva, los precios de la tienda, la ficha
de producto, el carrito y los dos pedidos de WhatsApp. Hay un selector en el formulario de
reserva y otro en los filtros de la tienda, y los dos escriben el mismo estado — el sitio
nunca muestra dos monedas distintas a la vez.

**El filtro de precios sigue comparando en dólares**, aunque muestre la etiqueta
convertida. Filtrar sobre el valor convertido metería el redondeo de la cotización en el
criterio de búsqueda: un producto entraría o saldría del listado según el cambio del día.

El pedido que sale por WhatsApp cumple lo que pide el pliego — *"guardar siempre moneda e
importe original del pago, tipo de cambio aplicado y equivalente"*:

```
Moneda de cobro: PYG
Total contratado: Gs 47.779.200
Saldo pendiente: Gs 38.707.200
Equivalente: USD 7.900 (1 USD = Gs 6.048, 07/10/2026)
```

## Formulario de reserva

Está en la sección "Reservá en cuatro pasos" y funciona de verdad: se elige viaje,
salida y paquete, se cargan los datos del participante, y el resumen calcula paquete,
pasajeros, total contratado, saldo pendiente y la barra de avance. La seña es fija
(`DEPOSIT`, USD 1.500).

**Falta poner el número real de WhatsApp.** El botón "Reservar mi lugar" valida los
campos y abre `wa.me` con la reserva ya escrita, pero apunta a la constante `WHATSAPP`
de `index.html`, que hoy tiene el número de relleno que ya traía el sitio
(`595981000000`). Formato internacional, sólo dígitos, sin `+` ni espacios.

### Desplegables

No hay ningún `<select>` nativo en el sitio. El nativo abre con el chrome del sistema
operativo — fondo blanco, resalte azul — y eso no se puede tematizar desde CSS, así que
desentonaba con todo lo demás. En su lugar hay un desplegable propio (`dropdown()` y
`dropdownOpts()` en la lógica), usado por los cuatro selectores de la reserva y por el
orden de la tienda.

Detalles que conviene conservar si se tocan:

- Disparador y opciones son `<button type="button">`, no `div`. Así se enfocan con Tab y
  se activan con Enter o Espacio sin escribir nada de teclado a mano.
- Cierra al tocar afuera gracias a una tapa `position:fixed` detrás del panel, no con un
  listener global en `document`: no hay que acordarse de desengancharlo.
- `openSel` guarda cuál está abierto, así que sólo puede haber uno a la vez.

Sobre los datos: el catálogo sólo modela **Route 66** en profundidad — es el único viaje
con salidas y paquetes propios (`DEPARTURES`, `PACKAGES`). Para los demás, el formulario
deriva una salida única y un "paquete base" de 1 persona a partir del propio evento, así
el total siempre sale de un precio real del catálogo. Si se quieren paquetes por viaje,
hay que extender esos datos.

## Si se reemplaza el export de DesignCode

El export emite las rutas internas **relativas** (`./support.js`, `assets/...`) y sin
`<title>`. Al reemplazar `index.html` hay que volver a:

1. pasar esas rutas a absolutas (`/support.js`, `/assets/...`),
2. re-agregar el `<title>` y el `<link rel="icon">` en el `<head>`,
3. re-agregar `<link rel="stylesheet" href="/anim.css">` y
   `<script src="/anim.js" defer></script>`, y
4. volver a poner los atributos `data-*` de la tabla de arriba.

## Límite conocido

`support.js` descarga React 18, ReactDOM y Babel standalone desde unpkg.com y transpila el
HTML en el browser. O sea: el sitio **necesita internet** para pintar y el primer paint baja
~1 MB de CDN, además de transpilar en caliente. Alcanza de sobra para mostrar el esqueleto;
si el sitio pasa a producción real, conviene portar las vistas a componentes de un framework
y dejar de depender de unpkg.

## Pago con tarjeta (Bancard)

Lo maneja el ERP (`neura-erp-amigosdelaruta`, ver su `docs/bancard.md`). El sitio solo:

- sabe si está encendido por `pago_tarjeta` del catálogo, y toma de `config.cobro_bancard` la seña (`DEPOSIT`) y la
  cotización a Gs, para mostrar lo mismo que se cobra;
- con **Tarjeta** elegida en la reserva (y un viaje del ERP), o con nombre cargado en el carrito, registra la
  reserva/pedido y abre el formulario de Bancard en un modal, **sin** mandar el mensaje de WhatsApp;
- al volver de Bancard (`/?pago=<id>`) muestra el resultado con fecha y hora, número, importe y respuesta, que es lo
  que Bancard exige mostrar (y nada de código de autorización ni respuesta extendida).

Con el pago apagado en el ERP, todo sigue como antes: WhatsApp.
