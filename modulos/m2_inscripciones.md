 equipo-2-Pamela

# Módulo 2: Inscripciones

## Información del Equipo

- **Equipo:** 2
- **Módulo:** Inscripciones
- **Integrantes:**
  - Pamela Concepción Abasolo Díaz
  - Héctor Jesús García Monroy
  - Kevin Alejandro Nabor Matías
  - Santiago Cuevas Sánchez

---

## 1. Resumen

El Módulo de Inscripciones se encarga de gestionar el proceso de registro y asignación de materias para los alumnos dentro del Sistema de Control Escolar.

Permite consultar la oferta académica, seleccionar materias y grupos, validar los requisitos necesarios para realizar una inscripción, verificar la disponibilidad de cupos, evitar traslapes de horarios y generar los comprobantes correspondientes.

Asimismo, permite consultar el estado de una inscripción o reinscripción y generar reportes de alumnos inscritos para los usuarios autorizados.

El módulo trabaja en conjunto con Periodos escolares, Alumnos, Materias y Aulas/Grupos para obtener la información necesaria durante el proceso de inscripción.

## 2. Objetivo y Alcance

### 2.1. Objetivo general

Automatizar el proceso de inscripción y reinscripción de alumnos, garantizando que el registro de materias y grupos se realice de manera organizada, segura y sin duplicidades.

### 2.2. Objetivos específicos

- Permitir la consulta de la oferta académica disponible.
- Facilitar la selección preliminar de materias y grupos.
- Verificar las fechas y condiciones habilitadas para la inscripción.
- Validar los requisitos académicos de las materias seleccionadas.
- Comprobar la disponibilidad de cupos por grupo.
- Detectar conflictos de horario.
- Registrar y confirmar las inscripciones.
- Generar comprobantes de inscripción.
- Permitir consultar el estado de las inscripciones y reinscripciones.
- Proporcionar reportes de alumnos inscritos a los usuarios autorizados.

### 2.3. Alcance

El módulo comprende las siguientes funcionalidades:

1. Consulta de la oferta académica del periodo escolar.
2. Selección temporal de materias y grupos.
3. Confirmación de la inscripción.
4. Validación de la ventana y, cuando corresponda, del turno de inscripción.
5. Validación de requisitos académicos.
6. Validación de cupos disponibles.
7. Validación de traslapes de horario.
8. Descarga del comprobante de inscripción.
9. Consulta del estado de inscripción o reinscripción.
10. Consulta de reportes de alumnos inscritos.

### 2.4. Relación con otros módulos

| Módulo | Información o funcionalidad relacionada |
|---|---|
| Periodos escolares | Proporciona el periodo vigente y las ventanas habilitadas para realizar inscripciones. |
| Alumnos | Proporciona la información del alumno y su situación académica. |
| Materias | Proporciona los datos de las materias, sus características y prerrequisitos. |
| Aulas/Grupos | Proporciona los grupos ofertados, horarios, profesores asignados y capacidades disponibles. |
| Registro de calificaciones | Proporciona información académica oficial necesaria para validar los requisitos de inscripción, según la integración acordada. |
| Calendario de exámenes | Puede utilizar la carga académica confirmada del alumno para consultar sus evaluaciones correspondientes. |

La asignación de aulas, horarios y profesores a los grupos no corresponde directamente al Módulo de Inscripciones.

## 3. Actores

| Actor | Descripción y funciones |
|---|---|
| Alumno | Consulta la oferta académica, selecciona materias y grupos, confirma su inscripción o reinscripción, descarga comprobantes y consulta el estado de sus trámites. |
| Personal de control escolar | Consulta reportes de alumnos inscritos y realiza las operaciones que su rol tenga autorizadas. |
| Coordinador académico | Consulta información académica y reportes cuando cuenta con los permisos correspondientes. |

### 3.1. Validaciones automáticas

El sistema realiza verificaciones de manera automática durante el proceso de inscripción:

- Consulta de la vigencia del periodo escolar.
- Verificación de la ventana de inscripción.
- Validación del turno, cuando exista una regla institucional aplicable.
- Comprobación de requisitos académicos.
- Verificación de cupos disponibles.
- Identificación de traslapes de horario.
- Prevención de inscripciones duplicadas.
- Registro consistente de la inscripción y sus grupos.

Estas validaciones son responsabilidades internas del sistema y no representan un actor humano adicional.

## 4. Requerimientos Funcionales (RF)

### RF01. Consultar oferta académica

El sistema debe permitir que el Alumno consulte las materias y grupos ofertados durante el periodo escolar correspondiente.

La consulta debe mostrar, cuando estén disponibles:

