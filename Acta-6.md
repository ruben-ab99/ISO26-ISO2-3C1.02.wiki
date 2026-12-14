## Acta 6 — Reunión de finalización y cierre del proyecto (13/12/2026)

- **Fecha:** Domingo, 13/12/2026
- **Hora de inicio:** 13:00 | **Hora de fin:** 13:45
- **Modalidad:** Reunión online (Discord / Microsoft Teams)
- **Secretario:** Álvaro Martínez Gutiérrez
- **Asistentes:** Rubén Alamino Borrallo, Álvaro Meléndez Rodríguez, Álvaro Martínez Gutiérrez, Javier Casasola Indiano, Raúl Martínez Villacañas, Silviu-Daniel Zamfir.
- **Ausentes:** Ninguno.

### 🎯 Orden del día
1. Aprobación de la release final **`v1.0.0`** en `main` (09/12/2026) y cierre de la Iteración de Transición (**ItN**).
2. Revisión de métricas finales del proyecto: cobertura y ejecución de pruebas, horas reales imputadas y limitaciones conocidas.
3. Comprobación de entregables pendientes antes del **15/12/2026**: bloque de Pruebas y Mantenimiento (`ET.02`), autoevaluaciones individuales y sincronización final entre la memoria (Word) y la Wiki.
4. Cierre formal del proyecto y disolución de roles operativos.

### 🤝 Decisiones y compromisos de cierre

| Responsable(s) | Decisión / Tarea acordada | Límite | Referencia |
| :--- | :--- | :--- | :--- |
| **Todo el equipo** | **Aprobar la release `v1.0.0` (Línea Base Final BL3):** se valida el cierre de ItN con los 24 casos de uso funcionales (`CU-01` a `CU-24`) implementados y los 5 de calidad (`CU-25` a `CU-29`) verificados. | Aprobado | Release `v1.0.0` / BL3 |
| **Rubén Alamino Borrallo** | Sincronizar las últimas actualizaciones entre la memoria en Word y la Wiki (`PUD`, `Planes de Gestión`, `Requisitos`, `Informes de pruebas` y publicación de este acta de cierre). | 14/12/2026 | Wiki / Memoria |
| **Álvaro Meléndez Rodríguez y Javier Casasola Indiano** | Verificar el estado final del repositorio en GitHub (ramas protegidas, tags `v0.0.1` a `v1.0.0`, cierre de issues y tablero Kanban) y el paquete de Testing (`ET.02`). | 14/12/2026 | GitHub / `ET.02` |
| **Raúl Martínez Villacañas y Silviu-Daniel Zamfir** | Validar la ejecución limpia de la suite completa (`mvn clean verify`) sobre `v1.0.0` (868 ejecuciones en 36 clases, 0 fallos, 2 omitidas) y el arranque de la interfaz JavaFX 21 (`cliente`). | 14/12/2026 | Build / `v1.0.0` |
| **Álvaro Martínez Gutiérrez y Todo el equipo** | Completar cada integrante su apartado en `Autoevaluacion-y-experiencia` y revisar la entrega definitiva del paquete completo antes del plazo límite. | 15/12/2026 | Entrega final |

### 📌 Balance final y seguimiento del proyecto
- **Cumplimiento de hitos:** Se completan las 9 iteraciones planificadas (`It0` a `It7` más `ItN`), culminando con `v0.8.0` el 01/12/2026 y la versión final `v1.0.0` en `main` el 09/12/2026.
- **Resultados de verificación:** La suite automatizada alcanza **868 ejecuciones en 36 clases de prueba** con **0 fallos** y **2 tests omitidos** (`@Disabled` en `CU-18` y `CU-22`, documentados como incidencias conocidas de conjetura de errores).
- **Esfuerzo registrado:** El registro de horas cierra con **25,4 h reales imputadas** frente a las **125,6 h estimadas** en dicho registro, reflejando el impacto del desarrollo asistido por agentes de IA bajo auditoría humana (*Man in the Loop*).
- **Limitaciones conocidas documentadas (Cap. 9 de la memoria):** Persistencia en memoria sin base de datos externa, ausencia de capa de red real cliente-servidor, autenticación SSO e integraciones hospitalarias (HCE, RIS/PACS) simuladas, e interfaz gráfica de escritorio operando sobre servicios simulados.


<details>
<summary>📎 Anexo de cierre: Nota de despliegue festivo (BL3)</summary>

> 🎄 **¡Feliz Navidad y próspero Año Nuevo 2027!** 🥂  
> Si habéis llegado hasta aquí revisando la Wiki, muchas gracias por toda la dedicación durante este cuatrimestre. De parte de todo el **Equipo 3C1.02**, os deseamos unas muy felices fiestas y un gran arranque de año (y que todos los `mvn clean verify` de las correcciones compilen siempre a la primera).

</details>