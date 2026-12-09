# 🏗️ Decisiones de Arquitectura y Modelo MVC

Esta página resume el registro de decisiones de arquitectura del proyecto (unificado y sincronizado con el archivo `DECISIONS.MD` ubicado en la raíz del repositorio) y describe la arquitectura **Modelo-Vista-Controlador (MVC)** sobre la que se construye el sistema de radiodiagnóstico del SESCAM.

---

## 📋 1. Registro de Decisiones de Arquitectura (ADRs)

### Tabla Resumen de Decisiones

| ID | Decisión | Estado | Origen / Trazabilidad |
| :--- | :--- | :--- | :--- |
| **ADR-001** | Proyecto Maven multimódulo con POM padre, servidor y cliente | Aprobado | Acta 1 · PR #3 · Issue #3 |
| **ADR-002** | Módulo de contratos e interfaces desacopladas | Aprobado | Acta 2 · Plan de Configuración (1.4) · Issue #3 |
| **ADR-003** | Mapeo 1 RF : 1 CU (24 Casos de Uso funcionales) | Aprobado | Acta 1 · Issue #4 · Wiki Requisitos |
| **ADR-004** | Agrupación de CUs por módulo Maven e iteración (n CU : 1 iteración) | Aprobado | Acta 3 · Issue #10 · Wiki PUD |
| **ADR-005** | Equipo polivalente, autor distinto del tester y reparto humano/IA | Aprobado | Acta 3 · Issues #10 y #17 · Wiki PUD |
| **ADR-006** | Reserva de contingencia del 15% y licencias de IA a 0 € | Aprobado | Acta 3 · Wiki PUD · Planes de Gestión |
| **ADR-007** | Git Flow, Pull Requests obligatorios, Conventional Commits y SemVer | Aprobado | Acta 1 · Plan de Configuración (1.5) · Issue #1 |
| **ADR-008** | Requisitos no funcionales como casos de uso de calidad (CU-25 a CU-29) | Aprobado | Acta 3 · Issues #14, #15, #16 · Wiki Planes de Gestión |
| **ADR-009** | Auditoría humana obligatoria de todo el código generado por IA | Aprobado | Acta 1 · Plan de Configuración (1.9) · Plan de Calidad |
| **ADR-010** | Stack tecnológico unificado: Java 21 LTS, Maven, JaCoCo, GitHub Actions y Visual Paradigm | Aprobado | Acta 2 · Enunciado · README.md |
| **ADR-011** | Baja lógica (*Soft Delete*) para el ciclo de vida de pacientes (CU-12) | Aprobado | Issue CU-12 · Wiki Casos de Uso · Plan de Calidad (CU-26) |
| **ADR-012** | Inyección de dependencias por constructor para aislamiento en pruebas unitarias | Aprobado | Issue CU-12 · ADR-002 · Plan de Calidad (CU-29) |
| **ADR-013** | Discretización de agendas médicas en tramos horarios con bloqueo lógico (CU-14) | Aprobado | Issue #55 · CU-14 · Plan de Calidad (CU-26) |
| **ADR-014** | Ordenación por prioridad clínica + FIFO e integración por interfaz en listas de espera (CU-15) | Aprobado | Issue #58 · CU-15 · ADR-002 · ADR-012 |
| **ADR-015** | Automatización de métricas de cobertura de código con JaCoCo en Maven | Aprobado | Issue #55 · ADR-008 · Plan de Calidad (CU-29) |
| **ADR-016** | Generación periódica de citas y cancelación en cascada en seguimientos clínicos (CU-07) | Aprobado | Issue #71 · CU-07 · ADR-002 · ADR-012 |
| **ADR-017** | Consultas de solo lectura como métodos `default` en contratos de otros dominios (CU-11, CU-16) | Aprobado | PR #98 · CU-11 · CU-16 · ADR-002 · ADR-012 |
| **ADR-018** | Criterios de cálculo de las métricas de analítica (CU-11, CU-16, CU-21) | Aprobado | PR #98 · PR #99 · CU-11 · CU-16 · CU-21 · ADR-017 |
| **ADR-019** | Controladores desacoplados por perfil en `cliente` y salto a `1.0.0-SNAPSHOT` | Aprobado | PR #109 · Módulo `cliente` |
| **ADR-020** | Monitorización de componentes y recuperación ante fallos en memoria (CU-26) | Aprobado | Issue #111 · PR #112 · CU-26 |
| **ADR-021** | Validación de interoperabilidad mediante simuladores externos (CU-27) | Aprobado | Issue #113 · PR #114 · CU-27 |
| **ADR-022** | Verificación de portabilidad multiplataforma y matriz de CI en GitHub Actions (CU-28) | Aprobado | Issue #116 · PR #117 · CU-28 |
| **ADR-023** | Interfaz gráfica de escritorio en JavaFX 21 para el módulo `cliente` | Aprobado | PR #115 · Módulo `cliente` |

