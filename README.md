# LEX ASESORÍA — Sitio Web

Sitio web estático para el estudio jurídico LEX ASESORÍA, especializado en accidentes de tránsito, despidos y ART. Capital Federal y GBA, Argentina.

## Estructura del proyecto

```
LEXasesoria/
├── index.html              ← Página principal (single page)
├── css/
│   └── styles.css          ← Estilos del sitio
├── js/
│   └── main.js             ← Interactividad (menú, formulario, etc.)
├── img/
│   └── logo-placeholder.svg ← Logo placeholder (reemplazar)
└── README.md               ← Este archivo
```

## Cómo correr el sitio localmente

El sitio es 100% estático (HTML + CSS + JS). No requiere build ni dependencias.

### Opción 1 — Abrir directamente
Abrí `index.html` en el navegador. El formulario de contacto no va a funcionar localmente (necesita Formspree configurado).

### Opción 2 — Servidor local (recomendado)
```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (npx)
npx serve .

# Con VS Code
# Instalá la extensión "Live Server" y hacé click en "Go Live"
```

Después abrí `http://localhost:8000` en el navegador.

## Deploy

El sitio está listo para subir a cualquiera de estos servicios:

### Netlify
1. Arrastrá la carpeta del proyecto a [app.netlify.com/drop](https://app.netlify.com/drop).
2. Listo. Netlify te da una URL pública automáticamente.

### Vercel
```bash
npx vercel --prod
```

### GitHub Pages
1. Subí el repo a GitHub.
2. Andá a Settings → Pages → Branch: `main` → Carpeta: `/ (root)`.
3. Guardá. En unos minutos tenés el sitio publicado.

## Cómo cambiar el logo

1. Reemplazá el archivo `img/logo-placeholder.svg` con tu logo (puede ser `.svg`, `.png` o `.webp`).
2. Si el formato cambió (ej: de `.svg` a `.png`), actualizá las 3 referencias en `index.html`:
   - Línea del favicon: `<link rel="icon" ... href="img/TU-LOGO.png">`
   - Logo en el header: `<img src="img/TU-LOGO.png" ...>`
   - Logo en el hero: `<img src="img/TU-LOGO.png" ...>`
   - Logo en el footer: `<img src="img/TU-LOGO.png" ...>`
3. Recomendaciones:
   - SVG es ideal (escala sin perder calidad).
   - Si usás PNG/WEBP, que tenga al menos 200x200 px.
   - Fondo transparente funciona mejor con el diseño actual.

## Cómo configurar el formulario de contacto (Formspree)

El formulario está preparado para funcionar con [Formspree](https://formspree.io/) (plan gratuito: 50 envíos/mes).

1. Registrate en [formspree.io](https://formspree.io/).
2. Creá un nuevo formulario.
3. Copiá tu Form ID (ej: `xpwzabcd`).
4. En `index.html`, buscá esta línea:
   ```html
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
5. Reemplazá `YOUR_FORM_ID` por tu ID real:
   ```html
   action="https://formspree.io/f/xpwzabcd"
   ```
6. Listo. Los envíos llegan a tu email de Formspree.

### Alternativa: Netlify Forms
Si desplegás en Netlify, podés usar Netlify Forms en vez de Formspree:
1. Agregá `data-netlify="true"` al tag `<form>`.
2. Eliminá el atributo `action`.
3. Netlify detecta el formulario automáticamente al hacer deploy.

## Cómo editar los textos

Todos los textos están en `index.html` en español. Buscá la sección que querés editar:

| Sección | Buscar en el HTML |
|---|---|
| Hero (título y subtítulo) | `class="hero__title"` / `class="hero__subtitle"` |
| Nosotros | `id="nosotros"` |
| Accidentes de tránsito | `id="accidentes"` |
| Derecho laboral | `id="laboral"` |
| Cómo trabajamos | `id="como-trabajamos"` |
| Preguntas frecuentes | `id="faq"` |
| Contacto | `id="contacto"` |
| Footer / Disclaimer | `class="footer"` |

## Cómo configurar las redes sociales

En el footer, buscá los links de redes sociales (tienen `href="#"` como placeholder):

```html
<a href="#" aria-label="Instagram" ...>
<a href="#" aria-label="Facebook" ...>
<a href="#" aria-label="LinkedIn" ...>
```

Reemplazá `#` por las URLs reales de cada red social.

## Datos de contacto

Si necesitás cambiar los datos de contacto, están en estos lugares:
- **Header meta tags** (SEO): `<head>` en `index.html`
- **JSON-LD** (datos estructurados): `<script type="application/ld+json">` en `index.html`
- **Sección de contacto**: `id="contacto"` en `index.html`
- **Footer**: `class="footer__contact"` en `index.html`
- **Links de WhatsApp**: buscá `wa.me/5491173574624` en `index.html` (aparece varias veces)

## Paleta de colores

Los colores se definen como CSS custom properties en `css/styles.css`:

```css
--clr-primary: #1a2744;      /* Azul marino (principal) */
--clr-secondary: #c4982a;    /* Dorado (acentos) */
--clr-bg: #ffffff;            /* Fondo blanco */
--clr-bg-alt: #f8f9fa;        /* Fondo gris claro */
--clr-text: #2d2d2d;          /* Texto principal */
```

Para cambiar la paleta, modificá los valores en el bloque `:root` al principio del CSS.

## Checklist final

- [x] Responsive: probado en mobile (< 768px), tablet (768–1024px) y desktop (> 1024px)
- [x] Links de WhatsApp: apuntan a `wa.me/5491173574624` con mensaje predefinido
- [x] Botón flotante de WhatsApp: visible y funcional
- [x] Navegación: scroll suave a cada sección, menú hamburguesa en mobile
- [x] SEO: title, meta description, Open Graph, JSON-LD, heading hierarchy (h1 > h2 > h3)
- [x] Accesibilidad: skip link, aria-labels, focus visible, contraste, roles ARIA
- [x] Formulario: validación client-side, estados de éxito/error, honeypot anti-spam
- [x] Footer: datos completos, disclaimer legal, links a redes (placeholder)
- [x] Año en el footer: se actualiza automáticamente con JavaScript
- [x] Favicon: usa el logo placeholder (SVG)
- [x] Print styles: oculta elementos innecesarios al imprimir
- [x] Reduced motion: respeta `prefers-reduced-motion`
- [ ] Logo: reemplazar `img/logo-placeholder.svg` por el logo real
- [ ] Formspree: configurar el Form ID real
- [ ] Redes sociales: completar URLs reales
- [ ] OG image: crear y subir `img/og-image.jpg` (1200x630 px recomendado)
