## **Requisitos funcionales**

Cada requisito está refinado y tiene su carpeta con **historia de usuario** (con criterios de aceptación) y **casos de uso**. Los requisitos amplios se dividieron en subrequisitos más pequeños y verificables. La prioridad de cada uno está justificada en Priorización de requisitos.

| ID | Requisito | Prioridad | Casos de uso | Carpeta |
|---|---|---|---|---|
| RF01 | Calendario | Must | CU-01 | RF - 01 |
| RF02 | Consultar detalle de actividad | Must | CU-02 | RF - 02 |
| RF03 | Crear y publicar actividades y avisos | Must | CU-03.1 a CU-03.4 | RF - 03 |
| RF04 | Editar y cancelar actividades y avisos | Must | CU-04.1, CU-04.2 | RF - 04 |
| RF05 | Contactos y horarios | Must | CU-05 | RF - 05 |
| RF06 | Gestión y visualización de líneas de ayuda | Must | CU-06.1 a CU-06.4 | RF - 06 |
| RF07 | Consultar material informativo | Should | CU-07.1, CU-07.2 | RF - 07 |
| RF08 | Gestionar material | Should | CU-08 | RF - 08 |
| RF09 | Fotogalería | Could | CU-09 | RF - 09 |
| RF10 | Tutorías y guías | Could | CU-13 | RF - 10 |
| RF11 | Inicio y cierre de sesión | Must | CU-14 | RF - 11 |

---

# RF01 - Calendario

El sistema mostrará un calendario de las actividades ya publicadas, cuya fecha sea igual o posterior al día actual, indicando nombre, lugar, fecha y hora de cada una.

# RF02 - Consultar detalle de actividad

El sistema deberá permitir al usuario seleccionar una actividad publicada en el calendario para consultar la siguiente información:
* Nombre de la actividad.
* Descripción.
* Fecha y hora de inicio y, cuando corresponda, de finalización.
* Modalidad: presencial, virtual o híbrida.
* Lugar, si es presencial; enlace de acceso, si es virtual; o ambos, si es híbrida.
* Institución u organizador responsable.

# RF03 - Crear y publicar actividades y avisos

El sistema deberá permitir al administrador registrar y publicar actividades y avisos mediante un formulario correspondiente al tipo de publicación. Antes de publicar, el sistema deberá validar los campos obligatorios y la coherencia de los datos. Una vez publicada, cada actividad deberá aparecer en el calendario y cada aviso en el espacio destinado a su consulta.

* **RF03.1 - Crear actividad:** el sistema deberá permitir al administrador registrar una actividad como borrador mediante un formulario con nombre, descripción, fecha y hora, modalidad, lugar o enlace según corresponda, e institución u organizador responsable.
* **RF03.2 - Publicar actividad:** el sistema deberá permitir al administrador publicar una actividad previamente registrada como borrador para que los usuarios puedan consultarla en el calendario.
* **RF03.3 - Crear aviso:** el sistema deberá permitir al administrador registrar un aviso como borrador mediante un formulario con título y contenido.
* **RF03.4 - Publicar aviso:** el sistema deberá permitir al administrador publicar un aviso previamente registrado como borrador para que los usuarios puedan consultarlo en el espacio de avisos.

# RF04 - Editar y cancelar actividades y avisos

* **RF04.1 - Editar actividad o aviso:** el sistema permitirá al administrador autenticado modificar los datos de una actividad o aviso ya publicado (nombre, descripción, fecha, hora, modalidad, lugar o enlace, y organizador).
* **RF04.2 - Cancelar o retirar actividad o aviso:** el sistema permitirá al administrador autenticado marcar una actividad o aviso como cancelado o retirado. Las actividades canceladas seguirán visibles en el calendario con la etiqueta "Cancelada" hasta su fecha original; no se eliminan del sistema.

# RF05 - Contactos y horarios

El sistema permitirá a cualquier usuario, sin necesidad de iniciar sesión, consultar el directorio del Departamento de Orientación y Consejo Educativo, mostrando para cada persona: nombre completo, cargo o área de atención, ubicación física (edificio y planta), horario de atención, y correo institucional o teléfono.

# RF06 - Gestión y visualización de líneas de ayuda

El sistema deberá permitir la consulta y gestión de las líneas de ayuda universitarias, así como de las líneas de disposición general locales, estatales y nacionales, organizadas por ámbito de atención (universitario, local, estatal y nacional). Cada línea pertenece a un solo ámbito.

