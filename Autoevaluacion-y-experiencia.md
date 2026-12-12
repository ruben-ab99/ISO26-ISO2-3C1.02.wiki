# 🧠 Autoevaluación y Experiencia del Equipo (Noviembre del 2026)

En esta sección, los miembros del equipo 3C1.02 reflexionan de forma individual sobre su experiencia durante el desarrollo del sistema de radiodiagnóstico para el SESCAM. Se hace especial hincapié en la adaptación del PUD.

---

### Raúl Martínez
**Rol:** Experto en Maven y Arquitectura

> "Durante estas primeras semanas de proyecto, centradas en las fases iniciales del PUD, mi trabajo se ha enfocado puramente en el diseño arquitectónico y la planificación, sin entrar todavía en la fase de codificación. Como Experto en Maven y co-responsable del repositorio en GitHub, mi principal reto ha sido investigar y definir cómo estructurar el paradigma cliente-servidor mediante un proyecto Maven. Tener esta base sólida es clave antes de empezar a programar. Como más adelante usaremos la IA para generar código, si no dejamos el esqueleto del proyecto en Maven y el repositorio bien configurados desde el principio, la integración va a ser mas problematica. Nuestro trabajo ahora es construir un molde perfecto para que luego la IA no nos desordene la arquitectura."

---

### Rubén Alamino
**Rol:** Coordinador y Responsable de Wiki

> "Como coordinador y responsable de la wiki, mi trabajo se ha centrado en coordinar al grupo y las entregas, y con la ayuda de Raúl poner a punto la wiki para que se vea lo mejor y más completa posible. A parte de dichas responsabilidades, como todos mis compañeros, he hecho un poco de todo, como la definición del PUD o generación de código con ayuda de IA apoyándonos en prompts proporcionados por los profesores o desarrollados por nosotros mismos."

---

### Álvaro Meléndez
**Rol:** Experto en GitHub y Git Flow

> *(Pendiente de redacción por parte del Integrante del Equipo).*

---

### Javier Casasola
**Rol:** Experto en GitHub y Git Flow

> > *"Durante estas primeras semanas del proyecto, centradas en las fases de Inicio y Elaboración del PUD, mi trabajo como Experto en GitHub y Git Flow se ha enfocado en preparar el entorno de trabajo colaborativo antes de empezar a programar. Junto a Álvaro Meléndez, me he encargado de configurar el tablero Kanban del proyecto y de definir cómo vamos a trabajar con Git Flow: una rama develop como base de integración, ramas por caso de uso enlazadas a sus issues, protección de ramas para que nada entre sin revisión y releases con versionado semántico al cierre de cada iteración. Mi principal reto ha sido adaptar el PUD a GitHub, haciendo que cada iteración planificada tuviera su reflejo en issues, ramas y versiones (de v0.1.0 a v1.0.0), de forma que el avance del proyecto se pueda seguir de un vistazo en el tablero. Considero que esta organización es clave para la fase de Construcción: cuando usemos la IA para generar código, la revisión obligatoria en las Pull Requests y la trazabilidad entre issue, rama y commit serán las que nos permitan auditar lo que produce y mantener el control humano sobre el proyecto."*

---

### Silviu-Daniel Zamfir
**Rol:** Experto en Maven y Arquitectura

> *Durante estas primeras semanas del proyecto, centradas en las fases de Inicio y Elaboración del PUD, mi trabajo se ha enfocado en la planificación analítica y la arquitectura del cliente. Como Experto en Maven y Arquitectura, mi principal reto ha sido asentar las bases funcionales diseñando los diagramas UML del frontend (integrando la norma ISO 25010), cuadrar los costes del PUD y estructurar la Wiki para mantener el orden. Tener esta arquitectura conceptual bien definida es clave antes de tocar código. Si no dejamos las reglas, los módulos y el repositorio claros ahora, cuando introduzcamos la IA en la fase de Construcción el proyecto perderá el rumbo. Apoyándome en las reuniones semanales, mi objetivo ha sido crear unos cimientos sólidos para que la integración futura sea limpia.*

---

### Álvaro Martínez
**Rol:** Secretario (apoyo en Maven y Arquitectura)

> *"Como Secretario, mi trabajo en las fases de Inicio y Elaboración consistió en dejar constancia de lo que decidíamos: redactar las actas y registrar las primeras decisiones de arquitectura (ADR-002 a ADR-007) para que cada acuerdo tuviera un responsable, una fecha y un issue asociado. En la fase de Construcción he sido responsable de la It7 (`analitica-auditoria`), con los casos de uso CU-19, CU-11, CU-16 y CU-21. Mi principal reto ha sido que los servicios de analítica necesitaban leer datos de módulos que ya estaban cerrados (citación, agendas y prescripciones) sin romper sus contratos. Lo resolvimos añadiendo consultas de solo lectura como métodos default (ADR-017) y fijando en ADR-018 los criterios de cálculo de las métricas. Ha sido imprescindible revisar cada parte del código, comprobar los permisos por rol y verificar que todo el proyecto seguía compilando y pasando las pruebas al integrar las ramas. Me llevo la importancia de la trazabilidad: un acta que termina en issues, rama y pull request es lo que permite que un equipo de seis personas avance sin pisarse."*