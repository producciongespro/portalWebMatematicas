# Estado del proyecto — Portal Web de Matemáticas

> Documento de continuidad para retomar la planificación en otra computadora o en una conversación nueva.
>
> **Última actualización:** 28 de octubre de 2026.
>
> **Estado observado en:** rama local `main`, commit `8be8ae8`.
>
> **Etapa:** planificación y revisión de especificaciones; la implementación no está autorizada.
>
> **Responsable de mantenerlo:** quien realice cambios relevantes de alcance, especificación, planificación, arquitectura, operación o implementación.

## 1. Instrucción rápida para retomar el trabajo

Al abrir el repositorio en otra computadora o iniciar una conversación nueva, solicitar:

> Lee completamente `AGENTS.md` y `estadoProyecto.md`. Después consulta `docs/CONSTITUTION.md`, `docs/SDD-WORKFLOW.md` y la especificación relacionada con la solicitud. Verifica el estado real de Git y de la documentación antes de continuar. No asumas que la fecha, el commit, la relación con el remoto ni los pendientes de este archivo siguen vigentes. No programes, instales ni configures el portal mientras la implementación no esté autorizada.

Este archivo facilita el relevo, pero **no sustituye** las fuentes canónicas:

1. `AGENTS.md`: reglas obligatorias del repositorio.
2. `docs/CONSTITUTION.md`: principios no negociables del producto.
3. `docs/SDD-WORKFLOW.md`: etapas, estados y puertas de calidad.
4. `docs/specs/`: requisitos y decisiones funcionales vigentes.
5. `docs/MATRIZ-TRAZABILIDAD.md`: relación entre necesidades, requisitos, criterios, tareas, pruebas y evidencias.
6. `docs/REGISTRO-DECISIONES.md`, `docs/REGISTRO-RIESGOS.md` y `docs/MODELO-AMENAZAS.md`.
7. El estado real de Git y las instrucciones nuevas de la persona usuaria.

Si este resumen contradice una fuente canónica, prevalece la fuente canónica y debe corregirse este archivo.

## 2. Resumen ejecutivo

El **Portal Web de Matemáticas** será un sitio institucional para centralizar, resguardar y facilitar el acceso a insumos técnico-pedagógicos destinados al fortalecimiento de la educación matemática en primero y segundo ciclos de Costa Rica.

- **Dependencia responsable:** Departamento de Primero y Segundo Ciclos, Dirección de Desarrollo Curricular.
- **Autoridad de aprobación:** GESPRO.
- **Públicos principales:** docentes, asesorías y estudiantes.
- **Acceso:** consulta pública sin registro; autenticación únicamente para administración técnica y gestión editorial.
- **Plataforma prevista:** WordPress y MySQL/MariaDB; XAMPP se utilizará como entorno local de desarrollo.
- **Idioma y codificación:** español de Costa Rica, UTF-8 y `utf8mb4`.
- **Accesibilidad obligatoria:** WCAG 2.2 nivel AA.

El repositorio contiene actualmente documentación de planificación. No contiene una instalación de WordPress, tema hijo, plugin propio, base de datos del portal ni implementación funcional.

## 3. Estado actual del ciclo SDD

El proyecto se encuentra entre las etapas de **aclaración** y **revisión de especificaciones**.

| Artefacto o puerta | Estado observado |
|---|---|
| Constitución | En revisión por GESPRO |
| SPEC-001 a SPEC-005 | En revisión |
| SPEC-006 y SPEC-007 | En aclaración técnica |
| SPEC-008 | En revisión |
| Checklists de requisitos | Solo existe la plantilla; no se observaron checklists completados |
| Puerta G2 — Especificación aprobada | No alcanzada |
| Planes técnicos | No creados; solo existe la plantilla |
| Puerta G3 — Plan aprobado | No alcanzada |
| Tareas ejecutables | No creadas; solo existe la plantilla |
| Puerta G4 — Lista para implementar | No alcanzada |
| Implementación | No iniciada ni autorizada |
| Puerta G5 — Aceptada | No aplica todavía |

La aprobación de una especificación no autoriza por sí sola a implementar. Antes deben existir planes y tareas trazables, un análisis de consistencia sin bloqueos y autorización de G4.

## 4. Alcance y decisiones confirmadas