* **RF06.1 - Consultar líneas de ayuda (usuario):** El sistema permitirá a cualquier usuario, sin necesidad de iniciar sesión, consultar el catálogo de líneas de ayuda agrupado por ámbito. Cada línea mostrará: nombre, institución responsable, número telefónico, descripción del tipo de apoyo que ofrece, horario o disponibilidad, si es gratuita y otros canales de contacto si existen (sitio web o correo).
* **RF06.2 - Acceso rápido a líneas de emergencia (usuario):** El sistema deberá mostrar, de forma visible desde cualquier parte de la página, las líneas que el administrador haya marcado como "destacadas" (emergencia y atención en crisis), sin que el usuario deba entrar al catálogo completo.
* **RF06.3 - Registrar línea de ayuda (administrador):** El sistema permitirá al administrador autenticado registrar una línea de ayuda mediante un formulario con los datos del RF06.1, el ámbito y la marca opcional de "destacada". Antes de guardar, el sistema validará los campos obligatorios (nombre, ámbito, número telefónico, descripción del apoyo y horario) y su correspondencia respecto a los formatos solicitados.
* **RF06.4 - Modificar línea de ayuda (administrador):** El sistema permitirá al administrador autenticado modificar los datos de una línea de ayuda, con las mismas validaciones del RF06.3.
* **RF06.5 - Eliminar línea de ayuda (administrador):** El sistema permitirá al administrador autenticado eliminar una línea de ayuda, previa confirmación explícita. Si la línea está marcada como "destacada", el sistema advertirá que dejará de aparecer en el acceso rápido (RF06.2).

# RF07 - Consultar material informativo

El sistema mostrará a cualquier usuario, sin necesidad de iniciar sesión, el material informativo sobre salud mental que esté publicado, y permitirá seleccionar cualquiera de ellos para consultar sus detalles completos.

* **RF07.1 - Catálogo:** El sistema mostrará los materiales publicados en una lista paginada, ordenada del más reciente al más antiguo. Cada material mostrará título, descripción breve (máximo 150 caracteres), tipo y, si existe, una miniatura.
* **RF07.2 - Filtrar materiales:** El sistema permitirá filtrar el catálogo por tipo (folletos, videos, documentos).
* **RF07.3 - Detalle:** Al seleccionar un material, el sistema mostrará su información completa: título, descripción completa, tipo, temática, autor o fuente, fecha de publicación y redirección a la ubicación del material de origen; y, según el tipo:
    * Video: Reproducción dentro de la página.
    * Folleto: Visualización en la página y opción de descarga.
    * Documento: Opción de descarga y, cuando sea posible, visualización en línea.

# RF08 - Gestionar material

El sistema deberá permitir al administrador registrar nuevos materiales informativos, modificar los materiales registrados y eliminar de la consulta pública los materiales publicados.

# RF09 - Fotogalería

El sistema deberá permitir al administrador gestionar (subir, actualizar y eliminar) imágenes y sus descripciones en la fotogalería de las actividades de salud mental de la Facultad de Matemáticas, así como permitir a los usuarios visualizar dicha galería de forma pública.

# RF10 - Tutorías y guías

El sistema deberá permitir a los usuarios consultar los contactos de apoyo (tutorías) y descargar las guías de carrera.

# RF11 - Inicio y cierre de sesión

El sistema deberá permitir al administrador iniciar y cerrar sesión con sus credenciales para acceder a las funciones de gestión de contenido.

---

## Nivel de cobertura

El prototipo HTML de la entrega 3 se revisó contra los **124 criterios de aceptación** de RF01 a RF11: **105** se cumplen con el flujo normal y **19** con un estado forzado (fallos del servidor o acciones de otra persona que solo se pueden simular). El detalle por requisito y la cobertura de los requisitos no funcionales están en [Cobertura del prototipo](<../../prototipo/COBERTURA.md>).

---

## Cambios respecto a la entrega 2

