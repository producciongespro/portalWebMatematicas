# Marco inicial del proyecto: Portal Web de Matemáticas

**Estado:** En revisión por GESPRO
**Metodología:** Specification-Driven Development (SDD)
**Etapa actual:** Planeación y definición de especificaciones
**Fecha:** 18 de agosto de 2026

## 1. Descripción general

El Portal Web de Matemáticas será un espacio institucional orientado a centralizar, resguardar, organizar y poner a disposición de la comunidad educativa nacional los insumos técnico-pedagógicos destinados al fortalecimiento de la educación matemática en Costa Rica.

La plataforma permitirá que personas docentes, asesorías regionales de Matemáticas y estudiantes consulten información oficial desde una fuente centralizada, intuitiva y accesible. Esto favorecerá la difusión oportuna de recursos, la unificación de criterios técnicos y el acompañamiento constante de los procesos educativos desarrollados en las aulas.

El equipo del proyecto construirá y configurará la base funcional, visual y organizativa del portal. Posteriormente, las personas autorizadas por la institución podrán crear, revisar, publicar y actualizar contenidos mediante roles y permisos definidos, sin depender del equipo técnico para las labores editoriales habituales.

## 2. Propósito

Proporcionar una plataforma institucional confiable que facilite el acceso organizado a programas, orientaciones, recursos educativos, actividades formativas, comunicaciones oficiales y otros materiales relacionados con la enseñanza y el aprendizaje de las Matemáticas.

## 3. Objetivos iniciales

- Centralizar en un único sitio la información y los recursos oficiales de Matemáticas.
- Facilitar la búsqueda y consulta de contenidos por parte de docentes, asesorías y estudiantes.
- Organizar los recursos con criterios comprensibles, consistentes y escalables.
- Permitir que el personal autorizado mantenga actualizado el portal mediante un flujo editorial controlado.
- Proteger la integridad de la información institucional mediante roles, permisos y responsabilidades claramente delimitados.
- Ofrecer una experiencia accesible, intuitiva, adaptable a dispositivos móviles y coherente con la identidad institucional.
- Preparar una solución que pueda instalarse, mantenerse y respaldarse en el servidor institucional.

## 4. Población usuaria

### 4.1 Públicos principales

- **Personas docentes:** consultarán programas, planeamientos, distribuciones de habilidades, carteles, recursos educativos y materiales formativos.
- **Asesorías regionales de Matemáticas:** consultarán, recomendarán y, cuando cuenten con autorización, gestionarán contenidos de su ámbito.
- **Estudiantes:** accederán a recursos seleccionados para apoyar el aprendizaje de las Matemáticas.

La primera versión se limita a primero y segundo ciclos. Todo el contenido será de consulta pública y no requerirá cuentas para docentes, estudiantes ni otras personas visitantes.

### 4.2 Usuarios internos

- Personas responsables de la administración institucional del portal.
- Personas editoras y revisoras de contenido.
- Personas autoras o colaboradoras autorizadas.
- Personal técnico responsable de la infraestructura, seguridad y mantenimiento.

## 5. Contenidos previstos

El portal contemplará inicialmente las siguientes familias de contenido:

1. Programa de estudio oficial de Matemáticas.
2. Modelajes y ejemplos de planeamiento didáctico.
3. Distribuciones de habilidades por mes.
4. Carteles de alcance y secuencia.
5. Recursos educativos de Matemáticas para docentes de primero y segundo ciclos.
6. Recursos recomendados para el aprendizaje de las Matemáticas, incluyendo recursos abiertos curados y materiales elaborados por asesorías, instituciones educativas u otras fuentes autorizadas.
7. Recursos diversos para estudiantes y docentes, organizados según las áreas matemáticas confirmadas.
8. Grabaciones de webinars y talleres formativos.
9. Información, comunicados oficiales y documentación relevante.
10. Enlaces de interés.

Estas familias son iniciales. Las áreas matemáticas ya están confirmadas; los tipos de recurso, públicos específicos, metadatos y relaciones se completarán mediante SPEC-002.

## 6. Organización general propuesta

La arquitectura de información deberá facilitar el acceso tanto por tipo de contenido como por las características relevantes para cada audiencia. Como punto de partida, se propone considerar:

- Inicio.
- Programa de estudio.
- Planeamiento y orientaciones didácticas.
- Habilidades, alcance y secuencia.
- Recursos para docentes.
- Recursos para estudiantes.
- Webinars y talleres.
- Comunicados y documentación oficial.
- Enlaces de interés.
- Buscador.

Los recursos podrán requerir criterios transversales de clasificación, por ejemplo:

- Público destinatario.
- Área matemática.
- Ciclo: primero o segundo ciclo.
- Tipo de recurso.
- Mes o periodo lectivo, cuando corresponda.
- Autoría o institución responsable.
- Fecha de publicación y fecha de actualización.
- Estado de vigencia.

