[English](Languages-and-Localization) · **Español**

# Idiomas y localización en CyberFiles

CyberFiles puede mostrar su interfaz en varios idiomas. Esta página explica la meta de idiomas, cómo cambiarlos y qué cubren las traducciones.

La meta de la suite es inglés, español, alemán, francés, italiano y portugués (Brasil). El inglés es la referencia y la reserva. Todas las apps con catálogo de idiomas incluyen los seis.

---

## Cambiar el idioma de la interfaz

1. Abre **Ajustes** en CyberFiles.
2. Selecciona **Idioma de la interfaz** y elige el idioma que quieras.
3. Aplica el cambio. Si la app pide reiniciarse, acéptalo.

El idioma elegido se guarda en la configuración de la app y sigue activo después de cerrarla.

---

## Qué cubren las traducciones

- Menús, botones, diálogos, avisos y mensajes de estado.
- Entradas del menú de bandeja y textos del instalador cuando ofrece selector de idioma.
- Etiquetas de atajos y textos de ayuda que forman parte de la interfaz.

El contenido del usuario no se traduce. Los títulos de artículos, notas, nombres de archivo y elementos del portapapeles conservan el idioma en que se crearon.

---

## Reserva y limitaciones

- Se usa el inglés cuando falta una traducción.
- Las fechas y los números siguen las reglas del idioma seleccionado cuando la app lo admite.
- Las capturas del README y la wiki se mantienen en inglés y español. Son material de documentación, no una afirmación de que la interfaz solo admita dos idiomas.

## Ayuda a traducir

Las correcciones van al catálogo de idioma del repositorio de la app, no a esta wiki. Esta página explica la función; el catálogo alimenta la app y se verifica en CI.

- Edita un catálogo: `src/locales/<language>.json`. Aquí el portugués de Brasil usa `pt.json`.
- Cambia solo el valor traducido. No toques claves ni marcadores de posición.
- Deja tal cual los nombres de producto, las teclas de atajo y los identificadores de código.
- Ejecuta `npm run i18n:check` antes de abrir el pull request.
- Para revisarlas en paralelo, ejecuta `curl -O https://raw.githubusercontent.com/CyberGems/.github/main/scripts/phrasebook.py` y `python phrasebook.py --locale de`, y abre el HTML generado.
- Envía un pull request por idioma y explica qué cadena cambió y por qué.

Si el texto que quieres corregir no está en un catálogo, por ejemplo el texto del instalador, abre un issue en el repositorio de la app.

Añadir un idioma nuevo requiere algo más que un catálogo: el registro de idiomas, todos los catálogos, el instalador y las guardias de localización. Abre un issue primero para planificarlo.

---

Más información: [¿Cómo se usa CyberFiles?](How-Do-You-Use-es)
