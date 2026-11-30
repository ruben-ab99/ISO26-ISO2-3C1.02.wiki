## 1. Restricciones impuestas
 
- **Composición del equipo:** 6 personas (Rubén Alamino, Álvaro Meléndez, Álvaro Martínez, Javier Casasola, Raúl Martínez y Silviu-Daniel Zamfir), todas con perfil junior y sin especialidad fija. Cada una dedica 10 h/semana, es decir, **60 h/semana de equipo**.
- **Costes por hora:** 20 €/hora para todos los miembros.
- **Estructura del presupuesto:**
  - La iteración inicial (It0) cuesta **1.060 €** (53 h): los 1.000 € (50 h) que fija el enunciado más 3 h del caso de uso de calidad CU-29.
  - La última iteración (ItN, integración y despliegue) cuesta **2.260 €** (113 h): los 2.000 € (100 h) que fija el enunciado más 13 h de los casos de uso de calidad CU-26, CU-27 y CU-28.
- **Fechas:** inicio el 5/10/2026, entrega del documento de teoría el 13/11/2026 y entrega final del proyecto (incluye pruebas y mantenimiento) el **15/12/2026**.
- **Tecnología:** Java, Maven multimódulo, arquitectura cliente-servidor, Git Flow y Semantic Versioning.
- **Funcionalidades requeridas**, agrupadas por actor:

| Actor | Casos de uso |
| :--- | :--- |
| Paciente | CU-01 Gestionar citas propias · CU-02 Recibir notificaciones · CU-03 Consultar historial · CU-04 Comunicar incidencias y encuestas · CU-05 Consultar pruebas de seguimiento |
| Médico | CU-06 Solicitar prueba · CU-07 Prescribir seguimiento · CU-08 Gestionar solicitudes y agendas · CU-09 Informes e imágenes · CU-10 Registrar realización · CU-11 Estadísticas de solicitudes |
| Personal de admisión | CU-12 Gestionar pacientes · CU-13 Gestionar citas · CU-14 Agendas de médicos · CU-15 Listas de espera · CU-16 Informes operativos |
| Administrador | CU-17 Configurar parámetros · CU-18 Roles y permisos · CU-19 Auditoría · CU-20 Integración con sistemas hospitalarios · CU-21 Estadísticas globales |
| Transversales | CU-22 Autenticarse (SSO) · CU-23 Visualizar imágenes DICOM · CU-24 Consultar catálogo de pruebas |
| Calidad (transversales) | CU-25 Proteger y auditar el acceso (seguridad) · CU-26 Continuidad del servicio (fiabilidad) · CU-27 Interoperar con sistemas hospitalarios (compatibilidad) · CU-28 Uso desde varias plataformas (portabilidad) · CU-29 Evolucionar sin romper módulos (mantenibilidad) |
 
---
 
## 2. Explicación de la planificación realizada
 
Para desglosar las iteraciones del proyecto se han tenido en cuenta estos factores:
 
- **Profesionales que componen el equipo:** el equipo son 6 personas con el mismo perfil y el mismo coste, así que todas pueden hacer cualquier disciplina (requisitos, análisis, diseño, implementación y pruebas). La única regla es que **quien implementa un módulo no lo prueba**. Además, parte de la implementación y de la ejecución de pruebas se delega en agentes de IA (Copilot, Claude y Gemini), mientras que los humanos deciden, diseñan las interfaces y auditan.
- **Importancia de los casos de uso:** el proyecto tiene **24 casos de uso funcionales**, uno por requisito funcional (1 RF : 1 CDU), más **5 casos de uso de calidad transversales** (CU-25 a CU-29). La prioridad de los funcionales se expresa con números del 1 al 7, siendo 1 la más prioritaria. Se ha decidido con estos criterios, por este orden:
  1. Dependencias: un caso incluido se hace antes que el que lo incluye (CU-22 en todos; CU-24 antes que CU-06; CU-02 antes que CU-13; CU-13 antes que CU-07).
  2. Riesgo: los casos de riesgo alto (SSO, roles, integración, DICOM, informes con RIS/PACS) se atacan primero, durante la Elaboración.
  3. Valor para el cliente: primero el flujo clínico (citar, solicitar, prescribir) y después las estadísticas.
  4. Cohesión: los casos que comparten dominio se agrupan en el mismo módulo Maven.

