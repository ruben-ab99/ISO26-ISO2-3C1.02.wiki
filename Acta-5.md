# Acta 5 - Seguimiento It7, ItN y Parte de Testing (29/11/2026)

- **Hora de inicio:** 13:00 | **Hora de fin:** 13:30
- **Modalidad:** Online (Microsoft Teams)
- **Asistentes:** Rubén Alamino, Raúl Martínez, Silviu-Daniel Zamfir, Álvaro Meléndez, Javier Casasola, Álvaro Martínez.
- **Ausentes:** Ninguno.
- **Nota metodológica:** Esta reunión sustituye a la ordinaria del 22/11, que se aplazó una semana. Entre el [Acta 4](Acta-4) y esta reunión, los casos de uso de It1 a It7 se repartieron en llamadas cortas por Teams, recogidas en las [actas de seguimiento](Actas-de-reuniones).

## 🎯 Orden del Día (Temas Tratados)
1. **Cierre de It7** (`analitica-auditoria`): CU-19, CU-11, CU-16 y CU-21 están fusionados y la release v0.7.0 se publicó el 28/11. Con ella están implementados los 24 casos de uso funcionales.
2. **Punto de control del 30/11 (PUD §6.5):** It5 se cerró el 23/11, así que no hay que reducir el alcance.
3. **ItN (v1.0.0):** reparto de las tareas de transición y calendario de v1.0.0-rc.1 (30/11) y v1.0.0 (3/12).
4. **Parte de Testing (ET.02):** el Paso 1 ya está en `develop` en los tres repositorios; se repasan los Pasos 2 y 3 según la matriz de parejas y la visibilidad de los repositorios.
5. **Wiki:** autoevaluaciones pendientes, estado real del PUD (§6.1) y actas de seguimiento de las iteraciones.

## 🤝 Decisiones y Compromisos Adquiridos

| Responsable(s) | Decisión / Tarea Acordada | Límite | Issue |
| :--- | :--- | :--- | :--- |
| **Todo el equipo** | **Punto de control superado:** se mantiene el alcance completo de ItN y el calendario del plan de recuperación. | — | — |
| **Raúl Martínez** | **Cliente:** completar los controladores del módulo `cliente` para los cuatro perfiles y pasar los POM a `1.0.0-SNAPSHOT`. | 30/11 | [#108](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/issues/108) · PR [#109](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/pull/109) |
| **Raúl Martínez** | **Interfaz gráfica:** aplicación de escritorio en JavaFX que solo use los controladores de `cliente` (apoyo a CU-28). | 3/12 | [#110](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/issues/110) |
| **Álvaro Meléndez** | **CU-26 Fiabilidad:** pruebas de fallo y recuperación. | 3/12 | [#111](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/issues/111) · PR [#112](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/pull/112) |
| **Álvaro Meléndez** | **CU-27 Compatibilidad:** pruebas finales con los simuladores (HL7/FHIR, DICOM y SSO). | 3/12 | [#113](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/issues/113) · PR [#114](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/pull/114) |
| **Silviu-Daniel Zamfir** | **Releases de ItN:** actualizar los POM y publicar v1.0.0-rc.1 y v1.0.0, como en las iteraciones anteriores, y mantener al día la tabla de releases de [Planes de Gestión](Planes-de-Gestión). | 3/12 | — |
| **Pareja 1 (Rubén y Javier)** | **ET.02:** Paso 2 (PDF de casos de prueba) del Problema 3 y Paso 3 (JUnit y JaCoCo ≥ 80 % en `hotfix`) del Problema 2. | 15/12 | [Parte Testing](Parte-Testing-(Trabajo-Teoríco-2)) |
| **Pareja 2 (Raúl y Silviu)** | **ET.02:** Paso 2 del Problema 1 y Paso 3 del Problema 3. | 15/12 | [Parte Testing](Parte-Testing-(Trabajo-Teoríco-2)) |
| **Pareja 3 (Álvaro Martínez y Álvaro Meléndez)** | **ET.02:** Paso 2 del Problema 2 y Paso 3 del Problema 1. | 15/12 | [Parte Testing](Parte-Testing-(Trabajo-Teoríco-2)) |
| **Javier, Raúl y Álvaro Meléndez** | **Repositorios de testing:** cada uno pasa a privado el suyo (P1, P2 y P3) y lo comparte con el equipo y con la profesora de prácticas. | Próxima reunión | — |
| **Rubén Alamino y Álvaro Meléndez** | **Autoevaluación:** redactar su párrafo en [Autoevaluación y experiencia](Autoevaluacion-y-experiencia). | Próxima reunión | [#12](https://github.com/ruben-ab99/ISO26-ISO2-3C1.02/issues/12) |
| **Álvaro Martínez** | **Actas y PUD:** redactar las actas de seguimiento de It1 a It7, enlazarlas desde sus issues y actualizar el estado real del PUD (§6.1). | Próxima reunión | — |

## 📌 Seguimiento (30/11/2026)
- El 30/11 se fusionaron los PR #109 (controladores de `cliente`), #115 (interfaz JavaFX), #112 (CU-26) y #114 (CU-27), todos con la aprobación de Silviu. `develop` compila y pasa 853 tests sin fallos ([Informes de pruebas](Informes-de-pruebas)).
- Quedan sin issue las demás tareas de ItN: CU-28 (portabilidad), pruebas de integración y de sistema, manual de usuario y despliegue.
- Los tres repositorios de testing siguen siendo públicos y todavía no tienen rama `hotfix`.
- Próxima reunión: domingo 06/12/2026 a las 13:00 en Microsoft Teams.