- Nombre oficial: **Portal Web de Matemáticas**.
- Alcance educativo inicial: primero y segundo ciclos.
- Áreas: Números, Geometría, Medidas, Relaciones y Álgebra, y Estadística y Probabilidad.
- Todo el contenido publicado será de acceso público.
- Roles autenticados iniciales:
  - Administrador General, a cargo de GESPRO.
  - Creador y Editor, a cargo del equipo de Matemáticas del Departamento de Primero y Segundo Ciclos.
- El rol Creador y Editor podrá completar el flujo editorial en la primera versión; el equipo deberá definir cuándo una segunda persona valida contenido sensible.
- Los videos se alojarán externamente, inicialmente en YouTube, y se presentarán como galería con reproducción bajo demanda mediante un modal accesible y enlace externo alternativo.
- Se propondrá una identidad visual propia para aprobación de GESPRO.
- Se priorizará funcionalidad nativa de WordPress.
- No se modificará el núcleo de WordPress ni código de terceros.
- Cualquier tema, plugin o servicio externo requerirá evaluación y justificación.

## 5. Especificaciones vigentes

| ID | Tema | Estado |
|---|---|---|
| SPEC-001 | Visión, alcance y públicos | En revisión |
| SPEC-002 | Modelo y gobernanza de contenidos | En revisión |
| SPEC-003 | Arquitectura de información y búsqueda | En revisión |
| SPEC-004 | Usuarios, roles y flujo editorial | En revisión |
| SPEC-005 | Idioma, accesibilidad y experiencia | En revisión |
| SPEC-006 | Plataforma, seguridad y datos | En aclaración técnica |
| SPEC-007 | Ambientes, despliegue y operación | En aclaración técnica |
| SPEC-008 | Calidad, pruebas y aceptación | En revisión |

El catálogo y las reglas de aprobación están en `docs/specs/README.md`. Ninguna especificación debe cambiar a **Aprobada** sin resolver sus decisiones pendientes, completar el checklist correspondiente y registrar responsables y fecha.

## 6. Contenidos inventariados

El inventario inicial define nueve familias:

| ID | Familia | Estado resumido |
|---|---|---|
| CNT-001 | Programa de estudio oficial de Matemáticas | Definición inicial completada; faltan archivo y datos reales |
| CNT-002 | Modelajes y ejemplos de planeamiento didáctico | Definición inicial; faltan muestra y volumen |
| CNT-003 | Distribuciones de habilidades por mes | Definición inicial; faltan muestra y volumen |
| CNT-004 | Carteles de alcance y secuencia | Definición inicial; faltan muestra y volumen |
| CNT-005 | Recursos para docentes | Pendiente |
| CNT-006 | Recursos para estudiantes | Pendiente |
| CNT-007 | Webinars y talleres | Pendiente |
| CNT-008 | Comunicados y documentos oficiales | Pendiente |
| CNT-009 | Enlaces de interés | Pendiente |

No deben configurarse tipos de contenido, taxonomías o campos de WordPress hasta aprobar su propósito, obligatoriedad, responsables y reglas.

## 7. Pendientes prioritarios

### 7.1 Infraestructura y operación

- Inventariar sistema operativo, Apache, PHP, MySQL/MariaDB, módulos, almacenamiento, memoria y límites del servidor institucional.
- Confirmar HTTPS, dominio o subdominio, correo y accesos.
- Confirmar si existe ambiente de preproducción.
- Definir método de despliegue, respaldos, restauración, monitoreo, alertas, soporte y ventanas de mantenimiento.

Estos puntos bloquean la aprobación del plan técnico y la puerta G3, aunque no impiden continuar la revisión de las especificaciones funcionales.

### 7.2 Contenido y arquitectura de información

- Completar CNT-005 a CNT-009.
- Conseguir muestras y estimar volumen para CNT-002 a CNT-004.
- Definir formatos autorizados, tamaños máximos, derechos de autor y licencias.
- Aprobar periodicidad de revisión, vigencia, retiro, migración y depuración.
- Definir página de inicio, filtros, alcance de búsqueda, contenidos destacados, recientes y relacionados.
- Definir paginación y volumen inicial de la galería de videos.

### 7.3 Identidad, accesibilidad y calidad