---

### Desglose Detallado de Decisiones

#### 📌 ADR-001: Proyecto Maven multimódulo con POM padre, servidor y cliente
* **Iteración / Fecha:** It0 · 19/10/2026
* **Contexto:** Se requiere desarrollar una arquitectura cliente-servidor para la gestión de radiodiagnóstico del SESCAM con componentes que evolucionen de forma independiente.
* **Decisión:** Crear un POM padre (`radiodiagnostico`) que centralice dependencias y versiones, con submódulos independientes (`servidor` y `cliente`).
* **Consecuencias:** Desacoplamiento entre presentación y backend, compilación unificada desde la raíz mediante `mvn clean verify` y gestión limpia de versiones.

#### 📌 ADR-002: Módulo de contratos e interfaces desacopladas
* **Iteración / Fecha:** It0 · 25/10/2026
* **Contexto:** Se debe garantizar la mantenibilidad y modularidad (CU-29), asegurando que los módulos solo dependan de interfaces orientadas al principio de *diseño por contrato*.
* **Decisión:** Definir interfaces Java y DTOs compartidos antes de que las clases concretas sean implementadas por desarrolladores o agentes de IA.
* **Consecuencias:** Independencia de la implementación interna, cumplimiento de inversión de dependencias (SOLID) y facilidad para emplear stubs/mocks en pruebas aisladas.

#### 📌 ADR-003: Mapeo 1 RF : 1 CU (24 Casos de Uso funcionales)
* **Iteración / Fecha:** It0 · 19/10/2026
* **Contexto:** El catálogo del SESCAM especifica 21 necesidades funcionales distribuidas por actores más necesidades transversales.
* **Decisión:** Mapear cada requisito funcional a un caso de uso (CU-01 a CU-21) e incorporar 3 CUs transversales funcionales: **CU-22 Autenticarse (SSO)**, **CU-23 Visualizar imágenes DICOM** y **CU-24 Consultar catálogo de pruebas**.
* **Consecuencias:** Trazabilidad directa 1:1 de 24 casos de uso funcionales completos. CU-22 condiciona el acceso y la seguridad, priorizándose en Elaboración (It1).

#### 📌 ADR-004: Agrupación de CUs por módulo Maven e iteración
* **Iteración / Fecha:** It0 · 31/10/2026
* **Contexto:** Realizar 24 iteraciones independientes (1 CU : 1 iteración) generaba sobrecarga inasumible de gestión, reuniones y releases.
* **Decisión:** Agrupar casos de uso cohesionados por módulo Maven en 7 iteraciones de construcción/elaboración (It1 a It7), más It0 e ItN, respetando dependencias, riesgo, valor para el cliente y cohesión.
* **Consecuencias:** Generación de entregables incrementales con sentido funcional en releases ordenadas (`v0.1.0` a `v0.7.0`) y reducción de la sobrecarga de gestión.

#### 📌 ADR-005: Equipo polivalente y reparto del trabajo Humano / IA
* **Iteración / Fecha:** It0 · 31/10/2026 (Actualizado 06/11/2026)
* **Contexto:** El equipo consta de 6 integrantes con tarifa de 20 €/h y dedicación semanal planificada.
* **Decisión:** Asumir un equipo polivalente donde **quien implementa un módulo nunca realiza sus pruebas**. Los humanos asumen el análisis, diseño de interfaces, validación y auditoría; los agentes de IA apoyan en la generación de código y pruebas unitarias.
* **Consecuencias:** Reducción estimada de esfuerzo (-20% en R/A/D, -55% en implementación, -40% en pruebas) con cobertura obligatoria y control de calidad entre pares.

#### 📌 ADR-006: Reserva de contingencia del 15% y licencias de IA a 0 €
* **Iteración / Fecha:** It0 · 31/10/2026
* **Contexto:** Se requiere estimar costes realistas mitigando el sesgo de optimismo de la IA y contemplando licencias.
* **Decisión:** Establecer una reserva de contingencia del 15% sobre las horas funcionales y utilizar herramientas de IA con licencias educativas/gratuitas (Copilot, Gemini, Claude) con coste directo de 0 €.
* **Consecuencias:** Control estricto del presupuesto centrado en horas/hombre (20 €/h) sin costes añadidos de licencias software.

