# Reglas de trabajo del repositorio

Estas instrucciones aplican a todo el repositorio. Su objetivo es preservar la calidad técnica, editorial e institucional del Portal Web de Matemáticas.

## 1. Desarrollo guiado por especificaciones

- El proyecto sigue Specification-Driven Development (SDD).
- Antes de implementar una capacidad, debe existir una especificación aprobada que defina alcance, reglas, casos relevantes, criterios de aceptación y Definition of Done.
- Si la implementación exige una decisión no contemplada, primero debe actualizarse la especificación correspondiente.
- Las especificaciones vigentes se encuentran en `docs/specs/` y constituyen la referencia funcional principal.
- La constitución del producto se encuentra en `docs/CONSTITUTION.md`; sus principios obligatorios prevalecen sobre planes y tareas.
- El proceso, estados y puertas de calidad se definen en `docs/SDD-WORKFLOW.md`.
- Debe mantenerse separación entre especificación (qué y por qué), plan (cómo) y tareas (trabajo ejecutable).
- Cada requisito debe conservar trazabilidad hasta sus criterios, tareas, pruebas y evidencias mediante `docs/MATRIZ-TRAZABILIDAD.md`.
- Durante la etapa de planeación no se debe instalar, configurar ni programar el portal salvo autorización expresa.

## 2. Idioma y calidad editorial

- El idioma principal del sitio, su interfaz y su contenido institucional es el español de Costa Rica.
- Todo texto visible debe respetar la ortografía vigente, incluidas tildes, diéresis, letra `ñ`, mayúsculas, puntuación y signos de apertura `¿` y `¡`.
- Debe escribirse «Matemáticas» con mayúscula cuando forme parte de un nombre oficial o título institucional; en uso común se seguirá el criterio editorial aprobado.
- Se deben evitar traducciones literales, anglicismos innecesarios, abreviaturas ambiguas y lenguaje técnico que la audiencia no necesite.
- Los nombres de menús, botones, estados, mensajes de error, ayudas, metadatos y textos alternativos deben estar en español claro.
- Antes de publicar, se debe revisar ortografía, gramática, claridad, consistencia terminológica y tono institucional.
- El contenido debe usar lenguaje respetuoso, inclusivo, comprensible y adecuado para su población destinataria, sin sacrificar precisión técnica.
- Las fechas visibles usarán un formato inequívoco en español; no se mostrarán fechas numéricas ambiguas cuando puedan confundirse día y mes.

## 3. Codificación y prevención de mojibake

- Todos los archivos de texto nuevos o modificados deben guardarse en UTF-8. No se debe convertir contenido a ANSI, Windows-1252 ni ISO-8859-1.
- No se deben eliminar tildes ni sustituir la `ñ` para evitar problemas de codificación.
- HTML debe declarar UTF-8 y WordPress debe conservar `charset` y `collate` compatibles con `utf8mb4`.
- La base de datos, tablas, conexiones, importaciones y exportaciones deben usar `utf8mb4` con una intercalación compatible con la versión institucional de MySQL/MariaDB.
- Deben evitarse conversiones manuales repetidas entre juegos de caracteres y funciones de reparación aplicadas sin diagnóstico.
- Toda importación de contenido debe probar palabras como: «Matemáticas», «educación», «niñez», «¿Qué aprenderé?» y «¡Importante!».
- Antes de cerrar un cambio editorial o de datos, se debe buscar evidencia de mojibake, por ejemplo: `Ã`, `Â`, `â€™`, `â€œ`, `â€` o el carácter de reemplazo `�`.

## 4. Convenciones técnicas

- No modificar el núcleo de WordPress ni archivos de terceros instalados mediante paquetes.
- Las personalizaciones deben residir en un tema hijo, plugin propio o mecanismo mantenible definido por una especificación.
- Se debe preferir funcionalidad nativa de WordPress antes de añadir dependencias.
- Cada tema o plugin externo requiere justificación, revisión de mantenimiento, compatibilidad, seguridad, licencia y necesidad real.
- Los identificadores técnicos deben ser estables, descriptivos y consistentes. No deben cambiarse solo por preferencia estética si ya almacenan datos.
- Los textos visibles no deben quedar incrustados de forma que impida su corrección o localización.
- Nunca se deben incluir credenciales, secretos, respaldos, volcados de producción ni datos personales en Git.
- La configuración específica de cada entorno debe mantenerse separada del código versionado.
- No asumir que XAMPP representa exactamente el entorno de producción; toda dependencia de versión debe documentarse y verificarse.