La estructura final deberá validarse con las personas responsables institucionales antes de iniciar su implementación.

## 7. Gestión de usuarios, roles y permisos

El portal utilizará un modelo de acceso basado en roles. Se aplicará el principio de mínimo privilegio: cada persona tendrá únicamente los permisos necesarios para cumplir sus funciones.

### 7.1 Roles confirmados para la primera versión

- **Administrador General (GESPRO):** administra configuración, usuarios, seguridad, mantenimiento, respaldos, soporte e infraestructura.
- **Creador y Editor (equipo de Matemáticas del Departamento de Primero y Segundo Ciclos):** crea, edita, revisa, aprueba, publica, actualiza, archiva y retira contenido.
- **Consulta pública:** accede a los contenidos públicos sin permisos de administración.

La primera versión utilizará estos dos roles autenticados. Se evitará conceder privilegios administrativos completos para resolver necesidades exclusivamente editoriales. WordPress deberá conservar autoría, fechas y revisiones aunque una misma persona pueda completar el flujo editorial.

### 7.2 Flujo editorial de la primera versión

1. Una persona autorizada crea o actualiza un contenido en estado de borrador.
2. El contenido se remite a revisión editorial y, cuando corresponda, a validación técnico-pedagógica.
3. Se solicitan y aplican correcciones si fueran necesarias.
4. Una persona con autoridad de publicación aprueba y publica el contenido.
5. El contenido se revisa periódicamente para confirmar su vigencia, actualizarlo o retirarlo.

El rol Creador y Editor podrá ejecutar todas las transiciones. El equipo de Matemáticas del Departamento de Primero y Segundo Ciclos deberá establecer internamente cuándo una segunda persona debe validar contenido sensible, aunque la plataforma no impondrá separación obligatoria en la primera versión.

## 8. Stack tecnológico previsto

- **Entorno local de desarrollo:** XAMPP, como paquete integrado para ejecutar Apache, PHP y MySQL/MariaDB durante la configuración, las pruebas y la validación inicial del portal.
- **Gestor de contenidos:** WordPress.
- **Base de datos:** MySQL.
- **Servidor de aplicaciones:** entorno institucional compatible con los requisitos de WordPress y PHP.
- **Publicación:** despliegue en el servidor institucional, una vez finalizadas las pruebas y aprobaciones correspondientes.
- **Administración de contenido:** panel de WordPress adaptado mediante configuración, roles y herramientas editoriales apropiadas.

Las versiones específicas de WordPress, PHP y MySQL, así como el sistema operativo, servidor web, certificados, dominio y restricciones de alojamiento, se documentarán después de revisar la infraestructura institucional. Se priorizarán versiones compatibles, mantenidas y con soporte de seguridad vigente al momento del despliegue.

## 9. Principios funcionales y de diseño

- **Carácter institucional:** la información oficial debe distinguirse claramente de los recursos externos o recomendados.
- **Facilidad de uso:** la navegación, búsqueda y lectura deben resultar comprensibles para los públicos definidos.
- **Accesibilidad:** el diseño y los contenidos deberán cumplir WCAG 2.2 nivel AA conforme a SPEC-005.
- **Diseño adaptable:** el portal deberá funcionar adecuadamente en computadoras, tabletas y teléfonos móviles.
- **Consistencia:** las páginas, fichas de recursos, etiquetas y acciones editoriales deberán seguir patrones uniformes.
- **Trazabilidad:** los contenidos deberán identificar, según corresponda, su autoría, procedencia, fecha, vigencia y última actualización.
- **Escalabilidad editorial:** la estructura permitirá incorporar nuevos recursos sin deteriorar la navegación ni depender de cambios técnicos frecuentes.
- **Rendimiento:** se procurará una carga ágil incluso en conexiones con limitaciones de velocidad.

## 10. Requisitos no funcionales iniciales

Las especificaciones posteriores deberán definir criterios verificables para:

- Seguridad de cuentas, permisos, sesiones y formularios.
- Política de contraseñas y recuperación de acceso.
- Actualizaciones controladas del núcleo, temas y extensiones.
- Copias de seguridad de archivos y base de datos, con pruebas de restauración.
- Registro de cambios y acciones editoriales relevantes.
- Protección y tratamiento de datos personales, si fueran recopilados.
- Accesibilidad y compatibilidad con tecnologías de asistencia.
- Rendimiento, optimización de documentos y recursos multimedia.
- Compatibilidad con navegadores y dispositivos objetivo.
- Disponibilidad, monitoreo y recuperación ante incidentes.
- Mantenimiento, soporte y transferencia de conocimiento.

## 11. Enfoque SDD

