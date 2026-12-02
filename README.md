# GA-TL-04 — Taller de diseño y documentación del API REST

Aplicaciones Distribuidas (ISR-701) · Grupo EHPT · Séptimo semestre, paralelo A.

Este taller documenta el API REST del microservicio Reservas y Agenda de CLAB, el Sistema de Gestión de Reservas de Laboratorio del Proyecto Fin de Curso.

<ins><code>https://github.com/Danxxx777/clab-pfc-7a</code></ins>

## Archivos del taller

| Archivo | Contenido |
| --- | --- |
| [Contrato OpenAPI](docs/api/openapi.yaml) | Operaciones, esquemas, autenticación Bearer JWT y respuestas. |
| [Colección Postman](docs/api/clab.postman_collection.json) y [entorno](docs/api/clab.postman_environment.json) | Solicitudes de ejemplo y variables de ejecución. |
| [Informe LaTeX](docs/informe/main.tex) y [PDF](docs/informe/main.pdf) | Decisiones de diseño, trazabilidad, aportes y declaración de IA. |
| [Reparto](reparto.md) | Operaciones previstas y responsabilidades del equipo. |

## Revisar el contrato y la colección

1. Importa `docs/api/openapi.yaml` en Swagger Editor y revisa los errores que indique el editor.
2. Importa la colección y el entorno en Postman. Selecciona el entorno **CLAB - Local**.
3. Configura `baseUrl` con el origen del servicio, sin `/api/v1`, y `token` con un JWT válido en tu entorno local. La colección añade `/api/v1` en cada solicitud. Mantén el token fuera de los archivos que se suban a GitHub.
4. Comprueba que los ejemplos de solicitud y respuesta de Postman coincidan con el contrato.

## Compilar el informe

El archivo principal es `docs/informe/main.tex`. Usa pdfLaTeX con los paquetes `babel` (español), `geometry`, `lmodern`, `tabularx`, `booktabs`, `array`, `xcolor` y `hyperref`. Desde la raíz del repositorio, ejecuta:

```sh
cd docs/informe
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado es `docs/informe/main.pdf`.

## Estado del taller

El contrato incorpora la creación, el listado paginado y la consulta de reservas por ID. Quedan por integrar la consulta de disponibilidad y la cancelación. Después de integrar las cinco operaciones, el equipo debe sincronizar los ejemplos en Postman, guardar la captura de validación de Swagger Editor y recompilar el informe final.
