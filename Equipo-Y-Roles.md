# 🧑‍💻 Equipo y Roles
 
El equipo 3C1.02 está formado por **6 personas** con perfil junior y sin especialidad fija, cada una con una dedicación de 10 h/semana (60 h/semana de equipo). La IA se incorpora como un miembro no humano: una herramienta que propone, mientras la responsabilidad final recae en los integrantes humanos.
 
## 1. Integrantes y roles
 
| Integrante | Rol | Responsabilidad principal |
| :--- | :--- | :--- |
| Rubén Alamino | Coordinador y Responsable de Wiki | Coordina al equipo, mantiene la wiki y la documentación estructural y custodia la línea base de requisitos |
| Álvaro Meléndez | Experto en GitHub y Git Flow | Tablero Kanban, protección de ramas, issues, releases y tags |
| Javier Casasola | Experto en GitHub y Git Flow | Tablero Kanban, protección de ramas, issues, releases y tags |
| Raúl Martínez | Experto en Maven y Arquitectura | Co-responsable del repositorio; POM padre, módulos y contratos |
| Silviu-Daniel Zamfir | Experto en Maven y Arquitectura | POM padre, módulos y contratos; diagramas UML |
| Álvaro Martínez | Secretario; Maven y Arquitectura | Redacta las actas y documenta decisiones y compromisos; apoyo en Maven |
 
Todos los integrantes pueden desempeñar cualquier disciplina (requisitos, análisis, diseño, implementación y pruebas); el rol indica la responsabilidad principal, no una especialidad exclusiva. Cada integrante redacta además su aportación en [[Autoevaluacion y experiencia]].
 
## 2. Responsables y revisores por iteración
 
| Iteración | Módulo | Responsable | Revisor/tester |
| :--- | :--- | :--- | :--- |
| It1 | `seguridad-integracion` | Raúl | Silviu |
| It2 | `informes-imagenes` | Álvaro Meléndez | Raúl |
| It3 | `catalogo-admin` | Rubén | Javier |
| It4 | `citacion` | Javier | Álvaro Martínez |
| It5 | `prescripciones` | Silviu | Rubén |
| It6 | `portal-paciente` | Álvaro Martínez | Álvaro Meléndez |
| It7 | `analitica-auditoria` | Raúl | Javier |
 
El responsable lidera la iteración y el revisor audita el código y ejecuta las pruebas, siempre una persona distinta del autor. Dentro de cada iteración, las seis personas se reparten el trabajo en parejas: un par diseña los casos de prueba mientras otro diseña y revisa la implementación de los agentes.
 
## 3. Reparto entre humanos y agentes de IA
 
| Actividad | Quién |
| :--- | :--- |
| Identificación de requisitos y priorización de casos de uso | Humanos |
| Planificación del proyecto y estimación | Humanos (contrastada con la IA) |
| Análisis y diseño de los casos de uso | Humanos |
| Decisiones de arquitectura y diseño de interfaces y contratos | Humanos |
| Diseño de los casos de prueba unitarios y de integración | Humanos |
| Revisión, auditoría y aprobación del código | Humanos |
| Esqueletos de diseño y propuestas de desglose | Agentes de IA (supervisados) |
| Implementación de los contratos | Agentes de IA (GitHub Copilot, Claude y Gemini) |
| Implementación y ejecución de los casos de prueba | Agentes de IA |
| Propuestas de refactorización | Agentes de IA |
 
Principio rector: **el Ingeniero diseña las interfaces y la IA implementa los contratos**. La IA propone, el humano audita y aprueba.
 
## 4. Organización y comunicación
 
- **Reunión semanal** los domingos a las 13:00 (online, por Discord o Teams). Cada reunión se documenta en [[Actas de reuniones]].
- **Trazabilidad:** las decisiones y compromisos de cada acta se convierten en issues de GitHub y se siguen en el tablero Kanban del proyecto.
- **Ramas y revisión:** trabajo en ramas `feature/`, integración mediante pull request y aprobación de otra persona (ver [[Planes de Gestión]]).
- **Decisiones:** se registran en [[Decisiones]] y en `DECISIONS.MD`.
## 5. Normas de trabajo
- El autor de un módulo no lo prueba ni lo aprueba.
- No se hacen commits directos a `main`.
- Ningún código generado por IA se fusiona sin revisión humana.
- Toda decisión de arquitectura se registra antes de implementarse.
 