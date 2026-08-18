# SPEC-004: Usuarios, roles y flujo editorial

**Estado:** En revisión
**Autoridad de aprobación:** GESPRO

## Objetivo

Definir responsabilidades, capacidades y controles para administrar el portal sin conceder privilegios innecesarios.

## Roles confirmados para la primera versión

- **Administrador General (GESPRO):** configura el portal; gestiona cuentas, roles, seguridad, mantenimiento, respaldos, soporte e infraestructura.
- **Creador y Editor (equipo de Matemáticas del Departamento de Primero y Segundo Ciclos):** crea, edita, revisa, aprueba, publica, actualiza, archiva y retira contenido.
- **Consulta pública:** representa acceso sin cuenta y no constituye un rol autenticado de WordPress.

## Flujo propuesto

`Borrador → En revisión → Requiere cambios o Aprobado → Publicado → Archivado o Retirado`

## Reglas

- **ROL-01:** Cada cuenta debe pertenecer a una persona identificable; no se permiten cuentas editoriales compartidas.
- **ROL-02:** Cada rol recibe solo las capacidades necesarias para su función.
- **ROL-03:** El rol Creador y Editor puede completar todo el flujo editorial, incluida la publicación.
- **ROL-04:** La aprobación y publicación deben conservar responsable, fecha e historial de revisión aunque una misma persona realice ambas acciones.
- **ROL-05:** Solo la administración técnica gestiona componentes, configuración sensible e infraestructura.
- **ROL-06:** GESPRO administra el equipo editorial; las credenciales del servidor deben limitarse a quienes realmente las necesiten.
- **ROL-07:** La baja o cambio de funciones de una persona debe activar revisión inmediata de su acceso.
- **ROL-08:** Las acciones de publicación, retiro y cambio de permisos deben ser trazables.
- **ROL-09:** Debe existir recuperación segura de acceso y un procedimiento para incidentes de cuentas.

## Matriz funcional inicial

| Capacidad | Administrador General | Creador y Editor | Público |
|---|---:|---:|---:|
| Consultar contenido publicado | Sí | Sí | Sí |
| Crear, editar y revisar contenido | Sí, para soporte | Sí | No |
| Aprobar, publicar, archivar y retirar | Sí, para contingencia | Sí | No |
| Gestionar medios y taxonomías aprobadas | Sí | Sí | No |
| Gestionar cuentas y roles | Sí | No | No |
| Configurar WordPress, temas y plugins | Sí | No | No |
| Gestionar servidor, respaldos y secretos | Sí, según acceso asignado | No | No |

## Criterios de aceptación

- Cada tarea editorial tiene un rol responsable y uno autorizador cuando corresponde.
- Las pruebas con cuentas de cada rol impiden acciones no autorizadas.
- Una persona con el rol Creador y Editor puede completar su trabajo habitual sin acceso administrativo.
- Un contenido rechazado o retirado conserva el estado y contexto necesarios.
- Existe procedimiento documentado para alta, cambio y baja de cuentas.

## Decisiones pendientes

- Autenticación reforzada y política institucional de contraseñas.
- Periodo de conservación de registros editoriales.
- Procedimiento interno del equipo de Matemáticas del Departamento de Primero y Segundo Ciclos para revisión por una segunda persona cuando el contenido sea sensible.

## Definition of Done

La matriz de permisos, el diagrama de estados, las excepciones y los procedimientos de cuentas están aprobados y pueden verificarse con pruebas por rol.
