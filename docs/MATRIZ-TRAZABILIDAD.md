# Matriz de trazabilidad

**Estado:** En construcción durante revisión
**Propósito:** Mantener una cadena verificable desde las necesidades institucionales hasta las evidencias de aceptación.

## Convenciones

- `NEC-###`: necesidad.
- Requisitos: identificador definido en cada especificación, por ejemplo `VIS-01`.
- `AC-{requisito}-{##}`: criterio de aceptación.
- `TASK-{requisito}-{##}`: tarea.
- `TEST-{requisito}-{##}`: prueba.
- `EVID-{requisito}-{##}`: evidencia.
- `DEC-###`: decisión.
- `RISK-###`: riesgo.

## Necesidades iniciales

| ID | Necesidad | Público | Especificaciones |
|---|---|---|---|
| NEC-001 | Acceder a información oficial centralizada | Docentes, asesorías, estudiantes | SPEC-001, SPEC-002, SPEC-003 |
| NEC-002 | Encontrar recursos pertinentes con facilidad | Docentes, estudiantes | SPEC-002, SPEC-003, SPEC-005 |
| NEC-003 | Mantener contenido sin intervención técnica habitual | Equipo editorial | SPEC-002, SPEC-004, SPEC-006 |
| NEC-004 | Proteger integridad y carácter oficial | Institución | SPEC-002, SPEC-004, SPEC-006 |
| NEC-005 | Ofrecer acceso inclusivo en diferentes dispositivos | Todos los públicos | SPEC-005, SPEC-008 |
| NEC-006 | Operar y recuperar el portal de forma segura | Equipo técnico e institución | SPEC-006, SPEC-007, SPEC-008 |

## Cobertura inicial de requisitos

Esta tabla debe ampliarse cuando cada especificación se refine. Los criterios, tareas, pruebas y evidencias todavía no creados se marcan como pendientes; no deben inventarse antes de aprobar el requisito.

| Necesidad | Requisito | Criterio | Tarea | Prueba | Evidencia | Riesgo/decisión | Estado |
|---|---|---|---|---|---|---|---|
| NEC-001 | VIS-01 a VIS-08 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-001, DEC-005, DEC-006 | En revisión |
| NEC-004 | CON-01 a CON-61 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-005, DEC-008, DEC-009, RISK-001, RISK-002, RISK-006, RISK-011 | En revisión |
| NEC-002 | IA-01 a IA-12 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-008, RISK-005 | En revisión |
| NEC-003 | ROL-01 a ROL-09 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-007, RISK-004 | En revisión |
| NEC-005 | UX-01 a UX-24 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-004, DEC-009, DEC-010, DEC-012, RISK-006, RISK-007 | En revisión |
| NEC-006 | TEC-01 a TEC-07 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-003, DEC-008, RISK-003, RISK-008 | En aclaración técnica |
| NEC-006 | SEG-01 a SEG-08 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-006, DEC-008, RISK-004, RISK-008 | En aclaración técnica |
| NEC-006 | OPS-01 a OPS-10 | Pendiente | Pendiente | Pendiente | Pendiente | RISK-009 | En aclaración técnica |
| NEC-001 a NEC-006 | QA-01 a QA-07 | Pendiente | Pendiente | Pendiente | Pendiente | DEC-002, DEC-009, DEC-011 | En revisión |

## Reglas de mantenimiento

- Actualizar la matriz al aprobar una especificación, plan o conjunto de tareas.
- No aprobar implementación si existen requisitos sin criterio o tareas sin fuente.
- No aceptar una capacidad si carece de prueba y evidencia.
- Enlazar archivos o reportes concretos; no usar «verificado» como sustituto de evidencia.
- Registrar trabajo no solicitado como hallazgo de convergencia y decidir si se elimina o se incorpora mediante control de cambios.

## Auditorías mínimas

- **Antes del plan:** todo requisito tiene criterio verificable.
- **Antes de implementar:** todo requisito tiene diseño, tarea y prueba prevista.
- **Antes de aceptar:** todo criterio tiene resultado y evidencia.
- **Después de un cambio:** no quedan enlaces obsoletos ni contradicciones.