- Proponer y aprobar identidad visual, tipografías, colores y logotipos.
- Definir glosario y guía de tono.
- Asignar responsabilidad por subtítulos, transcripciones y documentos accesibles.
- Definir navegadores, dispositivos y tecnologías de asistencia de la matriz de pruebas.
- Definir umbrales de rendimiento, disponibilidad y volumen.
- Definir severidades, herramientas de prueba y evidencias requeridas.

### 7.4 Seguridad, privacidad y gobernanza

- Definir autenticación reforzada, contraseñas, correo y recuperación de acceso.
- Definir privacidad, cookies y analítica, si corresponden.
- Asignar responsables nominales de producto, contenido, soporte y riesgos.
- Definir conservación de registros editoriales y revisión de contenido sensible.
- Completar el modelo de amenazas cuando se conozcan arquitectura e infraestructura.

## 8. Trazabilidad, riesgos y decisiones

- La matriz registra seis necesidades institucionales y las relaciona con grupos de requisitos.
- Los criterios, tareas, pruebas y evidencias todavía aparecen como pendientes.
- No se debe aprobar implementación con requisitos sin criterio verificable ni tareas sin fuente.
- Existen diez riesgos abiertos; sus responsables todavía figuran como «Por definir».
- Los riesgos más altos incluyen información desactualizada, barreras de accesibilidad, dependencias no mantenidas, arquitectura no alineada con las personas usuarias, diferencias entre XAMPP y producción y falta de responsables operativos.
- El modelo inicial registra amenazas sobre cuentas, privilegios, solicitudes falsificadas, inyección, cadena de suministro, secretos, respaldos, integridad, disponibilidad, enlaces externos y datos personales.

Toda decisión nueva de alcance, arquitectura, seguridad, permisos, datos o infraestructura debe registrarse en los artefactos correspondientes y seguir `docs/CONTROL-CAMBIOS.md`.

## 9. Próximo paso recomendado

El siguiente trabajo debe continuar en planificación, no en programación:

1. Obtener el levantamiento técnico del servidor institucional.
2. Completar el inventario representativo de contenidos y aportar muestras reales.
3. Resolver responsables y políticas institucionales pendientes.
4. Integrar las respuestas en las especificaciones correspondientes.
5. Crear y completar los checklists de requisitos.
6. Someter Constitución y especificaciones a aprobación de GESPRO para alcanzar G2.
7. Solo después, elaborar planes técnicos trazables y buscar aprobación de G3.
8. Descomponer los planes aprobados en tareas y pruebas previstas para alcanzar G4.

## 10. Estado de Git observado

Fotografía local del 28 de octubre de 2026:

- Repositorio remoto: `origin` → `https://github.com/producciongespro/portalWebMatematicas.git`.
- Rama activa: `main`.
- Upstream: `origin/main`.
- Commit de referencia: `8be8ae8` — `18-08-2026: Define la planificación SDD y las reglas operativas del portal`.
- Comparación con la referencia remota local: `0` commits adelante y `0` atrás.
- El árbol de trabajo estaba limpio antes de crear este archivo.
- No se ejecutó `git fetch`; por ello no se confirmó el estado actual de GitHub.
- La creación de `estadoProyecto.md` queda como cambio local sin confirmar.

Antes de sincronizar, cumplir la sección 11 de `AGENTS.md`: revisar estado, rama, remotos y upstream; ejecutar `fetch`; comparar divergencia; y no elegir automáticamente merge, rebase, reset o force push. No crear commits ni publicar cambios sin solicitud o autorización de la persona usuaria.

## 11. Reglas críticas para futuras sesiones

- Leer `AGENTS.md` completo antes de actuar.
- Aplicar Specification-Driven Development y mantener separados especificación, plan y tareas.
- No instalar, configurar ni programar el portal durante la etapa actual salvo autorización expresa y cumplimiento de las puertas SDD.
- No convertir observaciones, supuestos o recomendaciones en requisitos aprobados.
- Mantener español de Costa Rica, ortografía correcta y UTF-8/`utf8mb4`.
- Buscar evidencia de mojibake antes de cerrar cambios editoriales o de datos.
- Cumplir WCAG 2.2 AA y preservar la prioridad de las especificaciones y la identidad aprobada.
- No modificar WordPress ni archivos de terceros cuando exista implementación.
- No incluir credenciales, secretos, respaldos, volcados de producción ni datos personales en Git.
- Preservar cambios locales ajenos y revisar `git status` antes y después de trabajar.
- No crear commits ni sincronizar con GitHub salvo solicitud o autorización.
- Si se solicita un commit, usar exactamente `DD-MM-YYYY: descripción amplia y clara` y ejecutar todas las comprobaciones exigidas por `AGENTS.md`.

