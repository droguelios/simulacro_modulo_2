# 📱 Guía Completa de Responsive Design

## Índice
1. [Conceptos Básicos](#conceptos-básicos)
2. [Meta Viewport](#meta-viewport)
3. [Media Queries](#media-queries)
4. [Breakpoints Estratégicos](#breakpoints-estratégicos)
5. [Unidades Responsive](#unidades-responsive)
6. [Técnicas de Layout](#técnicas-de-layout)
7. [Imágenes Responsive](#imágenes-responsive)
8. [Tipografía Responsive](#tipografía-responsive)
9. [Mobile First vs Desktop First](#mobile-first-vs-desktop-first)
10. [Best Practices](#best-practices)
11. [Ejemplos Completos](#ejemplos-completos)

---

## 📚 Conceptos Básicos

### ¿Qué es Responsive Design?

El diseño responsive es un enfoque que hace que las páginas web se vean bien en todos los dispositivos (desktop, tablets, móviles). Adapta el layout, imágenes y funcionalidades según el tamaño de pantalla.

### Principios Fundamentales

1. **Fluid Grids** - Usar porcentajes en lugar de pixeles fijos
2. **Flexible Images** - Imágenes que se escalan con el contenedor
3. **Media Queries** - Reglas CSS que se aplican según condiciones
4. **Mobile First** - Diseñar primero para móvil, luego escalar

---

## 🔧 Meta Viewport

**SIEMPRE** incluye esta etiqueta en el `<head>` de tu HTML:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Explicación de cada parte:

```html
<!-- Ancho del viewport igual al ancho del dispositivo -->
width=device-width

<!-- Zoom inicial al 100% -->
initial-scale=1.0

<!-- Zoom máximo permitido -->
maximum-scale=5.0

<!-- Zoom mínimo permitido -->
minimum-scale=1.0

<!-- Permitir o no al usuario hacer zoom -->
user-scalable=yes
```

### Ejemplo completo:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Sitio Responsive</title>
</head>
<body>
    <!-- Tu contenido -->
</body>
</html>
```

---

## 📐 Media Queries

Las media queries son el corazón del responsive design. Permiten aplicar estilos CSS solo cuando se cumplen ciertas condiciones.

### Sintaxis Básica

```css
/* Sintaxis general */
@media tipo-de-medio and (condición) {
    /* Estilos que se aplican cuando se cumple la condición */
}
```

### Tipos de Medio

```css
/* Para pantallas (lo más común) */
@media screen { }

/* Para impresión */
@media print { }

/* Para todos los medios */
@media all { }

/* Para lectores de pantalla */
@media speech { }
```

### Operadores Lógicos

```css
/* AND - Todas las condiciones deben cumplirse */
@media screen and (min-width: 768px) and (max-width: 1024px) { }

/* OR - Al menos una condición debe cumplirse (usa coma) */
@media screen and (max-width: 768px), print { }

/* NOT - Invierte la condición */
@media not screen and (max-width: 768px) { }

/* ONLY - Para navegadores antiguos */
@media only screen and (min-width: 768px) { }
```

### Condiciones Comunes

#### Por Ancho de Pantalla

```css
/* Ancho mínimo (desde este tamaño hacia arriba) */
@media (min-width: 768px) {
    .elemento {
        width: 50%;
    }
}

/* Ancho máximo (desde este tamaño hacia abajo) */
@media (max-width: 767px) {
    .elemento {
        width: 100%;
    }
}

/* Rango específico */
@media (min-width: 768px) and (max-width: 1024px) {
    .elemento {
        width: 75%;
    }
}
```

#### Por Alto de Pantalla

```css
/* Útil para navegación fija o layouts verticales */
@media (min-height: 800px) {
    .sidebar {
        position: fixed;
    }
}

@media (max-height: 600px) {
    .header {
        height: 50px;
    }
}
```

#### Por Orientación

```css
/* Modo horizontal (landscape) */
@media (orientation: landscape) {
    .gallery {
        grid-template-columns: repeat(4, 1fr);
    }
}

/* Modo vertical (portrait) */
@media (orientation: portrait) {
    .gallery {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

#### Por Resolución de Pantalla

```css
/* Pantallas retina / alta densidad */
@media (-webkit-min-device-pixel-ratio: 2),
       (min-resolution: 192dpi),
       (min-resolution: 2dppx) {
    .logo {
        background-image: url('logo@2x.png');
    }
}
```

#### Preferencias del Usuario

```css
/* Modo oscuro */
@media (prefers-color-scheme: dark) {
    body {
        background: #1a1a1a;
        color: #ffffff;
    }
}

/* Modo claro */
@media (prefers-color-scheme: light) {
    body {
        background: #ffffff;
        color: #000000;
    }
}

/* Usuario prefiere menos movimiento */
@media (prefers-reduced-motion: reduce) {
    * {
        animation: none !important;
        transition: none !important;
    }
}

/* Usuario prefiere más contraste */
@media (prefers-contrast: high) {
    .button {
        border: 3px solid black;
    }
}
```

---

## 📏 Breakpoints Estratégicos

Los breakpoints son los puntos donde el diseño cambia. Aquí están los más comunes:

### Breakpoints Estándar

```css
/* Extra Small - Móviles pequeños */
/* 0px - 480px */
@media (max-width: 480px) {
    /* Estilos para móviles muy pequeños */
}

/* Small - Móviles */
/* 481px - 768px */
@media (min-width: 481px) and (max-width: 768px) {
    /* Estilos para móviles medianos */
}

/* Medium - Tablets */
/* 769px - 1024px */
@media (min-width: 769px) and (max-width: 1024px) {
    /* Estilos para tablets */
}

/* Large - Desktops */
/* 1025px - 1440px */
@media (min-width: 1025px) and (max-width: 1440px) {
    /* Estilos para desktop normal */
}

/* Extra Large - Pantallas grandes */
/* 1441px+ */
@media (min-width: 1441px) {
    /* Estilos para pantallas grandes */
}
```

### Breakpoints Basados en Contenido

```css
/* En lugar de tamaños fijos, usa el contenido como guía */

/* Cuando el texto se ve muy largo */
@media (min-width: 600px) {
    .article {
        max-width: 65ch; /* 65 caracteres de ancho */
    }
}

/* Cuando el menú no cabe horizontalmente */
@media (max-width: 850px) {
    .nav {
        flex-direction: column;
    }
}
```

### Breakpoints de Frameworks Populares

```css
/* Bootstrap */
/* xs: 0-575px */
/* sm: 576px-767px */
/* md: 768px-991px */
/* lg: 992px-1199px */
/* xl: 1200px-1399px */
/* xxl: 1400px+ */

/* Tailwind CSS */
/* sm: 640px */
/* md: 768px */
/* lg: 1024px */
/* xl: 1280px */
/* 2xl: 1536px */
```

---

## 📊 Unidades Responsive

### Unidades Absolutas vs Relativas

```css
/* ABSOLUTAS (evitar en responsive) */
.fixed {
    width: 300px;    /* Pixeles fijos */
    height: 200px;
}

/* RELATIVAS (mejores para responsive) */
.responsive {
    width: 50%;      /* Porcentaje del contenedor padre */
    font-size: 1.2em; /* Relativo al padre */
    padding: 2rem;    /* Relativo al root font-size */
}
```

### Unidades de Viewport

```css
.hero {
    /* 100% del ancho del viewport */
    width: 100vw;
    
    /* 100% del alto del viewport */
    height: 100vh;
    
    /* 50% del lado MÁS PEQUEÑO del viewport */
    font-size: 5vmin;
    
    /* 50% del lado MÁS GRANDE del viewport */
    font-size: 5vmax;
}
```

#### Ejemplos prácticos con viewport:

```css
/* Hero section que ocupa toda la pantalla */
.hero {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
}

/* Tipografía que escala con el viewport */
.title {
    font-size: 5vw; /* Se ajusta automáticamente */
}

/* Espaciado proporcional */
.section {
    padding: 10vh 5vw; /* Vertical y horizontal */
}
```

### REM y EM

```css
/* REM - Relativo al font-size del HTML (root) */
html {
    font-size: 16px; /* Base */
}

.element {
    font-size: 1.5rem;   /* 24px (16px * 1.5) */
    padding: 2rem;       /* 32px (16px * 2) */
    margin: 0.5rem;      /* 8px (16px * 0.5) */
}

/* EM - Relativo al font-size del elemento padre */
.parent {
    font-size: 20px;
}

.child {
    font-size: 1.5em;    /* 30px (20px * 1.5) */
    padding: 2em;        /* 60px (30px * 2) - ¡Cuidado! Se basa en su propio font-size */
}
```

#### Cuándo usar cada uno:

```css
/* Usa REM para: */
.spacing {
    padding: 2rem;       /* Espaciados consistentes */
    margin: 1rem;
    gap: 1.5rem;
}

/* Usa EM para: */
.button {
    font-size: 1rem;
    padding: 0.5em 1em;  /* El padding escala con el texto */
    border-radius: 0.25em;
}

.button-large {
    font-size: 1.5rem;   /* El padding automáticamente crece */
}
```

### Funciones CSS para Responsive

#### CLAMP() - La mejor para responsive

```css
/* Sintaxis: clamp(mínimo, preferido, máximo) */

.title {
    /* Nunca menor a 1.5rem, nunca mayor a 3rem, preferiblemente 5vw */
    font-size: clamp(1.5rem, 5vw, 3rem);
}

.container {
    /* Ancho responsive con límites */
    width: clamp(300px, 90%, 1200px);
}

.spacing {
    /* Padding que crece con la pantalla */
    padding: clamp(1rem, 3vw, 4rem);
}
```

#### MIN() y MAX()

```css
/* MAX() - Usa el valor más grande */
.element {
    /* Nunca más grande que 600px, pero puede ser menor */
    width: max(50%, 300px);
}

/* MIN() - Usa el valor más pequeño */
.element {
    /* Nunca más grande que 600px */
    width: min(100%, 600px);
}
```

#### CALC()

```css
.element {
    /* Combinar unidades diferentes */
    width: calc(100% - 40px);
    
    /* Hacer cálculos complejos */
    height: calc(100vh - 80px);
    
    /* Crear grids fluidos */
    width: calc(33.333% - 20px);
    
    /* Tipografía responsive */
    font-size: calc(16px + 0.5vw);
}
```

---

## 🎨 Técnicas de Layout

### Flexbox Responsive

```css
/* Container flexible que se adapta */
.flex-container {
    display: flex;
    flex-wrap: wrap;        /* Permite saltos de línea */
    gap: 20px;
}

.flex-item {
    flex: 1 1 300px;        /* grow shrink basis */
    /* Crece y se encoge, pero nunca menor a 300px */
}

/* Ejemplo: Cards que se ajustan automáticamente */
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
}

.card {
    flex: 1 1 calc(33.333% - 2rem); /* 3 columnas en desktop */
}

@media (max-width: 1024px) {
    .card {
        flex: 1 1 calc(50% - 2rem);    /* 2 columnas en tablet */
    }
}

@media (max-width: 768px) {
    .card {
        flex: 1 1 100%;                /* 1 columna en móvil */
    }
}
```

### Grid Responsive

```css
/* Grid automático responsive */
.grid-auto {
    display: grid;
    /* Se ajusta automáticamente según el espacio disponible */
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

/* auto-fit vs auto-fill */
.auto-fit {
    /* Las columnas se expanden para llenar el espacio */
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}

.auto-fill {
    /* Crea columnas vacías si hay espacio */
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}

/* Grid con breakpoints */
.grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 2rem;
}

@media (max-width: 1024px) {
    .grid {
        grid-template-columns: repeat(3, 1fr);
    }
}

@media (max-width: 768px) {
    .grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .grid {
        grid-template-columns: 1fr;
    }
}
```

### Container Queries (Nuevo!)

```css
/* Estilos basados en el tamaño del contenedor, no del viewport */
.container {
    container-type: inline-size;
}

@container (min-width: 400px) {
    .card {
        display: grid;
        grid-template-columns: 1fr 2fr;
    }
}

@container (min-width: 600px) {
    .card {
        grid-template-columns: 1fr 3fr;
    }
}
```

---

## 🖼️ Imágenes Responsive

### Técnica Básica

```css
/* Hacer que TODAS las imágenes sean responsive */
img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

### Object-Fit y Object-Position

```css
.image-container {
    width: 300px;
    height: 200px;
    overflow: hidden;
}

.image {
    width: 100%;
    height: 100%;
    
    /* Cubre todo el contenedor, puede recortar */
    object-fit: cover;
    
    /* Otras opciones: */
    /* object-fit: contain;     - La imagen cabe completa */
    /* object-fit: fill;        - Estira para llenar */
    /* object-fit: none;        - Tamaño original */
    /* object-fit: scale-down;  - contain o none, lo que sea más pequeño */
    
    /* Posicionar la parte visible */
    object-position: center center;
    /* object-position: top left; */
    /* object-position: 50% 50%; */
}
```

### Picture Element

```html
<!-- Diferentes imágenes para diferentes tamaños -->
<picture>
    <!-- Pantallas grandes (desktop) -->
    <source media="(min-width: 1024px)" srcset="imagen-grande.jpg">
    
    <!-- Pantallas medianas (tablet) -->
    <source media="(min-width: 768px)" srcset="imagen-mediana.jpg">
    
    <!-- Pantallas pequeñas (móvil) -->
    <source media="(min-width: 480px)" srcset="imagen-pequeña.jpg">
    
    <!-- Fallback para navegadores antiguos -->
    <img src="imagen-pequeña.jpg" alt="Descripción">
</picture>
```

### Srcset para Imágenes Retina

```html
<!-- Para pantallas de diferentes densidades -->
<img src="imagen.jpg"
     srcset="imagen.jpg 1x,
             imagen@2x.jpg 2x,
             imagen@3x.jpg 3x"
     alt="Descripción">

<!-- Basado en ancho del viewport -->
<img src="small.jpg"
     srcset="small.jpg 400w,
             medium.jpg 800w,
             large.jpg 1200w"
     sizes="(max-width: 480px) 400px,
            (max-width: 768px) 800px,
            1200px"
     alt="Descripción">
```

### Background Images Responsive

```css
.hero {
    /* Imagen pequeña por defecto */
    background-image: url('hero-small.jpg');
    background-size: cover;
    background-position: center;
}

@media (min-width: 768px) {
    .hero {
        background-image: url('hero-medium.jpg');
    }
}

@media (min-width: 1024px) {
    .hero {
        background-image: url('hero-large.jpg');
    }
}

/* Para pantallas retina */
@media (-webkit-min-device-pixel-ratio: 2),
       (min-resolution: 192dpi) {
    .hero {
        background-image: url('hero-large@2x.jpg');
    }
}
```

---

## ✍️ Tipografía Responsive

### Escalado Básico

```css
/* Escalado con media queries */
body {
    font-size: 14px;
}

@media (min-width: 768px) {
    body {
        font-size: 16px;
    }
}

@media (min-width: 1024px) {
    body {
        font-size: 18px;
    }
}
```

### Con Viewport Units

```css
.title {
    /* Problema: puede ser muy grande o muy pequeño */
    font-size: 5vw;
}
```

### Con CLAMP (Mejor método)

```css
.title {
    /* Mínimo 1.5rem, máximo 4rem, idealmente 5vw */
    font-size: clamp(1.5rem, 5vw, 4rem);
    line-height: 1.2;
}

.subtitle {
    font-size: clamp(1.2rem, 3vw, 2rem);
}

.body-text {
    font-size: clamp(1rem, 2vw, 1.2rem);
    line-height: 1.6;
}
```

### Sistema de Escalado

```css
:root {
    /* Escala base */
    --step--2: clamp(0.69rem, 0.66rem + 0.18vw, 0.84rem);
    --step--1: clamp(0.83rem, 0.78rem + 0.29vw, 1.05rem);
    --step-0:  clamp(1.00rem, 0.91rem + 0.43vw, 1.31rem);
    --step-1:  clamp(1.20rem, 1.07rem + 0.63vw, 1.64rem);
    --step-2:  clamp(1.44rem, 1.26rem + 0.89vw, 2.05rem);
    --step-3:  clamp(1.73rem, 1.48rem + 1.24vw, 2.56rem);
    --step-4:  clamp(2.07rem, 1.73rem + 1.70vw, 3.20rem);
}

small {
    font-size: var(--step--1);
}

p {
    font-size: var(--step-0);
}

h3 {
    font-size: var(--step-2);
}

h2 {
    font-size: var(--step-3);
}

h1 {
    font-size: var(--step-4);
}
```

### Line Length (Medida)

```css
/* El texto es más legible con 45-75 caracteres por línea */
.article {
    max-width: 65ch; /* ch = ancho del caracter "0" */
    margin: 0 auto;
}

/* Responsive automático */
.text {
    width: clamp(45ch, 50%, 75ch);
}
```

---

## 📱 Mobile First vs Desktop First

### Mobile First (Recomendado)

Empieza con estilos para móvil, luego agrega complejidad para pantallas más grandes.

```css
/* Estilos base para móvil */
.container {
    padding: 1rem;
}

.grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

.nav {
    flex-direction: column;
}

/* Tablet y más grande */
@media (min-width: 768px) {
    .container {
        padding: 2rem;
    }
    
    .grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 2rem;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        padding: 3rem;
    }
    
    .grid {
        grid-template-columns: repeat(3, 1fr);
        gap: 3rem;
    }
    
    .nav {
        flex-direction: row;
    }
}
```

**Ventajas:**
- ✅ Mejor rendimiento en móviles (carga menos CSS)
- ✅ Fuerza a priorizar contenido esencial
- ✅ Progresivamente mejorado
- ✅ Más fácil de mantener

### Desktop First

Empieza con escritorio, luego simplifica para móvil.

```css
/* Estilos base para desktop */
.container {
    padding: 3rem;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 3rem;
}

.nav {
    flex-direction: row;
}

/* Tablet */
@media (max-width: 1024px) {
    .container {
        padding: 2rem;
    }
    
    .grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 2rem;
    }
}

/* Móvil */
@media (max-width: 768px) {
    .container {
        padding: 1rem;
    }
    
    .grid {
        grid-template-columns: 1fr;
        gap: 1rem;
    }
    
    .nav {
        flex-direction: column;
    }
}
```

**Desventajas:**
- ❌ Móviles cargan CSS innecesario
- ❌ Puede resultar en diseños móviles más complejos
- ❌ Va contra el flujo natural de HTML

---

## ✅ Best Practices

### 1. Usa Box-Sizing Border-Box

```css
/* Al inicio de tu CSS */
*,
*::before,
*::after {
    box-sizing: border-box;
}

/* Ahora padding y border no aumentan el ancho */
.box {
    width: 100%;
    padding: 20px;  /* No hace overflow */
    border: 5px solid black;
}
```

### 2. Evita Fixed Widths

```css
/* ❌ Malo */
.container {
    width: 960px;
}

/* ✅ Bueno */
.container {
    width: 100%;
    max-width: 960px;
    margin: 0 auto;
    padding: 0 1rem;
}
```

### 3. Usa Relative Units

```css
/* ❌ Malo */
.text {
    font-size: 16px;
    padding: 20px;
    margin: 30px;
}

/* ✅ Bueno */
.text {
    font-size: 1rem;
    padding: 1.25rem;
    margin: 1.875rem;
}
```

### 4. Touch Targets Grandes

```css
/* Botones y enlaces deben ser fáciles de tocar */
.button,
.link {
    min-height: 44px;  /* Mínimo recomendado por Apple */
    min-width: 44px;
    padding: 12px 24px;
}
```

### 5. Ocultar Contenido Responsivamente

```css
/* ❌ Malo - Mal para accesibilidad */
.desktop-only {
    display: none;
}

@media (min-width: 1024px) {
    .desktop-only {
        display: block;
    }
}

/* ✅ Mejor - Mantiene accesibilidad */
.visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}

/* Para mostrar en desktop */
@media (min-width: 1024px) {
    .desktop-only {
        position: static;
        width: auto;
        height: auto;
        margin: 0;
        overflow: visible;
        clip: auto;
        white-space: normal;
    }
}
```

### 6. Performance

```css
/* Usa will-change con cuidado */
.animated-element {
    will-change: transform;
}

/* Quítalo después de la animación */
.animated-element.done {
    will-change: auto;
}

/* Reduce animaciones en móvil */
@media (max-width: 768px) {
    * {
        animation-duration: 0.5s !important;
    }
}

/* Respeta preferencias del usuario */
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}
```

---

## 🎯 Ejemplos Completos

### Ejemplo 1: Hero Section Responsive

```css
.hero {
    /* Mobile */
    min-height: 60vh;
    padding: 2rem 1rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
                url('hero-mobile.jpg');
    background-size: cover;
    background-position: center;
}

.hero h1 {
    font-size: clamp(2rem, 5vw, 4rem);
    margin-bottom: 1rem;
}

.hero p {
    font-size: clamp(1rem, 2vw, 1.5rem);
    max-width: 60ch;
    margin-bottom: 2rem;
}

.hero-buttons {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    width: 100%;
    max-width: 300px;
}

/* Tablet */
@media (min-width: 768px) {
    .hero {
        min-height: 70vh;
        padding: 3rem 2rem;
        background-image: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
                          url('hero-tablet.jpg');
    }
    
    .hero-buttons {
        flex-direction: row;
        max-width: none;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .hero {
        min-height: 100vh;
        padding: 4rem;
        background-image: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
                          url('hero-desktop.jpg');
    }
}
```

### Ejemplo 2: Navigation Responsive

```css
.nav {
    /* Mobile */
    padding: 1rem;
    background: white;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.nav-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.nav-logo {
    height: 40px;
}

/* Menu hamburguesa para móvil */
.nav-toggle {
    display: block;
    background: none;
    border: none;
    font-size: 1.5rem;
    cursor: pointer;
}

.nav-menu {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: white;
    flex-direction: column;
    padding: 1rem;
    box