En el Sprint 3 cada integrante verificó el requisito que refinó en la entrega 2, su historia de usuario y sus casos de uso contra los wireframes y contra los requisitos que dependen de él (issues #70 a #75). Lo encontrado se corrigió en los PR #77 a #80 y #83 y en commits directos para RF01, RF04 y RF05. La verificación de RF01, con sus 20 hallazgos, está en [Verificación RF - 01](<RF - 01/Verificación RF - 01.md>).

| Requisito | Entrega 2 | Entrega 3 |
|---|---|---|
| RF01 | Calendario de "eventos y avisos" con sede; CU-01 mezclaba pasos del estudiante y del administrador | Calendario solo de **actividades** (los avisos quedan en su espacio, como dice RF03); "sede" pasa a "lugar" o "Virtual"; nuevos criterios de actividad cancelada y no disponible; CU-01 queda solo con el estudiante |
| RF02 | Detalle según modalidad | Flujos alternativos de actividad no disponible y error de consulta con "Reintentar" y "Volver al calendario"; criterios de aceptación ampliados |
| RF03 | Cuatro subrequisitos de crear y publicar | Historia de usuario reescrita por escenarios: guardar como borrador, campos obligatorios según la modalidad (lugar, enlace o ambos), revisar y publicar; los borradores no son visibles para el estudiantado; CU-03.1 a CU-03.4 ajustados |
| RF04 | RF04.1 Editar y RF04.2 Cancelar | Criterios numerados CA1 a CA8 en RF04.1 (datos actuales, campos por tipo, cambio de fecha, validación, no editar lo cancelado, solo administrador) y confirmación antes de cancelar en RF04.2 |
| RF05 | Datos de cada persona del directorio | Siete criterios: acceso sin sesión, medios de contacto sin campos vacíos, ficha de detalle, directorio vacío, error de conexión y orden alfabético |
| RF06 | Consulta y gestión en una frase | Se divide en **RF06.1 a RF06.5**: consultar, acceso rápido a líneas destacadas, registrar, modificar y eliminar; se definen los datos de cada línea y las validaciones |
| RF07 | Catálogo y detalle | Se divide en **RF07.1 a RF07.3**: catálogo paginado, filtro por tipo y detalle con lo que se muestra según el tipo |
| RF08 | Agregar, actualizar y retirar | CU-08 reescrito; eliminar un material lo quita del sistema |
| RF09 | Un solo caso de uso | Se separa en **CU-09.1** (gestión por el administrador) y **CU-09.2** (consulta pública), con criterio de visualización de la galería |
| RF10 | Historia de usuario con nombre de RF13 | Historia y caso de uso renombrados a RF10, con criterios de aceptación y flujos de sin registros, error de conexión y guía no disponible |
| RF11 | Historia de usuario con nombre de RF14 | Historia renombrada a RF11; CU-14 con siete flujos alternativos (credenciales inválidas, campos vacíos, bloqueo tras 5 intentos, cancelar, sesión expirada, acceso sin sesión y error de conexión) |

Los requisitos no funcionales no cambiaron en esta entrega: se usaron como criterio para construir y revisar el prototipo ([cobertura](<../../prototipo/COBERTURA.md>)).

---

## Cambios respecto a la entrega 1

| Requisito | Entrega 1 | Entrega 2 |
|---|---|---|
| RF01 | "Catálogo/calendario"; el título mezclaba dos vistas | Se definió como **calendario**. Se agregaron caso de uso, flujos alternativos (sin eventos, error de conexión, actividad modificada) y 7 criterios de aceptación |
| RF02 | Lista de datos sin distinguir modalidad | Se especifica fecha de inicio y de finalización, y qué se muestra según la modalidad: lugar, enlace o ambos |
| RF03 | "Crear y publicar actividades y avisos" en una sola frase | Se dividió en **4 subrequisitos** (crear y publicar, para actividades y para avisos), con estado Borrador, campos por tipo y validación antes de publicar |
| RF04 | "Editar, retirar o cancelar" en una sola frase | Se dividió en **RF04.1 Editar** y **RF04.2 Cancelar**; se definió que lo cancelado no se borra y sigue visible con etiqueta hasta su fecha |
| RF05 | "Contactos y horarios" sin datos definidos | Se definen los datos de cada persona (nombre, cargo, edificio y planta, horario, contacto) y que no requiere iniciar sesión |
| RF06 | Solo consulta de dos líneas fijas (Línea de la Vida y Línea Amiga) | Catálogo organizado por cuatro ámbitos y **gestión por el administrador** (registrar, modificar y eliminar), con 4 casos de uso |
| RF07 | "Material informativo fijo" | El material deja de ser fijo: se gestiona desde RF08. Se separan el catálogo y el detalle, con lo que se muestra según el tipo de material |
| RF08 | "Agregar, actualizar y retirar" | Se precisa que eliminar un material lo quita de la consulta pública |
| RF09 | Solo consulta pública de la fotogalería | Se agregó la **gestión por el administrador** (subir, actualizar y eliminar fotos con su descripción) |
| RF10 | Consultar contactos de tutorías y guías | Se precisa que las guías se descargan; se agregaron caso de uso, historia de usuario y criterios de aceptación |
| RF11 | Iniciar y cerrar sesión | Se agregaron caso de uso, historia de usuario y criterios de aceptación (credenciales inválidas, cierre de sesión, panel protegido) |
| Todos | Historia de usuario dentro de la lista, sin criterios de aceptación ni casos de uso | Cada requisito tiene su carpeta con historia de usuario, criterios de aceptación y casos de uso |
