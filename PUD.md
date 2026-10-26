# 📋 Planificación del Proyecto según el Proceso Unificado de Desarrollo (PUD)

**Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM**

**Asignatura:** Ingeniería del Software II  
**Curso:** 2026/27  
**Fecha:** 25 de octubre de 2026

---

# Introducción y supuestos de partida

Este documento recoge la planificación del proyecto conforme al PUD: fases, iteraciones, calendario de releases y estimación de esfuerzo y costes.

El equipo es híbrido (paradigma AI4SE): cinco ingenieros humanos (IH1–IH5) que analizan el negocio, diseñan las interfaces, deciden y auditan, y agentes de IA que implementan los contratos y generan el código. El ingeniero diseña las interfaces y la IA implementa los contratos. Las tres características del PUD (dirigido por casos de uso, iterativo e incremental, centrado en la arquitectura) guían todas las decisiones posteriores.

---
# Fases e iteraciones

## Visión global

Se planifican 13 iteraciones (I0–I12): 1 de Inicio, 2 de Elaboración, 9 de Construcción y 1 de Transición.

| Iteración | Fase | Fechas | CU | Objetivo |
|---|---|---|---|---|
| I0 | Inicio | 26–30 oct | — | Delimitar alcance, identificar RF y CU, planificar, crear repositorio, wiki y Kanban, redactar `CONTEXT.md` y `DECISIONS.md` iniciales. |
| I1 | Elaboración | 2–6 nov | CU01 | Línea base arquitectónica: POM padre, módulos Cliente y Servidor, capas MVC, contratos transversales de seguridad; CU01 como esqueleto ejecutable de extremo a extremo. |
| I2 | Elaboración | 9–13 nov | CU02 | Modelo de dominio, interfaces de CU03–CU11, estrategia de pruebas de contrato y cierre de la línea base; entrega del documento teórico. |
| I3–I5 | Construcción (ola A) | 16–19 nov | CU03, CU04, CU05 | Núcleo asistencial: paciente, prescripción y citación. |
| I6–I8 | Construcción (ola B) | 20–25 nov | CU06, CU07, CU08 | Ciclo de ejecución: listas de espera, realización de la prueba, informes e imágenes. |
| I9–I11 | Construcción (ola C) | 26 nov – 1 dic | CU09, CU10, CU11 | Seguimiento al paciente, indicadores e integración con sistemas externos. |
| I12 | Transición | 2–15 dic | Todos | Integración, pruebas de sistema, auditoría, despliegue y manual de usuario. |

## Justificación por fase

### Inicio (1 iteración)

El alcance ya viene acotado por el enunciado, así que una sola iteración basta para identificar requisitos, casos de uso y plan. Más iteraciones repetirían análisis sin reducir riesgo.

Su coste (1.000 €, 50 h) lo fija el enunciado y se reparte así:

- Requisitos y casos de uso: 14 h.
- Arquitectura preliminar: 8 h.
- Planificación y estimación: 10 h.
- Repositorio, wiki, Kanban y gestión de configuración: 8 h.
- Prompts y reglas iniciales para agentes (`CONTEXT.md`, `DECISIONS.md`): 6 h.
- Análisis de riesgos: 4 h.

### Elaboración (2 iteraciones)

El objetivo del PUD en esta fase es estabilizar la arquitectura y mitigar los riesgos principales. Se usan dos iteraciones porque cumplen funciones distintas. I1 valida la arquitectura con un esqueleto ejecutable que atraviesa Cliente, Servidor y seguridad. I2 consolida el dominio y fija los contratos de todos los módulos restantes. Fusionarlas mezclaría validación técnica con diseño de contratos; añadir una tercera retrasaría la construcción sin aportar información nueva. I2 termina el 13 nov, de modo que la línea base arquitectónica y el documento teórico se cierran a la vez.

Esta es la fase donde la IA aumenta el esfuerzo humano. Un agente solo es fiable si recibe interfaces precisas, reglas de capa, convenciones, criterios de aceptación y casos de prueba de contrato; si no, toma decisiones arquitectónicas por omisión y alucina dependencias. Elaborar ese material (`CONTEXT.md`, `PLAN.md`, reglas del agente, contratos de los 11 componentes) cuesta más horas humanas que en un proyecto sin IA: **110 h frente a 70 h (+57 %)**.

**Desglose de I1 (60 h):**

- Arquitectura y POM: 12 h.
- Contratos transversales: 10 h.
- Especificación y pruebas de CU01: 10 h.
- Reglas y contexto de agentes: 10 h.
- Auditoría del esqueleto: 10 h.
- ADR y `DECISIONS.md`: 8 h.

**Desglose de I2 (50 h):**