## 12. Cómo mantener actualizado este archivo

Actualizar `estadoProyecto.md` cuando ocurra alguno de estos eventos:

- Cambie el estado o la aprobación de la Constitución o una especificación.
- Se resuelva una decisión pendiente o se apruebe un cambio de alcance.
- Se complete un checklist, plan, conjunto de tareas o puerta SDD.
- Se obtenga información de infraestructura, contenidos, identidad, seguridad u operación.
- Comience la implementación o cambie la arquitectura técnica.
- Se ejecute una validación relevante o aparezca un bloqueo nuevo.
- Cambien la rama principal, el procedimiento de despliegue o el flujo de sincronización.

Cada actualización debe:

1. Cambiar la fecha y el commit de referencia.
2. Confirmar el estado real de Git; no copiar cifras antiguas.
3. Separar hechos confirmados, pendientes, supuestos y aspectos no verificados.
4. Actualizar primero las fuentes canónicas cuando cambien requisitos o decisiones.
5. Evitar duplicar detalles extensos que ya estén mantenidos en las especificaciones.
6. No incluir secretos ni datos personales.
7. Registrar las validaciones ejecutadas y las que quedaron pendientes.

## 13. Plantilla breve de relevo

Antes de cerrar una etapa importante, agregar o actualizar el último relevo:

```text
Fecha:
Rama y commit:
Etapa o puerta SDD:
Objetivo de la iteración:
Cambios terminados:
Fuentes canónicas modificadas:
Validaciones ejecutadas y resultado:
Validaciones no ejecutadas:
Problemas o riesgos conocidos:
Siguiente paso recomendado:
Decisiones pendientes de la institución o persona usuaria:
```

### Último relevo registrado

- **Fecha:** 28 de octubre de 2026.
- **Rama y commit de referencia:** `main`, `8be8ae8`.
- **Etapa:** planificación; especificaciones en aclaración o revisión, sin aprobación para implementar.
- **Objetivo:** crear un documento de continuidad que permita retomar el proyecto desde otra computadora o conversación sin depender del historial del chat.
- **Cambio terminado:** se creó `estadoProyecto.md` a partir de la documentación canónica y del patrón utilizado en otros proyectos de trabajo.
- **Fuentes canónicas modificadas:** ninguna; este archivo resume el estado existente.
- **Validaciones ejecutadas:** revisión de la estructura documental, estados de las ocho especificaciones, inventario de contenidos, trazabilidad, decisiones, riesgos, modelo de amenazas, rama, upstream, commit y comparación con la referencia remota local.
- **Validaciones no ejecutadas:** `git fetch`, revisión institucional, checklists SDD, pruebas de implementación y revisión visual; todavía no existe una aplicación que ejecutar.
- **Problema conocido:** faltan información de infraestructura, muestras de contenido, responsables nominales y varias políticas necesarias para aprobar especificaciones y elaborar el plan técnico.
- **Siguiente paso recomendado:** realizar el levantamiento técnico del servidor y completar el inventario representativo de contenidos mientras se resuelven las decisiones funcionales pendientes.

## 14. Prompt para retomar con Codex

```text
Continúa el proyecto Portal Web de Matemáticas.

Lee completamente AGENTS.md y estadoProyecto.md. Después revisa docs/CONSTITUTION.md, docs/SDD-WORKFLOW.md y la especificación relacionada con la solicitud actual. Verifica el estado real de Git y no asumas que la fotografía registrada sigue vigente.

El proyecto está en planificación SDD. No instales, configures ni programes el portal salvo autorización expresa y cumplimiento de las puertas definidas. Mantén separadas especificación, plan y tareas; registra las decisiones en las fuentes canónicas; preserva los cambios ajenos; y no crees commits ni sincronices con GitHub sin solicitud o autorización.
```
