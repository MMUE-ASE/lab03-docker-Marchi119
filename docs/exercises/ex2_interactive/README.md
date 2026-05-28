# Exercise 2 — Containers are isolated and disposable

Full instructions are in the [exercises README](../README.md#exercise-2--containers-are-isolated-and-disposable-ex2_interactive).
This file is just the checklist.

## Checklist

- [x] `docker run --rm -it ubuntu:24.04 bash` drops you into a shell inside the container
- [x] `arm-none-eabi-gcc --version` fails — the base image has no toolchain
- [x] `apt-get install -y cowsay` succeeds inside the container
- [x] After `exit`, a **fresh** container does **not** have cowsay anymore
- [x] You can explain why the install did not persist

## Check your understanding

- **Where did the `cowsay` install actually go, and why was it lost on exit?**
  Se instaló en la capa de escritura temporal del contenedor. Se perdió porque al usar `--rm`, Docker destruyó esa capa y el contenedor al teclear `exit`.
- **The image was never modified — what *was* modified?**
  Única y exclusivamente el contenedor (la instancia en ejecución), no la plantilla base.
- **What is the right way to make a tool a permanent part of an image?**
  Escribiendo un archivo `Dockerfile` usando la instrucción `RUN` para crear una nueva imagen permanente.