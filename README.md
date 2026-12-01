<p align="center">
  <img src="Diseño/banner-readme.svg" alt="Sistema para la gestión del DOCE — Departamento de Orientación y Consejo Educativo, FMAT UADY" width="100%">
</p>

<p align="center">
  Una plataforma web para que los talleres, avisos y apoyos de salud mental de la Facultad de Matemáticas<br>
  <b>lleguen al estudiantado</b> en lugar de perderse en el correo.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-Entrega_3_·_pruebas-F4E9CF?style=flat-square&labelColor=002855" alt="Estado: Entrega 3, pruebas">
  <img src="https://img.shields.io/badge/FMAT-UADY-1F4E8C?style=flat-square&labelColor=002855" alt="FMAT UADY">
  <img src="https://img.shields.io/badge/periodo-ago–dic_2026-1F4E8C?style=flat-square&labelColor=002855" alt="Periodo agosto a diciembre 2026">
</p>

<p align="center">
  <a href="#el-problema">El problema</a> ·
  <a href="#qué-incluye">Qué incluye</a> ·
  <a href="#pruébalo">Pruébalo</a> ·
  <a href="#estado-del-proyecto">Estado</a> ·
  <a href="#documentación">Documentación</a> ·
  <a href="#equipo">Equipo</a>
</p>

<br>

## El problema

Hoy las convocatorias del DOCE se envían por correo institucional. Entre tantos mensajes,
**los avisos se pierden** y muchas personas no se enteran de las actividades a tiempo.

> [!NOTE]
> **Nuestra propuesta:** un solo lugar donde consultar el calendario de actividades, los contactos
> de orientación y el material de salud mental, y donde el personal del DOCE pueda publicar
> y actualizar todo sin depender del correo.

## Qué incluye

**Para la comunidad estudiantil**, sin necesidad de iniciar sesión:

| Sección | Qué se puede hacer |
|---|---|
| Calendario | Ver las actividades y avisos publicados a partir de hoy, con su sede, fecha y hora |
| Detalle de actividad | Consultar la descripción, la modalidad (presencial, virtual o híbrida), el lugar o enlace y quién organiza |
| Directorio | Saber a quién acudir: nombre, cargo, ubicación, horario y contacto del personal de orientación |
| Líneas de ayuda | Consultar las líneas universitarias, locales, estatales y nacionales, siempre a la vista |
| Material informativo | Revisar folletos, videos y documentos sobre salud mental |
| Fotogalería | Ver las fotos de las actividades realizadas |
| Tutorías y guías | Consultar los contactos de tutoría y descargar las guías de carrera |

**Para el personal del DOCE**, con inicio de sesión:

| Función | Qué se puede hacer |
|---|---|
| Actividades y avisos | Crear, revisar, publicar, editar y cancelar |
| Líneas de ayuda | Registrar, modificar y eliminar |
| Material informativo | Agregar, actualizar y retirar |
| Fotogalería | Subir, editar y eliminar fotos con su descripción |

## Pruébalo

