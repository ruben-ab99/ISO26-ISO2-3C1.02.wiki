# 📱 Arquitectura Funcional y Modelado UML - Módulo Cliente (SESCAM)

En esta sección se detalla el modelado conceptual y formal de la capa **Cliente (Frontend / Usuario)** del sistema de gestión de radiodiagnóstico del **SESCAM**. Siguiendo las directrices del **Proceso Unificado de Desarrollo (PUD)**, el diseño se enfoca en la interacción directa con los usuarios finales (Pacientes, Médicos, Personal de Admisión y Administradores).

---

## 📋 1. Diagrama de Requisitos del Cliente

Se ha formalizado el catálogo de requisitos funcionales (RF) del cliente en notación **SysML**, definiendo la interfaz de usuario, gestión de citas, prescripciones, notificaciones y la integración del visor web de imágenes **DICOM**.

![Diagrama de Requisitos - Cliente](https://github.com/user-attachments/assets/c9ccd88e-deea-4386-b09c-9abd83e1a6bb)

---

## 🔄 2. Diagrama de Casos de Uso del Cliente

Representa los actores humanos del sistema (Paciente, Médico, Admisión, Administrador) y sus fronteras de interacción con las distintas aplicaciones cliente (Web, Escritorio y Móvil), especificando las relaciones de extensión (`<<extend>>`) e inclusión (`<<include>>`).

![Diagrama de Casos de Uso - Cliente](images/usuario/casos_uso_cliente.png)

---

## 📦 3. Archivo del Modelo de Visual Paradigm (.vpp)

Para la auditoría y verificación del modelo nativo de la capa cliente en **Visual Paradigm**, se facilita el enlace directo de descarga del archivo de proyecto:

* 📄 [Descargar Modelo de Requisitos y Casos de Uso - Cliente (.vpp)](files/usuario/Modelo_Cliente.vpp)