#### 📌 ADR-007: Estrategia de ramificación Git Flow y gestión de configuración
* **Iteración / Fecha:** It0 · 19/10/2026
* **Contexto:** Necesidad de garantizar la trazabilidad de cambios y evitar conflictos en un entorno colaborativo de 6 personas.
* **Decisión:** Adoptar Git Flow con ramas estables `main` y `develop`, y ramas temporales `<issue>-cu<xx>-<descripcion>-<modulo>-v<version>`. Prohibidos los commits directos a `main` y `develop`. Aplicar Semantic Versioning (SemVer) y Conventional Commits.
* **Consecuencias:** Todo cambio requiere un Issue previo (`Closes #X`), desarrollo en rama propia y un Pull Request revisado por pares e integrado mediante CI.

#### 📌 ADR-008: Requisitos no funcionales como casos de uso de calidad (ISO 25010)
* **Iteración / Fecha:** It0 · 02/11/2026
* **Contexto:** Formalización de la calidad del producto según ISO 25010 (*Quality by Design*) desde análisis y diseño.
* **Decisión:** Definir 5 CUs de calidad transversales con pesos específicos: **CU-25 Seguridad (30%)**, **CU-26 Fiabilidad (25%)**, **CU-27 Compatibilidad (20%)**, **CU-29 Mantenibilidad (15%)** y **CU-28 Portabilidad (10%)**.
* **Consecuencias:** La calidad es una condición verificable en cada build mediante criterios medibles (cobertura $\ge 75\%$, 0 accesos no autorizados, stubs DICOM/HL7).

#### 📌 ADR-009: Auditoría humana obligatoria del código generado por IA ("Man in the Loop")
* **Iteración / Fecha:** It0 · 19/10/2026
* **Contexto:** Mitigar alucinaciones, vulnerabilidades o deuda técnica producida por modelos LLM.
* **Decisión:** Establecer la norma estricta de que **la IA propone y el humano audita**. Todo código, test o configuración generado por IA debe ser inspeccionado, compilado localmente (`mvn clean verify`) y aprobado por un miembro humano antes de ser fusionado.
* **Consecuencias:** Garantía de calidad, aprendizaje activo y ausencia de deuda técnica no supervisada en las ramas principales.

#### 📌 ADR-010: Stack tecnológico unificado y ejecutable (Java 21 LTS)
* **Iteración / Fecha:** It0 · 31/10/2026
* **Contexto:** Evitar discrepancias entre entornos locales (Windows/Linux/Mac) y el entorno de integración continua (GitHub Actions).
* **Decisión:** Unificar el compilador y runtime en **Java 21 LTS**, respaldado por Maven 3.x, JUnit 5, GitHub Actions (`maven.yml`), Visual Paradigm para modelado SysML/UML, e integración de JaCoCo (`0.8.12`) y `maven-site-plugin` para auditar una cobertura mínima del 75%.
* **Consecuencias:** Garantía de reproducibilidad de builds y verificación automatizada de calidad en cualquier entorno.

#### 📌 ADR-011: Baja lógica (*Soft Delete*) para el ciclo de vida de pacientes (CU-12)
* **Iteración / Fecha:** It3 · 16/11/2026
* **Contexto:** En CU-12 (Gestionar pacientes) se debe permitir la baja de pacientes sin dejar huérfanos sus estudios radiológicos (DICOM), citas o informes médicos previos.
* **Decisión:** Implementar baja lógica (*Soft Delete*) mediante `activo = false` y el registro obligatorio de un `motivoBaja` en `PacienteDTO`, bloqueando modificaciones futuras pero conservando los datos en el repositorio.
* **Consecuencias:** Se garantiza la integridad referencial y trazabilidad clínica (CU-26) evitando duplicados de DNI activos, filtrando el estado `activo` en altas y modificaciones.

#### 📌 ADR-012: Inyección de dependencias por constructor para aislamiento en pruebas unitarias
* **Iteración / Fecha:** It3 · 16/11/2026
* **Contexto:** Los servicios de negocio desde It3 (como `GestorPacientesServiceImpl`) dependen transversalmente del control de acceso y roles (`IGestorRolesService`).
* **Decisión:** Inyectar las interfaces de servicios colaboradores a través del constructor en `servidor`, prohibiendo instanciaciones directas (`new`) acopladas a clases concretas.
* **Consecuencias:** Refuerza la inversión de dependencias (ADR-002) y permite usar *stubs* ligeros en JUnit 5 para aislar pruebas sin depender de usuarios reales ni tokens SSO.

