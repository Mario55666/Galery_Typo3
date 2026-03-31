# Galería de Tipógrafos — Análisis Interactivo

## 📜 Descripción del Proyecto
"Galería de Tipógrafos" es una aplicación web interactiva y educativa diseñada para explorar la historia de la tipografía. Este repositorio en particular se enfoca en el **Bloque III: Las Vanguardias**, cubriendo figuras clave de los siglos XIX y XX. El proyecto permite a los estudiantes interactuar con la historia a través de una interfaz dinámica que incluye exploración visual, líneas de tiempo y un módulo de evaluación.

## ✨ Características Principales
El proyecto está compuesto por varias secciones modulares diseñadas para mejorar la retención del conocimiento:

* **Formulario de Identificación:** Captura de datos del estudiante (Nombre, Apellido, Correo) para el registro de la actividad.
* **Navegación por Pestañas (Tabs):** Interfaz fluida para alternar entre los diferentes tipógrafos del Bloque III sin recargar la página:
    * **William Morris (1834 – 1896):** Fundador del movimiento Arts & Crafts y la *Kelmscott Press*.
    * **Paul Renner (1878 – 1956):** Asociado a la Bauhaus y creador de la tipografía Futura (detalles en la aplicación).
    * **Jan Tschichold (1902 – 1974):** Pionero de la Nueva Tipografía (detalles en la aplicación).
* **Sistema de Marcadores (Hotspots):** Imágenes de referencia con marcadores interactivos que activan *tooltips* descriptivos al pasar el cursor, ideal para analizar detalles de las fuentes o la imprenta.
* **Línea de Tiempo Desplegable:** Eventos históricos organizados cronológicamente con paneles tipo acordeón para revelar detalles adicionales (ej. citas y fechas clave para cada tipógrafo).
* **Módulo de Evaluación (Quiz):**
    * Barra de progreso visual.
    * Preguntas de opción múltiple con retroalimentación inmediata (respuestas correctas/incorrectas).
    * Preguntas abiertas con contador de palabras y área de texto adaptable.
* **Diseño Responsivo:** Adaptación a dispositivos móviles.

## 🛠️ Tecnologías Utilizadas
* **HTML5:** Estructura semántica del contenido.
* **CSS3:** Estilos avanzados, variables nativas (`:root`), animaciones (`@keyframes pulse`), diseño responsivo.
* **JavaScript (Requerido):** Lógica para la manipulación del DOM, sistema de pestañas, interactividad de los tooltips y validación del formulario/cuestionario.

## 🎨 Diseño y UI (Interfaz de Usuario)
El diseño visual está tematizado para cada figura histórica, utilizando paletas de colores específicas:
* **Paleta General:** Tonos oscuros y pergamino (`#111`, `#1a1612`, `#f2ede3`).
* **William Morris (Arts & Crafts):** Tonos musgo, burdeos y oro (`#3d5c2a`, `#6b1a2a`, `#c4932a`).
* **Paul Renner (Bauhaus):** Rojo, negro y crema Bauhaus (`#cc2200`, `#111111`, `#f5f0e0`).
* **Jan Tschichold (Nueva Tipografía):** Azul, rojo y gris editorial (`#1d3d6b`, `#b52020`, `#d0d0d0`).
* **Tipografía:** Integración con Google Fonts:
    * *MedievalSharp, Futura, Josefin Sans, Playfair Display, IM Fell English, Libre Baskerville*.

## 🚀 Instalación y Uso
1. Clona o descarga este repositorio en tu máquina local.
2. Abre el archivo `index.html` en cualquier navegador web moderno.

---
*Nota: Este proyecto requiere la implementación de un script de JavaScript para habilitar la funcionalidad de las pestañas (`showPanel`), los tooltips globales (`#g-tip`), y el sistema de evaluación.*