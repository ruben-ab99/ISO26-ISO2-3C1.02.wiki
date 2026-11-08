# ⚙️ Planes de Gestión de Configuración y Calidad

Para garantizar la trazabilidad y el cumplimiento metodológico del Proceso Unificado de Desarrollo (PUD) en el sistema del SESCAM, el equipo 3C1.02 define los siguientes planes. Ambos están conectados: el Plan de Configuración fija **cómo se versiona, revisa y construye** el producto, y el Plan de Calidad usa esos mismos mecanismos (pull requests, build, tags) para **verificar** las características de calidad.

---

## 1. Plan de Gestión de Configuración

### 1.1 Objetivo y alcance
Identificar, versionar y controlar todos los elementos del proyecto (código, documentación y artefactos de IA) durante las 9 iteraciones del PUD (It0, It1–It7 e ItN). Cada cambio debe ser trazable, revisado por un humano y reproducible con `mvn verify`, algo crítico porque parte del código lo generan agentes de IA.

### 1.2 Roles y responsabilidades
| Persona | Rol (según Acta 1 y autoevaluación) | Funciones en configuración |
| :--- | :--- | :--- |
| Rubén Alamino | Coordinación y Wiki | Mantiene la línea base de requisitos y la wiki; convoca la reunión semanal |
| Álvaro Meléndez, Javier Casasola | Expertos en GitHub / Git Flow | Protegen ramas, gestionan Kanban, crean releases y tags |
| Raúl Martínez, Silviu-Daniel Zamfir | Expertos en Maven / Arquitectura | Mantienen el POM padre, los módulos y los contratos |
| Álvaro Martínez | Actas | Registra decisiones que afecten a la configuración |

**Reglas:** cada componente tiene un **responsable** y un **revisor distintos** (quien implementa un módulo no lo prueba). La IA propone y el humano decide: ningún agente aprueba ni fusiona.

### 1.3 Elementos de configuración
| ID | Elemento | Ubicación | Responsable | Aprueba |
| :--- | :--- | :--- | :--- | :--- |
| CI-01 | Requisitos y casos de uso (CU-01 a CU-29) | Wiki y `.vpp` | Coordinación | Equipo en reunión |
| CI-02 | Diagramas UML (cliente y servidor) | Wiki y `diagramas/` | Autor del diagrama | Coordinación |
| CI-03 | Contratos / interfaces | Módulo `contratos` | Expertos Maven | Equipo |
| CI-04 | Código de cada módulo | Repositorio | Responsable de la iteración | Revisor de la iteración |
| CI-05 | Pruebas | `src/test` de cada módulo | Revisor/tester | Revisor/tester |
| CI-06 | POM padre y POM de módulos | Repositorio | Expertos Maven | Coordinación |
| CI-07 | `DECISIONS.md`, `CONTEXT.md`, `PLAN.md` y reglas de agentes | Raíz del repo | Coordinación | Equipo |
| CI-08 | Plantillas de issue y PR | `.github/` | Expertos GitHub | Coordinación |
| CI-09 | Documentación (wiki, actas, manual) | Wiki | Secretario | Coordinación |
| CI-10 | Releases y artefactos empaquetados | GitHub Releases | Expertos GitHub | Equipo |

### 1.4 Estructura Maven multimódulo
Proyecto padre (`radiodiagnostico`) con un módulo por componente. Los módulos solo dependen de interfaces (módulo `contratos`), nunca de la implementación de otro (programación orientada a interfaces, MVC).

| Módulo | Iteración | Casos de uso |
| :--- | :--- | :--- |
| `contratos` | It0 | Interfaces y DTO compartidos cliente–servidor |
| `seguridad-integracion` | It1 | CU-22, CU-18, CU-20 |
| `informes-imagenes` | It2 | CU-09, CU-23, CU-10 |
| `catalogo-admin` | It3 | CU-24, CU-17, CU-12 |
| `citacion` | It4 | CU-02, CU-14, CU-13, CU-15 |
| `prescripciones` | It5 | CU-06, CU-07, CU-08, CU-05 |
| `portal-paciente` | It6 | CU-01, CU-03, CU-04 |
| `analitica-auditoria` | It7 | CU-19, CU-11, CU-16, CU-21 |
| `servidor` y `cliente` | ItN | Ensamblan los módulos de cada capa y los despliegan |

Los POM de módulo heredan del padre; versiones de plugins y dependencias se centralizan en `dependencyManagement`. 

