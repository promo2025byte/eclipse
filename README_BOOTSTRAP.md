# Eclipse Cafetería - Reestructuración con Bootstrap

## Resumen de cambios

El sitio web de Eclipse Cafetería ha sido completamente reestructurado para utilizar **solo Bootstrap 5.3.0** como framework CSS, eliminando todas las dependencias externas innecesarias.

## ¿Qué se cambió?

### 1. **Dependencias eliminadas:**
- ❌ Open Iconic Bootstrap CSS
- ❌ Animate.css
- ❌ Owl Carousel
- ❌ Magnific Popup
- ❌ AOS (Animate On Scroll)
- ❌ Ionicons
- ❌ Bootstrap Datepicker
- ❌ jQuery Timepicker
- ❌ Flaticon
- ❌ icomoon
- ❌ jQuery y plugins asociados
- ❌ Google Maps API

### 2. **Dependencias mantenidas:**
- ✅ **Bootstrap 5.3.0** - Framework CSS/JS
- ✅ **Google Fonts** - Poppins, Josefin Sans, Great Vibes
- ✅ **Font Awesome 6.4.0** - Iconos modernos

### 3. **Archivos HTML actualizados:**
- `index.html` - Página de inicio con hero section, servicios, contadores, testimonios
- `menu.html` - Menú de productos con categorías
- `services.html` - Página de servicios
- `about.html` - Página "Nosotros"
- `contact.html` - Página de contacto

## Características implementadas

### Navbar
- Navbar responsive con Bootstrap
- Logo con marca secundaria
- Menú colapsable en dispositivos móviles
- Estilos personalizados manteniendo la identidad visual

### Hero Section
- Imagen de fondo con overlay
- Contenido centrado
- Botón de llamada a la acción
- Responsive en todos los dispositivos

### Secciones principales
- **Intro Section**: Información de contacto y formulario de reserva
- **Services**: Tarjetas de servicios con iconos
- **Counter**: Contadores animados con JavaScript vanilla
- **Testimonials**: Carrusel de testimonios
- **Menu**: Listado de productos por categoría
- **Contact**: Formulario de contacto e información

### Estilos personalizados
- Colores corporativos: 
  - Primario: `#78d5ef` (azul claro)
  - Secundario: `#f96d00` (naranja)
- Tipografía: Poppins como fuente principal
- Efectos hover en tarjetas
- Animaciones suaves en transiciones
- Diseño responsive mobile-first

## Ventajas de esta reestructuración

1. **Menor tamaño de carga**: Eliminación de librerías innecesarias
2. **Mejor rendimiento**: Menos dependencias = menos solicitudes HTTP
3. **Mantenimiento simplificado**: Solo Bootstrap + CSS personalizado
4. **Compatibilidad**: Bootstrap 5 tiene excelente soporte en navegadores modernos
5. **Diseño consistente**: Bootstrap proporciona componentes estándar y confiables
6. **Facilidad de actualización**: Bootstrap se actualiza regularmente

## Estructura de archivos

```
eclipse/
├── index.html          # Página de inicio
├── menu.html           # Menú de productos
├── services.html       # Servicios
├── about.html          # Nosotros
├── contact.html        # Contacto
├── images/             # Imágenes (reutilizadas)
├── css/                # Estilos (ya no necesarios, pero se mantienen)
├── fonts/              # Fuentes (ya no necesarias, pero se mantienen)
└── js/                 # Scripts (ya no necesarios, pero se mantienen)
```

## Cómo usar

1. Abre `index.html` en tu navegador
2. Navega entre las páginas usando el menú
3. Todos los estilos están incluidos en el `<head>` de cada página
4. Bootstrap se carga desde CDN

## Personalización

Para personalizar los colores, edita las variables CSS en el `<style>`:

```css
:root {
  --primary-color: #78d5ef;      /* Azul claro */
  --secondary-color: #f96d00;    /* Naranja */
  --dark-color: #1a1a1a;         /* Gris oscuro */
  --light-color: #f8f9fa;        /* Gris claro */
}
```

## Compatibilidad

- ✅ Chrome/Edge (últimas versiones)
- ✅ Firefox (últimas versiones)
- ✅ Safari (últimas versiones)
- ✅ Dispositivos móviles (iOS, Android)

## Notas importantes

- Las imágenes originales se mantienen en la carpeta `images/`
- Las fuentes de Google se cargan desde CDN
- Los iconos se usan desde Font Awesome (CDN)
- No se requieren compiladores SCSS
- Todo funciona con HTML, CSS y JavaScript vanilla

## Próximas mejoras sugeridas

1. Agregar animaciones de scroll con Intersection Observer
2. Implementar formularios funcionales con backend
3. Agregar carrito de compras
4. Integrar sistema de reservas
5. Agregar galería de fotos interactiva