> [!TIP]
> **[Abrir el prototipo](https://prototipodoce.netlify.app/#/inicio)**. Para entrar al panel del personal usa `admin@doce.uady.mx` / `Doce2026` (datos de ejemplo).

También se abre sin internet con doble clic en [`prototipo/index.html`](prototipo/README.md).

## Resultados de la prueba de usabilidad

Prueba remota del 25 al 28 de noviembre de 2026 con **14 estudiantes** y la **coordinación del DOCE**. Detalle en el [reporte](<Pruebas de usabilidad/Reporte de la prueba de usabilidad.md>).

| Perfil | Resultado |
|---|---|
| Estudiantes | **84 %** de los apartados sin dificultad (93 % con o sin dificultad) · SUS promedio **83.9** (excelente) |
| Coordinación del DOCE | **2 de 8** apartados completados: el panel de administración necesita accesos directos a las tareas frecuentes |

Las 13 mejoras priorizadas que salen de la prueba están en la sección 9 del reporte.

## Estado del proyecto

| Etapa | Estado |
|---|---|
| **Entrega 1** — Propuesta, problemática y objetivos | Entregada |
| **Entrega 2** — Requisitos, casos de uso, historias de usuario, bocetos, wireframes y prototipo | Entregada |
| **Entrega 3** — Verificación de requisitos, prototipo HTML y prueba de usabilidad | Entregada |

## Documentación

Organizada según las secciones de la lista de cotejo.

| Sección | Documento | Contenido |
|---|---|---|
| Producto | [Propuesta](<docs/propuesta.md>) | Problemática, objetivos y usuarios (entrega 1) |
| | [Producto](<docs/producto.md>) | Evolución del producto, usuarios (perfil, personas y escenarios) e innovación |
| Requisitos | [Requisitos funcionales](<Requisitos/Requisitos funcionales>) | RF01 a RF11 con historia de usuario, criterios de aceptación, casos de uso, nivel de cobertura y cambios por entrega |
| | [Requisitos no funcionales](<Requisitos/Requisitos no funcionales>) | RNF01 a RNF06 con su criterio medible |
| | [Priorización](<Requisitos/Priorización de requisitos.md>) | Clasificación MoSCoW y dependencias |
| | [Diagrama de casos de uso](<Requisitos/Diagrama de casos de uso>) | Actores y casos de uso del sistema |
| Diseño | [Bocetos](<Diseño/Bocetos>) | Una carpeta por requisito, con sus estados |
| | [Guías de diseño](<Diseño/Guías y herramientas de diseño.md>) | Paleta 1c, tipografía, accesibilidad y herramientas |
| | [Wireframes](<Diseño/Wireframes/Wireframes y prototipo.md>) | Wireframes y prototipo en [Figma](https://www.figma.com/design/qplL37YMxA1qUtEYYCtmRH/Wireframe-definitivo) (entrega 2) |
| | [Prototipo HTML](prototipo/README.md) | Prototipo navegable, su [cobertura](prototipo/COBERTURA.md) contra los 124 criterios de aceptación y sus [decisiones](prototipo/DECISIONES.md) |
| | [Logotipo](<Diseño/Logotipo>) | Logotipo vectorizado y versiones a una tinta |
| Pruebas | [Guía de la prueba de usabilidad](<Pruebas de usabilidad/Guía de la prueba de usabilidad.md>) | Objetivo, participantes, apartados, protocolo y encuesta |
| | [Reporte de la prueba de usabilidad](<Pruebas de usabilidad/Reporte de la prueba de usabilidad.md>) | Resultados por apartado, SUS por perfil, cumplimiento de RNF01 y mejoras priorizadas |
| Proceso | [Descripción del proceso](<docs/proceso/Descripción del proceso.md>) | Scrum, roles y los tres sprints |
| | [Gestión del proceso](<docs/proceso/Gestión del proceso.md>) | Herramientas, recorrido de una tarea y seguimiento |
| | [Backlog Sprint 3](<docs/proceso/Backlog Sprint 3.md>) | Issues, responsables y fechas del Sprint 3 |
| | [Bitácoras](<docs/proceso/bitácoras>) | Reuniones del equipo y con la clienta |
| | [Métrica de contribución](<docs/roles y metas/metrica-contribucion-individual.md>) | Metas por integrante, evidencia y acumulado |
| | [To-do de la entrega 3](<docs/roles y metas/to-do-entrega-3.md>) | Cada punto de la lista de cotejo |
| Competencias | [Competencias](<docs/competencias>) | Competencias genéricas y específicas por entrega |
| | [Crítica constructiva al curso](<docs/competencias/Crítica constructiva al curso.md>) | Actividades a mejorar y propuestas alternativas |
| Otros | [Referencias](<docs/bibliografía>) | Referencias bibliográficas |
| | [Historial de prompts](<docs/Claude>) | Instrucciones usadas con Claude y skills de diseño |

**Videos de presentación:** [entrega 2](https://youtu.be/VTZ2iUp1qRs?si=Mxc6zNCrfXF_YfDs) · [entrega 3](https://youtu.be/a4lyQ8qRpnk).

## Equipo

| Integrante | Rol |
|---|---|
| Sofía Anael Barreiro Urcelay | Líder |
| Gabriel Eduardo Estrada Rejón | Integrante |
| Jennyfer Estefania Chan Tun | Integrante |
| Daniel Isai Yah Ku | Integrante |
| Jahzeel Alfonso Canul Ventura | Integrante |
| Rafael Jesús Jiménez Pereira | Integrante |

<br>

<p align="center">
  <sub>Proyecto integrador de <b>Fundamentos de Ingeniería de Software</b> · Facultad de Matemáticas, UADY · Agosto–diciembre 2026</sub>
</p>
