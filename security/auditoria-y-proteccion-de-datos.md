# Auditoría, trazabilidad y protección de datos de participantes menores de edad

## 1. Objetivo y alcance

Este documento reúne los controles de seguridad y auditoría que debe cumplir la plataforma ChuspaOlimpiada. Los participantes de la Olimpiada Científica de la Facultad Nacional de Ingeniería (FNI) son estudiantes de secundaria, en su mayoría menores de edad, por lo que sus datos personales requieren protección especial.

**Estado:** el proyecto está en etapa de documentación y aún no tiene tecnología definida. Lo descrito aquí es el comportamiento esperado del sistema, no funcionalidad implementada. Los detalles técnicos (algoritmos, herramientas) se definirán cuando se elija la arquitectura (ver [arquitectura.md](../docs/arquitectura.md)).

**Origen de cada regla.** En las tablas, la columna *Origen* indica de dónde sale cada punto:

- **Repositorio:** ya está en la documentación del proyecto.
- **#30 / requisitos:** viene de la issue #30 o del documento de requisitos original, y no figura todavía en `docs/`.
- **Propuesta:** no está definido oficialmente y debe ser confirmado por los responsables de la Olimpiada.

## 2. Requerimientos relacionados

| ID | Descripción | Fuente |
|---|---|---|
| RNF-001 | Proteger los datos personales de los participantes menores de edad. | [requerimientos.md](../docs/requerimientos.md) |
| RNF-002 | Registrar quién y cuándo crea o modifica cada inscripción. | [requerimientos.md](../docs/requerimientos.md) |
| RNF-003 | Restringir el acceso a la información y a las acciones según el rol del usuario. | [requerimientos.md](../docs/requerimientos.md) |
| RF-003 | Validar identidad y grado, y detectar inscripciones duplicadas en una misma área. | [requerimientos.md](../docs/requerimientos.md) |

Todos figuran como *Pendiente* en `requerimientos.md`.

## 3. Prevención de fraude: documento de identidad duplicado

| Regla | Origen | Estado |
|---|---|---|
| El sistema bloquea el registro de dos participantes con el mismo documento de identidad (cédula). | #30 / requisitos (sección 6: prevención de fraude) | Pendiente |
| Se detectan inscripciones duplicadas dentro de una misma área. | Repositorio (RF-003) | Pendiente |
| La validación se realiza antes de procesar el pago. | Repositorio ([inscripciones.md](../docs/inscripciones.md): el sistema verifica identidad y duplicados antes del pago) | Pendiente |

**Conflicto por resolver.** RF-003 solo menciona duplicados *en una misma área*, e [inscripciones.md](../docs/inscripciones.md) propone detectar la combinación estudiante + edición + área. La #30 pide bloquear el documento de identidad en todo el sistema. Hay que decidir cuál regla aplica y actualizar RF-003.

**Mensaje de rechazo (propuesta).** [inscripciones.md](../docs/inscripciones.md) propone mostrar el registro existente. Por privacidad, se propone mostrarlo solo al Tutor responsable o al Administrador, y a otros usuarios únicamente informarles que el documento ya está registrado.

## 4. Control de acceso por rol

| Rol | Acceso | Origen |
|---|---|---|
| Tutor | Solo los participantes bajo su responsabilidad: inscripciones, comprobantes y certificados digitales. | #30 / requisitos; [resultados-y-certificacion.md](../docs/resultados-y-certificacion.md) para certificados |
| Coordinador | Participantes, horarios y comunicaciones de las áreas que tiene asignadas. | #30 / requisitos |
| Administrador | Los datos necesarios para la administración de la plataforma, sujetos a controles de acceso. | #30 / requisitos; [glosario.md](../docs/glosario.md) |
| Evaluador | Registra las notas ([calificaciones.md](../docs/calificaciones.md)). Su acceso a datos personales no está definido. | Repositorio; pendiente |

Reglas del repositorio ([resultados-y-certificacion.md](../docs/resultados-y-certificacion.md), sección 5):

- Las operaciones se restringen según el rol del usuario.
- Las modificaciones de resultados solo las realizan usuarios autorizados.
- Se evita la descarga de certificados y planillas por usuarios no autorizados.

Regla de la #30: un Tutor no puede ver ni modificar participantes de otro Tutor.

**Pendiente.** RNF-003 nombra solo tres roles (Tutor, Coordinador, Administrador), pero la documentación también usa el Evaluador. Hay que decidir si es un rol del sistema y qué puede ver.

