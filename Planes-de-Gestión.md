# ⚙️ Planes de Gestión de Configuración y Calidad

Para garantizar la trazabilidad y el cumplimiento metodológico del Proceso Unificado de Desarrollo (PUD) en el sistema del SESCAM, el equipo 3C1.02 define los siguientes planes de gestión:

## 1. Plan de Gestión de Configuración

El control de versiones y la gestión de la arquitectura multimódulo (Maven) se regirán por las siguientes directrices:

*   **Estrategia de Ramificación (Git Flow):** Se prohíben los *commits* directos a la rama `main`. El desarrollo se dividirá en ramas de funcionalidad (`feature/`) que se integrarán en `develop` exclusivamente mediante *Pull Requests* (PR).
*   **Política de Versionado (Semantic Versioning):** Las *releases* del proyecto seguirán el estándar `vX.Y.Z` (Mayor.Menor.Parche). El salto de versión mayor se dará en las transiciones de fase del PUD (ej. fin de la fase de Construcción).
*   **Auditoría de Código AI4SE ("Man in the Loop"):** Dado que la implementación de los contratos se delega en agentes de Inteligencia Artificial, se establece una política de revisión estricta: todo código generado por la IA debe ser inspeccionado, validado y aprobado por los ingenieros humanos antes de ser fusionado. La IA propone, el humano audita y aprueba.

## 2. Plan de Gestión de Calidad (ISO 25010)

Al tratarse de un software de gestión de radiodiagnóstico hospitalario, el sistema exige estándares críticos. Basándonos en la norma ISO 25010, priorizaremos las siguientes características:

*   **Seguridad (Security):** Protección absoluta de la confidencialidad, integridad y disponibilidad de las pruebas médicas y datos de los pacientes del SESCAM.
*   **Fiabilidad (Reliability):** Garantizar la tolerancia a fallos y la disponibilidad continua del servidor para no interrumpir el flujo de diagnósticos en el hospital.
*   **Mantenibilidad y Refactoring Asistido:** Para asegurar un código limpio, se utilizarán herramientas LLM (ej. GitHub Copilot) orientadas a la refactorización continua. Los agentes de IA se emplearán para detectar *code smells*, optimizar la complejidad ciclomática de los algoritmos y mejorar la legibilidad del código sin alterar su comportamiento funcional.