#### 📌 ADR-013: Discretización de agendas médicas en tramos horarios con bloqueo lógico (CU-14)
* **Iteración / Fecha:** It4 · 17/11/2026
* **Contexto:** En CU-14 es necesario configurar la disponibilidad diaria de los médicos y permitir el bloqueo de franjas horarias por incidencias o sesiones clínicas sin perder trazabilidad ni permitir reservas sobre agendas cerradas.
* **Decisión:** Modelar cada jornada en `AgendaDiariaDTO` como una lista ordenada de tramos discretos (`TramoHorarioDTO`) generados automáticamente según la duración configurada por hueco, aplicando bloqueo lógico (`disponible = false` con `motivoBloqueo`) y cierre de agenda (`abierta = false`).
* **Consecuencias:** Simplifica la detección de solapamientos y conserva el motivo de auditoría de cada bloqueo; la duración de huecos queda fijada en la apertura diaria.

#### 📌 ADR-014: Ordenación por prioridad clínica + FIFO e integración por interfaz en listas de espera (CU-15)
* **Iteración / Fecha:** It4 · 23/11/2026
* **Contexto:** En CU-15 se requiere priorizar pacientes según urgencia médica y asignarles huecos libres en las agendas de CU-14 sin acoplar `GestorListasEsperaServiceImpl` a la implementación interna de agendas.
* **Decisión:** Definir el enumerado `PrioridadEspera` (`URGENTE(1)`, `PREFERENTE(2)`, `ORDINARIA(3)`), ordenar por prioridad y orden cronológico de registro (`fechaRegistro` - FIFO), e inyectar `IGestorAgendasService` por constructor para reservar y bloquear el hueco de forma atómica.
* **Consecuencias:** Garantiza equidad clínica dentro de cada nivel de urgencia, mantiene una única fuente de verdad sobre huecos libres y marca la solicitud como `atendida = true` evitando duplicados.

#### 📌 ADR-015: Automatización de métricas de cobertura de código con JaCoCo en Maven
* **Iteración / Fecha:** It4 · 17/11/2026
* **Contexto:** El ADR-008 exige una cobertura mínima de código ($\ge 75\%$) en pruebas unitarias, pero Surefire por sí solo no genera métricas ni informes verificables.
* **Decisión:** Configurar `jacoco-maven-plugin` (`0.8.12`) en el `pom.xml` padre enlazado al ciclo de vida de `maven-surefire-plugin` (`prepare-agent`, `report` en `test` y `check` en `verify`) junto con `maven-site-plugin`.
* **Consecuencias:** Auditoría objetiva de cobertura en cada Pull Request, requiriendo mantener sincronizado `${argLine}` entre JaCoCo y Surefire.

#### 📌 ADR-016: Generación periódica de citas y cancelación en cascada en seguimientos clínicos (CU-07)
* **Iteración / Fecha:** It5 · 23/11/2026
* **Contexto:** En CU-07 (Prescribir prueba de seguimiento) se deben pautar controles periódicos generando citas automáticamente (`CU-07 <<include>> CU-13`) sin acoplar `prescripciones` con `citacion` ni dejar citas huérfanas al anular el seguimiento.
* **Decisión:** Inyectar `ICatalogoPruebasService` e `IGestionCitasService` por constructor en `PrescripcionSeguimientoServiceImpl`, calcular las fechas (`fechaInicio + i * periodicidadDias`), almacenar sus IDs en `PrescripcionSeguimientoDTO` y propagar la cancelación en cascada al anular el seguimiento.
* **Consecuencias:** Mantiene el desacoplamiento entre dominios (ADR-002, ADR-012) y garantiza consistencia clínica validando previamente que la prueba esté activa en catálogo (CU-24) y exista disponibilidad horaria.