El desarrollo seguirá un enfoque guiado por especificaciones. Antes de implementar cada capacidad se deberá contar con una especificación revisada que describa, como mínimo:

- Problema o necesidad que se desea resolver.
- Alcance y elementos expresamente excluidos.
- Personas usuarias y escenarios de uso.
- Reglas funcionales y de negocio.
- Datos, clasificaciones y relaciones requeridas.
- Roles y permisos involucrados.
- Estados, flujos y casos excepcionales.
- Requisitos de accesibilidad, seguridad y rendimiento aplicables.
- Criterios de aceptación verificables.
- Dependencias, riesgos y decisiones pendientes.
- Definition of Done.

Las especificaciones serán la fuente principal para diseñar, implementar, probar y aceptar el portal. Cualquier cambio relevante deberá reflejarse primero en la especificación correspondiente.

## 12. Alcance de la etapa inicial

La etapa inicial contempla:

- Levantamiento y validación de requisitos.
- Identificación de públicos y responsables institucionales.
- Definición de arquitectura de información.
- Inventario y clasificación de contenidos.
- Definición de roles, permisos y flujo editorial.
- Definición visual y de experiencia de usuario.
- Especificación de requisitos técnicos y no funcionales.
- Elaboración de criterios de aceptación y plan de pruebas.
- Planificación del despliegue, capacitación y mantenimiento.

La codificación, instalación, configuración del servidor, carga definitiva de contenidos y publicación no forman parte de la etapa actual de planeación.

## 13. Entregables de planificación previstos

- Marco inicial del proyecto.
- Documento de alcance y exclusiones.
- Mapa de públicos, necesidades y escenarios de uso.
- Inventario y modelo de contenidos.
- Mapa del sitio y esquema de navegación.
- Matriz de roles y permisos.
- Flujo editorial y reglas de publicación.
- Requisitos funcionales y no funcionales.
- Lineamientos visuales, de contenido y accesibilidad.
- Especificación de infraestructura y despliegue.
- Estrategia de seguridad, respaldo y mantenimiento.
- Criterios de aceptación, Definition of Done y plan de pruebas.
- Plan de capacitación y transferencia a las personas administradoras del portal.

## 14. Supuestos iniciales

- La institución designará responsables de contenido, revisión, publicación y administración.
- El contenido será principalmente de consulta pública; cualquier sección privada deberá especificarse expresamente.
- La infraestructura institucional será evaluada antes de seleccionar versiones y componentes definitivos.
- Los documentos y recursos entregados para publicación contarán con autorización de uso y una procedencia identificable.
- La institución proporcionará o aprobará los elementos de identidad visual y los lineamientos oficiales aplicables.

## 15. Decisiones pendientes

- Dominio y subdominio institucional.
- Tipos de recurso, públicos específicos y metadatos obligatorios para cada familia de contenido.
- Alcance del buscador y filtros requeridos.
- Política de publicación, revisión periódica, vigencia y retiro de contenido.
- Estrategia para documentos pesados y otros recursos externos; los videos se alojarán externamente y se integrarán inicialmente desde YouTube.
- Aprobación de la propuesta visual institucional; WCAG 2.2 nivel AA ya se confirma como requisito.
- Características del servidor, ambientes disponibles y procedimiento de despliegue.
- Política de respaldo, monitoreo, soporte y respuesta ante incidentes.
- Analítica de uso, privacidad y consentimiento, si resultan necesarios.
- Volumen inicial de contenidos y responsables de su migración o carga.

## 15.1 Definiciones institucionales confirmadas

- **Nombre oficial:** Portal Web de Matemáticas.
- **Dependencia responsable:** Departamento de Primero y Segundo Ciclos, Dirección de Desarrollo Curricular.
- **Autoridad de aprobación de especificaciones:** GESPRO.
- **Alcance educativo:** primero y segundo ciclos.
- **Acceso:** contenido público; autenticación únicamente para gestión editorial y técnica.
- **Áreas:** Números, Geometría, Medidas, Relaciones y Álgebra, y Estadística y Probabilidad.
- **Video:** alojamiento externo, inicialmente YouTube, presentado como galería y reproducido mediante un modal accesible con alternativa de enlace externo.
- **Identidad visual:** se elaborará una propuesta para aprobación de GESPRO.
- **Accesibilidad:** WCAG 2.2 nivel AA.
- **Infraestructura productiva:** pendiente de levantamiento técnico.

## 16. Criterio de cierre de la planeación

La etapa de planeación podrá considerarse concluida cuando las partes responsables hayan revisado y aprobado el alcance, la arquitectura de información, el modelo de contenidos, los roles y flujos editoriales, los requisitos técnicos y no funcionales, los criterios de aceptación y el plan de despliegue. Solo después de esta aprobación se deberá iniciar la implementación.