- Clave y nombre de la materia.
- Grupo.
- Profesor asignado.
- Días y horarios.
- Cupo total y disponibilidad.
- Periodo escolar correspondiente.

### RF02. Seleccionar materias

El sistema debe permitir que el Alumno agregue o elimine materias y grupos de una selección preliminar.

Debe impedir que se agregue dos veces el mismo grupo o que se seleccione una misma materia en grupos diferentes dentro de una sola inscripción, de acuerdo con las reglas académicas establecidas.

La selección preliminar no representa una inscripción confirmada ni garantiza la reserva definitiva de cupo.

### RF03. Confirmar inscripción

El sistema debe permitir que el Alumno confirme su selección de materias y grupos, siempre que se cumplan las validaciones correspondientes.

Al confirmar una inscripción, el sistema debe:

- Comprobar que el periodo y la ventana permitan realizar el trámite.
- Verificar los requisitos académicos.
- Validar los cupos disponibles.
- Comprobar que no existan conflictos de horario.
- Registrar los datos de la inscripción.
- Asociar los grupos seleccionados.
- Generar un folio de identificación.
- Mostrar el resultado al Alumno.

El registro debe garantizar la consistencia de la información y evitar inscripciones parcialmente confirmadas.

### RF04. Verificar ventana y turno de inscripción

El sistema debe verificar que la solicitud se realice durante una ventana de inscripción habilitada por el Módulo de Periodos escolares.

Cuando exista una política institucional de turnos, también deberá comprobar que el Alumno pueda realizar su inscripción en el momento solicitado.

La ventana de inscripción no debe confundirse con la ventana de captura de calificaciones.

### RF05. Validar requisitos académicos

El sistema debe verificar que el Alumno cumpla los requisitos necesarios para inscribir las materias seleccionadas.

La validación debe considerar los prerrequisitos definidos en el plan de estudios y los resultados académicos oficiales del Alumno.

Cuando un requisito no se cumpla, el sistema debe mostrar la materia correspondiente y el motivo del incumplimiento.

### RF06. Validar cupo disponible

El sistema debe comprobar que los grupos seleccionados cuenten con disponibilidad.

La cantidad de alumnos inscritos no debe superar la capacidad establecida para cada grupo.

Durante la confirmación, el sistema debe evitar que dos operaciones simultáneas provoquen sobrecupos.

### RF07. Validar traslape de horario

El sistema debe verificar que los horarios de los grupos seleccionados no presenten conflictos.

Existe traslape cuando dos clases se programan el mismo día y sus intervalos de horario coinciden parcial o totalmente.

Cuando se detecte un conflicto, el sistema debe informar qué grupos presentan el traslape.

### RF08. Descargar comprobante

El sistema debe permitir que el Alumno descargue el comprobante de una inscripción confirmada.

El comprobante debe contener la información correspondiente al trámite, incluyendo folio, periodo escolar, materias y grupos registrados.

La descarga debe estar disponible únicamente para el Alumno propietario de la inscripción o para usuarios que cuenten con los permisos correspondientes.

### RF09. Consultar estado de inscripción o reinscripción

El sistema debe permitir que el Alumno consulte el estado de su trámite.

La consulta debe mostrar la información disponible de la inscripción, incluyendo folio, fecha, estado y grupos asociados.

Cuando no exista un registro para el periodo consultado, el sistema debe informar que no se encontró una inscripción.

### RF10. Consultar reporte de inscritos

El sistema debe permitir que los usuarios autorizados consulten reportes de alumnos inscritos.

Los reportes podrán incluir filtros por:

- Periodo escolar.
- Materia.
- Grupo.

El sistema debe verificar los permisos del usuario antes de proporcionar la información.

---

## 5. Diagramas UML

Los siguientes diagramas representan las funcionalidades, interacciones, procesos y componentes del Módulo de Inscripciones.

El código fuente de cada diagrama se encuentra almacenado en un archivo independiente con extensión `.wsd`.

En este documento únicamente se incluyen las referencias al código fuente y las imágenes correspondientes, de acuerdo con las indicaciones del profesor.

### 5.1. Diagrama de casos de uso

El diagrama representa los diez casos de uso del Módulo de Inscripciones y los actores que interactúan con sus funcionalidades.

También muestra las relaciones de inclusión entre la confirmación de una inscripción y las validaciones necesarias para realizarla.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcu.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcu.wsd)

**Diagrama:**

![Diagrama de casos de uso de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcu.png)

---

### 5.2. Diagramas de secuencia

Los diagramas de secuencia representan las interacciones entre los actores, las interfaces del sistema, los componentes de control y las entidades que participan en cada caso de uso.

