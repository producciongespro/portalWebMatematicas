# SPEC-008: Calidad, pruebas y aceptación

**Estado:** En revisión
**Autoridad de aprobación:** GESPRO

## Objetivo

Definir evidencias comunes para aceptar capacidades y declarar el portal listo para publicación.

## Estrategia de pruebas

- Revisión de requisitos y trazabilidad con especificaciones.
- Pruebas funcionales por escenario.
- Pruebas de permisos con cada rol.
- Revisión editorial y de contenido.
- Pruebas de búsqueda, filtros, enlaces y descargas.
- Pruebas manuales y automáticas de accesibilidad.
- Pruebas responsive y de compatibilidad.
- Pruebas de seguridad proporcionadas al riesgo.
- Pruebas de rendimiento con condiciones y umbrales acordados.
- Pruebas de UTF-8, importación, exportación, respaldo y restauración.
- Pruebas de despliegue y reversión.
- Auditoría visual razonada con `taste-ui-institucional` e `impeccable`, vinculando cada hallazgo con requisitos y evidencias.

## Reglas

- **QA-01:** Cada criterio de aceptación debe vincularse con una evidencia o resultado de prueba.
- **QA-02:** Los datos de prueba deben incluir caracteres españoles, textos largos, campos vacíos, archivos inválidos y permisos insuficientes.
- **QA-03:** No se puede aceptar una función basándose únicamente en su apariencia.
- **QA-04:** Los defectos deben registrar severidad, impacto, pasos de reproducción y decisión de tratamiento.
- **QA-05:** No se publicará con defectos críticos o altos abiertos; cualquier excepción menor requiere aceptación explícita.
- **QA-06:** La persona que aprueba debe representar la responsabilidad institucional correspondiente, no solo al equipo técnico.
- **QA-07:** Las pruebas y revisiones ejecutadas deben documentarse; no se afirmará que una prueba pasó si no se realizó.

## Definition of Done general

Una capacidad está terminada cuando:

- Su especificación está aprobada y sus criterios están satisfechos.
- La implementación y configuración fueron revisadas.
- Las pruebas aplicables pasaron y cuentan con evidencia.
- La interfaz y contenido están en español correcto y no muestran mojibake.
- Los roles autorizados e impedidos fueron comprobados.
- No existen barreras críticas de accesibilidad ni defectos críticos o altos abiertos.
- La documentación técnica, editorial y operativa está actualizada.
- Existe forma segura de desplegar y revertir el cambio.
- La persona responsable institucional otorgó aceptación.

## Criterios de aceptación del portal

- Los públicos principales completan las tareas acordadas con contenido representativo.
- La información oficial puede localizarse y distinguirse de recursos externos.
- El equipo editorial puede crear, revisar, publicar, actualizar y retirar contenido con permisos correctos.
- El portal cumple el estándar de accesibilidad y los objetivos de rendimiento finalmente aprobados.
- El portal demuestra conformidad con WCAG 2.2 nivel AA mediante evaluación automática y manual.
- La galería y el modal de YouTube cumplen navegación por teclado, gestión de foco, alternativa externa, carga bajo demanda y requisitos de privacidad aprobados.
- Las superficies representativas superan la auditoría institucional y visual acordada sin problemas críticos de jerarquía, legibilidad, consistencia, responsive o interacción.
- Respaldo, restauración, despliegue y reversión fueron demostrados.
- Se completaron capacitación, entrega documental y asignación de responsables.

## Decisiones pendientes

- Herramientas de prueba y evidencia requerida.
- Navegadores, dispositivos y tecnologías de asistencia objetivo.
- Umbrales de rendimiento, disponibilidad y volumen.
- Clasificación formal de severidades y autoridad para aceptar excepciones.

GESPRO será la autoridad de aceptación formal. Las unidades responsables de contenido y técnica aportarán las evidencias dentro de su competencia.

## Definition of Done de la especificación

La estrategia, matriz de trazabilidad, ambientes, datos de prueba, responsables y umbrales han sido aprobados y permiten decidir objetivamente si el portal puede publicarse.
