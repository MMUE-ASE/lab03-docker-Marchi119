# Exercise 1 — Run your first container

Full instructions are in the [exercises README](../README.md#exercise-1--run-your-first-container-ex1_hello).
This file is just the checklist.

- [x] `docker run hello-world` prints the "Hello from Docker!" message
- [x] Running it a second time does **not** re-download the image
- [x] `docker images` lists `hello-world`
- [x] `docker ps` shows nothing; `docker ps -a` shows the exited container
- [x] `docker container prune -f` removes stopped containers
- [x] `docker run --rm hello-world` leaves nothing in `docker ps -a`

## Check your understanding

- **What is the difference between an image and a container?**
  Una imagen es una plantilla inmutable y de solo lectura. Un contenedor es una instancia aislada y temporal en ejecución creada a partir de esa imagen.
- **Why did the second `docker run` skip the download step?**
  Porque Docker guardó la imagen en la caché local del disco duro tras la primera descarga.
- **What does `--rm` do, and why is it useful for build containers?**
  Destruye el contenedor automáticamente al terminar su tarea. Es vital para garantizar que cada compilación empiece desde un entorno limpio y evitar acumular contenedores basura.