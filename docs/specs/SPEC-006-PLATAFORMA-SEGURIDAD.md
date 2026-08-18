# SPEC-006: Plataforma, seguridad y datos

**Estado:** En aclaración técnica
**Autoridad de aprobación:** GESPRO

## Objetivo

Definir la base tecnológica y los controles que permitan una solución WordPress mantenible, segura y compatible con la infraestructura institucional.

## Plataforma prevista

- XAMPP como entorno local integrado para Apache, PHP y MySQL/MariaDB.
- WordPress como gestor de contenidos.
- MySQL como base de datos objetivo, sujeto a confirmar versión del servidor.
- Servidor institucional compatible con versiones soportadas de WordPress y PHP.

## Reglas

- **TEC-01:** Las versiones se fijarán después de inventariar el servidor y deberán tener soporte de seguridad vigente.
- **TEC-02:** No se modificará el núcleo de WordPress ni código de terceros.
- **TEC-03:** Toda personalización se implementará mediante una extensión mantenible y versionada.
- **TEC-04:** Cada plugin o tema externo requiere evaluación de necesidad, mantenimiento, compatibilidad, licencia, accesibilidad y seguridad.
- **TEC-05:** Debe minimizarse el número de extensiones y evitar duplicidad funcional.
- **TEC-06:** Los archivos y conexiones de base de datos deben operar con `utf8mb4` y una intercalación compatible.
- **TEC-07:** Los videos se alojarán externamente, inicialmente en YouTube, y se integrarán bajo demanda sin copiarlos al servidor institucional.
- **SEG-01:** Toda operación privilegiada debe comprobar autenticación, capacidad y protección contra solicitudes falsificadas.
- **SEG-02:** Las entradas deben validarse y sanearse; las salidas deben escaparse según su contexto.
- **SEG-03:** Credenciales y secretos no se almacenan en Git ni se exponen en registros o mensajes.
- **SEG-04:** La carga de archivos debe restringir tipo, tamaño y permisos según política aprobada.
- **SEG-05:** La recopilación de datos personales se limitará al mínimo necesario y se documentará.
- **SEG-06:** Se definirá un procedimiento de actualización, evaluación de vulnerabilidades y respuesta a incidentes.
- **SEG-07:** El ambiente de desarrollo no utilizará datos personales reales de producción sin autorización y anonimización.
- **SEG-08:** La integración de YouTube debe documentar conexiones de terceros, cookies o almacenamiento local y alternativas coherentes con la política de privacidad aprobada.

## Criterios de aceptación

- Existe una matriz de compatibilidad de WordPress, PHP, MySQL/MariaDB, Apache, tema y plugins.
- Las extensiones seleccionadas cuentan con justificación y responsable de mantenimiento.
- Los controles de autorización impiden el acceso fuera de cada rol.
- Un análisis acordado no presenta vulnerabilidades críticas o altas sin tratamiento aprobado.
- Los datos con caracteres españoles sobreviven creación, edición, consulta, respaldo y restauración.

## Decisiones pendientes

- Inventario exacto del servidor institucional: sistema operativo, Apache, PHP, MySQL/MariaDB, módulos, almacenamiento, memoria, límites, HTTPS, dominio, accesos y correo.
- Tema base y necesidad de plugins propios o externos.
- Política de autenticación reforzada, correo y recuperación.
- Requisitos de privacidad, cookies y analítica.
- Límites de carga para documentos y otros medios; la estrategia de videos ya se define como alojamiento externo.

## Definition of Done

La arquitectura técnica, versiones, dependencias, controles de seguridad y tratamiento de datos están documentados, aprobados y vinculados con pruebas verificables.