#### 📌 ADR-017: Consultas de solo lectura como métodos `default` en contratos de otros dominios (CU-11, CU-16)
* **Iteración / Fecha:** It7 · 26/11/2026
* **Contexto:** Los informes de It7 necesitan datos de citas, agendas y seguimientos de otros módulos, pero añadir métodos abstractos a sus interfaces rompería los stubs existentes en los tests de otros compañeros.
* **Decisión:** Añadir consultas de solo lectura como métodos `default` que devuelven `List.of()` en `IGestionCitasService`, `IGestorAgendasService` e `IPrescripcionSeguimientoService`, sobrescribiéndolas en sus implementaciones reales en memoria.
* **Consecuencias:** Mantiene el desacoplamiento por interfaces (ADR-002) y la compatibilidad con los stubs existentes (ADR-012) sin alterar tests de otros casos de uso.

#### 📌 ADR-018: Criterios de cálculo de las métricas de analítica (CU-11, CU-16, CU-21)
* **Iteración / Fecha:** It7 · 26/11/2026
* **Contexto:** Los informes de analítica calculan medias, porcentajes y tiempos de espera a partir de datos potencialmente incompletos, requiriendo criterios deterministas y uniformes.
* **Decisión:** Estandarizar el redondeo a 2 decimales (`0.0` si no hay datos), medición en días naturales mediante `LocalDate` y `Clock` inyectado, asignación secuencial de citas para espera en CU-11, adherencia al 100% sin revisiones vencidas, cálculo de ocupación sobre tramos no disponibles en CU-16, exportación CSV con `;` (`seccion;clave;valor`) en CU-21 y propagación solo de `SecurityException` ante fallos de colaboradores.
* **Consecuencias:** Resultados deterministas y verificables en tests mediante reloj controlado, requiriendo interpretar los ceros junto a sus contadores asociados.

#### 📌 ADR-019: Controladores desacoplados por perfil en `cliente` y salto a `1.0.0-SNAPSHOT`
* **Iteración / Fecha:** ItN · 30/11/2026
* **Contexto:** Al iniciar la iteración de transición hacia la release candidata (`1.0.0-SNAPSHOT`), el módulo `cliente` requería una capa de controladores que orquestara los flujos de cada actor sin acoplar la interfaz visual directamente a las implementaciones del `servidor`.
* **Decisión:** Actualizar las versiones de los POM (`pom.xml`, `contratos`, `servidor`, `cliente`) a `1.0.0-SNAPSHOT` y estructurar el cliente en cuatro controladores separados por rol (`PortalPacienteServiciosControlador`, `MedicoClinicoControlador`, `AdmisionCitasControlador` y `AdminSistemaControlador`) validados mediante pruebas unitarias.
* **Consecuencias:** Aísla la capa de presentación de la lógica de negocio, facilita las pruebas automatizadas por perfil y sirve de base directa para conectar la interfaz JavaFX 21 (ADR-023).

#### 📌 ADR-020: Monitorización de componentes y recuperación ante fallos en memoria (CU-26)
* **Iteración / Fecha:** ItN · 30/11/2026
* **Contexto:** El requisito no funcional CU-26 (Fiabilidad, peso 25% en ISO 25010) exige comprobar que el sistema detecta fallos en sus componentes críticos y puede recuperarlos de forma controlada sin comprometer la disponibilidad operativa.
* **Decisión:** Definir el contrato `IGestorFiabilidadService` y el DTO `EstadoComponenteDTO` en `contratos`, implementar la gestión de estados, simulación de caídas y recuperación en `GestorFiabilidadServiceImpl` (`servidor`) y exponer dichas operaciones mediante `FiabilidadSistemaControlador` (`cliente`).
* **Consecuencias:** Permite verificar escenarios de fallo y recuperación de forma automatizada (`GestorFiabilidadServiceImplTest` y `FiabilidadSistemaControladorTest`) manteniendo el desacoplamiento por interfaces (ADR-002).

#### 📌 ADR-021: Validación de interoperabilidad mediante simuladores externos (CU-27)
* **Iteración / Fecha:** ItN · 30/11/2026
* **Contexto:** El sistema SESCAM debe asegurar interoperabilidad con estándares y sistemas clínicos externos (DICOM, HL7, HCE/RIS-PACS) según CU-27 (Compatibilidad, peso 20% en ISO 25010), sin depender de infraestructura hospitalaria real durante las pruebas.
* **Decisión:** Formalizar el contrato `IGestorCompatibilidadService` y `ResultadoCompatibilidadDTO` en `contratos`, implementar la verificación contra simuladores en `GestorCompatibilidadServiceImpl` (`servidor`) y conectar su flujo a través de `CompatibilidadSimuladoresControlador` (`cliente`).
* **Consecuencias:** Garantiza pruebas deterministas y reproducibles de intercambio clínico en cada build sin dependencias externas en ejecución.

