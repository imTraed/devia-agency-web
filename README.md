# devIA · Sitio web de la agencia

> Sitio de presentación de **devIA**, agencia de software e inteligencia artificial. Aquí se explica cómo se construyó.

## Qué incluye

- **Hero y especialidades**: agentes autónomos, fine-tuning de LLMs, búsqueda semántica y software a medida.
- **Núcleo operativo y filosofía** ("Menos fricción. Más margen.") con secciones de ingeniería y preguntas frecuentes.
- **Portafolio "Labs & Proyectos"** con videos que se reproducen solos al aparecer y se pausan al salir de la pantalla o cambiar de pestaña.
- **Clientes**: logos de empresas con las que trabajamos.
- **Agenda / contacto**: sección para reservar una conversación sobre un proyecto.

## Cómo está hecho

- **HTML, CSS y JavaScript puros**, sin frameworks: unas 670 líneas de HTML, 480 de JS y 3.600 de CSS.
- **Dos experiencias**: en escritorio, paneles que se abren con hover y efectos que siguen al puntero; en móvil, *bottom sheets* y un portafolio paginado con gestos táctiles.
- **Rendimiento**: los videos solo se reproducen cuando se ven (eventos de scroll y `visibilitychange`) para ahorrar batería y datos.
- **SEO**: título y meta descripción optimizados para servicios de IA.

**Stack:** HTML5 · CSS3 · JavaScript (vanilla)
