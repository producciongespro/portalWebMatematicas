# SPEC-007: Ambientes, despliegue y operación

**Estado:** En aclaración técnica
**Autoridad de aprobación:** GESPRO

## Objetivo

Definir cómo se traslada, publica, mantiene, respalda y recupera el portal con riesgo controlado.

## Ambientes propuestos

- **Desarrollo local:** XAMPP, sin datos sensibles de producción.
- **Validación o preproducción:** entorno representativo para revisión institucional y pruebas finales, si la infraestructura lo permite.
- **Producción:** servidor institucional público y controlado.

## Reglas

- **OPS-01:** La configuración específica de cada ambiente debe separarse del código versionado.
- **OPS-02:** No se despliega en producción sin aprobación, pruebas de aceptación y respaldo verificable.
- **OPS-03:** Cada despliegue debe tener lista de cambios, responsable, ventana y procedimiento de reversión.
- **OPS-04:** Archivos y base de datos deben respaldarse con frecuencia y retención aprobadas.
- **OPS-05:** Una copia no se considera respaldo confiable hasta probar su restauración.
- **OPS-06:** Las migraciones deben preservar URL, medios, permisos, metadatos y caracteres Unicode.
- **OPS-07:** Producción debe usar HTTPS y configuración segura acorde con la infraestructura.
- **OPS-08:** Deben monitorearse disponibilidad, errores, capacidad, vigencia de certificados y actualizaciones críticas.
- **OPS-09:** La actualización de WordPress, temas y plugins debe probarse antes de producción.
- **OPS-10:** Deben definirse responsables y tiempos de respuesta para incidentes técnicos y editoriales.

## Criterios de aceptación

- Existe inventario de ambientes y diferencias documentadas.
- El procedimiento de despliegue puede repetirse y registra responsables.
- Se ejecutó con éxito una restauración de prueba.
- Se comprobó un procedimiento de reversión en un ambiente no productivo.
- La transferencia a operación incluye accesos, documentación y capacitación sin compartir secretos por canales inseguros.

## Decisiones pendientes

- Existencia y características de preproducción.
- Método de despliegue y restricciones de acceso al servidor.
- Frecuencia, ubicación, cifrado y retención de respaldos.
- Herramientas de monitoreo y canales de alerta.
- Acuerdos de soporte y ventanas de mantenimiento.
- Sistema operativo, Apache, PHP, MySQL/MariaDB, módulos, capacidad, HTTPS, dominio o subdominio y servicio de correo del servidor institucional.

Estas decisiones están formalmente pendientes de levantamiento y bloquean la aprobación del plan técnico y la puerta G3, pero no las especificaciones funcionales.

## Definition of Done

Los procedimientos de despliegue, reversión, respaldo, restauración, monitoreo, actualización e incidentes fueron probados y aprobados por responsables técnicos e institucionales.
