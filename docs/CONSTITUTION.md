# Constitución del Portal Web de Matemáticas

**Versión:** 1.0.0
**Estado:** En revisión por GESPRO
**Fecha:** 18 de agosto de 2026
**Autoridad de aprobación:** GESPRO

Esta constitución establece los principios no negociables del producto. Toda especificación, plan, tarea, implementación y decisión debe demostrar conformidad con ellos.

## I. Fuente institucional confiable

El portal debe identificar con claridad la institución responsable y diferenciar contenido oficial, contenido recomendado y recursos externos. Todo material publicado debe tener procedencia, responsable, vigencia y autorización de uso verificables.

**Implicaciones obligatorias:**

- No publicar contenido de procedencia incierta.
- Evitar duplicados que generen versiones oficiales contradictorias.
- Registrar revisión, sustitución, archivo y retiro.

## II. Accesibilidad desde el origen

La accesibilidad es un requisito del producto y del proceso editorial, no una corrección final. El estándar obligatorio confirmado es WCAG 2.2 nivel AA.

**Implicaciones obligatorias:**

- Diseñar, redactar, desarrollar y probar con accesibilidad.
- Incluir páginas, componentes, archivos, audio, video y herramientas editoriales dentro del alcance.
- Combinar evaluación automática con revisión humana y tareas con tecnologías de asistencia.

## III. Calidad visual institucional

La interfaz debe comunicar autoridad sin rigidez, cercanía sin informalidad y prioridad por el contenido. La calidad visual se evaluará con las guías pasivas `taste-ui-institucional` e `impeccable`, sin convertir preferencias estéticas en requisitos no aprobados.

**Implicaciones obligatorias:**

- Mantener jerarquía clara, tipografía legible, espaciado coherente, contraste suficiente y navegación predecible.
- Evitar decoración genérica, exceso de tarjetas, degradados sin fundamento, movimiento gratuito y controles ambiguos.
- Preservar información y tareas esenciales en móvil, zoom, reflow, teclado y reducción de movimiento.
- Someter la dirección visual y cualquier uso de activos institucionales a aprobación de GESPRO.
- Tratar ambas skills como orientación pasiva; no autorizan dependencias, servicios, telemetría ni automatización.

## IV. Español correcto e integridad Unicode

El portal operará principalmente en español de Costa Rica. La calidad ortográfica y la conservación de caracteres son requisitos verificables.

**Implicaciones obligatorias:**

- Usar UTF-8 y `utf8mb4` en toda la cadena de almacenamiento y transferencia.
- Conservar tildes, `ñ`, diéresis y signos de apertura.
- Revisar gramática, terminología, claridad y tono institucional.
- Probar importación, exportación, respaldo y restauración con caracteres representativos.

## V. Seguridad y mínimo privilegio

La seguridad debe definirse desde las especificaciones. Toda cuenta, integración y operación tendrá únicamente los privilegios necesarios.

**Implicaciones obligatorias:**

- Separar la administración técnica de la gestión editorial y conservar trazabilidad entre creación, revisión, aprobación y publicación, aunque el rol Creador y Editor pueda completar todo el flujo en la primera versión.
- Mantener cuentas individuales y trazabilidad de acciones sensibles.
- No almacenar secretos ni datos de producción en Git.
- Modelar amenazas y riesgos antes de aprobar arquitectura y despliegue.

## VI. Contenido gobernado y sostenible

El contenido se modelará según su significado, audiencia y ciclo de vida. La estructura debe permitir crecimiento sin depender de cambios técnicos frecuentes.

**Implicaciones obligatorias:**

- Definir metadatos y responsables antes de crear tipos o taxonomías.
- Establecer revisión periódica y tratamiento de enlaces rotos o recursos obsoletos.
- Validar la arquitectura con contenidos y tareas reales.

## VII. Especificación antes de implementación

Ninguna capacidad se implementará sin una especificación aprobada. Las especificaciones describen qué se necesita y por qué; los planes describen cómo; las tareas describen el trabajo ejecutable.

**Implicaciones obligatorias:**

- Resolver ambigüedades antes del plan técnico.
- Definir criterios observables y medibles.
- Analizar consistencia entre constitución, especificación, plan y tareas.
- Impedir trabajo no solicitado o no trazable.

## VIII. Evidencia y convergencia

Una declaración de cumplimiento requiere evidencia. Después de implementar se comparará el producto resultante contra constitución, especificación, plan y tareas hasta alcanzar convergencia.

**Implicaciones obligatorias:**

- Vincular necesidad, requisito, criterio, tarea, prueba y evidencia.
- Clasificar brechas como faltantes, parciales, contradictorias o no solicitadas.
- Convertir reglas deterministas en controles automáticos cuando sea viable.
- No declarar terminado aquello que no se verificó.

## IX. Mantenibilidad y dependencia responsable

Se priorizará funcionalidad nativa, estable y mantenible. Ninguna personalización debe comprometer actualizaciones o seguridad.

**Implicaciones obligatorias:**

- No modificar el núcleo de WordPress ni dependencias de terceros.
- Justificar temas, plugins y servicios mediante necesidad, licencia, procedencia, soporte, accesibilidad y riesgo.
- Registrar versiones y responsables de actualización.
- Verificar compatibilidad entre desarrollo, validación y producción.

## X. Privacidad y minimización de datos

Solo se recopilarán datos necesarios para una finalidad institucional definida. El acceso, conservación y eliminación deben estar especificados.

## XI. Cambios controlados y reversibles

Los cambios de alcance, arquitectura, permisos, datos o infraestructura requieren evaluación de impacto y aprobación. Todo despliegue material debe contar con respaldo, validación y reversión documentada.

## Gobernanza

- Esta constitución prevalece ante contradicciones con planes o tareas.
- Una excepción requiere justificación, riesgos, controles compensatorios, responsable, vigencia y aprobación institucional.
- Toda enmienda debe registrarse en `docs/REGISTRO-DECISIONES.md` y actualizar la versión.
- Cambios incompatibles en principios incrementan la versión mayor; nuevas obligaciones, la menor; aclaraciones sin cambio normativo, el parche.
- La ratificación inicial y cada cambio deben indicar fecha y responsables.

## Referencias rectoras

- [GitHub Spec Kit](https://github.github.com/spec-kit/index.html)
- [NIST Secure Software Development Framework, SP 800-218](https://csrc.nist.gov/projects/ssdf)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [W3C Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/)
