# 📋 Requisitos y Especificación de Casos de Uso

En base al catálogo de requisitos del SESCAM, se ha establecido la arquitectura funcional del sistema. Siguiendo las directrices del proyecto para simplificar la planificación en el Proceso Unificado de Desarrollo (PUD), mantenemos una **relación direccional entre Requisitos Funcionales (RF) y Casos de Uso (CDU) (1 Requisito == 1 Caso de Uso)**.

## 👥 1. Actor: Paciente
| ID | Caso de Uso | Descripción |
| :--- | :--- | :--- |
| **CU-01** | Gestionar citas propias | Consultar citas programadas, confirmarlas, solicitar cambio o cancelarlas. |
| **CU-02** | Recibir notificaciones y recordatorios | Avisos de cita, de preparación previa y de informe disponible. |
| **CU-03** | Consultar historial de pruebas | Listado de pruebas realizadas. |
| **CU-04** | Comunicar incidencias y encuestas | Reporte de incidencias y respuesta a encuestas de satisfacción. |
| **CU-05** | Consultar pruebas de seguimiento | Revisiones periódicas y cribados programados. |

## 🩺 2. Actor: Médico
| ID | Caso de Uso | Descripción |
| :--- | :--- | :--- |
| **CU-06** | Solicitar prueba diagnóstica | Indicación clínica, justificación y prioridad (urgente, preferente, ordinaria). |
| **CU-07** | Prescribir prueba de seguimiento | Define periodicidad y genera automáticamente la necesidad de nuevas citas. |
| **CU-08** | Gestionar solicitudes y agendas | Estado de sus solicitudes y agendas de realización disponibles. |
| **CU-09** | Crear y consultar informes e imágenes | Informe radiológico y acceso a imágenes de sus pacientes (Actor RIS/PACS/HCE). |
| **CU-10** | Registrar realización e incidencias | Marca la prueba como realizada y anota incidencias asociadas. |
| **CU-11** | Consultar estadísticas de solicitudes | Tiempos de espera, uso de recursos y adherencia al seguimiento. |

## 📁 3. Actor: Personal Administrativo / Admisión
| ID | Caso de Uso | Descripción |
| :--- | :--- | :--- |
| **CU-12** | Gestionar pacientes | Alta, modificación y baja en el sistema. |
| **CU-13** | Gestionar citas | Asignar, reprogramar y cancelar citas de las pruebas solicitadas. |
| **CU-14** | Gestionar agendas de médicos | Configuración y gestión de la agenda diaria de cada facultativo. |
| **CU-15** | Gestionar listas de espera y huecos | Administración de prioridades y huecos de agenda libres. |
| **CU-16** | Generar informes operativos | Estadísticas de ocupación de agendas, tiempos de espera y cancelaciones. |

## ⚙️ 4. Actor: Administrador del Sistema
| ID | Caso de Uso | Descripción |
| :--- | :--- | :--- |
| **CU-17** | Configurar parámetros del sistema | Tipos de prueba, protocolos, horarios, políticas de citación y prioridades. |
| **CU-18** | Gestionar roles y permisos | Asignación y control de acceso seguro por rol. |
| **CU-19** | Auditar actividad y accesos | Trazabilidad de accesos a datos clínicos. |
| **CU-20** | Integrar con sistemas hospitalarios | Conexión con SSO, HCE, admisión y RIS/PACS (actores secundarios). |
| **CU-21** | Generar estadísticas globales | Reportes generales de uso del sistema. |

## 🔄 5. Casos de Uso Transversales (Soporte al Sistema)
| ID | Caso de Uso | Justificación |
| :--- | :--- | :--- |
| **CU-22** | Autenticarse (SSO) | Prerrequisito de todos los CU. Se relaciona con CU-20 vía `<<include>>`. |
| **CU-23** | Visualizar imágenes DICOM | Requisito web. Extiende a CU-09 (`<<extend>>`). |
| **CU-24** | Consultar catálogo de pruebas | Base para Médicos (CU-06) y mantenido por Admins (CU-17). |

---

### 🕸️ Relaciones Estructurales (Para Diagrama de Casos de Uso)
El diseño de interfaces del sistema debe contemplar los siguientes contratos y dependencias entre casos de uso:
*   `CU-22` **\<\<include>>** en todos los Casos de Uso de actores humanos.
*   `CU-07` **\<\<include>>** `CU-13` (La prescripción periódica genera la necesidad de citación).
*   `CU-13` **\<\<include>>** `CU-02` (Gestionar una cita notifica automáticamente al paciente).
*   `CU-06` **\<\<include>>** `CU-24` (Solicitar una prueba exige seleccionarla del catálogo).
*   `CU-23` **\<\<extend>>** `CU-09` (La visualización avanzada DICOM extiende la consulta estándar de informes).
*   Los casos `CU-09` y `CU-10` dependen de sistemas externos (Actores Secundarios: RIS/PACS / HCE).

