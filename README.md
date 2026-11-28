# NADIA · Lentes de Contacto

Sitio web de **NADIA**, tienda de lentes de contacto de color y de efectos especiales. Incluye la colección **Halloween Edition (Nadia Crazy)** con 104 diseños.

🌐 **Sitio en vivo:** [lentesdecontactonadia.com](https://lentesdecontactonadia.com/)
📸 **Instagram:** [@nadialentesdecontacto.mx](https://www.instagram.com/nadialentesdecontacto.mx/)
💬 **WhatsApp:** [664 798 3274](https://wa.me/526647983274)

---

## Contenido de la página

| Sección | Descripción |
|---|---|
| **Barra de anuncio** | Aviso de la Halloween Edition con enlace a la sección. |
| **Hero (carrusel)** | Tres slides: Ámbar Noir, Azul Glaciar y Claridad Diaria. Cambian cada 6 segundos. |
| **La colección** | Productos con selector de tonos: el iris cambia de color al elegir un tono. |
| **Halloween Edition** | Banner, logo Nadia Crazy, 104 modelos con filtros por tipo y botón "Ver más modelos". |
| **Catálogo interactivo** | Visor de Simplebooklet que se carga solo cuando el usuario da clic en "Abrir catálogo". |
| **Tipos de lente** | Diarios, de color y mensuales. |
| **Tecnología** | Beneficios del producto (oxígeno, hidratación, protección UV). |
| **Tonos** | Miel Dorada, Gris Humo, Verde Jade y Avellana. |
| **Footer** | Redes sociales, enlaces de navegación, WhatsApp y sección legal. |

## Tecnologías

- **HTML5** semántico
- **CSS3**: variables, Grid, Flexbox y diseño responsivo (sin frameworks)
- **JavaScript** (vanilla): carrusel, selector de tonos, catálogo con filtros y carga diferida del visor
- **Google Fonts**: Cormorant Garamond y Montserrat
- **Hostinger**: hosting con despliegue desde GitHub

## Estructura del proyecto

```
Lentes nadia/
├── index.html            # Página principal
├── estilos/
│   └── styles.css        # Estilos del sitio
├── img/
│   └── halloween/
│       ├── banner.webp           # Banner de la Halloween Edition
│       ├── logo-nadia-crazy.webp # Logo optimizado
│       └── F1.webp … F104.webp   # Fotos de los 104 modelos
├── favicon.svg           # Icono de la pestaña
├── robots.txt            # Instrucciones para buscadores
├── sitemap.xml           # Mapa del sitio para Google
├── .htaccess             # Compresión y caché del servidor
└── README.md
```

> Las imágenes originales en `.jpg` / `.png` se conservan en la carpeta. La página usa las versiones `.webp`, que son más ligeras. El `banner.jpg` se usa para la vista previa al compartir el enlace en redes.

## Cómo editar

### Agregar o quitar modelos de Halloween
En `index.html`, dentro del `<script>`, edita el arreglo `hwNombres`. El orden de la lista corresponde al número de la foto: el primer nombre usa `F1.webp`, el segundo `F2.webp`, y así sucesivamente.

```js
const hwNombres = ['White Out', 'Yellow Out', 'Black Out', /* ... */];
```

Para un modelo nuevo, agrega su foto como `img/halloween/F105.webp` y su nombre al final de la lista. Los grupos de los filtros se definen en la función `hwGrupo()`.

### Editar la colección
En el mismo `<script>`, edita el arreglo `productos`. Cada tono es `[nombre, color claro, color oscuro]`.

### Cambios en el CSS
Cada vez que modifiques `styles.css`, sube el número de versión en el `<head>` del `index.html`. Así los visitantes no ven la versión guardada en caché:

```html
<link rel="stylesheet" href="estilos/styles.css?v=3">  <!-- cambiar a ?v=4, ?v=5... -->
```

## SEO

- Título y meta description con palabras clave
- Etiquetas Open Graph y Twitter Card para la vista previa en redes sociales
- Datos estructurados (JSON-LD) de tienda y sitio web
- Un solo `<h1>` y jerarquía de encabezados correcta
- Textos `alt` descriptivos en todas las imágenes
- `robots.txt` y `sitemap.xml`, registrados en Google Search Console

## Rendimiento

- Imágenes en formato **WebP** (~68% más ligeras que JPG)
- Carga diferida (`loading="lazy"`) de imágenes y del visor del catálogo
- `width` / `height` en las imágenes para evitar saltos de contenido
- Compresión y caché del navegador configuradas en `.htaccess`

## Publicación

El sitio se publica en **Hostinger** desde este repositorio (rama `main`):

1. Sube los cambios al repositorio.
2. En hPanel → **Git**, da clic en **Deploy** si no se despliega automáticamente.
3. Si no se ven los cambios, limpia la caché en hPanel y recarga con `Ctrl + F5`.

## Pendientes

- [ ] Enlace de Facebook
- [ ] Enlace de TikTok
- [ ] Páginas de *Aviso de privacidad* y *Uso bajo prescripción*
- [ ] Revisar nombres repetidos en la lista de Halloween (White Out, Red Out, Black Out)

---

© 2026 NADIA. Todos los derechos reservados.
*Consulta a tu especialista de la visión antes de usar lentes de contacto.*
