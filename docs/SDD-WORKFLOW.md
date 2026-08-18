# Flujo de trabajo SDD

**Estado:** En revisión por GESPRO
**Propósito:** Definir artefactos, estados y puertas de calidad desde una necesidad hasta su aceptación.

## Separación de responsabilidades documentales

| Artefacto | Responde | No debe contener |
|---|---|---|
| Constitución | ¿Qué principios son obligatorios? | Detalles de una función aislada |
| Especificación | ¿Qué necesita la persona usuaria y por qué? | Diseño técnico prematuro |
| Plan | ¿Cómo se satisfará la especificación? | Trabajo no requerido |
| Tareas | ¿Qué unidades verificables se ejecutarán y en qué orden? | Nuevas decisiones de producto |
| Pruebas y evidencias | ¿Cómo demostramos cumplimiento? | Afirmaciones sin ejecución |

## Ciclo obligatorio

### 1. Constitución

Confirmar principios aplicables y excepciones. Salida: constitución ratificada o impacto documentado.

### 2. Especificar

Documentar problema, públicos, escenarios, alcance, exclusiones, reglas, criterios medibles y riesgos. Salida: `SPEC-*` en Borrador.

### 3. Aclarar

Resolver términos ambiguos, decisiones que alteren alcance, errores, estados vacíos, permisos y casos límite. Las respuestas deben integrarse en la especificación, no permanecer solo en conversaciones.

**Puerta G1 — Preparada para revisión:** no quedan preguntas que impidan evaluar el comportamiento esperado.

### 4. Checklist de requisitos

Evaluar la especificación como producto: claridad, integridad, consistencia, verificabilidad, accesibilidad, seguridad, contenido, datos y operación.

**Puerta G2 — Especificación aprobada:** checklist satisfecho, decisiones críticas resueltas, responsables y fecha registrados.

### 5. Planificar

Definir arquitectura, modelo técnico, componentes, dependencias, migraciones, controles, ambientes y estrategia de pruebas. Las decisiones técnicas deben vincularse con requisitos.

**Puerta G3 — Plan aprobado:** compatible con infraestructura, constitución y riesgos aceptados.

### 6. Descomponer en tareas

Crear tareas pequeñas, dependientes y verificables. Cada tarea debe indicar requisito fuente, salida, prueba y condición de cierre. Marcar trabajo paralelizable solo cuando no comparta dependencias o archivos conflictivos.

### 7. Analizar consistencia

Revisar constitución, especificación, plan, tareas, riesgos y trazabilidad. Buscar requisitos sin cobertura, tareas sin origen, contradicciones, duplicados y criterios no medibles.

**Puerta G4 — Lista para implementar:** análisis sin hallazgos bloqueantes y matriz de trazabilidad completa hasta tareas y pruebas previstas.

### 8. Implementar y verificar incrementalmente

Ejecutar por historias o incrementos pequeños. Actualizar pruebas y documentación con cada cambio. No introducir alcance adicional durante implementación.

### 9. Converger

Comparar el estado real con todos los artefactos. Clasificar brechas:

- **Faltante:** requisito no implementado.
- **Parcial:** comportamiento incompleto.
- **Contradictorio:** resultado contrario a requisito o constitución.
- **No solicitado:** capacidad sin fundamento en la especificación.

Las brechas originan tareas trazables o correcciones en el artefacto que corresponda. Repetir hasta no tener brechas bloqueantes.

### 10. Aceptar y operar

Recopilar evidencias, aprobación institucional, documentación, respaldo, reversión y capacitación.

**Puerta G5 — Aceptada:** Definition of Done satisfecha y aceptación registrada.

## Estados de especificación

`Borrador → En aclaración → En revisión → Aprobada → En implementación → Implementada → Verificada → Sustituida`

Una especificación puede regresar a una fase anterior cuando un cambio o análisis descubre una brecha.

## Reglas de trazabilidad

- Requisitos: prefijo propio de la especificación, por ejemplo `CON-01`.
- Criterios: `AC-{requisito}-{secuencia}`.
- Tareas: `TASK-{requisito}-{secuencia}`.
- Pruebas: `TEST-{requisito}-{secuencia}`.
- Evidencias: `EVID-{requisito}-{secuencia}`.
- Cada elemento debe enlazar su fuente y no depender solo de coincidencias textuales.

## Verificaciones automatizables previstas

- Codificación UTF-8 y patrones de mojibake.
- Enlaces rotos y archivos faltantes.
- Reglas de estilo y estándares de WordPress/PHP.
- Análisis de accesibilidad automatizable.
- Detección de secretos y dependencias vulnerables.
- Metadatos obligatorios y permisos por rol.
- Trazabilidad documental incompleta.

Las verificaciones automáticas complementan, pero no reemplazan, la evaluación humana.

## Fuente metodológica

El ciclo adopta y adapta las etapas de constitución, especificación, aclaración, checklist, plan, tareas, análisis, implementación y convergencia descritas por [GitHub Spec Kit](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md).