Las horas de cada caso de uso funcional se han estimado según su complejidad (S = simple, M = media, L = alta) y ya incluyen la ayuda de la IA:
 
| Complejidad | R | A | D | I | P | Total |
|---|---|---|---|---|---|---|
| S | 0,4 | 0,8 | 0,8 | 1,35 | 0,6 | 3,95 |
| M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
 
| Orden | CDU | Prioridad | Compl. | R | A | D | I | P | Total |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CU-22 | 1 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 2 | CU-18 | 1 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 3 | CU-20 | 1 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 4 | CU-09 | 2 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 5 | CU-23 | 2 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 6 | CU-10 | 2 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 7 | CU-24 | 3 | S | 0,4 | 0,8 | 0,8 | 1,35 | 0,6 | 3,95 |
| 8 | CU-17 | 3 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 9 | CU-12 | 3 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 10 | CU-02 | 4 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 11 | CU-14 | 4 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 12 | CU-13 | 4 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 13 | CU-15 | 4 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 14 | CU-06 | 5 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 15 | CU-07 | 5 | L | 1,2 | 2,0 | 2,4 | 3,6 | 1,8 | 11,0 |
| 16 | CU-08 | 5 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 17 | CU-05 | 5 | S | 0,4 | 0,8 | 0,8 | 1,35 | 0,6 | 3,95 |
| 18 | CU-01 | 6 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 19 | CU-03 | 6 | S | 0,4 | 0,8 | 0,8 | 1,35 | 0,6 | 3,95 |
| 20 | CU-04 | 6 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 21 | CU-19 | 7 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 22 | CU-11 | 7 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 23 | CU-16 | 7 | M | 0,8 | 1,2 | 1,6 | 2,25 | 1,2 | 7,05 |
| 24 | CU-21 | 7 | S | 0,4 | 0,8 | 0,8 | 1,35 | 0,6 | 3,95 |
| | **Total** | | | **20,4** | **32,8** | **40,8** | **59,85** | **30,6** | **184,45** |

Cada caso de uso se hace en cinco fases (R, A, D, I y P) y la suma de las cinco da el tiempo del caso. Las iteraciones **no se solapan**, y como no todos los casos de uso justifican una iteración propia, **cada iteración agrupa los casos de uso de una misma prioridad que forman un módulo Maven** (en Elaboración, los de prioridad 1 y 2; en Construcción, los de prioridad 3 a 7). Esto da **7 iteraciones de casos de uso (It1–It7)**, más la iteración inicial (It0) y la final (ItN).

### Casos de uso de calidad (CU-25 a CU-29)

Los casos de uso de calidad son transversales: no tienen iteración propia y sus horas se suman a las de las iteraciones indicadas.

| CDU | Se trabaja en | Qué se hace | Horas con IA | Reparto |
| :--- | :--- | :--- | :---: | :--- |
| **CU-25** | It1 (CU-22, CU-18) e It7 (CU-19) | Pruebas de autorización por rol y de registro de accesos | 6 | It1: 3,5<br>It7: 2,5 |
| **CU-27** | It1 (CU-20), It2 (CU-09, CU-23) e ItN | Pruebas de contrato con stubs y simuladores DICOM/HL7/FHIR | 9 | It1: 2<br>It2: 4<br>ItN: 3 |
| **CU-29** | It0 y cada iteración | Reglas de dependencias, cobertura y revisión en el build | 6,5 | It0: 3<br>It1–It7: 0,5 cada una |
| **CU-26** | ItN | Prueba de fallo y recuperación | 4 | ItN: 4 |
| **CU-28** | ItN | Pruebas del cliente por plataforma | 6 | ItN: 6 |
| **TOTAL** | | | **31,5** | |

### Detalle de las iteraciones
 
Las horas son de equipo humano y la reserva (15 %) cubre el sesgo de optimismo de la IA y las reuniones de seguimiento.
 
