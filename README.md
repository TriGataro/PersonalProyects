# PersonalProyects

Portafolio web de [Claudio Ruiz](https://trigataro.github.io/PersonalProyects), donde se presentan proyectos personales, herramientas digitales y trabajos publicados.

## Sitio publicado

- **Portafolio:** https://trigataro.github.io/PersonalProyects
- **Perfil de GitHub:** https://github.com/TriGataro
- **Contacto:** claudio.m.ruiz.h@gmail.com

## Proyectos destacados

| Proyecto | Categoría |
| --- | --- |
| [Versículos bíblicos y concordancia](https://trigataro.github.io/RandomVerse) | Fe y estudio |
| [Catálogo de ventas](https://trigataro.github.io/Tamamarindo-Catalogo) | Catálogo |
| [Pack de Juegos](https://trigataro.github.io/Gamepack) | Juego |
| [Descargador de videos para Windows](https://1drv.ms/u/c/9c82272ba192b94d/IQCQA3HfU1F7RKBLyiktn55lAe4o2QjNB7Fv0jLNKQ2NrlU?e=qUu3iV) | Software |
| [Generador de códigos QR](https://trigataro.github.io/qrstudio) | Herramienta |
| [Aprendizaje de lenguaje y matemáticas](https://trigataro.github.io/Educativo/) | Educación |

## Tecnologías

- HTML5
- CSS3 y Bootstrap 5
- JavaScript con módulos ES
- Bootstrap Icons
- GitHub Pages

## Características

- Diseño adaptable para escritorio y dispositivos móviles.
- Tema claro y oscuro.
- Catálogo de proyectos administrable desde `js/data.js`.
- Compartir página mediante Web Share API o copia del enlace.
- Formulario de contacto con validación.
- Metadatos para SEO y redes sociales.

## Ejecutar localmente

El sitio no requiere instalación de paquetes ni proceso de compilación. Puedes servirlo con cualquier servidor estático.

```bash
python3 -m http.server 8000
```

Luego abre http://localhost:8000 en el navegador.

## Estructura

```text
.
├── index.html          # Estructura y contenido del sitio
├── style.css           # Estilos principales
├── orbit.css           # Estilos de la órbita tecnológica
├── img/                # Recursos gráficos
└── js/
    ├── data.js         # Catálogo de proyectos
    ├── projects.js     # Renderizado de tarjetas
    ├── index.js        # Inicialización
    ├── theme.js        # Selector de tema
    ├── sharing.js      # Compartir y copiar enlaces
    ├── contact.js      # Formulario de contacto
    └── orbit.js        # Animación de tecnologías
```

## Agregar un proyecto

Los proyectos se administran en `js/data.js` desde el arreglo `PROJECTS`. Para agregar uno nuevo, añade un objeto con `id`, `name`, `category`, `icon`, `description`, `link` y `visible`.