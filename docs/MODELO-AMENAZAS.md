# Modelo inicial de amenazas

**Estado:** En revisión; requiere arquitectura e infraestructura definitivas
**Alcance:** Portal WordPress, cuentas editoriales, contenidos, archivos, base de datos, extensiones y despliegue institucional.

Este documento orienta la planificación; debe revisarse cuando se conozcan infraestructura, integraciones y datos definitivos.

## Activos principales

- Integridad y disponibilidad de la información oficial.
- Cuentas, roles y sesiones editoriales.
- Base de datos y archivos publicados.
- Configuración, credenciales y respaldos.
- Identidad, reputación y dominio institucional.
- Datos personales eventualmente recopilados.
- Registro de autoría, revisión y publicación.

## Límites de confianza preliminares

- Navegante público ↔ portal.
- Persona editora ↔ administración de WordPress.
- WordPress ↔ tema y plugins.
- Aplicación ↔ MySQL/MariaDB.
- Desarrollo local ↔ preproducción ↔ producción.
- Portal ↔ correo, video, analítica o servicios externos futuros.
- Producción ↔ almacenamiento de respaldos.

## Amenazas y controles de planificación

| ID | Amenaza | Activo | Controles requeridos en la especificación | Referencia inicial |
|---|---|---|---|---|
| THR-001 | Apropiación de cuenta editorial | Cuentas y contenido | Cuentas individuales, autenticación reforzada, recuperación segura, registros y baja oportuna | ROL-01, ROL-07, ROL-09 |
| THR-002 | Elevación de privilegios | Roles y configuración | Capacidades mínimas, comprobación de autorización y pruebas negativas por rol | ROL-02, SEG-01 |
| THR-003 | Solicitudes falsificadas o acciones no intencionadas | Contenido y configuración | Nonces, confirmación proporcional al impacto y autorización | SEG-01 |
| THR-004 | Inyección o contenido activo malicioso | Base de datos y visitantes | Validación, saneamiento, escape contextual y política de archivos | SEG-02, SEG-04 |
| THR-005 | Plugin, tema o actualización comprometidos | Aplicación y servidor | Procedencia, inventario, mínimo de dependencias, revisión y respuesta | TEC-04, TEC-05, SEG-06 |
| THR-006 | Exposición de secretos o respaldos | Credenciales y datos | Separación de configuración, control de acceso, cifrado y exclusión de Git | SEG-03, OPS-04 |
| THR-007 | Alteración o eliminación de información oficial | Integridad y disponibilidad | Flujo editorial, trazabilidad, respaldo y restauración | ROL-08, OPS-04, OPS-05 |
| THR-008 | Denegación de servicio o agotamiento de recursos | Disponibilidad | Límites de carga, optimización, monitoreo y respuesta | SEG-04, OPS-08 |
| THR-009 | Redirección o enlace externo malicioso | Confianza institucional | Curación, revisión periódica y tratamiento de enlaces externos | CON-02, CON-05 |
| THR-010 | Uso indebido de datos personales | Privacidad | Minimización, finalidad, acceso, conservación y eliminación | SEG-05, SEG-07 |

## Actividades pendientes

- Elaborar diagrama de flujo de datos cuando se defina la arquitectura.
- Clasificar datos y operaciones por sensibilidad.
- Identificar superficies administrativas expuestas.
- Mapear requisitos seleccionados de OWASP ASVS 5.0.
- Evaluar abuso editorial, carga de archivos y cadena de suministro.
- Definir responsables, probabilidad, impacto y riesgo residual.
- Convertir mitigaciones en requisitos, tareas y pruebas trazables.

## Criterios para aprobar el diseño

- Todos los límites de confianza e integraciones están inventariados.
- Amenazas críticas y altas poseen prevención, detección y respuesta.
- Los controles están vinculados con requisitos y pruebas.
- Las excepciones tienen responsable, vencimiento y control compensatorio.
- El riesgo residual fue aceptado por la autoridad correspondiente.

## Referencias

- [NIST SSDF SP 800-218](https://csrc.nist.gov/projects/ssdf)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [CISA: Shifting the Balance of Cybersecurity Risk — Principles and Approaches for Secure by Design Software](https://www.cisa.gov/sites/default/files/2023-10/SecureByDesign_508c.pdf)
