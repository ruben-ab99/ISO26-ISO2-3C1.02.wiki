# 🏛️ Decisiones de Arquitectura y Modelo MVC
 
Esta página resume el registro de decisiones del proyecto (`DECISIONS.MD` del repositorio, que es la fuente) y describe el modelo MVC sobre el que se construye el sistema. Cada decisión indica su **estado**: *Aprobado* (acordado y reflejado en la wiki o en actas), *Propuesto* (pendiente de ratificar en reunión) o *Abierto* (aún sin decidir).
 
## 1. Registro de decisiones (DECISIONS.md)
 
| ID | Decisión | Estado | Origen |
| :--- | :--- | :--- | :--- |
| ADR-001 | Proyecto Maven multimódulo con POM padre, `servidor` y `cliente` | Aprobado | 19/10, PR #3 |
| ADR-002 | Módulo `contratos` con las interfaces y DTO compartidos | Propuesto | Plan de Configuración (1.4); ratificar en Acta 4 (8/11) |
| ADR-003 | Relación 1 RF : 1 CU y agrupación de los CU en iteraciones por módulo | Aprobado | PUD, supuesto 4 |
| ADR-004 | Orden de las iteraciones por dependencias, riesgo, valor y cohesión | Aprobado | PUD, sección 2 |
| ADR-005 | Equipo polivalente, autor distinto del tester y reparto humano/IA | Aprobado | PUD, supuestos 6 y 7 |
| ADR-006 | Reserva de contingencia del 15 % y licencias de IA a 0 € | Aprobado | PUD, supuestos 8 y 9 |
| ADR-007 | Git Flow, pull requests obligatorios, Conventional Commits y SemVer | Aprobado | Acta 1; Plan de Configuración |
| ADR-008 | Requisitos no funcionales como casos de uso de calidad (CU-25 a CU-29) | Aprobado (pesos por ratificar) | Acta 3; issue #14 |
| ADR-009 | Auditoría humana de todo el código generado por IA | Aprobado | Acta 1; Plan de Configuración (1.9) |
| ADR-010 | Stack: Java, Maven, GitHub (Actions), Visual Paradigm y agentes de IA | Aprobado, con un punto abierto | Enunciado |
 