| Iter. | Fechas | Horas (funcional + calidad) | Coste | Release | Responsable | Revisor |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **It0** | 5/10 - 11/10 | 50 + 3 = 53 | 1.060 € | v0.0.1 | Todo el equipo | Todo el equipo |
| **It1** | 12/10 - 15/10 | 33 + 6 = 39 | 780 € | v0.1.0 | Raúl | Silviu |
| **It2** | 15/10 - 20/10 | 33 + 4,5 = 37,5 | 750 € | v0.2.0 (línea base) | Álvaro Meléndez | Raúl |
| **It3** | 20/10 - 22/10 | 21 + 0,5 = 21,5 | 430 € | v0.3.0 | Rubén | Javier |
| **It4** | 22/10 - 27/10 | 37 + 0,5 = 37,5 | 750 € | v0.4.0 | Javier | Álvaro Martínez |
| **It5** | 27/10 - 30/10 | 38 + 0,5 = 38,5 | 770 € | v0.5.0 | Silviu | Rubén |
| **It6** | 30/10 - 3/11 | 21 + 0,5 = 21,5 | 430 € | v0.6.0 | Álvaro Martínez | Álvaro Meléndez |
| **It7** | 3/11 - 5/11 | 29 + 3 = 32 | 640 € | v0.7.0 | Raúl | Javier |
| **ItN** | 5/11 - 19/11 | 100 + 13 = 113 | 2.260 € | v1.0.0-rc.1 (13/11) y v1.0.0 (19/11) | Todo el equipo | Todo el equipo |
| **Total** | | **362 + 31,5 = 393,5** | **7.870 €** | | | |

Dentro de cada iteración, las seis personas se reparten el trabajo en parejas. Un par diseña los casos de prueba mientras otro diseña y revisa la implementación de los agentes. El responsable lidera y el revisor audita el código y ejecuta las pruebas, siempre una persona distinta del autor.
 
---
 
## 3. Suposiciones tomadas
 
**1. Se planifica de lunes a viernes**
- **Justificación:** el calendario nominal usa solo días laborables para que las fechas sean comparables. Los festivos (12/10 y 8/12) no reducen la capacidad de su semana, porque se recupera en fin de semana.
- **Impacto en el resultado final:** el cómputo de fechas es simple y reproducible. Los fines de semana quedan como holgura, salvo las reuniones de seguimiento de los domingos a las 13:00.

**2. Dedicación de 10 h/semana por persona (12 h por día de equipo)**

- **Justificación:** es la dedicación realista de un grupo de estudiantes junior, que equivale a 2 h/día por persona y 6 personas.
- **Impacto en el resultado final:** la capacidad es de 60 h/semana. Si la dedicación real es menor, las fechas se desplazan y se usa la ventana final como holgura.

**3. Se puede empezar una iteración el mismo día que se termina otra**

- **Justificación:** los límites entre iteraciones se calculan acumulando horas, así que una iteración puede acabar a mitad de un día y la siguiente empieza a continuación.
- **Impacto en el resultado final:** no hay tiempos muertos entre iteraciones y el flujo de trabajo es continuo.

**4. Los casos de uso se agrupan por módulo (n CDU : 1 iteración)**

- **Justificación:** con 10 h/semana por persona, 24 iteraciones de 4 a 11 horas no son operativas. Agrupar casos cohesionados da módulos Maven versionados con máxima cohesión y mínimo acoplamiento.
- **Impacto en el resultado final:** menos sobrecarga de gestión y releases con sentido funcional. La trazabilidad por caso de uso se conserva en la tabla de horas.

**5. Las iteraciones no se solapan**

- **Justificación:** terminar cada módulo antes de empezar el siguiente evita conflictos de dependencias (por ejemplo, CU-13 incluye CU-02) y facilita auditar el código generado por los agentes.
- **Impacto en el resultado final:** la duración total puede ser algo mayor, pero el desarrollo es más controlado y con menos errores de integración.

**6. Equipo polivalente y separación entre quien implementa y quien prueba**

- **Justificación:** no hay especialistas, pero es buena práctica que el autor de un módulo no lo pruebe.
- **Impacto en el resultado final:** mejora la calidad de las pruebas. Cada iteración necesita un responsable y un revisor distintos.

**7. Efecto de la IA en el esfuerzo**

- **Justificación:** los humanos siguen decidiendo en requisitos, análisis y diseño (−20 % de esfuerzo), y los agentes implementan y ejecutan pruebas (−55 % en implementación, revisión humana incluida, y −40 % en pruebas).
- **Impacto en el resultado final:** el desarrollo funcional baja de 301,5 h a 184,45 h. Son hipótesis y se recalibrarán con las horas reales.

**8. Reserva de contingencia del 15 %**

- **Justificación:** las estimaciones de la IA suelen ser optimistas y las reuniones consumen horas. La reserva se aplica solo a las horas de los casos de uso funcionales.
- **Impacto en el resultado final:** se añaden 27,55 h al desarrollo (551 €), con lo que se reduce el riesgo de retraso.