#### 5.2.1. CU01 — Consultar oferta académica

Este diagrama muestra la consulta del periodo escolar vigente y la recuperación de la información de materias, grupos, horarios y cupos disponibles.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu01.wsd)

**Diagrama:**

![Diagrama de secuencia CU01](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu01.png)

#### 5.2.2. CU02 — Seleccionar materias

Este diagrama representa el proceso mediante el cual el Alumno agrega o elimina grupos de su selección preliminar.

También muestra la verificación de grupos y materias duplicadas.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu02.wsd)

**Diagrama:**

![Diagrama de secuencia CU02](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu02.png)

#### 5.2.3. CU03 — Confirmar inscripción

Este diagrama representa la confirmación definitiva del trámite.

Se muestran las validaciones de ventana y turno, requisitos académicos, cupos y traslapes de horario, así como el registro de la inscripción y la generación del folio.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu03.wsd)

**Diagrama:**

![Diagrama de secuencia CU03](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu03.png)

#### 5.2.4. CU04 — Verificar ventana y turno de inscripción

Este diagrama representa la consulta del periodo escolar activo y la verificación de las fechas habilitadas para realizar una inscripción.

La información de la ventana se obtiene del Módulo de Periodos escolares.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu04.wsd)

**Diagrama:**

![Diagrama de secuencia CU04](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu04.png)

#### 5.2.5. CU05 — Validar requisitos académicos

Este diagrama muestra la consulta del historial académico oficial del Alumno y la comparación de las materias aprobadas con los prerrequisitos necesarios.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu05.wsd)

**Diagrama:**

![Diagrama de secuencia CU05](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu05.png)

#### 5.2.6. CU06 — Validar cupo disponible

Este diagrama representa la consulta de los cupos de los grupos y la verificación de los alumnos inscritos para determinar si existe disponibilidad.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu06.wsd)

**Diagrama:**

![Diagrama de secuencia CU06](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu06.png)

#### 5.2.7. CU07 — Validar traslape de horario

Este diagrama muestra la comparación de los horarios de los grupos seleccionados para determinar si existen conflictos entre clases.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu07.wsd)

**Diagrama:**

![Diagrama de secuencia CU07](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu07.png)

#### 5.2.8. CU08 — Descargar comprobante

Este diagrama representa la búsqueda de una inscripción confirmada y la generación del comprobante correspondiente.

También contempla la verificación de que el trámite pertenezca al Alumno solicitante.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu08.wsd)

**Diagrama:**

![Diagrama de secuencia CU08](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu08.png)

#### 5.2.9. CU09 — Consultar estado de inscripción o reinscripción

Este diagrama muestra la consulta del trámite de inscripción o reinscripción correspondiente al Alumno y al periodo escolar seleccionado.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu09.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu09.wsd)

**Diagrama:**

![Diagrama de secuencia CU09](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu09.png)

#### 5.2.10. CU10 — Consultar reporte de inscritos

Este diagrama representa la solicitud de un reporte, la validación de permisos y la recuperación de la información de alumnos inscritos.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu10.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu10.wsd)

**Diagrama:**

![Diagrama de secuencia CU10](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu10.png)

---

### 5.3. Diagramas de actividades

Los diagramas de actividades representan el flujo de cada caso de uso, mostrando las acciones, decisiones y resultados posibles durante la ejecución de los procesos.

#### 5.3.1. CU01 — Consultar oferta académica

Representa el proceso de consulta del periodo escolar, recuperación de grupos y presentación de la oferta académica.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu01.wsd)

**Diagrama:**

![Diagrama de actividades CU01](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu01.png)

#### 5.3.2. CU02 — Seleccionar materias

Representa el proceso de selección preliminar de grupos y la verificación de duplicados.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu02.wsd)

**Diagrama:**

![Diagrama de actividades CU02](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu02.png)

#### 5.3.3. CU03 — Confirmar inscripción

Representa las validaciones necesarias para confirmar una inscripción y registrar los grupos seleccionados.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu03.wsd)

**Diagrama:**

![Diagrama de actividades CU03](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu03.png)

#### 5.3.4. CU04 — Verificar ventana y turno de inscripción

Representa la validación del periodo vigente y de las fechas y condiciones habilitadas para realizar una inscripción.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu04.wsd)

**Diagrama:**

![Diagrama de actividades CU04](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu04.png)

#### 5.3.5. CU05 — Validar requisitos académicos

Representa la consulta del historial académico y la comprobación de los prerrequisitos de las materias seleccionadas.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu05.wsd)

**Diagrama:**

![Diagrama de actividades CU05](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu05.png)

#### 5.3.6. CU06 — Validar cupo disponible

