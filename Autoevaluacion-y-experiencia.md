# 🧠 Autoevaluación y Experiencia del Equipo (Noviembre del 2026)

En esta sección, los miembros del equipo 3C1.02 reflexionan de forma individual sobre su experiencia durante el desarrollo del sistema de radiodiagnóstico para el SESCAM. Se hace especial hincapié en la adaptación del PUD.

---

### Raúl Martínez
**Rol:** Experto en Maven y Arquitectura

### Raúl Martínez
**Rol:** Experto en Maven y Arquitectura

> "A lo largo del desarrollo completo del sistema para el SESCAM bajo el proceso PUD —abarcando desde las fases iniciales de Inicio y Elaboración hasta Construcción y Transición—, mi trabajo como Experto en Maven y co-responsable del repositorio ha evolucionado desde la definición arquitectónica hasta la implementación, integración y auditoría del sistema. En las primeras semanas me centré en sentar las bases: configurar la estructura multimódulo en Maven (`contratos`, `servidor` y `cliente`), definir la arquitectura desacoplada por interfaces (ADR-001 y ADR-002) y colaborar en el montaje del repositorio y la Wiki. Haber construido ese 'molde' desde el principio fue clave para que, al introducir agentes de IA en la fase de programación, el código generado respetara las capas y no desordenara la arquitectura.
>
> Durante las fases de Elaboración, Construcción y Transición participé directamente en el diseño por contrato, implementación asistida por IA y pruebas unitarias de buena parte del núcleo funcional y transversal del sistema: la autenticación SSO (CU-22), la integración hospitalaria (CU-20), el catálogo y configuración del sistema (CU-24 y CU-17), los informes y registro de realización de pruebas (CU-09 y CU-10), la gestión de citas y notificaciones (CU-13 y CU-02), las solicitudes y prescripciones médicas (CU-06, CU-07 y CU-05), las incidencias y encuestas del portal del paciente (CU-04) y las estadísticas de solicitudes (CU-11). Además, en la iteración final (ItN) me encargué de alinear las versiones a `1.0.0` y estructurar los controladores desacoplados por perfil en el módulo `cliente` (ADR-019).
>
> Más allá de picar código, una parte fundamental de mi trabajo fue la revisión cruzada de Pull Requests de mis compañeros y el control de calidad de la integración continua (`mvn clean verify`), asegurando que los módulos no se acoplaran entre sí y que los permisos por rol y la auditoría funcionaran de forma transversal. Como balance personal, me llevo lo importante que es el enfoque 'Man in the Loop' (ADR-009): la IA multiplica la velocidad de implementación y de generación de pruebas en JUnit, pero la responsabilidad de que los contratos sean coherentes, las ramas estén limpias y el sistema sea mantenible sigue siendo 100 % del criterio humano."

---

### Rubén Alamino
**Rol:** Coordinador y Responsable de Wiki

> "Como coordinador y responsable de la wiki, mi trabajo se ha centrado en coordinar al grupo y las entregas, y con la ayuda de Raúl poner a punto la wiki para que se vea lo mejor y más completa posible. A parte de dichas responsabilidades, como todos mis compañeros, he hecho un poco de todo, como la definición del PUD o generación de código con ayuda de IA apoyándonos en prompts proporcionados por los profesores o desarrollados por nosotros mismos."

---

### Álvaro Meléndez
**Rol:** Experto en GitHub y Git Flow

> > *"Tras concluir el proyecto, evalúo mi desempeño en la gestión de la configuración con GitHub y Git Flow como altamente sólido, habiendo garantizado la integridad, coherencia y trazabilidad de cada elemento de configuración a lo largo del ciclo de vida. Estructuré rigurosamente el flujo de trabajo mediante ramas permanentes (master y develop) y temporales (feature, release y hotfix), lo que evitó colisiones entre desarrolladores y permitió establecer líneas base (baselines) inmutables etiquetadas bajo los criterios de Semantic Versioning 2.0. Asimismo, integré la gestión de cambios con el aseguramiento de la calidad mediante pull requests revisadas y flujos automatizados de construcción (build) y pruebas unitarias y de regresión antes de cada fusión, logrando mantener la estabilidad del producto en producción, minimizar el impacto de las correcciones urgentes y preservar una alta mantenibilidad y limpieza en el repositorio."*

---

### Javier Casasola
**Rol:** Experto en GitHub y Git Flow