- Modelo de dominio: 10 h.
- Interfaces de CU03–CU11: 16 h.
- CU02 (especificación y auditoría): 8 h.
- Plan de pruebas y calidad: 6 h.
- Redacción del documento teórico: 10 h.

### Construcción (9 iteraciones)

Hay una iteración por caso de uso (S4). Como los componentes solo se comunican mediante interfaces ya definidas en Elaboración, pueden desarrollarse de forma independiente, así que las iteraciones se agrupan en tres olas de tres iteraciones en paralelo.

Se limita el trabajo en curso a 3 iteraciones simultáneas porque cada una necesita un responsable y un revisor humano distintos, y cinco personas no pueden auditar con rigor más de tres flujos a la vez.

Cada ola dura 4 días laborables:

1. 1 día para especificar y lanzar los agentes.
2. Entre 4 y 12 horas-agente por componente (ya con el factor 1,25).
3. 2 días para auditar y corregir.
4. 1 día para aceptación y release.

CU05 es la ruta crítica de la ola A, pues depende de CU03 y CU04; se mitiga desarrollándolo contra mocks de sus interfaces y integrándolo al final de la ola.

La IA reduce radicalmente el coste de esta fase: la implementación (código, pruebas unitarias, documentación técnica) pasa a ser trabajo de agente, y el esfuerzo humano se limita a especificar, diseñar casos de prueba y auditar. El apartado 5 cuantifica la reducción.

### Transición (1 iteración)

Se mantiene una única iteración de cierre (2.000 €, 100 h, fijadas por el enunciado) con duración de 2 semanas porque sus tareas están encadenadas: sin integrar no se pueden hacer pruebas de sistema y sin ellas no se puede auditar ni desplegar.

El reparto es el siguiente:

- Integración de componentes y release candidate: 25 h.
- Pruebas de integración y de sistema (casos diseñados por humanos, ejecutados por agentes): 30 h.
- Auditoría del código generado y de seguridad: 20 h.
- Empaquetado y despliegue: 10 h.
- Manual de usuario: 10 h.
- Cierre (wiki, autoevaluación, lecciones aprendidas): 5 h.

Aquí la IA también aumenta el esfuerzo humano. El código generado se produce deprisa pero sin responsabilidad: puede duplicar lógica, introducir dependencias no pedidas o vulnerabilidades en el tratamiento de datos clínicos, y la responsabilidad final recae en los humanos.

Estimamos que sin IA esta iteración requeriría unas 70 h; con IA son 100 h (+43 %), debido a la auditoría y la regresión adicionales.

---

# Plan de releases 🚀

Las versiones siguen Semantic Versioning. Se usan versiones 0.y.0 hasta que los contratos entre Cliente y Servidor estén estabilizados y auditados; cada incremento de versión menor indica un nuevo conjunto de componentes funcionales. La versión 1.0.0 declara el contrato estable.

Siguiendo Git Flow, al final de cada ola se crea una rama `release/x.y.z` desde `develop`, que se integra en `main` mediante pull request revisado por un humano distinto del autor y se etiqueta; nunca se hacen commits directos en `main`.

| Release | Fecha | Contenido | Valor de negocio para el SESCAM |
|---|---|---|---|
| Hito teórico | 13 nov | Documento de planificación, gestión de configuración y calidad. | Compromiso explícito de alcance, plazo y coste antes de construir. |
| v0.1.0 | 13 nov | Línea base arquitectónica; CU01 y CU02. | El servicio puede validar el modelo de seguridad y configurar su catálogo de pruebas. La arquitectura queda congelada y auditada. |
| v0.2.0 | 19 nov | CU03, CU04, CU05. | Primer flujo de extremo a extremo (paciente, prescripción, cita). Sustituye la gestión manual de citas, que es el proceso con mayor impacto asistencial. |
| v0.3.0 | 25 nov | CU06, CU07, CU08. | Se cierra el ciclo solicitud, realización e informe; la lista de espera se gestiona por prioridad (urgente, preferente, ordinario). |
| v0.4.0 | 1 dic | CU09, CU10, CU11. | Funcionalidad completa: recordatorios para reducir ausencias, indicadores de gestión e interfaces preparadas para SSO, HCE y RIS/PACS. |
| v1.0.0-rc.1 | 10 dic | Sistema integrado, probado y auditado. | Candidato a aceptación: el servicio puede evaluarlo antes de la entrega final. |
| v1.0.0 | 15 dic | Entrega final: despliegue, manual y wiki. | Producto desplegable con contratos estables y documentación completa. |

Planificar cuatro releases funcionales antes de la entrega final permite dos cosas: el SESCAM puede validar valor de forma incremental y cada release limita el impacto de una desviación. La fecha del 13 nov coincide a propósito con el cierre de la línea base: el documento teórico describe una arquitectura que ya existe y está versionada.

