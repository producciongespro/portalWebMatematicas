# Especificaciones del Portal Web de Matemáticas

Este directorio contiene la base documental SDD del proyecto. Las especificaciones funcionales están **En revisión** por GESPRO; las condicionadas por información del servidor permanecen **En aclaración técnica**. Ninguno de estos estados autoriza implementación.

## Documentos rectores

- [Constitución del proyecto](../CONSTITUTION.md)
- [Flujo de trabajo SDD](../SDD-WORKFLOW.md)
- [Matriz de trazabilidad](../MATRIZ-TRAZABILIDAD.md)
- [Inventario inicial de contenidos](../INVENTARIO-CONTENIDOS.md)
- [Registro de decisiones](../REGISTRO-DECISIONES.md)
- [Registro de riesgos](../REGISTRO-RIESGOS.md)
- [Modelo de amenazas](../MODELO-AMENAZAS.md)
- [Control de cambios](../CONTROL-CAMBIOS.md)
- [Plantillas documentales](../templates/README.md)

## Estados

- **Borrador:** en elaboración; no autoriza implementación.
- **En aclaración técnica:** requiere información externa concreta antes de revisión final.
- **En revisión:** disponible para validación institucional.
- **Aprobada:** constituye una base autorizada para implementar.
- **Sustituida:** reemplazada por una versión o decisión posterior.

## Catálogo inicial

| ID | Especificación | Propósito | Estado |
|---|---|---|---|
| SPEC-001 | [Visión, alcance y públicos](SPEC-001-VISION-ALCANCE.md) | Define el problema, objetivos, audiencias, alcance y exclusiones. | En revisión |
| SPEC-002 | [Modelo y gobernanza de contenidos](SPEC-002-CONTENIDOS.md) | Define familias, metadatos, calidad, vigencia y procedencia. | En revisión |
| SPEC-003 | [Arquitectura de información y búsqueda](SPEC-003-ARQUITECTURA-INFORMACION.md) | Define navegación, clasificación, búsqueda y descubrimiento. | En revisión |
| SPEC-004 | [Usuarios, roles y flujo editorial](SPEC-004-ROLES-FLUJO-EDITORIAL.md) | Define permisos, responsabilidades y estados de publicación. | En revisión |
| SPEC-005 | [Idioma, accesibilidad y experiencia](SPEC-005-IDIOMA-ACCESIBILIDAD-UX.md) | Define español, ortografía, UTF-8, accesibilidad y responsive. | En revisión |
| SPEC-006 | [Plataforma, seguridad y datos](SPEC-006-PLATAFORMA-SEGURIDAD.md) | Define WordPress, XAMPP, MySQL, extensiones, seguridad y privacidad. | En aclaración técnica |
| SPEC-007 | [Ambientes, despliegue y operación](SPEC-007-DESPLIEGUE-OPERACION.md) | Define ambientes, respaldos, despliegue, monitoreo y mantenimiento. | En aclaración técnica |
| SPEC-008 | [Calidad, pruebas y aceptación](SPEC-008-CALIDAD-ACEPTACION.md) | Define estrategia de pruebas y Definition of Done. | En revisión |

## Plantilla mínima para nuevas especificaciones

Toda nueva especificación debe incluir:

1. Identificador, estado, responsables y fecha de revisión.
2. Contexto y objetivo.
3. Alcance y exclusiones.
4. Personas usuarias y escenarios.
5. Requisitos y reglas numerados.
6. Casos excepcionales y riesgos.
7. Dependencias y decisiones pendientes.
8. Criterios de aceptación verificables.
9. Definition of Done.

## Regla de aprobación

Una especificación no cambia a **Aprobada** hasta que sus responsables institucionales hayan validado las decisiones pendientes y sus criterios sean suficientemente concretos para diseñar pruebas. El cambio de estado debe registrar fecha y responsables.

Antes de aprobarla deben completarse la aclaración y el checklist de requisitos descritos en el flujo SDD. Antes de implementar deben existir plan, tareas y análisis de consistencia aprobados.
