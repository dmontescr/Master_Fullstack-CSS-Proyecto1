# 🌿 GlowQueen — Header & Hero Spa & Beauty | Módulo de CSS (1/5)

Proyecto final **1 de 5** (*CSS Tarea entregable 1 — Header Spa & Beauty*) desarrollado para el módulo de CSS del **Máster en Desarrollo Web Full-Stack** de [Conquer Blocks](https://www.conquerblocks.com/).

Maquetación de la sección **Header-Hero** para **GlowQueen**, un centro de estética, spa y cuidado facial. El objetivo principal de esta entrega es lograr la máxima fidelidad visual respecto al diseño estático proporcionado en Figma y PDF, cuidando la arquitectura de estilos con Sass, la semántica del HTML y las microinteracciones en estado `:hover`.

🔗 **Demo en vivo:** [Ver proyecto desplegado]([https://tu-usuario.github.io/nombre-del-repo](https://dmontescr.github.io/Master_Fullstack-CSS-Proyecto1/))

---

## 📸 Vista Previa

![Vista previa de GlowQueen - Header Spa & Beauty](./Proyecto1_1920x1080.png)

---

## ✅ Requerimientos Cumplidos

* **Fidelidad al diseño:** Reproducción precisa de la composición estática de escritorio definida en el prototipo de Figma y el PDF de referencia.
* **HTML5 Semántico:** Estructuración limpia del documento (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, etc.) priorizando la accesibilidad y claridad del código.
* **Arquitectura con Sass (SCSS):** Uso de *boilerplate* propio con Vite y organización modular en parciales (`abstracts`, `base`, `components`, `layout`, `pages`, `themes`, `vendors`) compilados desde `app.scss`.
* **Gráficos e iconos en SVG:** Exportación e integración de todo el logotipo (`logo_GlowQueen.svg`) y la iconografía en formato vectorial SVG para garantizar nitidez sin pérdida de calidad.
* **Interactividad (`:hover`):** Estados visuales diferenciados en enlaces de navegación, desplegables, iconos de acción y botones principales (*Sign In*, *Sign Up*, *Book Now* y *Watch Video*).

---

## 🛠️ Stack Tecnológico

* **Estructura:** HTML5 Semántico
* **Estilos:** CSS3 (Flexbox, CSS Grid, posicionamiento y variables)
* **Preprocesador:** Sass (SCSS)
* **Entorno de desarrollo y build:** Vite
* **Diseño UI:** Figma
* **Despliegue:** GitHub Pages / Cloudflare Pages *(ajusta según la plataforma donde lo publiques)*

---

## 📁 Estructura del Proyecto

```text
├── index.html
├── 404.html
├── robots.txt
├── vite.config.js
├── package.json
├── public/
└── src/
    ├── main.js
    ├── img/                 # Logotipo e iconos en SVG, favicon e imagen principal
    └── sass/
        ├── abstracts/       # Variables, mixins y funciones
        ├── base/            # Reset y estilos tipográficos
        ├── components/      # Botones, tarjetas de métricas y testimonios
        ├── layout/          # Header, barra de navegación y composición Hero
        ├── pages/           # Estilos específicos de la vista
        ├── themes/          # Configuración de temas
        ├── vendors/         # Estilos de terceros
        ├── _settings.scss   # Ajustes globales
        └── app.scss         # Archivo principal de entrada de Sass
