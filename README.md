# Humble Bundle Tools

Userscript for the Humble Store: wishlist tools plus GG.deals and PCGamingWiki buttons. / Userscript para la Humble Store: herramientas de lista de deseos y botones a GG.deals y PCGamingWiki.

**⚡ Quick install / Instalación rápida:** **[Install / Instalar](https://github.com/g31w0fw0rld/humble-bundle-tools/raw/main/humble-bundle-tools.user.js)** — also on / también en [GreasyFork](https://greasyfork.org/scripts/588193) · [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/Humble_Bundle_Tools).

> You need a userscript manager first: [Violentmonkey](https://violentmonkey.github.io/) (open source) or [Tampermonkey](https://www.tampermonkey.net/). On Chrome and Edge, also turn on **Allow user scripts** on the extension's own page in `chrome://extensions` — without it nothing runs. Step-by-step under [English](#english).
>
> Necesitas antes un gestor de userscripts: [Violentmonkey](https://violentmonkey.github.io/) (código abierto) o [Tampermonkey](https://www.tampermonkey.net/). En Chrome y Edge, activa además **Allow user scripts** en la página de la propia extensión en `chrome://extensions`; sin eso no se ejecuta nada. Pasos detallados en [Español](#español).

![The toolbar the script adds above the Humble wishlist](docs/screenshot-wishlist.png)

*Wishlist (`/wishlist`): sort, direction, platform filter, "only discounted", "remember", copy link and "Learn more", all in one row above your games. / Lista de deseos (`/wishlist`): orden, dirección, filtro de plataforma, "solo con descuento", "recordar", copiar enlace y "Saber más", todo en una fila sobre tus juegos.*

<img src="docs/screenshot-wishlist-mobile.png" width="375" alt="The same wishlist toolbar at phone width, wrapped into rows">

*The same toolbar on a phone: sort and platform share the first row, the two checkboxes the second, and copy link with "Learn more" the third. / La misma barra en un móvil: orden y plataforma comparten el primer renglón, las dos casillas el segundo, y copiar enlace con "Saber más" el tercero.*

![The GG.deals and PCGamingWiki buttons in a single row at the end of the purchase column of a Humble product page](docs/screenshot-store.png)

*Product page (`/store/`): both buttons close the purchase column in a single row, below "Add to cart" and the wishlist button. / Página de producto (`/store/`): los dos botones cierran la columna de compra en una sola fila, bajo "Add to cart" y el botón de lista de deseos.*

<img src="docs/screenshot-store-mobile.png" width="375" alt="The two buttons closing the purchase column at phone width">

*The same page on a phone: the pair still closes the column, under "Add to cart" and the wishlist button, sharing one row at full width. / La misma ficha en un móvil: el par sigue cerrando la columna, bajo "Add to cart" y el botón de lista de deseos, compartiendo un renglón a todo el ancho.*

## English

### What it does

**Wishlist (`/wishlist`)**

> **On hold since December 2026.** Humble rebuilt its store and took the wishlist down while it rebuilds it: `/store/wishlist` now says it will be back soon, and `/wishlist` returns 404. Until it is back, the script shows a notice there instead of the toolbar, with the "Learn more" button; once the list works again we will check whether these features are still needed, since the new one may already have them. What follows is the toolbar as it worked on the old wishlist.

- **Sort** by date added, name, price or discount percentage, with an **↑ / ↓ toggle** for ascending or descending. "Added" restores Humble's own original order — it is read from the index Humble puts on each row, not guessed from the current layout.
- **Filter by platform:** Steam, Epic, GOG, Ubisoft, EA, key or DRM-free. The dropdown is **built from what is actually in your list**, so it never offers a platform that would return nothing.
- **Only discounted:** hides everything that is not on sale. A game counts as discounted if Humble marks it on sale *or* if the original price is higher than the current one, and when the percentage badge is missing the script works the discount out from the two prices — so sorting by discount stays correct either way.
- **Remember:** saves your sort and filters and reapplies them when you come back. Turn it off and nothing is written: the toolbar stops persisting anything.
- **Copy link:** builds a URL that reproduces your sort, direction, platform and "only discounted" when opened. The parameters are **plain and readable** (`wlsort`, `wldir`, `wlplat`, `wldisc`), so the link is bookmarkable and you can even edit it by hand. If the browser blocks clipboard access, the URL is shown in a dialog so you can copy it yourself.
- **"Learn more"** button with the full explanation inside the page, and a tooltip on every control — drawn with **Humble's own tooltip**, the same one the product buttons use, and not the browser's little grey box. If Humble ever drops those styles, the control falls back to the browser tooltip so the explanation is never lost.

**Product pages (`/store/`)**
- Adds a **GG.deals** button (prices and deals across stores) and a **PCGamingWiki** button (fixes, technical notes, known issues), side by side in a single row at the end of the purchase column, each taking half the width.
- **Only on PC games.** The script first checks the product's platform icons for a PC one — Windows, Linux or Mac, a PC-only store such as Steam, GOG or Epic, or the Humble app — so console-only products are left alone: PCGamingWiki would have nothing to say about them.
- Both search by the game's name, which is **cleaned first**: the commercial wrapping Humble adds ("Buy …", "… on Humble Store", trademark symbols) is stripped so the search sees the name and nothing else. PCGamingWiki gets a bit more work: the edition suffix comes off, and on a DLC it is sent to the base game instead — the wiki documents DLC inside the game and has no page of its own for them. Humble names it only in the notice it shows you ("requires the base game …"), which now comes in the page's language with the base game as a link, so the script takes the name from that link whatever the language; if the notice arrives after the buttons, the link is rewritten when it does. Being name searches they can still miss, so **each button says so in its tooltip** — the label carries the destination, the tooltip carries the uncertainty.
- The PCGamingWiki logo travels **inline as SVG**, because its favicon returns 403 to hotlinking; the GG.deals favicon loads as a normal image and, if it were ever blocked, removes itself and leaves the button working with just its label.
- Both open in a new tab, with `rel="nofollow noopener external"`.

**Language:** the toolbar comes in **6 languages** — Spanish, English, German, French, Italian and Chinese — taken from the language ticked in Humble's own footer selector, so the toolbar does not contradict the page around it; then from `<html lang>`, then from your browser, falling back to English.

**Install:**
1. Install a userscript manager: [Violentmonkey](https://violentmonkey.github.io/) (open source, Chrome/Edge/Firefox) or [Tampermonkey](https://www.tampermonkey.net/). On Chrome and Edge, also turn on **Allow user scripts** on the extension's own page in `chrome://extensions` — without it nothing runs.
2. Open the installer: [humble-bundle-tools.user.js](https://github.com/g31w0fw0rld/humble-bundle-tools/raw/main/humble-bundle-tools.user.js) (also on [GreasyFork](https://greasyfork.org/scripts/588193) and [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/Humble_Bundle_Tools)).

**Site:** `humblebundle.com`

## Español

### Qué hace

**Lista de deseos (`/wishlist`)**

> **En pausa desde diciembre de 2026.** Humble rehízo su tienda y retiró la lista de deseos mientras la rehace: `/store/wishlist` dice ahora que volverá pronto, y `/wishlist` da 404. Mientras no vuelva, el script muestra ahí un aviso en lugar de la barra, con el botón "Saber más"; cuando la lista vuelva a funcionar revisaremos si estas funciones siguen haciendo falta, porque puede que la nueva ya las traiga. Lo que sigue es la barra tal como funcionaba en la lista de deseos anterior.

- **Ordenar** por fecha de agregado, nombre, precio o porcentaje de descuento, con un **botón ↑ / ↓** para ascendente o descendente. "Agregado" restaura el orden original de Humble — se lee del índice que Humble pone en cada fila, no se adivina de la maquetación actual.
- **Filtrar por plataforma:** Steam, Epic, GOG, Ubisoft, EA, clave o sin DRM. El desplegable **se arma con lo que realmente hay en tu lista**, así que nunca ofrece una plataforma que devolvería cero.
- **Solo con descuento:** oculta todo lo que no está en oferta. Un juego cuenta como rebajado si Humble lo marca en oferta *o* si el precio original es mayor que el actual, y cuando falta el badge de porcentaje el script lo calcula a partir de los dos precios — así ordenar por descuento sigue siendo correcto en cualquier caso.
- **Recordar:** guarda tu orden y tus filtros y los reaplica al volver. Si lo apagas no se escribe nada: la barra deja de persistir.
- **Copiar enlace:** genera una URL que al abrirla reproduce tu orden, dirección, plataforma y "solo con descuento". Los parámetros son **legibles** (`wlsort`, `wldir`, `wlplat`, `wldisc`), así que el enlace se puede guardar en marcadores e incluso editar a mano. Si el navegador bloquea el portapapeles, muestra la URL en un diálogo para copiarla tú.
- Botón **"Saber más"** con la explicación completa dentro de la página, y un tooltip en cada control —dibujado con **el tooltip de Humble**, el mismo que usan los botones de las fichas, y no con la cajita gris del navegador—. Si Humble quitara esos estilos, el control cae al tooltip del navegador y la explicación no se pierde.

**Páginas de producto (`/store/`)**
- Añade un botón de **GG.deals** (precios y ofertas entre tiendas) y otro de **PCGamingWiki** (arreglos, notas técnicas, problemas conocidos), lado a lado en una sola fila al final de la columna de compra, a mitad de ancho cada uno.
- **Solo en juegos de PC.** El script comprueba antes que entre los iconos de plataforma de la ficha haya uno de PC —Windows, Linux o Mac, una tienda que solo existe en PC como Steam, GOG o Epic, o la app de Humble—, así que los productos solo de consola se quedan sin botones: PCGamingWiki no tendría nada que decir de ellos.
- Los dos buscan por el título del juego, que se **limpia antes**: el envoltorio comercial que añade Humble ("Comprar …", "… en la tienda Humble", símbolos de marca registrada) se quita para que la búsqueda vea el nombre y nada más. PCGamingWiki lleva un paso más: se le quita el sufijo de edición y, en un DLC, se le manda el juego base, porque la wiki documenta los DLC dentro del juego y no tiene página propia para ellos. Humble lo nombra solo en el aviso que te muestra ("requiere el juego base …"), que ahora sale en el idioma de la página y con el juego base como enlace, así que el script toma el nombre de ese enlace sea cual sea el idioma; si el aviso llega después de los botones, el enlace se reescribe cuando aparece. Aun así, al buscar por nombre pueden no acertar, así que **cada botón lo dice en su tooltip** — la etiqueta carga el destino y el tooltip la incertidumbre.
- El logo de PCGamingWiki viaja **como SVG en línea**, porque su favicon devuelve 403 al enlazarlo desde fuera; el favicon de GG.deals carga como imagen normal y, si alguna vez lo bloquearan, se quita solo y deja el botón funcionando con su etiqueta.
- Los dos abren en una pestaña nueva, con `rel="nofollow noopener external"`.

**Idioma:** la barra viene en **6 idiomas** —español, inglés, alemán, francés, italiano y chino—, tomados del idioma marcado en el propio selector del pie de Humble, para que la barra no contradiga a la página que la rodea; luego del `<html lang>`, luego del navegador, con inglés como respaldo.

**Instalación:**
1. Instala un gestor de userscripts: [Violentmonkey](https://violentmonkey.github.io/) (código abierto, Chrome/Edge/Firefox) o [Tampermonkey](https://www.tampermonkey.net/). En Chrome y Edge, activa además **Allow user scripts** en la página de la propia extensión en `chrome://extensions`; sin eso no se ejecuta nada.
2. Abre el instalador: [humble-bundle-tools.user.js](https://github.com/g31w0fw0rld/humble-bundle-tools/raw/main/humble-bundle-tools.user.js) (también en [GreasyFork](https://greasyfork.org/scripts/588193) y [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/Humble_Bundle_Tools)).

**Sitio:** `humblebundle.com`

## Privacy / Privacidad

**EN:** the script makes no network requests: it reads names, prices and platforms from the page itself to sort and filter, and builds the GG.deals and PCGamingWiki links from what the product page already says — including the base game a DLC page names. It declares `@grant none`, so it has no access to the userscript manager's privileged APIs (storage, cross-origin requests). It stores in `localStorage` on `humblebundle.com` (key `hbwl-settings`) only your sort order and filters — and only while "Remember" is on; the copy-link button writes to the clipboard only when you click it. Nothing is sent to third parties or to the author, and you only visit GG.deals or PCGamingWiki if you click a button.

**ES:** el script no hace ninguna petición de red: lee de la propia página los nombres, precios y plataformas para ordenar y filtrar, y construye los enlaces a GG.deals y PCGamingWiki con lo que la propia ficha ya dice, incluido el juego base que nombra una ficha de DLC. Declara `@grant none`, así que no tiene acceso a las APIs privilegiadas del gestor de userscripts (almacenamiento, peticiones entre dominios). Guarda en `localStorage` de `humblebundle.com` (clave `hbwl-settings`) solo tu orden y tus filtros —y solo mientras "Recordar" esté activo—; el botón de copiar enlace escribe en el portapapeles únicamente cuando haces clic. No se envía nada a terceros ni al autor, y solo visitas GG.deals o PCGamingWiki si haces clic en un botón.

## Support / Apoyar

This is part of something I'm building to grow. If it helps you and you'd like to support it, you can tip me on **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —only if you want—; and if a cause needs it more than I do, help that one instead.

Esto es parte de algo que estoy construyendo para crecer. Si te sirve y quieres apoyar, puedes invitarme un café en **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —solo si quieres—; y si hay una causa que lo necesite más que yo, ayúdala a ella.

---
Author / Autor: **g31w0fw0rld** · License / Licencia: **MIT**
