# Reparto de trabajo — GA-TL-04

[Volver al README](README.md)

**Grupo:** EHPT · **Semana 6:** 30 de noviembre al 6 de diciembre de 2026.  
**PFC seleccionado:** Gestión de Reservas de Laboratorio (CLAB).  
**Microservicio:** Reservas y Agenda.  
**Repositorio del PFC:** https://github.com/Danxxx777/clab-pfc-7a

## 1. Responsabilidades

| Integrante | Responsabilidad técnica | Aporte al informe |
|---|---|---|
| Juliana Romina Emanuel Pino | Estructura base de `openapi.yaml`: título, versión, descripción, servidor; creación y listado de reservas con paginación. Coordinar integración al PFC. | Justificación de nombres, métodos, versionado y paginación (`decisiones-rest.tex`). |
| Humberto Aldair Herrera Barco | Esquemas de datos, campos obligatorios, formatos, ejemplos, Bearer JWT, errores comunes y consulta de reserva por ID. | Justificación de códigos HTTP y formato de errores (`decisiones-http.tex`). |
| Belinda Betzabeth Toaquiza Zambrano | Consulta de disponibilidad y cancelación; revisión de reglas REST y validación integral en Swagger Editor; captura con fecha y hora. | Tabla de trazabilidad endpoint–RF (`trazabilidad.tex`). |
| Nixon Antonio Piguave Montaño | Colección Postman de los cinco endpoints, ejemplos de solicitud y respuesta, variables `baseUrl` y `token`, exportación JSON. | Consolidación, tabla de aportes (`aportes.tex`) y compilación del informe. |

**Declaración de IA (`uso-ia.tex`):** cada integrante redacta su propia declaración según su uso real de IA, o indica que no la utilizó. Nixon únicamente consolida el informe.

## 2. Endpoints propuestos

| Método | Ruta | Operación | Responsable |
|---|---|---|---|
| POST | `/api/v1/reservas` | Crear reserva | Juliana |
| GET | `/api/v1/reservas` | Listar reservas con paginación | Juliana |
| GET | `/api/v1/reservas/{id}` | Consultar reserva por ID | Humberto |
| GET | `/api/v1/disponibilidades` | Consultar disponibilidad | Belinda |
| PATCH | `/api/v1/reservas/{id}` | Cancelar reserva mediante actualización parcial | Belinda |

Las rutas son propuestas iniciales; deben contrastarse con los RF y decisiones arquitectónicas vigentes. No inventar identificadores de requisitos. Acordar previamente nombres de esquemas, parámetros, estados y ejemplos. Juliana y Humberto deben establecer la base común antes de integrar las operaciones; todos deben evitar duplicar claves YAML, especialmente `/reservas` y `/reservas/{id}`.

## 3. Entregables y rutas

```text
 docs/
 ├── api/
 │   ├── openapi.yaml
 │   ├── clab.postman_collection.json
 │   └── clab.postman_environment.json  # recomendado, sin secretos
 ├── evidencias/
 │   └── validacion-swagger.png
 └── informe/
     ├── main.tex
     ├── main.pdf
     └── secciones/
         ├── decisiones-rest.tex
         ├── decisiones-http.tex
         ├── trazabilidad.tex
         ├── aportes.tex
         └── uso-ia.tex
```

## 4. Secuencia de trabajo

| Fecha | Actividad |
|---|---|
| 1 dic. | Acordar alcance, RF, rutas y responsabilidades. |
| 2 dic. | Base OpenAPI, esquemas, seguridad y errores. |
| 3 dic. | Completar endpoints y preparar colección Postman. |
| 4 dic. | Validar contrato, comprobar ejemplos, captura y completar informe. |
| 5 dic. | Integrar al PFC, verificar el historial, entregar el PDF SGA ya elaborado y solicitar retroalimentación inmediatamente. |
| Tras revisión docente | Responder el issue indicando cambios y aplicar las correcciones antes de PE-U2. |

## 5. Criterios comunes

- Contrato OpenAPI X.X: acordar la versión compatible con Swagger Editor y consignarla en el archivo.
- Incluir métodos, rutas, parámetros y cuerpos cuando correspondan; respuestas 200, 400, 404 y 500 exigidas por la guía, 201 para creación y 401 en rutas protegidas. No agregar cuerpos de solicitud a GET; acordar el uso de 200/201 en creación y documentar su semántica. Considerar 409 para conflictos de agenda y 503 para dependencias no disponibles cuando corresponda.
- Usar recursos en plural, versionado `/api/v1/`, paginación y consulta/modificación por identificador.
- Aplicar JWT a rutas protegidas y reutilizar el mismo esquema de errores.
- Validar sin errores en Swagger Editor y guardar captura con fecha y hora.
- Los ejemplos Postman deben coincidir con OpenAPI. No publicar tokens reales.
- Informe final de 1 a 2 páginas, sin marcadores rojos pendientes.
- Cada integrante realiza commits propios en el contrato o colección. Conservar autoría al integrar (evitar squash merge). Si se trabaja en un repositorio separado, trasladar los commits al PFC preservando la autoría y acordar permisos con el equipo original.
- Solicitar retroalimentación al docente inmediatamente después de entregar; todo el equipo responde y corrige según el issue.

## 6. Fuentes internas del PFC

- [ADR-001](https://github.com/Danxxx777/clab-pfc-7a/blob/main/docs/adr/ADR-001-estilo-arquitectonico.md)
- [Diagramas C4](https://github.com/Danxxx777/clab-pfc-7a/blob/main/docs/diagramas/c4.md)
- [Historias de usuario y requisitos](https://github.com/Danxxx777/clab-pfc-7a/blob/main/docs/Byron.tex#L197)

El reparto y las fechas son una propuesta de coordinación; confirmar con el equipo antes de iniciar.
