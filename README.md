# devIA Agency Website

Website for **devIA**, a software and artificial intelligence agency. This repository explains how it was designed and built.

[English](#english) | [Español](#español)

<p align="center">
  <img src="screenshots/hero.png" alt="devIA home" width="90%">
</p>
<p align="center">
  <img src="screenshots/especialidades.png" alt="Specialties panel" width="45%">
  <img src="screenshots/portafolio.png" alt="Portfolio panel" width="45%">
</p>
<p align="center">
  <img src="screenshots/ingenieria.png" alt="Engineering and leadership panel" width="60%">
  <img src="screenshots/mobile.png" alt="Mobile home" width="16%">
  <img src="screenshots/mobile-menu.png" alt="Mobile menu" width="16%">
</p>

---

## English

### Concept

Instead of a long scrolling page, the home screen is a single centered logo with four doors around it: **Specialties** (top), **Portfolio** (right), **Contact** (bottom) and **Engineering & Leadership** (left). Each one opens a full-screen panel, so the site feels like an interface rather than a brochure.

### Sections

- **Specialties**: autonomous agents, LLM fine-tuning, semantic search and custom software, plus the companies we work with.
- **Labs & Projects**: portfolio cards with detail views and videos of real projects.
- **Contact**: a direct WhatsApp conversation starter with a pre-written message.
- **Engineering & Leadership**: the agency's philosophy ("Less friction. More margin.") and the technical director profile with the stack.

### How it is built

- **Plain HTML, CSS and JavaScript**, no frameworks: about 670 lines of HTML, 480 of JavaScript and 3,600 of CSS.
- **Two experiences**: on desktop, panels open from the edges of the screen and a glow follows the pointer; on mobile, a header menu, a bottom sheet and a paginated portfolio with touch gestures.
- **Performance**: portfolio videos only play while visible and pause when you leave the panel or switch tabs, saving battery and data.
- **SEO**: title and meta description optimized for AI services.

**Stack:** HTML5, CSS3, JavaScript (vanilla)

---

## Español

### Concepto

En lugar de una página larga con scroll, la portada es un solo logo centrado con cuatro puertas alrededor: **Especialidades** (arriba), **Portafolio** (derecha), **Contacto** (abajo) e **Ingeniería y Liderazgo** (izquierda). Cada una abre un panel a pantalla completa, así el sitio se siente como una interfaz y no como un folleto.

### Secciones

- **Especialidades**: agentes autónomos, fine-tuning de LLMs, búsqueda semántica y software a medida, además de las empresas con las que trabajamos.
- **Labs y Proyectos**: tarjetas de portafolio con vista de detalle y videos de proyectos reales.
- **Contacto**: inicio directo de conversación por WhatsApp con un mensaje ya escrito.
- **Ingeniería y Liderazgo**: la filosofía de la agencia ("Menos fricción. Más margen.") y el perfil del director técnico con su stack.

### Cómo está hecho

- **HTML, CSS y JavaScript puros**, sin frameworks: unas 670 líneas de HTML, 480 de JavaScript y 3.600 de CSS.
- **Dos experiencias**: en escritorio, los paneles se abren desde los bordes de la pantalla y un brillo sigue al puntero; en móvil, menú en la cabecera, bottom sheet y portafolio paginado con gestos táctiles.
- **Rendimiento**: los videos del portafolio solo se reproducen mientras se ven y se pausan al salir del panel o cambiar de pestaña, para ahorrar batería y datos.
- **SEO**: título y meta descripción optimizados para servicios de IA.

**Tecnologías:** HTML5, CSS3, JavaScript (vanilla)
