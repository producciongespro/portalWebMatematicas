# Registro de decisiones

**Estado:** Activo desde la planeación

Este registro conserva decisiones que afectan producto, arquitectura, contenido, seguridad, operación o gobernanza. Una decisión no reemplaza una especificación: debe enlazar y actualizar los artefactos afectados.

## Estados

- Propuesta.
- Aprobada.
- Rechazada.
- Sustituida.

## Decisiones iniciales

### DEC-001: Usar WordPress como gestor de contenidos

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Contexto:** Se necesita que personal no técnico pueda administrar contenido mediante roles.
**Decisión:** Utilizar WordPress como gestor de contenidos del portal.
**Consecuencias:** Se requiere gobernanza de temas y plugins, actualización continua, permisos específicos, capacitación y compatibilidad con el servidor institucional.
**Artefactos afectados:** SPEC-001, SPEC-004, SPEC-006, SPEC-007.

### DEC-002: Adoptar SDD como metodología del proyecto

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Contexto:** El proyecto requiere claridad institucional antes de implementar.
**Decisión:** Utilizar constitución, especificaciones, aclaración, checklist, planes, tareas, análisis de consistencia y convergencia.
**Consecuencias:** Ninguna capacidad inicia implementación sin especificación aprobada y trazabilidad suficiente.
**Artefactos afectados:** Todos.

### DEC-003: Utilizar XAMPP para desarrollo local

**Estado:** Definida para desarrollo local, pendiente de compatibilidad con producción
**Fecha:** 2026-08-18
**Contexto:** Se requiere un entorno integrado para configuración y pruebas iniciales.
**Decisión:** Utilizar XAMPP localmente para Apache, PHP y MySQL/MariaDB.
**Consecuencias:** Deben compararse sus versiones y configuración con producción; XAMPP no define por sí mismo la arquitectura productiva.
**Artefactos afectados:** SPEC-006, SPEC-007.

### DEC-004: Usar español como idioma principal y Unicode integral

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Decisión:** Usar español de Costa Rica para interfaz y contenidos, y UTF-8/`utf8mb4` en toda la cadena técnica.
**Consecuencias:** Se requieren revisión editorial y pruebas antimojibake en datos, archivos, migraciones y respaldos.
**Artefactos afectados:** SPEC-002, SPEC-005, SPEC-006, SPEC-008.

### DEC-005: Limitar la primera versión a primero y segundo ciclos

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Decisión:** Clasificar y publicar en la primera versión recursos dirigidos a primero y segundo ciclos. Otros niveles requieren control de cambios.
**Artefactos afectados:** SPEC-001, SPEC-002, SPEC-003.

### DEC-006: Ofrecer consulta pública sin cuentas de visitantes

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Decisión:** Todo contenido publicado será de acceso público. Solo iniciarán sesión los roles responsables de administración y contenido.
**Artefactos afectados:** SPEC-001, SPEC-004, SPEC-006.

### DEC-007: Utilizar dos roles autenticados

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Decisión:** Utilizar Administrador General (GESPRO) y Creador y Editor (equipo de Matemáticas del Departamento de Primero y Segundo Ciclos). El segundo podrá completar el flujo editorial.
**Consecuencias:** La plataforma conservará historial, pero no exigirá separación técnica entre revisión y publicación en la primera versión.
**Artefactos afectados:** SPEC-004, SPEC-006, SPEC-008.

### DEC-008: Integrar videos alojados externamente

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Decisión:** Alojar videos externamente, inicialmente en YouTube; mostrarlos en una galería y reproducirlos bajo demanda mediante modal accesible, con enlace externo alternativo.
**Consecuencias:** Deben especificarse privacidad, cookies, subtítulos, transcripciones, gestión de foco y comportamiento cuando el servicio no esté disponible.
**Artefactos afectados:** SPEC-002, SPEC-003, SPEC-005, SPEC-006, SPEC-008.

### DEC-009: Adoptar WCAG 2.2 nivel AA

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Decisión:** Tratar WCAG 2.2 AA como requisito obligatorio para páginas completas, componentes, medios y contenido editorial.
**Artefactos afectados:** Constitución, SPEC-005, SPEC-008.

### DEC-010: Elaborar una propuesta visual institucional

**Estado:** Definida, pendiente de propuesta y aprobación de GESPRO
**Fecha:** 2026-08-18
**Decisión:** Crear una dirección visual propia del portal porque no se dispone todavía de identidad específica, preservando cualquier activo institucional que sea suministrado.
**Artefactos afectados:** SPEC-005 y futuro plan de diseño.

### DEC-011: Asignar aprobación formal a GESPRO

**Estado:** Definida
**Fecha:** 2026-08-18
**Decisión:** GESPRO será la autoridad encargada de aprobar formalmente las especificaciones y la aceptación final del portal.
**Artefactos afectados:** Todos.

### DEC-012: Adoptar `impeccable` como guía pasiva de calidad de interfaz

**Estado:** Definida, en revisión por GESPRO
**Fecha:** 2026-08-18
**Contexto:** La propuesta visual necesita criterios sistemáticos de jerarquía, tipografía, color, espaciado, responsive, movimiento, accesibilidad y consistencia.
**Decisión:** Utilizar `impeccable` junto con `taste-ui-institucional` durante planificación, diseño, auditoría y refinamiento de la interfaz.
**Consecuencias:** Las recomendaciones deben trazarse a requisitos y respetar WCAG 2.2 AA, la identidad aprobada y el alcance SDD. La guía no autoriza instalaciones, dependencias, telemetría, servicios ni cambios externos.
**Artefactos afectados:** AGENTS.md, Constitución, SPEC-005, SPEC-008 y futuro plan visual.

## Plantilla de decisión

### DEC-XXX: [Título]

**Estado:** Propuesta
**Fecha:** AAAA-MM-DD
**Responsable:** [Por definir]
**Contexto:** [Problema y restricciones.]
**Opciones consideradas:** [Alternativas y razones.]
**Decisión:** [Elección.]
**Consecuencias:** [Beneficios, costos, riesgos y reversibilidad.]
**Artefactos afectados:** [Specs, planes, tareas y operación.]
**Sustituye o es sustituida por:** [Si aplica.]
