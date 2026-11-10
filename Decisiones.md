# 🏗️ Decisiones de Arquitectura y Modelo MVC

Esta página resume el registro de decisiones de arquitectura del proyecto (unificado y sincronizado con el archivo `DECISIONS.MD` ubicado en la raíz del repositorio) y describe la arquitectura **Modelo-Vista-Controlador (MVC)** sobre la que se construye el sistema de radiodiagnóstico del SESCAM.

---

## 📋 1. Registro de Decisiones de Arquitectura (ADRs)

### Tabla Resumen de Decisiones

| ID | Decisión | Estado | Origen / Trazabilidad |
| :--- | :--- | :--- | :--- |
| **ADR-001** | Proyecto Maven multimódulo con POM padre, servidor y cliente | Aprobado | PR #3 · Acta 1 |
| **ADR-002** | Módulo de contratos para interfaces y DTOs compartidos | Aprobado | Plan de Configuración · Issue #3 |
| **ADR-003** | Mapeo 1 RF : 1 CU (24 Casos de Uso funcionales) | Aprobado | Issue #4 · Wiki Requisitos |
| **ADR-004** | Agrupación de CUs por módulo Maven (n CU : 1 iteración) | Aprobado | Issue #10 · Wiki PUD |
| **ADR-005** | Equipo polivalente, autor distinto del tester y reparto humano/IA | Aprobado | Issues #10 y #17 · Wiki PUD |
| **ADR-006** | Reserva de contingencia del 15% y licencias de IA a 0 € | Aprobado | Wiki PUD · Planes de Gestión |
| **ADR-007** | Git Flow, Pull Requests obligatorios, Conventional Commits y SemVer | Aprobado | Acta 1 · Plan de Configuración |
| **ADR-008** | Requisitos no funcionales como casos de uso de calidad (CU-25 a CU-29) | Aprobado | Acta 3 · Issues #14, #15, #16 |
| **ADR-009** | Auditoría humana obligatoria de todo el código generado por IA | Aprobado | Acta 1 · Plan de Configuración |
| **ADR-010** | Stack tecnológico: Java 21 LTS, Maven, GitHub Actions y Visual Paradigm | Aprobado | Enunciado · README |

---

### Desglose Detallado de Decisiones

#### 📌 ADR-001: Arquitectura multimódulo en Maven
* **Contexto:** Se requiere desarrollar una arquitectura cliente-servidor para la gestión de radiodiagnóstico del SESCAM con componentes que evolucionen de forma independiente.
* **Decisión:** Crear un POM padre (`radiodiagnostico`) que centralice dependencias y versiones, con submódulos independientes (`servidor` y `cliente`).
* **Consecuencias:** Desacoplamiento entre presentación y backend, compilación unificada desde la raíz mediante `mvn clean verify` y gestión limpia de versiones.

#### 📌 ADR-002: Módulo de Contratos e Interfaces
* **Contexto:** Se debe garantizar la mantenibilidad y modularidad (CU-29), asegurando que los módulos solo dependan de interfaces orientadas al principio de *diseño por contrato*.
* **Decisión:** Definir interfaces Java claras en la capa backend/servidor antes de la implementación concretada por desarrolladores o agentes de IA.
* **Consecuencias:** Independencia de la implementación interna, facilidad para sustituir clases concretas y posibilitar la generación de pruebas aisladas mediante stubs.

#### 📌 ADR-003: Mapeo 1 RF : 1 CU (24 Casos de Uso Funcionales)
* **Contexto:** El enunciado especifica las necesidades funcionales del sistema SESCAM distribuidas por actores.
* **Decisión:** Mapear cada requisito funcional a un caso de uso (CU-01 a CU-21) e incorporar 3 CUs transversales funcionales: **CU-22 Autenticarse (SSO)**, **CU-23 Visualizar imágenes DICOM** y **CU-24 Consultar catálogo de pruebas**.
* **Consecuencias:** Trazabilidad directa de 24 casos de uso funcionales completos. CU-22 condiciona el acceso y la seguridad, situándose en la primera iteración de Elaboración (It1).

#### 📌 ADR-004: Agrupación de CUs por Módulo e Iteración
* **Contexto:** Realizar 24 iteraciones independientes (1 CU : 1 iteración) generaba sobrecarga inasumible de gestión.
* **Decisión:** Agrupar casos de uso cohesionados por módulo Maven en 7 iteraciones de construcción/elaboración (It1 a It7), respetando dependencias, riesgo, valor para el cliente y cohesión.
* **Consecuencias:** Generación de entregables con sentido funcional en releases ordenadas (v0.1.0 a v0.7.0) y reducción de la sobrecarga de gestión.

#### 📌 ADR-005: Organización del Equipo y Reparto Humano / IA
* **Contexto:** El equipo consta de 6 integrantes con dedicación semanal planificada.
* **Decisión:** Asumir un equipo polivalente donde **quien implementa un módulo nunca realiza sus pruebas**. Los humanos asumen el análisis, diseño y validación; los agentes de IA apoyan en la generación de código y pruebas.
* **Consecuencias:** Reducción estimada de esfuerzo (-20% en R/A/D, -55% en implementación, -40% en pruebas) sujeta a recalibración periódica con las horas reales.

