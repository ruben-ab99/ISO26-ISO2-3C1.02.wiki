# 👥 Equipo y roles

Roles acordados en el [Acta 1](Acta-1) (18/10/2026). Reunión semanal de seguimiento: **domingos a las 13:00**.

| Miembro | GitHub | Rol | Responsabilidades |
| :--- | :--- | :--- | :--- |
| Rubén Alamino | [@ruben-ab99](https://github.com/ruben-ab99) | Coordinador | Coordina el equipo y convoca la reunión semanal. Mantiene la wiki y la línea base de requisitos. Propietario del repositorio. |
| Raúl Martínez | [@RaulMartinez30](https://github.com/RaulMartinez30) | Experto en Maven | POM padre, módulos y contratos del proyecto multimódulo. |
| Silviu-Daniel Zamfir | [@Silviu-Z](https://github.com/Silviu-Z) | Experto en Maven | POM padre, módulos y contratos del proyecto multimódulo. |
| Álvaro Meléndez | [@Alvaro63374](https://github.com/Alvaro63374) | Experto en GitHub | Tablero Kanban, Git Flow, protección de ramas, releases y etiquetas. |
| Javier Casasola | [@jcasaasola](https://github.com/jcasaasola) | Experto en GitHub | Tablero Kanban, Git Flow, protección de ramas, releases y etiquetas. |
| Álvaro Martínez | [@tetraedro1](https://github.com/tetraedro1) | Secretario | Actas de las reuniones, registro de decisiones (`DECISIONS.md`) y compromisos, y documentación de la wiki. |

Profesora de prácticas: Carmen Ormeño.

## Responsables por iteración

Según la [planificación PUD](PUD) (plan de recuperación, sección 6.5) y los [Planes de Gestión](Planes-de-Gestión) (apartado 1.7).

| Iteración | Módulo | Responsable | Revisor / aprobador | Fecha prevista |
| :--- | :--- | :--- | :--- | :--- |
| It1 | seguridad-integracion | Raúl Martínez | Silviu-Daniel Zamfir | 11/11 |
| It2 | informes-imagenes | Álvaro Meléndez | Raúl Martínez | 13/11 |
| It3 | catalogo-admin | Rubén Alamino | Javier Casasola | 16/11 |
| It4 | citacion | Javier Casasola | Álvaro Martínez | 18/11 |
| It5 | prescripciones | Silviu-Daniel Zamfir | Rubén Alamino | 20/11 |
| It6 | portal-paciente | Álvaro Martínez | Álvaro Meléndez | 23/11 |
| It7 | analitica-auditoria | Raúl Martínez | Javier Casasola | 25/11 |
| ItN | integración y despliegue | Todo el equipo | Todo el equipo | 3/12 |

## Reglas de trabajo

- Cada componente tiene un responsable y un revisor distintos: quien implementa un módulo no lo prueba.
- Nadie aprueba su propio pull request. `main` y `develop` están protegidas (pull request con 1 aprobación).
- La IA propone y el humano decide: ningún agente aprueba ni fusiona.
- Cada compromiso de un acta es un issue con responsable, en el [tablero del proyecto](https://github.com/users/ruben-ab99/projects/3).
