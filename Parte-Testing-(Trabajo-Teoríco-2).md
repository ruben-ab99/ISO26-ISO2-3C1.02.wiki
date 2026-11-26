## 🧪 Parte Testing y Mantenimiento

📅 **Entrega:** Martes 15/12/2026 · 🎓 **Ingeniería del Software II (Curso 2026/27)** · 👥 **Equipo 3C1.02**

Esta sección centraliza los repositorios independientes, el reparto rotativo por parejas y el seguimiento de entregables correspondientes al **Segundo Ejercicio Teórico (ET.02)** y a la **Segunda Parte de las Prácticas (JUnit, Surefire y JaCoCo)**.

---

### 🔗 Repositorios de los Problemas

| Problema | Dominio | Repositorio GitHub | Estado |
| :--- | :--- | :--- | :--- |
| **Problema 1** | 🅿️ Gestión de Aparcamiento | [ISO2-2026-Grupo3C1.02-Testing-P1](https://github.com/jcasaasola/ISO2-2026-Grupo3c1.02-Testing-P1) | ✅ Creado · Paso 1 en `develop` |
| **Problema 2** | 🎓 Becas Universitarias | [ISO2-2026-Grupo3C1.02-Testing-P2](https://github.com/RaulMartinez30/ISO2-2026-Grupo3C1.02-Testing-P2) | ✅ Creado · Paso 1 en `develop` |
| **Problema 3** | 🌱 Domótica Agrícola (Riego) | [ISO2-2026-Grupo3C1.02-Testing-P3](https://github.com/xtreme330066/ISO2-2026-Grupo3C1-Testing-P3) | ✅ Creado · Paso 1 en `develop` |

---

### 👥 Conformación de Parejas (Paso 0)

* **Pareja 1:** **Rubén Alamino** y **Javier Casasola**
* **Pareja 2:** **Raúl Martínez** y **Silviu-Daniel Zamfir**
* **Pareja 3:** **Álvaro Martínez** y **Álvaro Meléndez**

---

### 🔄 Matriz de Reparto de Trabajo por Etapas

Siguiendo el flujo de separación de responsabilidades entre desarrollo y pruebas, cada pareja participa en las tres fases rotando de problema:

| Problema | Paso 1: Implementación (`develop`) | Paso 2: Diseño Casos de Prueba (PDF) | Paso 3: Tests JUnit + JaCoCo (`hotfix`) |
| :--- | :---: | :---: | :---: |
| **P1 · Aparcamiento** | Pareja 1 | Pareja 2 | Pareja 3 |
| **P2 · Becas** | Pareja 2 | Pareja 3 | Pareja 1 |
| **P3 · Riego Invernadero** | Pareja 3 | Pareja 1 | Pareja 2 |

---

### ✅ Checklist de Entrega y Control de Calidad

* [ ] **Repositorios y permisos:** Los 3 repositorios creados con visibilidad privada y compartidos con todos los miembros del equipo y el profesor de prácticas.
* [x] **Paso 1 (Código Maven):** Implementación desacoplada (principios SOLID) subida a la rama `develop` de cada repositorio.
* [ ] **Paso 2 (Ejercicio Teórico):** Documentos `ISO2-2026-Grupo3C1.02-Testing-P1.pdf`, `P2.pdf` y `P3.pdf` enlazados en la Wiki de cada proyecto y entregados en un único `.zip` en Campus Virtual por el coordinador.
* [ ] **Paso 3 (Prácticas Laboratorio):** Casos de prueba implementados en `src/test` sobre la rama `hotfix`, alcanzando una cobertura **$\ge 80\%$** en JaCoCo y publicando los informes de Surefire y JaCoCo en la Wiki de cada repositorio.