# Registro de riesgos

**Estado:** En revisión continua
**Escala propuesta:** Probabilidad e impacto de 1 (bajo) a 5 (muy alto). Exposición = probabilidad × impacto.

## Criterio de tratamiento

- 15–25: crítico; requiere tratamiento y responsable antes de aprobar el plan.
- 8–14: alto; requiere mitigación y seguimiento explícito.
- 4–7: medio; controlar y revisar.
- 1–3: bajo; aceptar o vigilar.

La institución debe ratificar escala, tolerancia y autoridad para aceptar riesgos.

## Riesgos iniciales

| ID | Riesgo | P | I | Exposición | Tratamiento propuesto | Responsable | Estado |
|---|---|---:|---:|---:|---|---|---|
| RISK-001 | Publicación de información desactualizada o contradictoria | 4 | 5 | 20 | Responsable, vigencia, revisión periódica y fuente canónica | Por definir | Abierto |
| RISK-002 | Uso de recursos sin licencia o procedencia suficiente | 3 | 5 | 15 | Política de derechos, campos obligatorios y aprobación editorial | Por definir | Abierto |
| RISK-003 | Dependencia excesiva de plugins o tema no mantenido | 4 | 4 | 16 | Evaluación, inventario, mínimos componentes y alternativa de salida | Por definir | Abierto |
| RISK-004 | Permisos excesivos o cuentas comprometidas | 3 | 5 | 15 | Mínimo privilegio, cuentas individuales, revisión de acceso y autenticación reforzada | Por definir | Abierto |
| RISK-005 | Arquitectura de información no alineada con docentes y estudiantes | 4 | 4 | 16 | Pruebas con tareas y contenidos reales antes de implementar | Por definir | Abierto |
| RISK-006 | Barreras de accesibilidad en interfaz o documentos | 4 | 5 | 20 | WCAG 2.2 AA, revisión manual, capacitación editorial y evidencias | Por definir | Abierto |
| RISK-007 | Mojibake o pérdida de caracteres durante migraciones | 3 | 4 | 12 | UTF-8/`utf8mb4`, datos patrón y pruebas de ida y vuelta | Por definir | Abierto |
| RISK-008 | Diferencias entre XAMPP y el servidor institucional | 4 | 4 | 16 | Inventario de versiones, preproducción y matriz de compatibilidad | Por definir | Abierto |
| RISK-009 | Respaldo no restaurable o reversión fallida | 3 | 5 | 15 | Pruebas periódicas de restauración y simulación de reversión | Por definir | Abierto |
| RISK-010 | Falta de responsables después de la entrega | 4 | 4 | 16 | Modelo operativo, capacitación, calendario y acuerdos de soporte | Por definir | Abierto |
| RISK-011 | Exposición de datos o registro inadecuado de estudiantes menores de edad en servicios externos | 3 | 5 | Evaluación previa, advertencias, minimización, consentimiento aplicable, revisión periódica y alternativa sin cuenta | Por definir | Abierto |

## Plantilla

| Campo | Valor |
|---|---|
| ID | RISK-XXX |
| Descripción y causa | |
| Consecuencia | |
| Probabilidad / impacto | |
| Indicadores tempranos | |
| Prevención | |
| Contingencia | |
| Responsable | |
| Fecha de revisión | |
| Riesgo residual | |
| Estado | Abierto/Tratado/Aceptado/Cerrado |

## Reglas

- Revisar riesgos en cada puerta de calidad y antes de producción.
- No aceptar riesgos críticos sin autoridad institucional identificada.
- Vincular mitigaciones con requisitos, tareas y pruebas.
- Registrar riesgos emergentes de incidentes, dependencias y cambios.
