# Verificación de RF01 - Calendario (issue #70)

Revisado sobre la rama `entrega-3`: `Requisitos funcionales.md`, `RF - 01/Historia de usuario RF - 01.md`, `RF - 01/CU-01.md`, diagrama de casos de uso y wireframes P01, P02, P02b y P02c. Se comparó contra RF02, RF03 y RF04.2, que dependen de RF01.

## Hallazgos

### Requisito

1. **Avisos en el calendario.** RF01 dice que el calendario muestra "eventos y avisos" con nombre, sede, fecha y hora. Pero RF03.3 define el aviso solo con título y contenido (sin sede, fecha ni hora) y RF03 dice que los avisos se publican "en el espacio destinado a su consulta", no en el calendario. Los dos documentos se contradicen. **Se decidió que el calendario muestre solo actividades** (ver la propuesta de cambios).
2. **"Sede" no aplica a actividades virtuales.** RF02 usa "lugar" o "enlace" según la modalidad. Una actividad virtual no tiene sede.
3. **Vocabulario.** RF01 dice "eventos"; RF02, RF03 y RF04 dicen "actividades".
4. **Canceladas.** RF04.2 dice que las actividades canceladas siguen en el calendario con la etiqueta "Cancelada" hasta su fecha, y P02 ya lo muestra, pero RF01 no lo menciona.
5. Prioridad Must: coherente con O1 y O6 de la priorización. Sin cambios.

### Historia de usuario

6. **CA4 duplica RF02 y lo contradice.** CA4 dice que al hacer clic se abre una ventana con nombre, sede, fecha y hora. RF02 (CA1 a CA5) ya define qué pasa al seleccionar una actividad y muestra más campos. El diagrama marca CU-02 como «extend» de CU-01, así que el detalle pertenece a RF02.
7. **CA7 contradice RF04.** Dice "editada o eliminada", pero editar no debería impedir abrirla, y RF04.2 dice que las actividades no se eliminan. RF02 CA6 ya cubre "actividad no disponible".
8. No hay criterio para actividades canceladas (punto 4).
9. El rol "usuario del sistema" es genérico; RF02 y el diagrama usan "estudiante".

### Caso de uso CU-01

10. **Mezcla actores.** El actor es "Usuario principal", pero el paso 4 y los flujos alternativos 4 y 5 son del administrador (ingresar, editar fecha, eliminar). Eso ya está en CU-03.1, CU-04.1 y CU-04.2. En el diagrama CU-01 solo se conecta con el Estudiante.
11. **FA5 contradice RF04.2**: elimina actividades y muestra "Actividad eliminada con éxito"; RF04.2 dice que se cancelan, no se eliminan.
12. **El filtro está en el paso equivocado.** El paso 2 (abrir una actividad) dice "filtrando o mostrando únicamente las actividades cuya fecha sea igual o posterior al día actual"; eso pertenece al paso 1.
13. La precondición dice que el usuario ya entró a la pestaña "Calendario", y el paso 1 es entrar a esa pestaña.
14. El nombre es "Calendario"; en el diagrama es "Consultar calendario".
15. La columna "Acción Actor" de los flujos alternativos contiene condiciones, no acciones. Falta numerar la acción del sistema del paso 4.
16. Trazabilidad apunta a `docs/diagramas de casos de uso/`; la carpeta real es `Requisitos/Diagrama de casos de uso/`.

### Wireframes (Figma)

17. **P02 no muestra la sede en la celda**: solo hora y nombre. CA1 pide nombre, sede, fecha y hora. Opciones: agregar el lugar a la celda, o decir en CA1 que la celda muestra hora y nombre y que el lugar se ve en la vista Lista y en el detalle.
18. P02 muestra dos avisos (16 y 23 de noviembre), lo que depende de la decisión del punto 1.
19. P02b dice "Todavía no hay actividades publicadas para este mes", consistente con CA5. P02c cumple CA6 y agrega "Reintentar". Sin cambios.
20. No hay pantalla de P02 para CA7; el caso queda cubierto por P03c (RF02 CA6) si CA7 se alinea con RF02.

## Propuesta de cambios

Supone la opción recomendada para el punto 1: el calendario muestra solo actividades; los avisos viven en su espacio (RF03).

### RF01 en `Requisitos funcionales.md` y en la historia de usuario

> RF01 - El sistema mostrará un calendario de las actividades ya publicadas, cuya fecha sea igual o posterior al día actual, indicando nombre, lugar, fecha y hora de cada una.

### Historia de usuario