### 1.5 Estrategia de ramificación (Git Flow)
| Rama | Origen | Se integra en | Uso |
| :--- | :--- | :--- | :--- |
| `main` | — | — | Solo versiones liberadas y etiquetadas. **Prohibido el commit directo** |
| `develop` | `main` | `release/*` | Integración continua |
| `feature/CUxx-nombre` | `develop` | `develop` (PR) | Trabajo de una iteración o caso de uso |
| `release/x.y.z` | `develop` | `main` y `develop` (PR) | Cierre de cada iteración |
| `hotfix/x.y.z` | `main` | `main` y `develop` (PR) | Corrección urgente |

- `main` y `develop` exigen **pull request**, 1 aprobación de alguien distinto del autor.
- Commits en formato *Conventional Commits* (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`) con referencia al issue (`#12`).
- El código generado por IA se marca en el PR (casilla de la plantilla).

### 1.6 Plan de versiones (Semantic Versioning)
Versión `vMAYOR.MENOR.PARCHE`. Hasta `v1.0.0` los contratos cliente–servidor pueden cambiar (`0.y.z`). Al cerrar cada iteración se crea `release/x.y.z`, se fusiona en `main` y se etiqueta.

| Release | Plan original | Plan de recuperación | Iteración | Contenido | Fecha real |
| :--- | :--- | :--- | :--- | :--- | :--- |
| v0.0.1 | 11/10 | - | It0 | Estructura Maven y documentación | Sin liberar |
| v0.1.0 | 15/10 | 11/11 | It1 | Seguridad, roles e integración (contratos) | Sin liberar |
| v0.2.0 | 20/10 | 13/11 | It2 | **Línea base de la arquitectura**: informes e imágenes DICOM | Sin liberar |
| v0.3.0 | 22/10 | 16/11 | It3 | Catálogo, parámetros y pacientes | Sin liberar |
| v0.4.0 | 27/10 | 18/11 | It4 | Citación, agendas y notificaciones | Sin liberar |
| v0.5.0 | 30/10 | 20/11 | It5 | Solicitud y seguimiento de pruebas | Sin liberar |
| v0.6.0 | 3/11 | 23/11 | It6 | Portal del paciente | Sin liberar |
| v0.7.0 | 5/11 | 25/11 | It7 | Analítica y auditoría | Sin liberar |
| v1.0.0-rc.1 | 13/11 | 30/11 | ItN | Sistema integrado y probado | Sin liberar |
| v1.0.0 | 19/11 | 3/12 | ItN | Entrega del producto | Sin liberar |

**Versión de cada componente.** Cada módulo nace en `0.1.0` en su iteración. Sube MENOR si cambia su contrato antes de `1.0.0` y PARCHE si solo se corrige. En ItN todos pasan a `1.0.0`. 

### 1.7 Responsables y aprobación por iteración
| Iteración | Módulo | Responsable | Revisor/aprobador |
| :--- | :--- | :--- | :--- |
| It1 | `seguridad-integracion` | Raúl | Silviu |
| It2 | `informes-imagenes` | Álvaro Meléndez | Raúl |
| It3 | `catalogo-admin` | Rubén | Javier |
| It4 | `citacion` | Javier | Álvaro Martínez |
| It5 | `prescripciones` | Silviu | Rubén |
| It6 | `portal-paciente` | Álvaro Martínez | Álvaro Meléndez |
| It7 | `analitica-auditoria` | Raúl | Javier |

**Quién aprueba qué:** los **requisitos** los aprueba el equipo en la reunión semanal y quedan en acta; tras la línea base solo cambian mediante *change request* (issue con etiqueta). Cada **componente** lo aprueba su revisor al aceptar el PR. Cada **release** la aprueba el equipo completo.

### 1.8 Líneas base, builds y control de cambios
- **Líneas base:** BL0 requisitos (fin de It0), BL1 arquitectura (v0.2.0, It2), BL2 capacidad operacional (v0.7.0) y BL3 final (v1.0.0).
- **Builds:** `mvn -B verify` desde el POM padre, ejecutado automáticamente por GitHub Actions en cada push y PR a `main` y `develop`. Solo se etiqueta una release si el build completo pasa.
- **Control de cambios:** todo cambio nace como issue (objetivos y disciplinas RADIT, contratos afectados, criterios de aceptación, estimación en horas con y sin agente) → rama `feature/` → PR → revisión → merge. Los cambios sobre una línea base se evalúan en reunión y se registran en acta y en `DECISIONS.md`.

### 1.9 Auditoría del código generado por IA ("Man in the Loop")
Los agentes reciben solo interfaces, reglas de capa y criterios de aceptación aprobados. Todo código generado debe ser inspeccionado, probado y aprobado por un humano distinto del autor antes de fusionarse. La IA propone, el humano audita y aprueba.

---

## 2. Plan de Gestión de Calidad (ISO 25010)

### 2.1 Enfoque
Se aplica *quality by design*: la calidad se define como adecuación al uso y se mide con un modelo de calidad ponderado (características + peso) derivado de ISO/IEC 25010. Las características se formalizan como **casos de uso de calidad (CU-25 a CU-29)** en [[Requisitos y casos de uso]] y se verifican con los mecanismos del Plan de Configuración.

### 2.2 Características elegidas y justificación
| Característica | CU | Peso | Por qué es importante en este producto |
| :--- | :--- | :--- | :--- |
| **Seguridad** | CU-25 | 30 % | Datos clínicos: confidencialidad, integridad, trazabilidad y autenticidad |
| **Fiabilidad** | CU-26 | 25 % | Hospital 24/7: la caída del sistema interrumpe urgencias |
| **Compatibilidad** | CU-27 | 20 % | El enunciado exige integrar SSO, HCE, admisión y RIS/PACS (DICOM, HL7, FHIR) |
| **Mantenibilidad** | CU-29 | 15 % | Arquitectura modular y código generado por agentes: debe poder cambiarse sin romper módulos |
| **Portabilidad** | CU-28 | 10 % | Clientes de escritorio, móvil y web sobre un único contrato |

**Características no priorizadas (se vigilan sin CU propio):** adecuación funcional (se cubre con las pruebas de aceptación de CU-01 a CU-24), eficacia de desempeño (criterio de carga de imágenes DICOM dentro de CU-23) y capacidad de uso (accesibilidad, a revisar cuando exista el cliente). Se descartan como prioritarias por alcance y tiempo del proyecto. 

### 2.3 Cómo se controlan
| Característica | Criterio medible | Cómo se verifica | Cuándo |
| :--- | :--- | :--- | :--- |
| Seguridad | 0 accesos sin autenticación y rol; 100 % de accesos registrados | Pruebas JUnit de autorización por rol; revisión de logs de auditoría | It1 e It7, y en ItN |
| Fiabilidad | Disponibilidad ≥ 99,9 %; recuperación < 15 min | Prueba de fallo y recuperación sobre el sistema integrado | ItN |
| Compatibilidad | Conformidad DICOM/HL7/FHIR sin pérdida de datos | Pruebas de contrato con stubs y simuladores | It1, It2 e ItN |
| Mantenibilidad | 0 dependencias a implementaciones ajenas; cobertura ≥ 70 % | Regla de dependencias en el build y cobertura de pruebas (JaCoCo) | Cada iteración |
| Portabilidad | Misma funcionalidad en web, escritorio y móvil | Build y pruebas en distintas plataformas | ItN |

Las herramientas de análisis (cobertura, reglas de dependencias, complejidad) se incorporan al build cuando exista código; hasta entonces se registran como propuesta.

### 2.4 Cómo se mejora (ciclo PDCA por iteración)
1. **Plan:** al iniciar la iteración se fijan los umbrales de calidad aplicables a sus CU.
2. **Do:** se implementa (con IA) respetando contratos y reglas de capa.
3. **Check:** el revisor evalúa siguiendo los pasos de ISO 25040 (establecer, especificar, diseñar, ejecutar y finalizar la evaluación) y calcula un **índice de calidad = Σ (peso × valor 0–100)** de las características que aplican. Objetivo mínimo: 70.
4. **Act:** las no conformidades abren issues de corrección y las acciones preventivas se anotan en acta o en `DECISIONS.md`.

### 2.5 Refactoring asistido con IA
Se usan herramientas LLM (p. ej. GitHub Copilot) para detectar *code smells*, reducir la complejidad ciclomática y mejorar la legibilidad **sin alterar el comportamiento**. Cada refactorización pasa por PR, con las mismas pruebas en verde, y la aprueba un humano.

### 2.6 Calidad del proceso
Como referencia de madurez se toman las prácticas del nivel 2 de MMIS 2.0: planificación de proyectos, control y evaluación, gestión de la configuración, medición y aseguramiento de la calidad. No se busca certificación; se usa como lista de comprobación de que el proceso es gestionado y repetible.