## 5. Arquitectura de contenido

- El contenido debe modelarse según su significado y ciclo de vida, no únicamente según su apariencia visual.
- Antes de crear tipos de contenido, taxonomías o campos, debe existir una definición aprobada de propósito, obligatoriedad y responsables.
- La información oficial debe distinguirse claramente de recursos recomendados, externos o de terceros.
- Todo recurso debe registrar, cuando aplique: título, resumen, audiencia, nivel o ciclo, área matemática, tipo de recurso, procedencia, autoría institucional, fecha, vigencia y responsable de revisión.
- No duplicar archivos o páginas si pueden representarse mediante una única fuente y relaciones o clasificaciones adecuadas.
- Los enlaces y documentos deben tener nombres descriptivos; se deben evitar textos como «clic aquí» o nombres de archivo incomprensibles.

## 6. Roles y flujo editorial

- Aplicar siempre el principio de mínimo privilegio.
- No conceder rol de administración técnica para resolver una necesidad meramente editorial.
- Separar, cuando sea viable, autoría, revisión y publicación.
- Todo contenido oficial debe seguir el flujo aprobado de borrador, revisión, aprobación, publicación, actualización y retiro.
- Los cambios de roles, permisos o estados editoriales requieren una especificación o decisión registrada y pruebas con cada perfil afectado.
- Las cuentas deben ser individuales; no se deben compartir credenciales entre personas.
- Las acciones editoriales relevantes deben conservar trazabilidad cuando la plataforma lo permita.

## 7. Accesibilidad, experiencia y diseño

- Utilizar las skills pasivas `taste-ui-institucional` e `impeccable` durante la definición, revisión y mejora de la interfaz.
- `taste-ui-institucional` orienta el carácter educativo, la confianza pública y la coherencia institucional; `impeccable` complementa la revisión de jerarquía visual, tipografía, color, espaciado, composición, responsive, movimiento, UX copy y consistencia.
- Estas skills son guías de análisis: no autorizan instalaciones, nuevas dependencias, automatizaciones, telemetría, despliegues ni cambios fuera de una especificación aprobada.
- Ante una contradicción, prevalecen la constitución, las especificaciones aprobadas, WCAG 2.2 AA, la identidad validada por GESPRO y las instrucciones explícitas de la persona usuaria.
- La experiencia debe diseñarse primero para las necesidades reales de docentes, asesorías y estudiantes.
- El portal debe ser utilizable con teclado, tecnologías de asistencia, ampliación y dispositivos móviles.
- Se debe mantener jerarquía semántica, foco visible, contraste suficiente, etiquetas comprensibles y textos alternativos pertinentes.
- No se debe comunicar información exclusivamente mediante color, posición, iconos o animación.
- Los documentos descargables también deben cumplir los criterios de accesibilidad definidos para el proyecto.
- Se deben evitar carruseles automáticos, movimiento innecesario, ventanas emergentes intrusivas y patrones que dificulten la lectura.
- Toda decisión visual debe respetar la identidad institucional aprobada y la especificación de accesibilidad.

## 8. Seguridad, privacidad y operación

- Validar y sanear entradas; escapar salidas según el contexto; usar nonces y comprobaciones de capacidad en operaciones de WordPress.
- Mantener WordPress, temas y plugins bajo versiones compatibles y con soporte de seguridad.
- Minimizar la recopilación de datos personales. Toda recopilación debe tener propósito, base institucional, periodo de conservación y acceso definidos.
- No usar datos reales de producción en desarrollo local salvo autorización y anonimización documentadas.
- Los respaldos deben incluir archivos y base de datos, estar protegidos y someterse a pruebas periódicas de restauración.
- Los cambios de alto impacto deben poder revertirse mediante un procedimiento documentado.
- No desplegar directamente en producción sin validación previa, respaldo y autorización institucional.

## 9. Pruebas y Definition of Done

- Cada cambio debe demostrar los criterios de aceptación de su especificación.
- Las pruebas deben cubrir, según corresponda: roles, flujo editorial, contenido, enlaces, búsqueda, formularios, accesibilidad, diseño adaptable, seguridad, rendimiento y codificación UTF-8.
- No considerar terminado un cambio si quedan errores conocidos que incumplen criterios de aceptación.
- La documentación y las instrucciones operativas deben actualizarse junto con el comportamiento que describen.
- Antes de entregar, revisar el cambio completo y confirmar que no se alteraron archivos ajenos al alcance.

## 10. Git y commits

