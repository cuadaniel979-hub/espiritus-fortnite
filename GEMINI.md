# Reglas del Proyecto: Fortnite Espíritus Tracker

Este archivo contiene las directivas permanentes para cualquier sesión de trabajo en este repositorio (`fortnite_espiritus_tracker`).

---

## 1. Publicación automática en Netlify (GitHub Sync)
Cada vez que el usuario pida agregar, editar o mover espíritus en el futuro:
- Al terminar de guardar todos los cambios en el código (`index.html`, nuevas capturas en `imagenes/`, etc.), se deben ejecutar automáticamente y de forma consecutiva los siguientes comandos:
  ```bash
  git add .
  git commit -m "Actualización de espíritus"
  git push
  ```
- **Objetivo:** Permitir que Netlify detecte automáticamente el nuevo commit en GitHub (`https://github.com/cuadaniel979-hub/espiritus-fortnite.git`) y despliegue la versión actualizada del sitio web en producción de manera inmediata y sin intervención manual.

---

## 2. Integridad del Catálogo y Modo Solo Consulta
- **Modo solo consulta:** Las tarjetas del catálogo web nunca deben incluir botones de edición, eliminación o modificación interactiva en la interfaz pública.
- **Estructura de datos:** Toda la colección de espíritus debe permanecer cargada directamente en el arreglo constante `ESPIRITUS_BASE` dentro de `index.html`, sin dependencias de `localStorage` para el estado inicial.
- **Rutas e imágenes:** Todas las imágenes deben utilizar rutas relativas limpias (`imagenes/espiritu-X.png`) con encuadre nativo y alta calidad.
- **Diseño responsivo:** Mantener intacto el tema oscuro/neón y la fluidez visual en pantallas móviles, tabletas y computadoras.
