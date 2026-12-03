# Catálogo Botanara

Sitio estático del catálogo de Botanara, publicado en GitHub Pages.

Dirección pública: https://miguelangelcs568-boop.github.io/catalogo-botanara/

El logotipo oficial (hojas en círculo y el nombre Botanara) aparece en el encabezado, el inicio, el pie de página y la vista previa para WhatsApp. El color oliva `#80904C` y el gris `#343434` se tomaron del logo.

## Qué puedes cambiar

Todo está en `index.html`, al inicio del cuerpo de la página, en el bloque **CONFIGURACIÓN**:

- `STORE_NAME` — nombre de la tienda (hoy: Botanara).
- `WHATSAPP_NUMBER` — número con código de país, sin `+` ni espacios (hoy: 573226281962).
- `PRODUCTS` — lista de productos. Para agregar otro, copia el objeto del kit y pégalo debajo, con sus propias fotos en `assets/`.

Las fotos del kit son las reales del producto. El logo no debe redibujarse: usa los archivos de `assets/` (`logo-mark.png`, `logo-wordmark.png`, `logo-full.png`).

## Archivos

- `index.html` — la página completa (estilos y datos incluidos).
- `assets/` — logo, fotos del kit, favicon e imagen de vista previa para WhatsApp (`og-image.jpg`).