## 5. Protección de datos de menores

Principios que ya están en la documentación:

- Los resultados publicados no incluyen datos personales innecesarios ni cuya difusión no esté autorizada ([publicacion-de-notas.md](../docs/publicacion-de-notas.md)).
- Las planillas de Ingreso Libre contienen únicamente la información necesaria para el procedimiento institucional ([resultados-y-certificacion.md](../docs/resultados-y-certificacion.md)).
- El comprobante de inscripción se consulta o descarga con protección de datos personales ([inscripciones.md](../docs/inscripciones.md)).
- Los estudiantes menores de edad deben contar con la autorización de su padre, madre o tutor ([REGULATION.md](../docs/REGULATION.md)).

### Datos públicos y restringidos (propuesta)

La #30 pide definir qué datos se muestran públicamente y cuáles no. No existe una lista oficial; esta es una propuesta:

| Dato | Visibilidad propuesta |
|---|---|
| Área, grado, nivel o categoría | Público en los resultados oficiales |
| Posición y calificación final | Público en los resultados oficiales |
| Nombre del participante | Público solo si la organización lo autoriza |
| Unidad educativa | Público solo si la organización lo autoriza |
| Documento de identidad | Restringido. Aparece en las planillas de Ingreso Libre, pero nunca en publicaciones |
| Datos de contacto | Restringido: Tutor responsable y Administrador |
| Comprobantes y estado de pago | Restringido: Tutor responsable y Administrador |

## 6. Registro de acciones (auditoría)

| Evento | Qué se registra | Origen |
|---|---|---|
| Creación o modificación de una inscripción | Quién y cuándo | RNF-002 |
| Cambio en una calificación | Quién, cuándo y qué cambió | [calificaciones.md](../docs/calificaciones.md) |
| Modificación de resultados | Quién y cuándo | [resultados-y-certificacion.md](../docs/resultados-y-certificacion.md) |
| Publicación de resultados oficiales | Fecha y usuario responsable | [resultados-y-certificacion.md](../docs/resultados-y-certificacion.md) |
| Generación y modificación de planillas de Ingreso Libre | Generación y cambios realizados | [resultados-y-certificacion.md](../docs/resultados-y-certificacion.md) |
| Incidentes durante las pruebas | Prueba, área, fecha, hecho observado y responsables de informar | [reglas-sanciones.md](../docs/reglas-sanciones.md) |

Propuestas:

- Cada registro de auditoría guarda como mínimo: usuario, fecha y hora, acción, registro afectado y, si corresponde, el valor anterior y el nuevo.
- Los usuarios comunes no pueden editar ni eliminar registros de auditoría.
- La consulta de auditoría corresponde al Administrador.

## 7. Autenticación y sesiones (propuesta)

Estos puntos vienen de la #30 y no están en la documentación base:

- Las contraseñas se almacenan cifradas con un algoritmo de hash seguro, nunca en texto plano.
- Las sesiones expiran tras un periodo de inactividad.

## 8. Aspectos pendientes de definición

| Aspecto | Qué falta decidir |
|---|---|
| Regla de duplicados | Documento de identidad global, o estudiante + edición + área (sección 3). |
| Estudiantes sin cédula | Qué documento se usa. |
| Rol Evaluador | Si es un rol del sistema y qué datos puede ver. |
| Datos públicos | Qué datos se publican en los resultados oficiales. |
| Consentimiento | Si hace falta autorización del padre, madre o tutor para publicar nombres. |
| Sesiones | Tiempo de expiración por inactividad. |
| Conservación | Cuánto tiempo se guardan los registros de auditoría. |

## 9. Estado de los controles

| Control | Estado |
|---|---|
| Bloqueo de documento de identidad duplicado | Pendiente |
| Control de acceso por rol | Pendiente |
| Protección de datos de menores | Pendiente |
| Registro de auditoría | Pendiente |
| Contraseñas y sesiones | Pendiente |

## 10. Documentos relacionados

- [SECURITY.md](SECURITY.md): política de reporte de vulnerabilidades. Este documento no la reemplaza; trata de los controles de auditoría y protección de datos que debe cumplir la plataforma.
- [requerimientos.md](../docs/requerimientos.md): RNF-001, RNF-002 y RNF-003.
- [arquitectura.md](../docs/arquitectura.md): aquí se definirá la tecnología con la que se implementarán estos controles.
- `tests/casos/no-funcionales/seguridad/`: carpeta donde podrán ubicarse las pruebas de seguridad cuando exista código.