---

# Estimación de esfuerzo y costes 💰

## Modelo de coste

El coste laboral se calcula exclusivamente con horas de ingenieros humanos a 20 €/h (S3). Las horas-agente se contabilizan aparte como consumo de tokens, porque el agente no cobra por hora sino por uso.

Se separan así dos magnitudes: las horas humanas de diseño y auditoría (que la IA incrementa en Elaboración y Transición) y las horas de implementación (que la IA reduce de forma drástica en Construcción).

## Esfuerzo humano y coste por iteración (con IA)

| Iteración | Fase | Horas humanas | Coste (20 €/h) |
|---|---|---:|---:|
| I0 | Inicio | 50 | 1.000 € |
| I1 | Elaboración | 60 | 1.200 € |
| I2 | Elaboración | 50 | 1.000 € |
| I3–I11 | Construcción (9 CU) | 125 | 2.500 € |
| I12 | Transición | 100 | 2.000 € |
| **Total** | | **385** | **7.700 €** |

La carga encaja con la capacidad (S2): 385 h entre 55 h/semana son 7,0 semanas, dentro de las 7,4 disponibles. Esto deja un margen de solo 0,4 semanas, por lo que la reserva del apartado 5.6 es necesaria.

## Fase de Construcción: humano, agente y alternativa sin IA

Las horas humanas de cada caso de uso se reparten aproximadamente en un 25 % de especificación y prompts, un 20 % de diseño de casos de prueba y un 55 % de auditoría y aceptación.

Las horas sin IA corresponden a un ingeniero junior que diseña, implementa, prueba y documenta el componente en Cliente y Servidor. Los valores son ponderados por complejidad: CU05 es el más complejo por afectar a agendas, prioridades y paciente, y CU08 incluye el visor de imágenes.

| CU | Horas humanas con IA | Horas-agente | Horas humanas sin IA | Ahorro humano |
|---|---:|---:|---:|---|
| CU03 Pacientes | 10 | 4 | 28 | 18 h (64 %) |
| CU04 Prescripción | 14 | 6 | 40 | 26 h (65 %) |
| CU05 Citas y agendas | 22 | 12 | 70 | 48 h (69 %) |
| CU06 Listas de espera | 12 | 5 | 36 | 24 h (67 %) |
| CU07 Realización e incidencias | 12 | 5 | 34 | 22 h (65 %) |
| CU08 Informes, imágenes e historial | 16 | 8 | 48 | 32 h (67 %) |
| CU09 Notificaciones y seguimiento | 14 | 6 | 40 | 26 h (65 %) |
| CU10 Estadísticas e informes | 12 | 5 | 36 | 24 h (67 %) |
| CU11 Integración | 13 | 6 | 38 | 25 h (66 %) |
| **Total** | **125** | **57** | **370** | **245 h (66 %)** |

La reducción es de dos tercios porque la parte más intensiva en horas (codificar, escribir pruebas unitarias y documentar) pasa al agente. Sin embargo, el ahorro no es del 100 %: las 125 horas restantes son precisamente las que no se pueden delegar, es decir, entender el caso de uso, decidir qué se prueba y verificar que lo generado cumple el contrato.

## Comparación por fase

| Fase | Horas sin IA | Horas con IA | Variación | Peso con IA |
|---|---:|---:|---:|---:|
| Inicio | 50 | 50 | 0 % | 13 % |
| Elaboración | 70 | 110 | +57 % | 29 % |
| Construcción | 370 | 125 | −66 % | 32 % |
| Transición | 70 | 100 | +43 % | 26 % |
| **Total** | **560** | **385** | **−31 %** | **100 %** |

Sin IA, la Construcción absorbería el 66 % del esfuerzo; con IA baja al 32 % y el esfuerzo se desplaza hacia Elaboración (diseño de contratos) y Transición (auditoría y pruebas), que pasan de representar el 25 % al 55 % del total.

El efecto es el buscado por el enfoque AI4SE: el trabajo humano de más valor (decidir, diseñar y auditar) aumenta, mientras que el de menor valor diferencial (teclear código) se automatiza.

También es el único escenario viable en plazo: sin IA, 560 h a 55 h/semana serían 10,2 semanas, frente a las 7,4 disponibles.

## Presupuesto total

