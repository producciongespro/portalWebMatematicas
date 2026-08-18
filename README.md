# Portal Web de Matemáticas

Portal institucional para centralizar, resguardar y facilitar el acceso a insumos técnico-pedagógicos destinados al fortalecimiento de la educación matemática en primero y segundo ciclos de Costa Rica.

**Dependencia responsable:** Departamento de Primero y Segundo Ciclos, Dirección de Desarrollo Curricular.
**Autoridad de aprobación:** GESPRO.
**Etapa:** Planeación y revisión de especificaciones; la implementación aún no está autorizada.

## Alcance confirmado

- Consulta pública sin registro.
- Inicio de sesión únicamente para administración y gestión de contenido.
- Áreas: Números, Geometría, Medidas, Relaciones y Álgebra, y Estadística y Probabilidad.
- Roles autenticados: Administrador General (GESPRO) y Creador y Editor (equipo de Matemáticas del Departamento de Primero y Segundo Ciclos).
- Videos alojados externamente, inicialmente en YouTube, presentados como galería y reproducidos bajo demanda mediante un modal accesible.
- Español de Costa Rica, UTF-8/`utf8mb4` y cumplimiento obligatorio de WCAG 2.2 nivel AA.
- WordPress y MySQL como plataforma objetivo; XAMPP como entorno local de desarrollo.

## Documentación de planificación

- [Reglas de trabajo del repositorio](AGENTS.md)
- [Marco inicial del proyecto](docs/MARCO_INICIAL_PROYECTO.md)
- [Constitución del proyecto](docs/CONSTITUTION.md)
- [Flujo de trabajo SDD y puertas de calidad](docs/SDD-WORKFLOW.md)
- [Catálogo y estado de las especificaciones](docs/specs/README.md)
- [Matriz de trazabilidad](docs/MATRIZ-TRAZABILIDAD.md)
- [Inventario inicial de contenidos](docs/INVENTARIO-CONTENIDOS.md)
- [Registro de decisiones](docs/REGISTRO-DECISIONES.md)
- [Registro de riesgos](docs/REGISTRO-RIESGOS.md)
- [Modelo inicial de amenazas](docs/MODELO-AMENAZAS.md)
- [Control de cambios](docs/CONTROL-CAMBIOS.md)
- [Plantillas SDD](docs/templates/README.md)

## Estado de las especificaciones

| Especificaciones | Estado | Condición siguiente |
|---|---|---|
| SPEC-001 a SPEC-005 y SPEC-008 | En revisión por GESPRO | Resolver decisiones restantes, completar checklist y obtener aprobación formal. |
| SPEC-006 y SPEC-007 | En aclaración técnica | Completar el levantamiento del servidor institucional antes del plan técnico. |

La aprobación de una especificación no autoriza por sí sola la implementación. Antes deben existir planes y tareas trazables, análisis de consistencia sin bloqueos y autorización de la puerta G4 definida en el flujo SDD.

## Criterios rectores

- Desarrollo guiado por especificaciones, con separación entre qué/por qué, cómo y tareas ejecutables.
- Commits pequeños y coherentes cuando se autorice versionar los cambios, con encabezado obligatorio `DD-MM-YYYY: descripción amplia y clara`.
- Sincronización con GitHub solo por solicitud explícita y después de revisar estado, rama, remotos, upstream, `fetch` y divergencia.
- Seguridad desde el diseño, mínimo privilegio y trazabilidad editorial.
- Revisión automática y manual de accesibilidad.
- Uso conjunto de las guías pasivas `taste-ui-institucional` e `impeccable`, subordinadas a WCAG 2.2 AA, las especificaciones y la aprobación de GESPRO.
- No modificar el núcleo de WordPress ni incorporar dependencias sin evaluación y aprobación.

## Pendiente prioritario

- Inventario del servidor: sistema operativo, Apache, PHP, MySQL/MariaDB, módulos, capacidad, límites, HTTPS, dominio, correo y accesos.
- Completar el inventario representativo de las familias CNT-002 a CNT-009 y estimar el volumen de migración.
- Metadatos definitivos por familia, formatos y tamaños de archivo.
- Identidad visual propuesta y aprobada por GESPRO.
- Política de privacidad, cookies, autenticación, respaldos, monitoreo y soporte.
- Navegadores, dispositivos, tecnologías de asistencia y umbrales de rendimiento para las pruebas.