> > *"Durante estas primeras semanas del proyecto, centradas en las fases de Inicio y Elaboración del PUD, mi trabajo como Experto en GitHub y Git Flow se ha enfocado en preparar el entorno de trabajo colaborativo antes de empezar a programar. Junto a Álvaro Meléndez, me he encargado de configurar el tablero Kanban del proyecto y de definir cómo vamos a trabajar con Git Flow: una rama develop como base de integración, ramas por caso de uso enlazadas a sus issues, protección de ramas para que nada entre sin revisión y releases con versionado semántico al cierre de cada iteración. Mi principal reto ha sido adaptar el PUD a GitHub, haciendo que cada iteración planificada tuviera su reflejo en issues, ramas y versiones (de v0.1.0 a v1.0.0), de forma que el avance del proyecto se pueda seguir de un vistazo en el tablero. Considero que esta organización es clave para la fase de Construcción: cuando usemos la IA para generar código, la revisión obligatoria en las Pull Requests y la trazabilidad entre issue, rama y commit serán las que nos permitan auditar lo que produce y mantener el control humano sobre el proyecto."*

---

### Silviu-Daniel Zamfir
**Rol:** Experto en Maven y Arquitectura

> A lo largo del desarrollo completo del proyecto del SESCAM —abarcando las fases de Inicio, Elaboración, Construcción y Transición bajo el proceso PUD—, mi rol como **Experto en Maven y Arquitectura** ha evolucionado desde la definición conceptual inicial hasta la implementación, verificación y cierre de calidad del sistema. Durante las primeras semanas senté las bases del proyecto configurando la estructura multimódulo en Maven (`contratos`, `servidor` y `cliente`) sobre Java 21, diseñando los diagramas UML e integrando los criterios de calidad de la norma **ISO 25010** (`ADR-008`), además de cuadrar la estimación de costes y contingencias del PUD y estructurar la Wiki y el registro de decisiones de arquitectura (`DECISIONS.MD`).

> En las fases de Construcción y Transición pude comprobar que haber definido desde el principio una arquitectura desacoplada por contratos (`ADR-002`) y reglas claras de **Git Flow** evitó que el proyecto perdiera el rumbo al incorporar herramientas de IA. Siguiendo el patrón de inyección de dependencias por constructor (`ADR-012`), participé en el desarrollo de funcionalidades clave del núcleo del sistema: la gestión de pacientes con baja lógica (**CU-12**), la gestión de agendas médicas por tramos horarios con bloqueo lógico (**CU-14**), la gestión de listas de espera priorizadas por urgencia clínica y orden FIFO (**CU-15**) y la gestión de solicitudes y agendas del médico (**CU-08**).

> Finalmente, en el cierre de calidad y mantenimiento me encargué de configurar en el POM padre los informes automatizados de **Surefire**, **JaCoCo** (asegurando el umbral mínimo del 75 % de cobertura) y **`maven-site-plugin`**, además de diseñar y automatizar baterías de pruebas unitarias en **JUnit 6** aplicando clases de equivalencia, valores límite y conjetura de errores[cite: 19, 97, 99, 100]. Como balance personal, el mayor aprendizaje ha sido interiorizar el enfoque *"Man in the Loop"* (`ADR-009`): la IA acelera enormemente la codificación y la generación de pruebas, pero sin una arquitectura limpia, revisión humana constante y auditoría cruzada entre compañeros es imposible garantizar un software mantenible y con el CI siempre en verde.

---

### Álvaro Martínez
**Rol:** Secretario (apoyo en Maven y Arquitectura)

> *"Como Secretario, mi trabajo en las fases de Inicio y Elaboración consistió en dejar constancia de lo que decidíamos: redactar las actas y registrar las primeras decisiones de arquitectura (ADR-002 a ADR-007) para que cada acuerdo tuviera un responsable, una fecha y un issue asociado. En la fase de Construcción he sido responsable de la It7 (`analitica-auditoria`), con los casos de uso CU-19, CU-11, CU-16 y CU-21. Mi principal reto ha sido que los servicios de analítica necesitaban leer datos de módulos que ya estaban cerrados (citación, agendas y prescripciones) sin romper sus contratos. Lo resolvimos añadiendo consultas de solo lectura como métodos default (ADR-017) y fijando en ADR-018 los criterios de cálculo de las métricas. Ha sido imprescindible revisar cada parte del código, comprobar los permisos por rol y verificar que todo el proyecto seguía compilando y pasando las pruebas al integrar las ramas. Me llevo la importancia de la trazabilidad: un acta que termina en issues, rama y pull request es lo que permite que un equipo de seis personas avance sin pisarse."*