**9. Iteración 0 e iteración N con coste fijo, y licencias de IA a 0 €**

- **Justificación:** el enunciado fija 1.000 € y 2.000 € para It0 e ItN; a esos importes se suman las horas de los casos de uso de calidad que se realizan en ellas (3 h y 13 h). Copilot y Gemini se usan con licencia de estudiante y Claude con plan gratuito. Se emplean modelos generalistas con soporte de herramientas; un modelo más grande o más especializado en código puede reducir revisiones y tokens, pero con estas licencias el límite es el cupo de uso y no el precio. Se anotará qué modelo genera cada módulo para contrastar la hipótesis del −55 % del supuesto 7.
- **Impacto en el resultado final:** el presupuesto solo incluye mano de obra. Si se contrata alguna suscripción, hay que sumar su coste.

---
 
## 4. Agenda
 
**Fase de Inicio (5 – 11 de octubre):** se definen los objetivos, el alcance, los requisitos y casos de uso, la estructura Maven, el repositorio y el plan de proyecto. Hito: objetivo de ciclo de vida y plan de proyecto.
 
**Fase de Elaboración (12 – 20 de octubre):** se diseña la arquitectura base y se tratan los riesgos más altos (seguridad, integración, DICOM e informes). Hito: **línea base de la arquitectura (v0.2.0, 20/10)**.

**Fase de Construcción (20 de octubre – 5 de noviembre):** se implementa el resto de la funcionalidad por módulos sobre la línea base. Hito: **capacidad operacional inicial (v0.7.0, 5/11)**.

**Fase de Transición (5 – 19 de noviembre):** integración de todos los módulos, pruebas de sistema, despliegue, manual de usuario y cierre. Hito: **entrega del producto (v1.0.0, 19/11)**. El documento de teoría se entrega el 13/11 (v1.0.0-rc.1).

**Días libres entre la transición y la entrega (20 de noviembre – 15 de diciembre):** quedan unas tres semanas y media (216 h de capacidad). Se usan para las prácticas de pruebas y mantenimiento, que se entregan junto con esta parte, y como holgura por si el proyecto tarda más de lo previsto.
 
**Entrega final (15 de diciembre):** entrega del proyecto completo.

### Calendario de liberaciones (Semantic Versioning)
 
| Release | Fecha | Iteración | Contenido |
| :--- | :--- | :--- | :--- |
| v0.0.1 | 11/10 | It0 | Estructura Maven y documentación |
| v0.1.0 | 15/10 | It1 | Seguridad, roles e integración |
| v0.2.0 | 20/10 | It2 | **Línea base de la arquitectura**: informes e imágenes DICOM |
| v0.3.0 | 22/10 | It3 | Catálogo, parámetros y pacientes |
| v0.4.0 | 27/10 | It4 | Citación, agendas y notificaciones |
| v0.5.0 | 30/10 | It5 | Solicitud y seguimiento de pruebas |
| v0.6.0 | 3/11 | It6 | Portal del paciente |
| v0.7.0 | 5/11 | It7 | **Capacidad operacional inicial**: analítica y auditoría |
| v1.0.0-rc.1 | 13/11 | ItN | Sistema integrado y probado |
| v1.0.0 | 19/11 | ItN | Entrega del producto |
 
---
 
## 5. Fases de desarrollo
 
**Fase de Inicio:**
- **Iteración:** It0
- **Coste:** 1.060 €
- **Duración:** 53 h (5 días laborables)
- **Descripción:** se establece la visión general del proyecto, los objetivos, los requisitos y casos de uso y el plan, y se prepara el entorno (repositorio, Maven, wiki y tablero). Una sola iteración basta porque el alcance ya viene acotado por el enunciado.

**Fase de Elaboración:**
- **Iteraciones:** It1 – It2
- **Coste:** 1.530 €
- **Duración:** 76,5 h (7 días laborables)
- **Descripción:** se estabiliza la arquitectura y se tratan los riesgos más altos. It1 cubre seguridad e integración (CU-22, CU-18, CU-20), que condicionan al resto. It2 cubre informes e imágenes DICOM (CU-09, CU-23, CU-10), de riesgo alto por depender de sistemas externos, que se simulan con stubs. Se separan en dos porque una valida la base transversal y la otra el riesgo de integración externa.

