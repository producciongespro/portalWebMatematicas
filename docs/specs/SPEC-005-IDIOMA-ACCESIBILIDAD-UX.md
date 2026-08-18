# SPEC-005: Idioma, accesibilidad y experiencia

**Estado:** En revisión
**Autoridad de aprobación:** GESPRO

## Objetivo

Garantizar una experiencia institucional en español, comprensible, inclusiva, accesible y consistente en todos los dispositivos previstos.

## Reglas de idioma y codificación

- **UX-01:** El idioma principal del documento y de WordPress debe configurarse como español adecuado al contexto institucional.
- **UX-02:** Todo texto visible debe cumplir las reglas de ortografía, gramática y puntuación del español, incluidos signos de apertura.
- **UX-03:** La terminología debe ser coherente con el programa oficial y un glosario editorial aprobado.
- **UX-04:** Archivos, HTML, base de datos, conexiones e importaciones deben conservar Unicode mediante UTF-8/`utf8mb4`.
- **UX-05:** Las pruebas deben detectar tanto pérdida de caracteres como mojibake y caracteres de reemplazo.

## Reglas de accesibilidad y experiencia

- **UX-06:** El portal debe cumplir WCAG 2.2 nivel AA.
- **UX-07:** Toda función debe ser operable mediante teclado y mostrar foco visible.
- **UX-08:** La estructura debe utilizar títulos, regiones, listas, tablas y controles semánticos.
- **UX-09:** Las imágenes informativas requieren texto alternativo; las decorativas deben ignorarse correctamente.
- **UX-10:** Audio y video requieren alternativas accesibles según el medio, como subtítulos, transcripción o descripción pertinente.
- **UX-11:** El color no puede ser el único medio para comunicar información y el contraste debe cumplir el criterio aprobado.
- **UX-12:** Formularios y errores deben tener etiquetas, instrucciones y mensajes asociados de manera programática.
- **UX-13:** El contenido debe adaptarse desde pantallas móviles hasta escritorio sin pérdida de información o funcionalidad esencial.
- **UX-14:** Se respetarán preferencias de reducción de movimiento y ampliación del texto.
- **UX-15:** Los documentos descargables deben evaluarse como parte de la experiencia, no como una excepción automática.
- **UX-16:** El modal de video debe gestionar apertura, cierre, foco inicial, contención de foco, cierre mediante `Escape` y retorno del foco al control activador.
- **UX-17:** Cada video debe ofrecer un enlace alternativo comprensible para abrirlo directamente en YouTube.
- **UX-18:** La conexión con el reproductor externo debe iniciarse bajo demanda y explicarse conforme a la política de privacidad y cookies aprobada.

## Dirección visual para propuesta

- **Lectura:** interfaz educativa institucional para docentes, asesorías y estudiantes de primero y segundo ciclos, orientada a localizar recursos oficiales con confianza y rapidez.
- **Variación:** 4/10; composición reconocible con diferenciación moderada entre contenidos.
- **Movimiento:** 2/10; transiciones breves y funcionales, respetando `prefers-reduced-motion`.
- **Densidad:** 5/10; agrupación clara y escaneo eficiente sin saturación.
- Comunicar autoridad sin rigidez y cercanía sin informalidad.
- Priorizar contenido, jerarquía, legibilidad y conexiones lentas.
- Evitar estética infantil, plantillas comerciales genéricas, degradados decorativos, glassmorphism y animación continua.
- Definir tokens para color, tipografía, espaciado, bordes, radios, sombras, anchos, breakpoints, estados y foco antes de diseñar páginas completas.
- GESPRO deberá aprobar la propuesta y cualquier uso de activos institucionales antes de implementación visual.

## Guías de diseño y auditoría

- **UX-19:** La propuesta y las revisiones de interfaz deben utilizar conjuntamente `taste-ui-institucional` e `impeccable` como guías pasivas.
- **UX-20:** `taste-ui-institucional` debe preservar el carácter educativo, oficial y contextual del portal.
- **UX-21:** `impeccable` debe apoyar la evaluación de jerarquía, tipografía, color, contraste, espaciado, composición, comportamiento responsive, movimiento, UX copy y consistencia.
- **UX-22:** Las recomendaciones de las skills deben trazarse hacia un requisito, hallazgo de accesibilidad, necesidad de usuario o criterio aprobado; una preferencia estética aislada no justifica cambios.
- **UX-23:** Ninguna guía puede introducir por sí sola dependencias, analítica, telemetría, automatizaciones, servicios externos o modificaciones fuera del alcance.
- **UX-24:** Ante conflicto, prevalecen WCAG 2.2 AA, la constitución, las especificaciones aprobadas y la identidad validada por GESPRO.

## Criterios de aceptación

- Una muestra representativa supera revisión automática y manual de accesibilidad.
- Las tareas principales pueden completarse con teclado y lector de pantalla en el alcance acordado.
- Los textos de interfaz fueron revisados editorialmente.
- Las pruebas con contenido acentuado y signos españoles no presentan mojibake en pantalla, base de datos, exportación ni importación.
- Las vistas aprobadas funcionan en los anchos y navegadores objetivo.

## Decisiones pendientes

- Identidad visual, tipografías, colores y uso de logotipos.
- Glosario y guía de tono.
- Responsabilidad de producir subtítulos, transcripciones y PDF accesibles.
- Navegadores y tecnologías de asistencia incluidos en la matriz de pruebas.

## Definition of Done

Los criterios de idioma, contenido, accesibilidad y responsive están aprobados; las pruebas manuales y automáticas requeridas están definidas y no existen barreras críticas conocidas.