---

## 🎯 6. Casos de Uso de Calidad (Requisitos No Funcionales - ISO 25010)

Siguiendo el enfoque *quality by design* y el modelo de calidad ISO 25010, los requisitos no funcionales se expresan como **casos de uso de calidad**. Así se mantiene la relación 1 requisito : 1 caso de uso y la trazabilidad con las iteraciones del PUD. Cada uno indica la característica de calidad, su peso en el modelo de calidad del producto, un criterio medible y cómo se verifica.

| ID | Caso de Uso de Calidad | Característica ISO 25010 | Peso | Criterio medible | Verificación |
| --------- | ---------------------------------------------- | ------------------------ | ---- | ---------------- | ------------ |
| **CU-25** | Proteger el acceso a datos clínicos | Seguridad | 30 % | 0 accesos sin autenticación y rol; 100 % de accesos registrados; cifrado en tránsito y en reposo | Pruebas de seguridad y revisión de logs |
| **CU-26** | Garantizar la continuidad del servicio | Fiabilidad | 25 % | Disponibilidad ≥ 99,9 % mensual; recuperación < 15 min; | Monitorización y prueba de recuperación |
| **CU-27** | Interoperar con sistemas hospitalarios | Compatibilidad | 20 % | Conformidad con DICOM, HL7 y FHIR; intercambio con HCE, RIS/PACS y SSO sin pérdida de datos | Pruebas de integración con simuladores |
| **CU-28** | Usar el sistema desde distintas plataformas | Portabilidad | 10 % | Misma funcionalidad en web, escritorio (Windows/Linux/Mac) y móvil (Android/iOS) sobre un único contrato de servidor | Pruebas por plataforma |
| **CU-29** | Evolucionar el sistema sin romper módulos | Mantenibilidad | 15 % | 0 dependencias entre módulos salvo vía `contratos`; cobertura de pruebas ≥ 70 % en dominio | Análisis estático y cobertura en el build |

### 📄 Especificación resumida

**CU-25 Proteger y auditar el acceso a datos clínicos**
- *Subcaracterísticas:* confidencialidad, integridad, responsabilidad, autenticidad.
- *Actores:* todos los usuarios; Administrador del Sistema.
- *Precondición:* usuario autenticado mediante SSO (CU-22).
- *Flujo:* el sistema comprueba el rol (CU-18), permite o deniega el acceso, y registra usuario, acción, dato y fecha (CU-19).
- *Criterio de aceptación:* ningún acceso a datos clínicos queda sin comprobación de rol ni sin registro.

**CU-26 Garantizar la continuidad del servicio**
- *Subcaracterísticas:* madurez, disponibilidad, tolerancia a fallos, capacidad de recuperación.
- *Actores:* Administrador del Sistema.
- *Flujo:* ante un fallo del servidor, el sistema se recupera sin interrumpir las operaciones urgentes y sin pérdida de datos clínicos.
- *Criterio de aceptación:* se cumplen los umbrales de disponibilidad y recuperación en la prueba de fallo.

**CU-27 Interoperar con sistemas hospitalarios**
- *Subcaracterísticas:* coexistencia, interoperabilidad.
- *Actores secundarios:* SSO, HCE, sistema de admisión, RIS/PACS.
- *Flujo:* el servidor intercambia datos e imágenes con los sistemas externos mediante DICOM, HL7 y FHIR a través de interfaces definidas.
- *Criterio de aceptación:* los intercambios con simuladores de cada sistema se completan sin pérdida ni alteración de datos.

**CU-28 Usar el sistema desde distintas plataformas**
- *Subcaracterísticas:* adaptabilidad, capacidad para ser instalado, capacidad para ser reemplazado.
- *Actores:* todos los usuarios.
- *Flujo:* el usuario accede desde web, escritorio o móvil y dispone de la misma funcionalidad.
- *Criterio de aceptación:* los CU de cada actor se ejecutan en todas las plataformas definidas.

**CU-29 Evolucionar el sistema sin romper módulos**
- *Subcaracterísticas:* modularidad, reusabilidad, capacidad para ser analizado, modificado y probado.
- *Actores:* equipo de desarrollo (humanos y agentes de IA).
- *Flujo:* un módulo se modifica o regenera dependiendo solo de las interfaces del módulo `contratos`; el build comprueba las dependencias y ejecuta las pruebas.
- *Criterio de aceptación:* el build falla si un módulo depende de la implementación de otro o la cobertura baja del umbral.

### 🕸️ Relaciones con otros casos de uso

- `CU-25` **<<include>>** `CU-18` y `CU-19` (control de acceso y auditoría).
- `CU-25` **<<include>>** `CU-22` (autenticación previa).
- `CU-27` **<<include>>** `CU-20` (integración con sistemas hospitalarios).
- `CU-27` aplica a `CU-09` y `CU-23` (informes e imágenes DICOM).
- `CU-26`, `CU-28` y `CU-29` son transversales a todos los casos de uso.