**Como** estudiante de la Facultad de Matemáticas,
**quiero** ver en un calendario los próximos talleres y actividades de bienestar del DOCE,
**para** conocer su nombre, fecha, hora y lugar y enterarme a tiempo sin depender del correo.

**CA1 – Se muestran las actividades próximas**
**Dado** que existen actividades publicadas con fecha igual o posterior al día actual,
**cuando** el usuario entra a la pestaña "Calendario",
**entonces** cada una aparece en el día que le corresponde, con su nombre, hora y lugar (o "Virtual").

**CA2 – No se muestran actividades pasadas** (sin cambios, "evento" pasa a "actividad")

**CA3 – No se muestran borradores** (sin cambios, "evento" pasa a "actividad")

**CA4 – Abrir una actividad**
**Dado** que el calendario muestra al menos una actividad,
**cuando** el usuario la selecciona,
**entonces** el sistema muestra su detalle según RF02.

**CA5 – Calendario sin actividades** (sin cambios, "eventos ni avisos" pasa a "actividades")

**CA6 – Error de conexión** (sin cambios)

**CA7 – Actividad cancelada**
**Dado** que una actividad publicada fue cancelada y su fecha es igual o posterior al día actual,
**cuando** el usuario entra a la pestaña "Calendario",
**entonces** la actividad aparece en su día con la etiqueta "Cancelada".

**CA8 – Actividad no disponible**
**Dado** que una actividad dejó de estar publicada después de que el usuario cargó el calendario,
**cuando** el usuario la selecciona,
**entonces** el sistema lo regresa al calendario y muestra el mensaje "La actividad ya no está disponible".

### CU-01

| Campo | Descripción |
|---|---|
| **Nombre del Caso de Uso** | Consultar calendario |
| **Código del Caso de Uso** | CU-01 |
| **Actor(es)** | Estudiante |
| **Precondición** | El usuario está en cualquier página pública del sistema. No necesita iniciar sesión. |

Objetivo: el usuario consulta en el calendario las actividades publicadas a partir de hoy, con su nombre, fecha, hora y lugar.

Flujo principal

| Acción Actor | Acción Sistema |
|---|---|
| 1. El usuario selecciona la pestaña "Calendario" | 2. El sistema muestra el mes actual con las actividades publicadas cuya fecha sea igual o posterior al día actual, cada una en su día con nombre, hora y lugar. Las canceladas llevan la etiqueta "Cancelada" |
| 3. El usuario cambia de mes o a la vista Lista | 4. El sistema muestra las actividades del periodo elegido con el mismo filtro |
| 5. El usuario selecciona una actividad | 6. El sistema muestra su detalle (extiende a CU-02) |

Flujos alternativos

| Flujo | Condición | Acción Sistema |
|---|---|---|
| FA1 | No hay actividades publicadas a partir de hoy (paso 2) | 1) El calendario aparece vacío<br>2) Debajo se muestra "No hay eventos por mostrar" |
| FA2 | No hay conexión con el servidor (paso 2) | 1) El usuario permanece en la pestaña "Calendario"<br>2) Se muestra "No se pudo conectar con los servidores, intenta de nuevo más tarde" |
| FA3 | La actividad seleccionada dejó de estar publicada (paso 5) | 1) El sistema regresa al calendario<br>2) Se muestra "La actividad ya no está disponible" |

Se quitan el paso 4 y los FA4 y FA5 actuales (los cubren CU-03.1, CU-04.1 y CU-04.2).

Poscondición: el usuario consultó las actividades publicadas a partir de hoy. Frecuencia: cada vez que un usuario consulta el calendario. Trazabilidad: `Requisitos/Diagrama de casos de uso/`.

### Wireframes (Figma)

- P02: agregar el lugar en cada celda de actividad (o aceptar el ajuste de CA1 del punto 17).
- P02: quitar los dos avisos y la leyenda "Aviso", si se aprueba la opción recomendada.

## Comentario para el issue #70

> Revisé RF01, su historia de usuario, CU-01 y los wireframes P01, P02, P02b y P02c.
> Cambios: calendario solo de actividades (los avisos quedan en su espacio, como dice RF03); "sede" pasa a "lugar" o "Virtual"; se agregan los criterios de actividad cancelada (alineado con RF04.2) y de actividad no disponible (alineado con RF02 CA6); CA4 remite a RF02; CU-01 queda solo con el estudiante como actor y sin los pasos del administrador, que ya cubren CU-03 y CU-04; se corrige la ruta del diagrama. En Figma: se agrega el lugar a la celda de P02 y se quitan los avisos.
