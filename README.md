# Sitio Web Casino - Documentación

## Descripción

Este es un sitio web completo basado en la landing page de BetLuck Zeus Monte Carlo, que incluye todas las secciones, imágenes y funcionalidades del sitio original.

## Estructura del Proyecto

```
casino-website/
├── index.html          # Archivo HTML principal
├── images/             # Carpeta con todas las imágenes
│   ├── fondo.png       # Imagen de fondo
│   ├── logo-montecarlo.png
│   ├── logo-zeus.png
│   ├── logo-betluck.png
│   ├── logo_whatsapp.png
│   └── juegos.png      # Imagen de juegos destacados
└── README.md           # Este archivo
```

## Características Implementadas

### Secciones Principales

1. **Header con Logos**: Tres logos principales (Monte Carlo, Zeus, BetLuck) con efecto de sombra dorada
2. **Hero Section**: 
   - Badge "ACCESO VIP"
   - Título principal con efecto degradado dorado
   - Subtítulo descriptivo
   - Botón de WhatsApp oficial con animación hover
   - Aviso de atención 24/7
3. **Tabla de Bonos**: Grid con información de:
   - Bono: 100%
   - Mínimo de carga: $1.000
   - Mínimo de retiro: $2.000
4. **Sección de Juegos**: Imagen de juegos destacados con título "Nuevos"
5. **Footer**: Información de copyright y aviso +18

### Funcionalidades

- **Diseño Responsive**: Adaptable a móviles, tablets y desktop
- **Animaciones**: 
  - Efecto hover en botón de WhatsApp
  - Animación de entrada al hacer scroll
  - Transiciones suaves
- **Optimización**:
  - Fuentes de Google Fonts (Montserrat)
  - Imágenes optimizadas
  - CSS inline para carga rápida
- **Accesibilidad**: Meta tags para SEO y redes sociales

### Estilos y Diseño

- **Paleta de colores**:
  - Fondo: Degradados morados y azules oscuros
  - Acentos: Dorado (#d4af37) y verde (#29D366)
  - Texto: Blanco y tonos claros
- **Tipografía**: Montserrat (500, 600, 700, 800)
- **Efectos visuales**:
  - Backdrop blur
  - Box shadows con glow
  - Gradientes
  - Border radius redondeados

## Cómo Usar

### Opción 1: Abrir Directamente

1. Navega a la carpeta `casino-website`
2. Abre el archivo `index.html` en tu navegador web

### Opción 2: Servidor Local

```bash
cd casino-website
python3 -m http.server 8000
```

Luego abre en tu navegador: `http://localhost:8000`

### Opción 3: Servidor con Node.js

```bash
cd casino-website
npx serve
```

## Personalización

### Cambiar el enlace de WhatsApp

Edita la línea 317 en `index.html`:

```html
<a href="https://wa.link/tu-enlace" class="whatsapp-btn" target="_blank">
```

Reemplaza `tu-enlace` con tu enlace de WhatsApp real.

### Modificar Colores

Los colores están definidos en las variables CSS (líneas 18-32):

```css
:root {
    --primary: #d4af37;
    --success: #29D366;
    --text: #f0e6ff;
    /* ... más variables ... */
}
```

### Cambiar Imágenes

Simplemente reemplaza los archivos en la carpeta `images/` manteniendo los mismos nombres.

## Compatibilidad

- ✅ Chrome/Edge (últimas versiones)
- ✅ Firefox (últimas versiones)
- ✅ Safari (últimas versiones)
- ✅ Dispositivos móviles (iOS/Android)

## Notas Importantes

- El sitio es completamente estático (HTML/CSS/JS puro)
- No requiere backend ni base de datos
- Todas las imágenes están incluidas localmente
- El enlace de WhatsApp debe ser configurado antes de publicar

## Soporte

Para cualquier consulta o modificación, revisa el código HTML que está completamente comentado y organizado.
