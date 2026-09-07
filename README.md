<div align="center">

# PFO1 | Portfolio Personal

### Landing page responsive para presentar mi perfil, habilidades, formación y formas de contacto.

<br>

<a href="" target="_blank">
  <img src="assets/img/preview.png" alt="Vista previa del Portfolio Personal" width="100%" style="border-radius: 12px; box-shadow: 0px 4px 15px rgba(0,0,0,0.1);">
</a>

<br><br>

<!-- Badges -->
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive_Design-success?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Deployed-black?style=for-the-badge&logo=github)

<br>

[🌐 **Ver Demo GitHub Page**](https://yohaolivera.github.io/pfo-portfolio-yohana/) &nbsp;&nbsp;•&nbsp;&nbsp; [🌐 **Ver Demo Vercel**](https://pfo1portfolioyohana.vercel.app/) &nbsp;&nbsp;•&nbsp;&nbsp; [💻 **Ver Repositorio**](https://github.com/YohaOlivera/pfo-portfolio-yohana) &nbsp;&nbsp;•&nbsp;&nbsp; [👩‍💻 **Mi GitHub**](https://github.com/YohaOlivera)

</div>

---

## Sobre el proyecto

**PFO1 | Portfolio Personal** es una landing page desarrollada en el marco de la materia **Desarrollo de Sistemas Web · Front End** de la carrera **Tecnicatura Superior en Desarrollo de Software** del **IFTS N.º 29**.

El objetivo del proyecto consistió en desarrollar una landing page de portfolio personal que permita presentar mi perfil, mis habilidades, mi formación y diferentes formas de contacto, incluyendo un enlace visible a mi perfil de GitHub.

La aplicación fue construida principalmente utilizando **HTML5** y **CSS3**, incorporando **JavaScript Vanilla** como complemento para agregar interactividad y mejorar la experiencia de usuario.

> 💡 **Nota:** El proyecto fue diseñado como una **Single Page Application (SPA)** visual, donde la navegación permite desplazarse de manera fluida entre las diferentes secciones del portfolio.

---

## Características principales

-  Diseño completamente **responsive** (Mobile First).
-  Navegación fluida entre secciones mediante enlaces internos.
-  Menú adaptable (`Off-canvas`) para dispositivos móviles.
-  Indicador visual de la sección activa durante el scroll (Scroll Spy).
-  Implementación de **modo claro y oscuro**.
-  Persistencia de la preferencia del tema mediante `localStorage`.
-  Sección de habilidades organizada mediante acordeones interactivos.
-  Efectos `hover`, transformaciones y transiciones suaves.
-  Botón flotante para volver al inicio de la página ("Back to top").
-  Desplazamiento suave mediante CSS (`scroll-behavior: smooth`).
-  Presentación estructurada de habilidades técnicas (Hard Skills) y blandas (Soft Skills).
-  Sección cronológica destinada a mostrar la formación académica.
-  Formulario de contacto funcional mediante servicio externo.
-  Enlaces directos a redes profesionales y perfil de GitHub.
-  Uso de recursos gráficos e iconografía vectorial para complementar la interfaz.
-  Aplicación de buenas prácticas de **accesibilidad**: HTML semántico, atributos `alt` descriptivos y etiquetas asociadas a los campos del formulario.

---

## Tecnologías utilizadas

| Tecnología | Uso dentro del proyecto |
|---|---|
| **HTML5** | Estructura semántica y organización del contenido. |
| **CSS3** | Diseño visual, responsive design, animaciones y gestión de temas. |
| **JavaScript (Vanilla)** | Interactividad, manipulación del DOM y comportamiento dinámico. |
| **CSS Grid** | Organización de layouts complejos y distribución de contenidos. |
| **Flexbox** | Alineación y distribución de elementos unidimensionales. |
| **Google Fonts** | Gestión de tipografía principal del proyecto (Poppins). |
| **Unicons / Font Awesome** | Iconografía escalable de la interfaz. |
| **FormSubmit** | Procesamiento y envío de correos del formulario de contacto. |
| **localStorage** | Persistencia de la preferencia del usuario (tema claro/oscuro). |

<br>

<div align="center">

![HTML](https://img.shields.io/badge/HTML5-Semantic_Structure-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-Styling-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactivity-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-Poppins-4285F4?style=flat-square&logo=googlefonts&logoColor=white)

</div>

---

## Decisiones de Diseño y Maquetación

Durante el desarrollo del proyecto se tomaron diferentes decisiones estratégicas relacionadas con la estructura, organización visual, diseño responsive y experiencia de usuario.

### Uso de CSS Grid y Flexbox
Se utilizaron **CSS Grid** y **Flexbox** de manera complementaria para resolver distintos desafíos de maquetación:

*   **CSS Grid:** Empleado principalmente para organizar estructuras bidimensionales complejas. Se utilizó en la estructura general de secciones, la distribución del contenido de presentación, la información académica y la adaptación del layout a distintos tamaños de pantalla.
*   **Flexbox:** Utilizado para la alineación y distribución de componentes en un único eje (unidimensional). Aplicado en botones, menús de navegación, iconos, información de contacto, enlaces del footer y tarjetas de habilidades mediante `flex-wrap`.

> **¿Por qué combinar ambas?** Esta sinergia permitió mantener un código más limpio, flexible y fácilmente adaptable a cualquier breakpoint.

### Sistema de variables CSS (Custom Properties)
Para facilitar el mantenimiento y mantener una identidad visual coherente, se implementó un sistema robusto de **variables CSS** en la pseudo-clase `:root`:

```css
:root {
    --header-height: 3rem;
    --hue-color: 250; /* Color primario base */
    
    /* Colores derivados */
    --first-color: hsl(var(--hue-color), 69%, 61%);
    --title-color: hsl(var(--hue-color), 8%, 15%);
    --text-color: hsl(var(--hue-color), 8%, 45%);
    --body-color: hsl(var(--hue-color), 60%, 99%);
    
    /* Tipografía */
    --body-font: 'Poppins', sans-serif;
    --font-medium: 500;
    --font-semi-bold: 600;
}
```

El uso de variables evitó la repetición de "números mágicos" y facilitó exponencialmente la implementación del modo oscuro.

### Tema Claro / Oscuro
El cambio visual se implementó redefiniendo las variables CSS cuando el elemento `body` recibe una clase específica:

```css
body.dark-theme {
    --title-color: hsl(var(--hue-color), 8%, 95%);
    --text-color: hsl(var(--hue-color), 8%, 75%);
    --body-color: hsl(var(--hue-color), 28%, 12%);
}
```

JavaScript se encarga de gestionar esta clase y persistir la preferencia en el navegador del usuario:

```javascript
// Toggle del tema
document.body.classList.toggle('dark-theme');

// Guardado de la preferencia
localStorage.setItem('selected-theme', getCurrentTheme());
```

### Diseño Responsive
El proyecto fue desarrollado considerando diferentes tamaños de pantalla.
Se implementaron diferentes *Media Queries* para adaptar la interfaz desde dispositivos pequeños hasta pantallas de gran resolución.

Algunos puntos de ruptura utilizados son:

| Tamaño (`min-width` / `max-width`) | Dispositivo Objetivo |
| :--- | :--- |
| `max-width: 350px` | Dispositivos muy pequeños |
| `min-width: 568px` | Móviles en landscape y dispositivos medianos |
| `min-width: 768px` | Tablets y pantallas medianas |
| `min-width: 968px` | Laptops y pantallas grandes |
| `min-width: 1024px` | Monitores de Escritorio |
| `min-width: 1920px` | Pantallas de ultra alta resolución (4K) |

### Tipografía y Accesibilidad
*   **Fuente Principal:** Se utilizó **Poppins** (Google Fonts) en pesos de `400`, `500` y `600` para establecer una clara jerarquía visual.
*   **Accesibilidad:** Implementación de HTML5 semántico (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`), contrastes revisados, uso estricto de atributos `alt` en imágenes y vinculación de `<label>` a sus respectivos `<input>` mediante el atributo `for`.

---

## Interactividad y Experiencia de Usuario (JS Vanilla)

Toda la lógica de interactividad se maneja de forma nativa sin depender de frameworks de terceros (como jQuery o React).

1.  **Menú Responsive:** Control de apertura/cierre dinámico.
2.  **Acordeón de Habilidades:** Gestión de clases `skills__open` y `skills__close` para optimizar el espacio en pantalla.
3.  **Scroll Spy:** Detección de la sección visible en el viewport para resaltar el enlace correspondiente (`active-link`) en la navegación.
4.  **⬆Scroll to Top:** Aparición dinámica de un botón flotante al superar cierto umbral de scroll (`show-scroll`).
5.  **Smooth Scroll:** Desplazamiento fluido nativo configurado vía CSS (`scroll-behavior: smooth`).

---

## Efectos Hover y Transiciones
Se incorporaron diferentes efectos visuales para proporcionar retroalimentación durante la interacción.

Entre ellos:

- Cambio de color en enlaces.
- Cambio de color en botones.
- Transformaciones en elementos.
- Escalado de tarjetas de habilidades.
- Sombras.
- Rotación del indicador de los acordeones.
- Transiciones en el menú responsive.
- Animación visual del botón de scroll.

---

## Arquitectura del Formulario de Contacto

Al ser un proyecto estrictamente Frontend, se integró el servicio **FormSubmit** para evitar la necesidad de un backend propio. Se utilizó la siguiente estructura para su implementación:

```html
<form action="https://formsubmit.co/TU_IDENTIFICADOR" method="POST">
    <!-- Redirección post-envío -->
    <input type="hidden" name="_next" value="URL_DE_TU_PAGINA">
    <!-- Auto-respuesta al usuario -->
    <input type="hidden" name="_autoresponse" value="Gracias por contactarte. Responderé a la brevedad.">
    <!-- Formato de recepción -->
    <input type="hidden" name="_template" value="table">
    
    <!-- Campos del formulario -->
</form>
```
---
## Cambios durante el desarrollo
### Eliminación de la sección de proyectos y Swiper
Durante una etapa inicial del diseño se había planificado incorporar una sección destinada a mostrar proyectos realizados. Para esta funcionalidad se había considerado utilizar Swiper para implementar un carrusel adaptable, especialmente pensado para dispositivos móviles. Inicialmente se habían incorporado recursos relacionados con esta librería, incluyendo:
* `swiper-bundle.min.css`
* `swiper-bundle.min.js`

Sin embargo, durante el desarrollo se decidió modificar el alcance final del portfolio y no incluir la sección de proyectos. Como consecuencia, se eliminaron:
1. La hoja de estilos de Swiper.
2. El archivo JavaScript correspondiente.
3. Las referencias a dichos recursos dentro de `index.html`.

Esta decisión permitió mantener el proyecto enfocado en los objetivos principales de la PFO y evitar dependencias o código que no formaran parte de la versión final.

---

## 📂 Estructura del proyecto

```text
PFO1-Portfolio/
│
├── index.html           # Estructura semántica principal
├── README.md            # Documentación del proyecto
│
└── assets/
    ├── css/
    │   └── style.css    # Estilos, variables y media queries
    │
    ├── img/             # Recursos gráficos (Avatares, iconos SVG, etc.)
    │   ├── about1.png
    │   ├── perfil.png
    │   ├── blob.svg
    │   └── [...otros assets]
    │
    └── js/
        └── main.js      # Lógica de interactividad nativa
```

---

## Instalación y ejecución local

No es necesario instalar Node.js ni configurar servidores locales complejos. Solo necesitas un navegador web moderno.

1. **Clonar el repositorio:**
   ```bash
   git clone URL_DEL_REPOSITORIO_AQUI
   ```

2. **Ingresar a la carpeta del proyecto:**
   ```bash
   cd NOMBRE_DEL_REPOSITORIO
   ```

3. **Ejecutar el proyecto:**
   * **Opción A:** Abre el archivo `index.html` directamente en tu navegador.
   * **Opción B (Recomendada):** Abre la carpeta en Visual Studio Code y utiliza la extensión **Live Server** para tener recarga en vivo.

---

## 🤖 Uso de Inteligencia Artificial y Autoría

Durante el desarrollo de este proyecto se utilizaron herramientas de IA de forma transparente como asistentes creativos y de documentación:

### ChatGPT
Utilizado para mejoras en la redacción de este README y refinamiento de prompts.
* **Plan utilizado:** `Plan gratuito`
* **Experiencia previa:** `La uso como herramienta de apoyo para resolver dudas de sintaxis, comprender errores de lógica de programación y explorar conceptos de diseño web. Ya contaba con familiaridad en la elaboración de prompts técnicos y en la iteración de respuestas (gracias a los cursos de AluraLatam y Oracle)."`

### Nano Banana de Gemini
Utilizado para la generación de avatares, ilustraciones y adaptación de recursos visuales a la estética del proyecto basándose en fotografías propias.
* **Plan utilizado:** `Plan Pro para Estudiantes`
* **Experiencia previa:** `En cuanto a Gemini y Nano Banana para generar imágenes, esta es la primera vez que las utilizo para una página web, las he utilizado anteriormente para realizar imágenes infantiles enfocadas en facilitar el aprendizaje para mi sobrina que es TEA`

<details>
<summary><b>Ver Prompts Utilizados (Click para expandir)</b></summary>

* **Avatar principal:**  
  > `Convierte esta foto en un personaje de animación 3D de alta calidad, estilo Pixar. Mantén el color de cabello, los ojos y los rasgos faciales principales de la persona, pero con un diseño tierno, expresivo, iluminación suave de estudio y sin fondo  `

* **Imagen "Sobre mí":**  
  > `Manteniendo todos los rasgos fisicos de la imagen que generaste, modifica su sonrisa para que sea mas amplia y amigable`

* **README.md:**  
  > `Corrige los errores de redacción e indicame qué mejoras (en cuanto a la estructura del README que te acabo de pasar) puedo realizar para que el mismo se vea profesional y llamativo`

</details>

> ⚠️ **Nota de Autoría:** Todas las sugerencias brindadas por IA fueron rigurosamente analizadas, testeadas y adaptadas a las necesidades específicas del proyecto. La lógica final, la arquitectura y las decisiones de diseño recaen estrictamente en la autora.

---

## Contribuciones y Licencia

* **Contribuciones:** Este proyecto es una entrega académica individual, por lo que no recibe Pull Requests en este momento. ¡Sin embargo, cualquier *feedback* es más que bienvenido! Si quieres usarlo como base, siéntete libre de hacer un **Fork** (¡y no olvides dar los créditos y una ⭐! 😉).
* **Licencia:** Proyecto con fines educativos y de presentación personal. El código base puede usarse para aprendizaje. Los recursos visuales y la información personal pertenecen exclusivamente a su autora.

---

<div align="center">

### Autora

**Yohana Daniela Olivera Macias**  
*Estudiante de Tecnicatura Superior en Desarrollo de Software*  
 **IFTS N.º 29**

💻 [**GitHub**](https://github.com/YohaOlivera) | 🌐 [**Portfolio en vivo GitHub Page**](https://yohaolivera.github.io/pfo-portfolio-yohana/) | [**Portfolio en vivo Vercel**](https://pfo1portfolioyohana.vercel.app/)

<br>

⭐ *Si llegaste hasta acá, ¡gracias por visitar mi proyecto!*  
**Hecho con HTML, CSS y JavaScript.**

</div>