- Antes de ejecutar cualquier `git commit`, es obligatorio leer esta sección completa, aunque el estado de Git ya se haya revisado durante la tarea.
- Revisar `git status` antes y después de trabajar. Los cambios preexistentes pertenecen a otras personas y deben preservarse.
- Cuando la persona usuaria solicite un commit, revisar el estado real de Git antes de redactar el mensaje.
- Antes de confirmar, revisar `git diff --cached --stat` y `git diff --cached --check` para validar el alcance y detectar errores.
- Crear commits pequeños, coherentes y enfocados en una sola intención verificable.
- No mezclar refactorizaciones, formato masivo, contenido y funcionalidad sin necesidad.
- El commit debe describir de forma amplia y clara todos los cambios incluidos en esa iteración, salvo que la persona usuaria delimite otro alcance.
- El encabezado debe usar obligatoriamente el formato exacto `DD-MM-YYYY: descripción amplia y clara`, con la fecha actual al inicio, dos puntos y un espacio. Ejemplo: `18-08-2026: Define el marco SDD y las especificaciones iniciales del portal`.
- Nunca ejecutar `git commit` con un mensaje que omita la fecha o use otro separador, aunque los commits recientes utilicen formatos diferentes.
- Si la persona usuaria solicita un prefijo específico adicional, debe respetarse sin eliminar la fecha obligatoria.
- Cuando exista un identificador de especificación, incluirlo en el cuerpo del commit o en la documentación del cambio.
- No reescribir, aplastar ni eliminar historial compartido sin autorización expresa.
- No crear commits vacíos ni declarar pruebas exitosas si no se ejecutaron.
- La creación de commits requiere que el alcance esté revisado y que la persona usuaria lo haya solicitado o autorizado dentro del flujo de trabajo.
- Después del commit, comprobar el encabezado real con `git log -1 --format=%s`. Si no cumple esta regla y todavía no fue publicado, corregirlo inmediatamente mediante `git commit --amend`.

## 11. Sincronización con GitHub

- Antes de ejecutar cualquier operación de sincronización con GitHub, es obligatorio leer esta sección completa, aunque el estado del repositorio ya se haya revisado durante la tarea.
- No asumir que «sincronizar» significa únicamente `push` o únicamente `pull`.
- Antes de modificar el repositorio local o remoto, revisar como mínimo `git status --short --branch`, la rama activa, los remotos configurados y la rama upstream. Si falta upstream o el destino es ambiguo, pedir confirmación antes de continuar.
- Ejecutar `git fetch` antes de decidir si corresponde integrar cambios, publicar commits o realizar ambas acciones. No inferir divergencia mediante referencias remotas desactualizadas.
- Después del `fetch`, comparar explícitamente la rama local con su upstream e informar cuántos commits está adelantada y atrasada.
- Si existen cambios locales sin confirmar, no ejecutar `pull`, rebase, cambio de rama ni otra operación que pueda mezclarlos o sobrescribirlos. Preservar el trabajo y explicar el bloqueo o solicitar una decisión.
- Si la rama local solo está atrasada y el árbol de trabajo está limpio, preferir una actualización fast-forward mediante `git pull --ff-only`.
- Si existe divergencia, no elegir automáticamente entre merge, rebase, reset o force push. Presentar el estado y solicitar autorización para cualquier estrategia que combine o reescriba historial.
- Ejecutar `push` solamente cuando la persona usuaria haya solicitado publicar o sincronizar con GitHub, los commits locales estén verificados y el destino remoto sea inequívoco.
- Nunca usar `git push --force`, `git push --force-with-lease`, `git reset --hard` ni otra operación destructiva sin solicitud o autorización explícita.
- Después de sincronizar, verificar nuevamente el estado de la rama y confirmar que la relación local/upstream sea la esperada.
- El reporte final debe indicar si se ejecutó `fetch`, `pull`, `push` o una combinación, junto con la rama y el remoto afectados.

## 12. Documentación de decisiones

- Las decisiones que afecten arquitectura, contenido, seguridad, permisos o infraestructura deben quedar registradas.
- Cada decisión debe indicar contexto, alternativa seleccionada, razones, consecuencias y fecha.
- Los supuestos no confirmados deben marcarse como tales y no presentarse como requisitos aprobados.
- Evitar que el README duplique especificaciones extensas; debe orientar hacia la documentación canónica.
- Los cambios de alcance o requisitos deben seguir `docs/CONTROL-CAMBIOS.md`.
- Los riesgos y decisiones relevantes deben registrarse en `docs/REGISTRO-RIESGOS.md` y `docs/REGISTRO-DECISIONES.md`.
