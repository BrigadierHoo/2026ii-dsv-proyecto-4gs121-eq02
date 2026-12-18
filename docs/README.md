
# Proyecto semestral — Biblioteca Universitaria

**Desarrollo de Software V**  
Universidad Tecnológica de Panamá  
Centro Regional de Veraguas  
Profesor: José Peralta B.  
Grupo: 4GS121 · Equipo 02

## Descripción del proyecto

El proyecto consiste en un sitio web interactivo para el servicio de préstamo a domicilio de la Biblioteca Universitaria, desarrollado con HTML, CSS y JavaScript.

Su propósito es facilitar la consulta de libros disponibles, conocer las condiciones de préstamo, consultar los préstamos activos, realizar renovaciones simuladas y completar el formulario de solicitud.

El sitio permite acceder a esta información de manera organizada, accesible y adaptable a diferentes tamaños de pantalla.

## Integrantes del equipo

| Código de lista | Nombre completo |
| --- | --- |
| 4GS121-01 | Luis Gerardo Barragán Vásquez |
| 4GS121-06 | Job Eliu Herrera Mudarra |
| 4GS121-07 | Brigadier Robinson Hoo Gómez |
| 4GS121-13 | Emely Nicole Soto Campos |

## Páginas del sitio

| Archivo | Descripción |
| --- | --- |
| `index.html` | Información general sobre el préstamo a domicilio y sus condiciones. |
| `catalogo.html` | Consulta del catálogo, disponibilidad de ejemplares y renovación de préstamos. |
| `prestamo.html` | Formulario de solicitud de préstamo con validación nativa. |
| `creditos.html` | Información sobre los créditos del proyecto. |

## Enlaces del proyecto

- [Repositorio en GitHub](https://github.com/BrigadierHoo/2026ii-dsv-proyecto-4gs121-eq02)
- [Sitio publicado en GitHub Pages](https://brigadierhoo.github.io/2026ii-dsv-proyecto-4gs121-eq02/)

## Cómo ejecutar el proyecto en local

### Opción 1: Live Server

1. Abrir la carpeta `docs` del proyecto en Visual Studio Code.
2. Tener instalada la extensión Live Server.
3. Abrir el archivo `index.html`.
4. Seleccionar Open with Live Server.

### Opción 2: Servidor local con Python

Desde la carpeta principal del repositorio, ejecutar:

```bash
cd docs
python -m http.server 8000
```

Luego, abrir en el navegador:

http://localhost:8000/

Es necesario utilizar un servidor HTTP para cargar los archivos JSON y el menú compartido. Si se abre un archivo HTML directamente mediante doble clic (file://), los datos no cargarán correctamente. Este comportamiento es esperado.

## Limitaciones del proyecto

- El sitio es estático y no cuenta con una base de datos ni un servidor de aplicación.
- Las renovaciones de préstamos son simuladas y se pierden al recargar la página.
- El formulario utiliza validación nativa de HTML, pero no registra ni almacena solicitudes.
- Los datos del catálogo y de la cuenta se obtienen de archivos JSON locales.
