# Exercise 3 — Build your own image

Full instructions are in the [exercises README](../README.md#exercise-3--build-your-own-image-ex3_first_image).
Complete TODOs T1–T4 in [`Dockerfile`](Dockerfile), then use this checklist.

## Checklist

- [x] `docker build -t my-first-image .` completes without errors
- [x] `docker run --rm my-first-image` prints `Hello from an image I built myself!`
- [x] A second `docker build` shows every step as `CACHED` and finishes instantly
- [x] After editing `greet.sh`, the `COPY` step and everything below it rebuild, but the
      `FROM`/`RUN` steps stay `CACHED`

## Check your understanding

- **What does each of `FROM`, `COPY`, `RUN`, `CMD` do? Which run at build time and which at container start time?**
  `FROM` (define imagen base), `COPY` (copia archivos locales) y `RUN` (ejecuta comandos de instalación) ocurren en **build time**. `CMD` define la acción por defecto y ocurre en **container start time**.
- **Why did editing `greet.sh` invalidate the `COPY` layer but not the layers above it?**
  Porque Docker lee el `Dockerfile` secuencialmente de arriba a abajo. Un cambio invalida la capa actual (`COPY`) y todas las que van por debajo, pero mantiene en caché las anteriores.
- **In the lab `Dockerfile`, should the slow `apt-get install` go near the top or the bottom? Why?**
  Cerca del **top** (arriba). Así se instala una sola vez, se guarda en la caché, y no se vuelve a ejecutar cada vez que modificas el código fuente C (que irá en un `COPY` más abajo).