### ADR-001: Arquitectura multimódulo en Maven
- **Contexto:** el enunciado exige una arquitectura cliente-servidor con distintos tipos de cliente y componentes que evolucionen de forma independiente.
- **Decisión:** POM padre que centraliza versiones y plugins, módulo `servidor` (lógica de negocio e integración con los servicios del SESCAM) y módulo `cliente` (interfaz de usuario).
- **Consecuencias:** menor acoplamiento entre presentación y negocio, compilación desde la raíz y posibilidad de que la IA implemente contratos de forma aislada. Exige control estricto de paquetes y del ciclo de vida de Maven.
### ADR-002: Módulo `contratos`
- **Contexto:** el CU-29 exige que los módulos solo dependan de interfaces, y el enunciado indica que "el ingeniero diseña las interfaces; la IA implementa los contratos".
- **Decisión:** crear el módulo `contratos` con las interfaces y los DTO compartidos entre cliente y servidor. Ningún módulo depende de la implementación de otro. Amplía la estructura de ADR-001.
- **Consecuencias:** desacopla los módulos y permite sustituir implementaciones; el build puede comprobar las dependencias. Añade un módulo que hay que mantener estable.
### ADR-003: 1 RF : 1 CU y agrupación por módulo
- **Contexto:** el enunciado sugiere 1 RF : 1 CU y 1 CU : 1 iteración, pero con 10 h/semana por persona, 24 iteraciones de 4 a 11 horas no son operativas.
- **Decisión:** se mantiene 1 RF : 1 CU y se agrupan los CU cohesionados de igual prioridad en una iteración, que produce un módulo Maven (7 iteraciones, It1 a It7).
- **Consecuencias:** menos sobrecarga de gestión y releases con sentido funcional; la trazabilidad por CU se conserva en la tabla de horas.
### ADR-004: Criterios de orden de las iteraciones
- **Decisión:** se ordena por este orden de criterios: dependencias (un caso incluido va antes), riesgo (SSO, roles, integración, DICOM e informes se atacan primero), valor para el cliente (flujo clínico antes que estadísticas) y cohesión por módulo.
- **Consecuencias:** los riesgos altos se tratan en la Elaboración; las iteraciones no se solapan.
### ADR-005: Equipo polivalente y reparto humano/IA
- **Decisión:** los seis integrantes tienen el mismo perfil junior y pueden hacer cualquier disciplina; quien implementa un módulo no lo prueba. Los humanos deciden y diseñan; los agentes implementan y ejecutan pruebas.
- **Consecuencias:** el esfuerzo se estima con una reducción del 20 % en requisitos, análisis y diseño, del 55 % en implementación y del 40 % en pruebas. Son hipótesis que se recalibrarán con las horas reales.
### ADR-006: Contingencia y licencias
- **Decisión:** reserva del 15 % sobre el desarrollo por el sesgo de optimismo de la IA y las reuniones; licencias de IA a 0 € (Copilot y Gemini con licencia de estudiante, Claude con plan gratuito).
- **Consecuencias:** el presupuesto solo incluye mano de obra; si se contrata alguna suscripción hay que sumarla.
### ADR-007: Gestión de la configuración
- **Decisión:** Git Flow (`main`, `develop`, `feature/`, `release/`, `hotfix/`), sin commits directos a `main`, pull requests con una aprobación de otra persona, Conventional Commits y Semantic Versioning.
- **Consecuencias:** cada cambio es trazable y revisado; el detalle está en el Plan de Gestión de Configuración.
### ADR-008: Requisitos no funcionales como casos de uso de calidad
- **Contexto:** el Tema 3 pide derivar requisitos funcionales y no funcionales según ISO 25010 (*quality by design*).
- **Decisión:** cinco casos de uso de calidad (seguridad 30 %, fiabilidad 25 %, compatibilidad 20 %, mantenibilidad 15 % y portabilidad 10 %), cada uno con criterio medible y verificación. Se vigilan sin CU propio la adecuación funcional, el desempeño y la capacidad de uso.
- **Consecuencias:** la calidad es verificable y trazable. Pesos y umbrales son una propuesta inicial que se ratifica en reunión.
### ADR-009: Auditoría humana del código de IA
- **Decisión:** todo el código generado por IA se inspecciona, prueba y aprueba por un humano distinto del autor antes de fusionarse. La IA propone y el humano audita.
- **Consecuencias:** la revisión humana limita la velocidad, pero evita decisiones arquitectónicas por omisión y deuda técnica.
### ADR-010: Stack y herramientas
- **Decisión:** Java con Maven y JUnit, GitHub (repositorio, Projects, Actions y wiki), Visual Paradigm para el modelado UML y agentes de IA como herramienta de apoyo.
- **Punto abierto:** unificar la versión de Java; el `README` indica Java 25, pero el POM y el workflow de GitHub Actions usan Java 21.
## 2. Decisiones abiertas
- **Protocolo de comunicación cliente-servidor** (tecnología y formato de los contratos).
- **Persistencia** de los datos (tecnología de base de datos).
- **Versión de Java** (ver ADR-010).
- **Ratificación de pesos y umbrales** de los casos de uso de calidad (ADR-008).
- **Herramientas de análisis de calidad** del build (cobertura, reglas de dependencias, complejidad).
## 3. Modelo MVC
 
El sistema aplica el patrón **Modelo-Vista-Controlador** sobre una arquitectura cliente-servidor multicapa. El módulo `contratos` define las interfaces entre capas, de modo que cada módulo se comunica con los demás solo a través de ellas (programación orientada a interfaces).
 
<img width="854" height="480" alt="Gemini_Generated_Image_c672mvc672mvc672" src="https://github.com/user-attachments/assets/9721f47d-b15b-44f3-9860-770c7cd2255f" />
 
| Capa MVC | Módulos | Responsabilidad |
| :--- | :--- | :--- |
| **Vista** | `cliente` (web, escritorio y móvil) | Interfaz de usuario y visor DICOM; no contiene lógica de negocio |
| **Controlador** | Controladores del `servidor` | Reciben las peticiones del cliente, comprueban el rol y delegan en los servicios mediante los contratos |
| **Modelo** | Módulos funcionales (`seguridad-integracion`, `informes-imagenes`, `catalogo-admin`, `citacion`, `prescripciones`, `portal-paciente`, `analitica-auditoria`) | Dominio, reglas de negocio, persistencia e integración con sistemas externos |
| **Contratos** | `contratos` | Interfaces y DTO compartidos entre capas |
 
**Reglas de la arquitectura** (guardarraíles para los agentes de IA):
- La vista nunca accede directamente al modelo; siempre pasa por el controlador.
- Un módulo solo depende de `contratos`, nunca de la implementación de otro.
- El Ingeniero diseña las interfaces; la IA implementa los contratos.
- Cualquier cambio de arquitectura se registra como decisión (ADR) antes de implementarse.
 