**Fase de Construcción:**
- **Iteraciones:** It3 – It7
- **Coste:** 3.020 €
- **Duración:** 151 h (13 días laborables)
- **Descripción:** se añade funcionalidad sobre la línea base agrupando los casos de uso por módulo: administración y catálogo, citación, prescripciones, portal del paciente y analítica. El orden respeta las dependencias y da prioridad al flujo clínico sobre las estadísticas.

**Fase de Transición:**
- **Iteración:** ItN
- **Coste:** 2.260 €
- **Duración:** 113 h (10 días laborables)
- **Descripción:** integración de módulos, pruebas de integración y de sistema, corrección de defectos, despliegue, manual de usuario y cierre. Sus tareas están encadenadas, por lo que forman una única iteración.

### Resumen de coste y fecha final

| | Con IA | Sin IA |
| :--- | :--- | :--- |
| **Horas** | 393,5 | 491 |
| **Coste** | 7.870 € (7.319 € sin reserva)* | 9.820 € |
| **Fin del desarrollo** | 19/11/2026 | 01/12/2026 |
| **Margen hasta el 15/12** | ≈ 3,5 semanas | ≈ 2 semanas |

\* La reserva del 15 % se aplica solo a las horas de los casos de uso funcionales. Las horas sin IA de los casos de uso de calidad (39,5 h frente a las 31,5 h con IA) son una estimación del equipo: en tareas de pruebas y verificación la IA reduce el esfuerzo en torno a un 20 %.

---

## 6. Desviaciones respecto a la planificación y plan de recuperación

El calendario de las secciones anteriores es la **línea base original**. Esta sección recoge el estado real a 8/11/2026 y el plan de recuperación.