### 🗓️ Asignación a iteraciones

| Caso de uso de calidad | Iteración | Motivo |
| ---------------------- | --------- | ------ |
| CU-25, CU-29 | I1 (línea base arquitectónica) | Condicionan la arquitectura, los módulos y los contratos desde el inicio |
| CU-27 | I11 (integración con sistemas externos) | Se implementa junto a CU-20 |
| CU-26, CU-28 | Verificación al final de cada ola y en I12 | Se comprueban sobre el sistema integrado |

---

# 📱 Arquitectura Funcional y Modelado UML - Módulo Cliente (SESCAM)

En esta sección se detalla el modelado conceptual y formal de la capa **Cliente (Frontend / Usuario)** del sistema de gestión de radiodiagnóstico del **SESCAM**. Siguiendo las directrices del **Proceso Unificado de Desarrollo (PUD)**, el diseño se enfoca en la interacción directa con los usuarios finales (Pacientes, Médicos, Personal de Admisión y Administradores).

---

## 📋 1. Diagrama de Requisitos del Cliente

Se ha formalizado el catálogo de requisitos funcionales (RF) del cliente en notación **SysML**, definiendo la interfaz de usuario, gestión de citas, prescripciones, notificaciones y la integración del visor web de imágenes **DICOM**.

![Diagrama de Requisitos - Cliente](https://github.com/user-attachments/assets/c9ccd88e-deea-4386-b09c-9abd83e1a6bb)

---

## 🔄 2. Diagrama de Casos de Uso del Cliente

Representa los actores humanos del sistema (Paciente, Médico, Admisión, Administrador) y sus fronteras de interacción con las distintas aplicaciones cliente (Web, Escritorio y Móvil), especificando las relaciones de extensión (`<<extend>>`) e inclusión (`<<include>>`).

![Diagrama de Casos de Uso - Cliente](https://github.com/user-attachments/assets/3e70dcc8-23a0-4e39-ae58-ca22c5558663)

---

## 📋 3. Diagrama de Requisitos del Servidor

Se ha formalizado el catálogo de requisitos funcionales (RF) del servidor en notación SysML, definiendo los procesos de auditoría, estadísticas, autenticación (SSO) y la integración de backend (DICOM, HL7, FHIR).

![Diagrama de Requisitos del Servidor](https://github.com/user-attachments/assets/cc9def1f-2639-468b-8375-5e997ad97df9)

## ⚙️ 4. Diagrama de Casos de Uso del Servidor

A continuación, se representa la vista de casos de uso correspondiente al backend, destacando la participación del Administrador del Sistema y las dependencias estructurales con los actores secundarios (SSO, HCE, RIS/PACS).

![Diagrama de Casos de Uso del Servidor](https://github.com/user-attachments/assets/562b52e5-06f6-47fb-96fd-92a1ae5fdd89)

## Diagrama de Requisitos de Calidad

El diagrama agrupa los requisitos no funcionales del sistema según las características de calidad de la norma ISO/IEC 25010 (seguridad, compatibilidad, portabilidad, fiabilidad y mantenibilidad). Cada requisito está trazado («trace») a los casos de uso a los que afecta.

![Diagrama de Requisitos de Calidad](https://github.com/user-attachments/assets/e5fa495b-c1a0-49c5-99af-51eb89c4af7b)

## Diagrama de Casos de Uso de Calidad 

El diagrama recoge las funcionalidades del sistema de gestión de radiodiagnóstico del SESCAM y los actores que las utilizan: pacientes, médicos, personal administrativo y administradores, junto con los sistemas hospitalarios externos (SSO, HCE, RIS/PACS y admisión). También muestra las relaciones «include» y «extend» entre casos de uso.

![Diagrama de Casos de Uso de Calidad](https://github.com/user-attachments/assets/5c2d3050-c078-4472-9b14-2eac23b4a3e0)

## 📦 5. Archivo del Modelo de Visual Paradigm (.vpp)

Para la auditoría y verificación del modelo nativo de la capa cliente en **Visual Paradigm**, se facilita el enlace directo de descarga del archivo de proyecto:

* 📄 [Descargar Modelo de Requisitos y Casos de Uso - Cliente (.vpp)](https://raw.githubusercontent.com/wiki/ruben-ab99/ISO26-ISO2-3C1.02/diagramas/Diagramas%20para%20cliente.vpp)

* 📄[Descargar Modelo de Requisitos y Casos de Uso - Cliente (Actualizado) (.vpp)](https://drive.google.com/file/d/1pIlFFKgqjWtXlxOFT9XDLH-JBPsF8eGk/view?usp=drive_link)






