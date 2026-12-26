# MovieApp

Aplicación web para descubrir películas: tendencias, populares, próximos estrenos, búsqueda y tráilers. Los datos vienen de la API de [TMDB](https://www.themoviedb.org/).

**[Ver demo](https://skivadev.github.io/movie-appv2/)**

![Inicio](.github/capturas/inicio.jpg)

## Qué puedes hacer

- Ver las películas en tendencia, populares y por estrenarse.
- Filtrar por género y buscar por nombre.
- Abrir la ficha de cada película con puntuación, duración, sinopsis y tráiler.
- Cambiar el idioma entre español e inglés. La app recuerda tu elección.
- Navegar con paginación en pantallas grandes y con scroll infinito en móviles y tablets.

| Categorías | Detalle de película |
| --- | --- |
| ![Categorías](.github/capturas/categorias.jpg) | ![Detalle](.github/capturas/detalle.jpg) |

## Tecnologías

React 18, React Router, Axios, i18next, Sass, Material UI y Swiper. Publicada en GitHub Pages.

## Ejecutarla en local

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/SkivaDev/movie-appv2
   cd movie-appv2
   npm install
   ```

2. Copia `.env.example` como `.env` y pon tu **API Key** de TMDB (la corta, no el "Read Access Token").

3. Inicia la aplicación:

   ```bash
   npm start
   ```

   En Windows abre en `http://localhost:3006`; en otros sistemas, en `http://localhost:3000`.

---

Este producto usa la API de TMDB, pero no está avalado ni certificado por TMDB.