Representa la verificación de la capacidad de los grupos y la cantidad de alumnos inscritos.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu06.wsd)

**Diagrama:**

![Diagrama de actividades CU06](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu06.png)

#### 5.3.7. CU07 — Validar traslape de horario

Representa la comparación de días y horarios de los grupos seleccionados para identificar conflictos.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu07.wsd)

**Diagrama:**

![Diagrama de actividades CU07](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu07.png)

#### 5.3.8. CU08 — Descargar comprobante

Representa la validación de una inscripción confirmada y la generación del comprobante correspondiente.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu08.wsd)

**Diagrama:**

![Diagrama de actividades CU08](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu08.png)

#### 5.3.9. CU09 — Consultar estado de inscripción o reinscripción

Representa la búsqueda del trámite y la consulta de su estado, folio y grupos asociados.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu09.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu09.wsd)

**Diagrama:**

![Diagrama de actividades CU09](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu09.png)

#### 5.3.10. CU10 — Consultar reporte de inscritos

Representa la validación de permisos y la generación del reporte de alumnos inscritos.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu10.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu10.wsd)

**Diagrama:**

![Diagrama de actividades CU10](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu10.png)

---

### 5.4. Diagrama de componentes

El diagrama de componentes representa la organización interna del Módulo de Inscripciones y las relaciones con los demás módulos que proporcionan información necesaria durante el proceso de inscripción.

Permite identificar las dependencias relacionadas con la oferta académica, las validaciones, el registro de inscripciones y la generación de comprobantes.

**Código fuente:**

[../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dco.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dco.wsd)

**Diagrama:**

![Diagrama de componentes de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dco.png)

---

### 5.5. Diagramas de estados

**Pendiente de incorporación.**

Los diagramas de estados representarán el ciclo de vida de los objetos relevantes para el Módulo de Inscripciones.

Las referencias a los archivos `.wsd` y `.png` se incorporarán cuando los diagramas estén disponibles en el repositorio.

### 5.6. Diagrama de clases

**Pendiente de incorporación.**

El diagrama de clases representará las entidades principales del módulo, sus atributos, operaciones y relaciones.

Se agregará la referencia al código fuente y a su representación gráfica cuando los archivos correspondientes estén disponibles.

---
## 6. Requerimientos No Funcionales (RNF)

### RNF01. Usabilidad

La interfaz debe ser intuitiva y permitir que el Alumno complete el proceso de inscripción mediante pasos claros y organizados.

### RNF02. Rendimiento

El sistema debe proporcionar tiempos de respuesta adecuados durante la consulta de la oferta académica, las validaciones y la confirmación de inscripciones.

### RNF03. Integridad de datos

El sistema debe garantizar que no existan inscripciones duplicadas, registros inconsistentes o sobrecupos provocados por operaciones simultáneas.

### RNF04. Disponibilidad

El módulo debe encontrarse disponible durante las ventanas oficiales de inscripción establecidas por la institución.

### RNF05. Compatibilidad

La interfaz debe ser accesible y funcional desde navegadores web modernos, como Google Chrome, Mozilla Firefox y Microsoft Edge.

### RNF06. Seguridad

El sistema debe verificar la identidad de los usuarios y controlar el acceso a las funciones de inscripción, consulta de comprobantes y generación de reportes de acuerdo con los permisos correspondientes.

## 7. Glosario y abreviaturas

| Término | Descripción |
|---|---|
| Alumno | Usuario que realiza el proceso de inscripción o reinscripción. |
| Materia | Unidad académica que el Alumno puede inscribir. |
| Grupo | Oferta específica de una materia que cuenta con horario, capacidad y profesor asignado. |
| Inscripción | Registro del Alumno en uno o varios grupos durante un periodo escolar. |
| Reinscripción | Proceso mediante el cual un Alumno continúa sus estudios en un nuevo periodo escolar. |
| Periodo escolar | Intervalo académico en el que se desarrollan las actividades escolares. |
| Ventana de inscripción | Intervalo habilitado para realizar los trámites de inscripción. |
| Ventana de captura | Intervalo habilitado para registrar calificaciones; es diferente de la ventana de inscripción. |
| Cupo | Capacidad máxima de alumnos que pueden registrarse en un grupo. |
| Traslape de horario | Coincidencia parcial o total entre los horarios de dos grupos. |
| Folio | Identificador asociado al registro de una inscripción. |
| RF | Requerimiento funcional. |
| RNF | Requerimiento no funcional. |
| CU | Caso de uso. |
| UML | Lenguaje Unificado de Modelado. |
| BD | Base de datos. |
| UI | Interfaz de usuario. |
