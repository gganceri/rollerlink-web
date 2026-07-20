# RollerLink — Landing premium

Sitio de una sola página (single-file), hecho a mano, mobile-first y optimizado para **campañas de Google Ads**. Todo el contenido (productos, precios, fotos, dirección, WhatsApp) sale de la KB real del tenant RollerLink.

## Cómo verla
- Doble clic en `index.html` (abre en cualquier navegador), **o**
- Servidor local para probar bien video/fuentes:
  ```
  cd rollerlink-web
  npx serve .        (o: python -m http.server 8080)
  ```

## Cómo publicarla (rápido y gratis)
Arrastrá la carpeta `rollerlink-web` a **Netlify Drop** (app.netlify.com/drop) o subila a **Vercel** / **GitHub Pages**. No necesita build ni servidor: son archivos estáticos.
Después apuntá el dominio `rollerlink.com` al hosting.

## Estructura
```
rollerlink-web/
├─ index.html            ← todo el sitio (HTML + CSS + JS inline)
├─ assets/
│  ├─ favicon.svg
│  ├─ img/               ← fotos reales (JPG + WebP optimizado)
│  └─ video/             ← videos de producto (roller motorizada, zebra, bandas)
└─ LEEME.md
```

## Google Ads — conversiones
El sitio ya dispara eventos en cada CTA (`data-cta`) hacia `dataLayer`. Para medir conversiones:
1. Pegá el tag de **Google Ads / GA4** antes de `</head>`.
2. En `index.html`, buscá `// Google Ads conversion` (en el `<script>` final) y descomentá poniendo tu `AW-XXXXXXXXX/XXXX`.
3. El envío del formulario ya empuja `generate_lead`; el clic a WhatsApp empuja `cta_click`.

## Editar contenido
- **Teléfono/WhatsApp:** buscá `5491162480574` (reemplazá todas las apariciones).
- **Precios:** sección `#precios` (cards `.pcard` y la tabla de riel).
- **Productos/fotos:** sección `#productos`. Para cambiar una foto, reemplazá el archivo en `assets/img/` manteniendo el nombre (y regenerá el `.webp`).
- **Dirección / redes:** sección `#cotizar` y el footer.

## Datos de contacto usados
- WhatsApp: +54 9 11 6248 0574
- Email: info@rollerlink.com
- Instagram: @rollerlink.ar
- Showroom: Av. Los Incas 4732, CABA (con cita)