#### 📌 ADR-022: Verificación de portabilidad multiplataforma y matriz de CI en GitHub Actions (CU-28)
* **Iteración / Fecha:** ItN · 30/11/2026
* **Contexto:** El caso de uso de calidad CU-28 (Portabilidad, peso 10% en ISO 25010) requiere asegurar que la compilación y ejecución funcionan sin incidencias entre distintos sistemas operativos (Windows, Linux, macOS).
* **Decisión:** Definir el enumerado `Plataforma`, el DTO `ResultadoPortabilidadDTO` y el contrato `IGestorPortabilidadService` en `contratos`, implementar la verificación de entorno en `GestorPortabilidadServiceImpl` (`servidor`) y `PortabilidadControlador` (`cliente`), y ampliar `.github/workflows/maven.yml` para ejecutar pruebas multiplataforma en CI.
* **Consecuencias:** Evita dependencias ocultas de rutas, codificaciones o librerías ligadas a un único sistema operativo y valida automáticamente la portabilidad en cada Pull Request.

#### 📌 ADR-023: Interfaz gráfica de escritorio en JavaFX 21 para el módulo cliente
* **Iteración / Fecha:** ItN · 30/11/2026
* **Contexto:** El módulo `cliente` requiere una interfaz gráfica ejecutable que permita operar los flujos de Paciente, Médico, Admisión y Administrador sobre los controladores desacoplados, sin acoplar `cliente` con `servidor` (CU-29) ni romper la ejecución *headless* de pruebas en GitHub Actions.
* **Decisión:** Adoptar **JavaFX 21** (`org.openjfx:javafx-controls` y `javafx-maven-plugin`) en `cliente/pom.xml` con punto de entrada `es.uclm.esi.iso2.cliente.ui.SescamJavaFxApp`, excluyendo el paquete visual `**/ui/**` de la cobertura de JaCoCo para centrar la métrica en los controladores.
* **Consecuencias:** Proporciona una interfaz de escritorio moderna con pestañas por perfil conectada directamente a los contratos e interfaces del sistema, ejecutable con `mvn -pl cliente javafx:run`.

---

## 🔓 2. Decisiones Abiertas

Las siguientes decisiones se encuentran en evaluación y se ratificarán en las próximas reuniones de seguimiento:

1. **Protocolo de comunicación cliente-servidor:** Elección definitiva entre REST/JSON o gRPC/Protobuf para el intercambio de datos entre clientes y backend.
2. **Tecnología de persistencia de datos:** Definición del ORM / base de datos (H2 para pruebas/desarrollo rápido vs. PostgreSQL para producción).

---

## 🏛️ 3. Modelo Arquitectónico MVC

El sistema aplica el patrón **Modelo-Vista-Controlador (MVC)** sobre una arquitectura cliente-servidor multicapa desacoplada mediante interfaces:

| Capa MVC | Módulos del Proyecto | Responsabilidad Principal |
| :--- | :--- | :--- |
| **Vista** | `cliente` (Escritorio JavaFX 21) | Interfaz gráfica de usuario por perfiles y visualización médica (visor DICOM). No contiene lógica de negocio. |
| **Controlador** | Controladores de `cliente` y Servicios (`servidor`) | Orquestan los flujos por actor (`PortalPaciente`, `Medico`, `Admision`, `Admin`), validan autenticación/roles (CU-22, CU-18) y delegan en el dominio. |
| **Modelo** | Lógica de Dominio (`servidor`) | Entidades, reglas de negocio clínicas, fiabilidad/portabilidad, persistencia e integración simulada con sistemas externos (HCE, RIS/PACS). |
| **Contratos** | Interfaces Java compartidas (`contratos`) | Definen las firmas de los métodos y DTOs, aislando la vista y los controladores de la implementación concreta. |

### Reglas de Arquitectura (Guardarraíles del Proyecto)
1. **Acceso estricto por capas:** La capa de presentación (Vista) nunca accede directamente al dominio de persistencia sin pasar por la capa de controladores/servicios.
2. **Inversión de dependencias:** Un módulo solo depende de interfaces/contratos, nunca de implementaciones concretas de otros submódulos.
3. **Diseño previo:** El desarrollador humano diseña las interfaces Java; el desarrollador/agente de IA implementa los métodos concretos.
4. **Trazabilidad:** Cualquier modificación en la arquitectura debe registrarse como un nuevo ADR antes de su implementación en código.