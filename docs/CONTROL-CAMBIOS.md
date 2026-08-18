# Control de cambios

**Estado:** Activo desde la planeación
**Propósito:** Evitar cambios implícitos, deriva entre artefactos y trabajo fuera de alcance.

## Cambios que requieren solicitud formal

- Alcance, exclusiones o públicos.
- Requisitos o criterios aprobados.
- Roles, permisos o flujo editorial.
- Modelo de contenido, taxonomías o migraciones.
- Arquitectura, dependencias, infraestructura o integraciones.
- Seguridad, privacidad, accesibilidad o retención de datos.
- Fechas, prioridades o condiciones de aceptación.

Las correcciones ortográficas sin cambio de significado pueden registrarse en el historial del documento sin solicitud independiente.

## Flujo

`Propuesta → Análisis de impacto → Decisión → Actualización de artefactos → Reanálisis → Comunicación → Cierre`

## Solicitud de cambio

| Campo | Contenido |
|---|---|
| ID | CHG-XXX |
| Fecha y solicitante | |
| Descripción | |
| Justificación | |
| Urgencia | |
| Especificaciones afectadas | |
| Impacto en usuarios y contenido | |
| Impacto técnico y de datos | |
| Impacto en accesibilidad, seguridad y privacidad | |
| Impacto en cronograma y operación | |
| Riesgos y compatibilidad | |
| Migración y reversión | |
| Alternativas | |
| Decisión y autoridad | |
| Fecha de entrada en vigor | |

## Reglas de decisión

- Ningún cambio aprobado se implementa antes de actualizar su especificación fuente.
- Una decisión debe indicar qué artefactos se regeneran o revisan.
- Después de modificar una spec aprobada se repiten checklist, trazabilidad y análisis de consistencia afectados.
- Si el cambio altera datos existentes, debe incluir migración, validación y reversión.
- Si introduce una excepción constitucional, debe seguir la gobernanza de la constitución.
- Cambios urgentes por seguridad pueden usar un flujo abreviado, pero deben documentarse retrospectivamente y analizar causas.

## Registro

| ID | Resumen | Estado | Decisión | Artefactos | Responsable | Fecha |
|---|---|---|---|---|---|---|
| | | Propuesta/Aprobada/Rechazada/Cerrada | | | | |

## Cierre

Un cambio se cierra cuando los artefactos están sincronizados, las pruebas y evidencias fueron actualizadas, la matriz no contiene enlaces rotos y las personas afectadas fueron informadas.
