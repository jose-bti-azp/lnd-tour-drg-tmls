# Landing · Tour Timeless de Dr. Grandel (Timeless PRO)

Gira de talleres gratuitos para profesionales de la estética. Bilingüe castellano (por defecto desde el 09/12/2026) / catalán.
Dominio: https://tour-timeless.dr-grandel.es

- `index.html`: página completa (HTML + CSS + JS en un solo archivo). Fechas, direcciones (`EVENTS`) y teléfonos de cada convocatoria (`CONVOCA`) al principio del script.
- `aviso-legal.html`: aviso legal y privacidad.
- `img/`, `fonts/`: imágenes y tipografías locales (la página no hace peticiones a terceros).
- `?lang=ca` abre en catalán (`?lang=es`, castellano, es el idioma por defecto) · `?lang=de` abre la versión en alemán (oculta: no tiene botón en la cabecera) · `?c=girona` abre con la ciudad elegida.
- `?a=mt` (Montse), `?a=ma` (Maria Àngels), `?a=sa` (Sandra), `?a=na` (Natalia), `?a=as` (Asun), `?a=es` (Esther): fuerza el WhatsApp de esa asesora sea cual sea la ciudad elegida; se mantiene al compartir el enlace. Se combina con los demás (`?a=mt&lang=es&c=tarragona`).

Publicada con GitHub Pages (rama `main`, carpeta raíz).

## Flujo de trabajo (ramas)

- **`main`** = producción. Lo que hay aquí es lo que se ve en https://tour-timeless.dr-grandel.es. No se edita directamente.
- **`beta`** = pruebas. Los cambios se suben aquí.

1. Edita en la rama `beta` y súbelo (commit + push).
2. Avisa a Claude: «he subido un cambio a beta». Claude lo carga en el panel editor de claude.ai para revisarlo en móvil y ordenador.
3. Si está bien, di «aprobado, pásalo a main». Claude lo fusiona en `main` y GitHub Pages lo publica en uno o dos minutos.

## Estadísticas (GoatCounter, sin cookies)

Panel: https://tour-timeless.goatcounter.com. Eventos: `ciutat-<ciudad>`, `reserva-<ciudad>-<mati|tarda>[-a-<asesora>]`, `asesora-<código>`, `compartir-whatsapp|copiar|mes`, `idioma-<ca|es>`, `visita-alemany`.
Campañas: añadir `utm_campaign` (y opcionalmente `utm_source`) al enlace; GoatCounter las muestra solas en el widget «Campaigns».
