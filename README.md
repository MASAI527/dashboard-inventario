# Dashboard Administrativo – Inventario (HTML + CSS)

## Descripción
Dashboard administrativo para un sistema de gestión de inventario. Incluye navegación lateral, encabezado superior, tarjetas KPI, tabla de productos y un gráfico de barras hecho con CSS. Las pestañas cambian el contenido sin JavaScript usando radio buttons ocultos y CSS con :checked.
Cada tab es un label que activa un input radio y con CSS muestro el panel correspondiente.

## Tecnologías usadas
- HTML5 (semántico)
- CSS3
  - CSS Grid (layout principal)
  - Flexbox (componentes internos)
  - Variables CSS (custom properties)
  - Media queries (responsivo)
- Accesibilidad: roles ARIA, navegación por teclado, focus visible

## Componentes principales
- Sidebar (colapsable, CSS-only)
- Topbar con buscador y acciones
- Tarjetas de resumen (KPIs)
- Tabla de productos recientes (semántica con thead/tbody)
- Gráfico de barras por categoría (CSS)

## Decisiones de diseño
- Estética moderna con superficies oscuras y acentos en gradiente para resaltar KPIs.
- Interacciones visuales con hover y focus-visible para una experiencia clara con mouse y teclado.
- Sidebar colapsable sin JavaScript usando un input checkbox + label.

## Accesibilidad
- `role="navigation"` y `role="main"` en las secciones principales.
- `aria-label` en controles y regiones.
- Estados `:focus-visible` para navegación por teclado.
- Tabla semántica para lectura con ayudas técnicas.

## Capturas
> Agrega aquí tus screenshots en: `assets/`

### Escritorio
![Escritorio](assets/desktop.png)

### Tablet
![Tablet](assets/tablet.png)

### Móvil
![Móvil](assets/mobile.png)

## Cómo ejecutar
1. Descarga o clona el repositorio
2. Abre `index.html` en el navegador