| Concepto | Con IA | Sin IA |
|---|---:|---:|
| Coste laboral humano | 7.700 € | 11.200 € |
| Licencias de modelos: GitHub Copilot con licencia campus (0 €) y 2 puestos premium × 2 meses × 20 € | 80 € | — |
| Consumo de tokens: 57 horas-agente × ≈ 3 €/h | 170 € | — |
| Entorno de pruebas (hosting, 2 meses) | 30 € | 30 € |
| Reserva de riesgo (10 % del coste laboral) | 770 € | 1.120 € |
| **Total** | **8.750 €** | **12.350 €** |

La IA ahorra **3.600 € (−29 %) y 175 horas humanas**, y el coste de licencias y tokens (250 €, un 3 % del presupuesto) es marginal frente al ahorro laboral.

Los precios de licencias y tokens son hipótesis que habrá que ajustar con los datos reales de consumo; la elección del modelo importa: uno más especializado en código requiere menos ciclos de revisión, lo que reduce simultáneamente tokens y horas de auditoría.

**Fecha de finalización estimada:** 15 de diciembre de 2026, con v1.0.0 etiquetada ese día.

## Sesgo de optimismo y reserva

Las estimaciones propuestas por agentes son sistemáticamente optimistas, porque ignoran el tiempo de espera de la revisión humana, la depuración de integración y la deriva de contexto.

Por eso (S6) las horas-agente de la tabla ya incluyen un factor 1,25 y se añade una reserva del 10 % sobre el coste laboral.

Además, el margen temporal de solo 0,4 semanas se protege con una regla de recorte: si una ola se retrasa más de 1 día, se aplaza o simplifica el CU de menor valor de esa ola (CU10 o CU11, de menor impacto asistencial) antes que reducir la auditoría de la Transición.

---

# Riesgos de planificación ⚠️

| Riesgo | Efecto | Mitigación |
|---|---|---|
| Cuello de botella en la revisión humana | Los agentes quedan bloqueados esperando aprobación. | Plazo máximo de revisión de 24 h; revisor asignado por componente; reglas automáticas (análisis estático y pruebas de contrato) como primer filtro. |
| Contratos ambiguos | El agente toma decisiones arquitectónicas por omisión. | Ningún agente se lanza sin interfaz, reglas y criterios de aceptación aprobados (S8). |
| Dependencias entre iteraciones paralelas (CU05) | Retraso en cascada dentro de la ola. | Desarrollo contra mocks de interfaces e integración al final de la ola. |
| Agotamiento de tokens o caída del modelo | Pérdida de ritmo en construcción. | Reserva de tokens, modelo alternativo y agente local como contingencia. |
| Disponibilidad del equipo en periodo de exámenes | Menos de 55 h/semana. | Seguimiento semanal en Insights; regla de recorte de alcance (5.6). |
| Desconocimiento de Git y Maven | Errores de integración. | Práctica previa en proyectos pequeños, como recomienda el enunciado; el responsable de configuración revisa cada pull request. |

---

# Trazabilidad con GitHub y seguimiento 🔍

Cada iteración se corresponde con un milestone de GitHub y cada caso de uso con un issue con plantilla rigurosa: objetivos y disciplinas RADIT, contratos e interfaces implicados, criterios de aceptación (definition of done) y estimación en horas con y sin agente.

Las decisiones de cada reunión se registran en acta y se convierten en issues asignados a un responsable, con fecha coherente con esta planificación. El tablero Kanban refleja el estado y GitHub Insights permite comparar horas y fechas reales con las planificadas.

Si hay desviaciones, se analizan con sinceridad en la wiki y se documentan las medidas correctoras. Todo el material (esta planificación, actas, casos de uso, ficheros de Visual Paradigm, imputación de horas, `DECISIONS.md`) se enlaza desde la wiki.

**Reparto de responsabilidades humanas:**

| Responsable | Función |
|---|---|
| IH1 | Coordinación y arquitectura. |
| IH2 | Gestión de configuración (Git Flow, Maven, releases). |
| IH3 | Calidad y pruebas. |
| IH4 | Módulo Servidor. |
| IH5 | Módulo Cliente. |

Cada componente tiene un responsable y un revisor distintos, y el reparto rota entre olas para que todos los miembros auditen y comprendan todo el sistema.

---

# Conclusiones ✅

La planificación propone **13 iteraciones y 7 releases**, con fecha de finalización el **15 de diciembre de 2026**, un esfuerzo de **385 horas humanas** y un presupuesto de **8.750 €**.

La tesis central es que la IA no elimina el trabajo del ingeniero sino que lo reubica: reduce un 66 % el esfuerzo de Construcción, pero incrementa un 57 % el de Elaboración, donde se diseñan los contratos que guían al agente, y un 43 % el de Transición, donde se audita lo generado.

El resultado es un proyecto un **31 % más corto en horas y un 29 % más barato** que el equivalente sin IA, y viable en el plazo disponible, con un control humano explícito en cada decisión.