#### 📌 ADR-006: Reserva de Contingencia y Presupuesto de Herramientas
* **Contexto:** Se requiere estimar costes realistas mitigando el sesgo de optimismo de la IA.
* **Decisión:** Establecer una reserva de contingencia del 15% sobre las horas funcionales y utilizar herramientas de IA con licencias educativas/gratuitas (Copilot, Gemini, Claude) con coste directo de 0 €.
* **Consecuencias:** Control estricto del presupuesto centrado en horas hombre (20 €/h) sin costes añadidos de licencias software.

#### 📌 ADR-007: Estrategia de Ramificación y Gestión de Configuración (Git Flow)
* **Contexto:** Necesidad de garantizar la trazabilidad de cambios en un entorno colaborativo.
* **Decisión:** Adoptar Git Flow con ramas `main`, `develop` y ramas de funcionalidad `feature/`. Prohibidos los commits directos a `main` y `develop`. Aplicar Semantic Versioning (SemVer) y Conventional Commits.
* **Consecuencias:** Todo cambio requiere un Issue previo, desarrollo en rama propia y un Pull Request integrado mediante integración continua (CI).

#### 📌 ADR-008: Requisitos No Funcionales como Casos de Uso de Calidad (ISO 25010)
* **Contexto:** Formalización de la calidad del producto según ISO 25010 (*Quality by Design*).
* **Decisión:** Definir 5 CUs de calidad transversales con pesos específicos: **CU-25 Seguridad (30%)**, **CU-26 Fiabilidad (25%)**, **CU-27 Compatibilidad (20%)**, **CU-29 Mantenibilidad (15%)** y **CU-28 Portabilidad (10%)**.
* **Consecuencias:** La calidad no es una fase final sino una condición verificable en cada build mediante criterios medibles y pruebas automatizadas.

#### 📌 ADR-009: Auditoría Humana del Código Generado por IA ("Man in the Loop")
* **Contexto:** Mitigar alucinaciones, código redundante o de baja calidad producido por modelos LLM.
* **Decisión:** Todo código o test generado por IA debe ser inspeccionado, compilado localmente (`mvn clean verify`) y aprobado por un miembro humano del equipo antes de ser fusionado.
* **Consecuencias:** Garantía de calidad y ausencia de deuda técnica no supervisada en la rama principal.

#### 📌 ADR-010: Stack Tecnológico y Unificación de Versiones
* **Contexto:** Coexistencia de referencias entre versiones de Java en documentación y configuración.
* **Decisión:** Unificar el entorno de desarrollo y ejecución en **Java 21 LTS**, respaldado por Maven, JUnit 5, GitHub Actions (CI) y Visual Paradigm para el modelado SysML/UML.
* **Consecuencias:** Garantía de reproducibilidad de builds en cualquier entorno de desarrollo y en la integración continua.

---

## 🔓 2. Decisiones Abiertas

Las siguientes decisiones se encuentran en evaluación y se ratificarán en las próximas reuniones de seguimiento:

1. **Protocolo de comunicación cliente-servidor:** Elección definitiva entre REST/JSON o gRPC/Protobuf para el intercambio de datos entre clientes y backend.
2. **Tecnología de persistencia de datos:** Definición del ORM / base de datos (H2 para pruebas/desarrollo rápido vs. PostgreSQL para producción).
3. **Ratificación final de umbrales ISO 25010:** Ajuste del porcentaje mínimo de cobertura en JaCoCo ($\ge 70\%$) según avance la complejidad del dominio.

---

## 🏛️ 3. Modelo Arquitectónico MVC

El sistema aplica el patrón **Modelo-Vista-Controlador (MVC)** sobre una arquitectura cliente-servidor multicapa desacoplada mediante interfaces:

| Capa MVC | Módulos del Proyecto | Responsabilidad Principal |
| :--- | :--- | :--- |
| **Vista** | `cliente` (Web, Escritorio, Móvil) | Interfaz de usuario y visualización médica (visor DICOM). No contiene lógica de negocio. |
| **Controlador** | Servicios REST / Controllers (`servidor`) | Recibe las peticiones de los clientes, valida autenticación/roles (CU-22, CU-18) y delega en el dominio. |
| **Modelo** | Lógica de Dominio (`servidor`) | Entidades, reglas de negocio clínicas, persistencia e integración con sistemas externos (HCE, RIS/PACS). |
| **Contratos** | Interfaces Java compartidas | Definen las firmas de los métodos y DTOs, aislando la vista y el controlador de la implementación. |

### Reglas de Arquitectura (Guardarraíles del Proyecto)
1. **Acceso estricto por capas:** La capa de presentación (Vista) nunca accede directamente al dominio de persistencia sin pasar por la capa de servicio/controlador.
2. **Inversión de dependencias:** Un módulo solo depende de interfaces/contratos, nunca de implementaciones concretas de otros submódulos.
3. **Diseño previo:** El desarrollador humano diseña las interfaces Java; el desarrollador/agente de IA implementa los métodos concretos.
4. **Trazabilidad:** Cualquier modificación en la arquitectura debe registrarse como un nuevo ADR antes de su implementación en código.