### 6.1 Estado real (a 30/11/2026)
- **Hecho:**
  - It0: requisitos y casos de uso (CU-01 a CU-29), diagramas, planes de gestión, estructura Maven multimódulo (issue #3, PR #5), integración continua y registro de decisiones (ADR-001 a ADR-012).
  - It1 (v0.1.0): CU-22, CU-18 y CU-20.
  - It2 (v0.2.0, línea base): CU-09, CU-10 y CU-23.
  - It3 (v0.3.0): CU-24, CU-17 y CU-12.
  - It4 (v0.4.0): CU-02, CU-13, CU-14 y CU-15.
  - It5 (v0.5.0): CU-06, CU-07, CU-08 y CU-05.
  - It6 (v0.6.0): CU-01, CU-03 y CU-04.
  - It7 (v0.7.0, 28/11): CU-19 (con las pruebas de seguridad de CU-25), CU-11, CU-16 y CU-21 (PRs #98, #99, #101 y #103).
  - ItN (30/11): controladores del módulo `cliente` y paso de todos los módulos a `1.0.0-SNAPSHOT` (issue #108, PR #109), primera versión de la interfaz gráfica JavaFX del cliente (issue #110, PR #115), CU-26 fiabilidad (issue #111, PR #112) y CU-27 compatibilidad (issue #113, PR #114).
  - En total, los 24 CU funcionales, con informes de Surefire, JaCoCo y site configurados en Maven (resultados en [Informes de pruebas](Informes-de-pruebas)): 853 tests (845 en `servidor` y 8 en `cliente`), 0 fallos, 97,4 % de cobertura de líneas en `servidor`.
- **En curso:** ItN (integración y despliegue), incluida la integración final de la interfaz de usuario del cliente.
- **Pendiente:** CU-28 portabilidad; pruebas de integración y de sistema; empaquetado y despliegue; manual de usuario; releases v1.0.0-rc.1 (prevista el 30/11) y v1.0.0 con su rama `release/x.y.z` y el pom padre sin `-SNAPSHOT`; parte de pruebas y mantenimiento (ET.02, entrega el 15/12).
- **Horas reales imputadas:** 60

| Hito del plan | Fecha plan original | Fecha plan de recuperación | Estado real |
| :--- | :--- | :--- | :--- |
| It0 (v0.0.1) | 11/10 | — | Cerrada (prolongada hasta noviembre) |
| It1 (v0.1.0) | 15/10 | 11/11 | ✅ Cerrada el 11/11 |
| It2 (v0.2.0) | 20/10 | 13/11 | ✅ Cerrada el 16/11 |
| It3 (v0.3.0) | 22/10 | 16/11 | ✅ Cerrada el 17/11 |
| It4 (v0.4.0) | 27/10 | 18/11 | ✅ Cerrada el 18/11 |
| It5 (v0.5.0) | 30/10 | 20/11 | ✅ Cerrada el 23/11 |
| It6 (v0.6.0) | 3/11 | 23/11 | ✅ Cerrada el 24/11 |
| It7 (v0.7.0) | 5/11 | 25/11 | ✅ Cerrada el 28/11 |
| ItN (v1.0.0) | 19/11 | 3/12 | 🔄 En curso (CU-26, CU-27 y la interfaz JavaFX fusionados el 30/11; faltan CU-28, integración, despliegue, manual y releases) |

### 6.3 Causas
- El equipo se coordinó tarde: la reunión de arranque fue el 18/10 (Acta 1), dos semanas después del inicio del calendario.
- El trabajo hasta ahora se concentró en requisitos, diagramas y documentación, más costoso de lo estimado para un equipo sin experiencia previa en PUD, Maven y Git Flow, y no se ha empezado la construcción.
- La planificación fijó las fechas desde el inicio sin contrastarlas con la dedicación real del equipo: las 10 h/semana por persona del supuesto 2 eran una hipótesis que no se había medido.
- Tras el plan de recuperación del 9/11 el ritmo mejoró de forma clara: It1 a It4 se cerraron en unas dos semanas. It5 es la primera iteración que supera la fecha del plan de recuperación (20/11).

### 6.4 Impacto
A 23/11 quedan **205 h** del plan (It5: 38,5; It6: 21,5; It7: 32; ItN: 113), sin contar el documento de teoría ni las prácticas de pruebas y mantenimiento. Empezando el 23/11:

| Dedicación por persona | Capacidad de equipo | Fin estimado |
| :--- | :--- | :--- |
| 10 h/semana | 60 h/semana | ≈ 18/12 (**después de la entrega**) |
| 15 h/semana (vigente) | 90 h/semana | ≈ 8/12 |
| 20 h/semana | 120 h/semana | ≈ 3/12 |

*(Cálculo con la convención del supuesto 1: lunes a viernes, festivos recuperados en fin de semana.)*

### 6.5 Plan de recuperación
Después de hablarlo en el acta 4, hemos puesto en común, realizar una dedicación de **15 h/semana por persona** desde el 9/11. Mantener 10 h/semana haría terminar el desarrollo hacia el 16/12, después de la entrega, y con 20 h/semana (≈ 27/11) la dedicación exigida sería el doble de la planificada. Con 15 h/semana el desarrollo termina hacia el 3/12 y quedan casi dos semanas para las prácticas de pruebas y mantenimiento. Calendario resultante:

| Iteración | Plan original | Plan de recuperación | Release |
| :--- | :--- | :--- | :--- |
| It1 | 15/10 | 11/11 | v0.1.0 |
| It2 | 20/10 | 13/11 | v0.2.0 (línea base) |
| It3 | 22/10 | 16/11 | v0.3.0 |
| It4 | 27/10 | 18/11 | v0.4.0 |
| It5 | 30/10 | 20/11 | v0.5.0 |
| It6 | 3/11 | 23/11 | v0.6.0 |
| It7 | 5/11 | 25/11 | v0.7.0 |
| ItN | 19/11 | 3/12 | v1.0.0-rc.1 (30/11) y v1.0.0 (3/12) |

Medidas adicionales:
1. Delegar más implementación y ejecución de pruebas en agentes de IA, con reglas claras para que la revisión humana no sea el cuello de botella.
2. Mantener el orden por riesgo (It1 e It2 primero) y registrar las horas reales de cada issue para recalibrar.
3. **Punto de control el 22/11:** si It1 a It4 no están cerradas, se reduce el alcance de It6 e It7 a una versión mínima documentada en acta.
4. Crear un milestone y un issue con plantilla por iteración, y etiquetar cada release al cerrarla.
5. **Punto de control del 22/11:** superado, porque It1 a It4 estaban cerradas. No se reduce el alcance de It6 e It7. 
6. **Punto de control el 30/11:** si It5 no está cerrada, se reduce el alcance de It6 e It7 a una versión mínima documentada en acta.
7. **Punto de control del 30/11:** superado, porque It5 se cerró el 23/11 (y también It6 e It7). No se reduce el alcance.