# Aprende Python · Penarrrieta Jose
Repositorio del examen de **Despliegue de Aplicaciones Web** (UT1).
Aprende Python · Peñarrieta Jose
Web estática para aprender Python, publicada con GitHub Pages mediante un pipeline de GitHub Actions.
<!-- Comentario oculto: esto no se ve en GitHub -->

Índice
[Descripción](#descripción)
Estructura del proyecto
[Tecnologías](#tecnologías)
[Cómo ejecutarlo](#cómo-ejecutarlo)
[Autoría](#autoría)
Descripción
Proyecto del examen de la UT1 de Despliegue de Aplicaciones Web (2.º DAW, IES Ramón Arcas Meca).
Muestra una lista de lecciones de Python generada con JavaScript.

Los tests se ejecutan con node tests/test_web.js.

Estructura del proyecto
```text
aprende-python-penarrieta-jose/
├── .github/
│ └── workflows/
│ └── web.yml # pipeline: tests + GitHub Pages
├── css/
│ └── estilos.css
├── examen/
│ ├── LEEME_EXAMEN.md
│ ├── conflicto/
│ │ └── CONTRIBUIR.md
│ └── pipeline/
│ └── web.yml
├── js/
│ ├── app.js
│ └── lecciones.js
├── tests/
│ └── test_web.js
├── .gitignore
├── CHANGELOG.md
├── index.html
└── README.md
```

Tecnologías
Tecnología	Uso
HTML y CSS	Estructura y estilos de la web
JavaScript	Pinta las lecciones en la página
Node.js	Ejecuta los tests
GitHub Actions	Pipeline de tests y despliegue
GitHub Pages	Alojamiento de la web
Requisitos
Git
Node.js
versión 20 o superior
Un navegador web
Cómo ejecutarlo
Clona el repositorio.
Entra en la carpeta.
Abre index.html en el navegador o pasa los tests:
node tests/test_web.js
```bash
git clone https://github.com/joseiverp/aprende-python-penarrieta-jose.git
cd aprende-python-penarrieta-jose
node tests/test_web.js
```

Tareas
Repositorio local y remoto
Fork e integración de ficheros
Añadir más lecciones
Enlaces
Web publicada: GitHub Pages
Documentación de [Git][git] y de [Markdown][md]
Historial de cambios: [CHANGELOG.md](CHANGELOG.md)
[git]: https://git-scm.com/doc
[md]: https://docs.github.com/es/get-started/writing-on-github

Imagen
!Logo de Python

Autoría
Jose Iver Peñarrieta · versión 0.1 versión 1.0