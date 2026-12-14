# 🧪 Informes de pruebas

Esta página recoge **cómo se diseñan las pruebas** del sistema y **qué resultados dan** en cada caso de uso. Se actualiza al cerrar cada iteración y antes de cada release.

- **Última ejecución:** 30/11/2026, rama `develop` (commit `137da3c`, versión `1.0.0-SNAPSHOT`), JDK 21 y Maven 3.
- **Comando:** `mvn clean verify` (JUnit 5 + Surefire + JaCoCo). El informe HTML completo se genera con `mvn site` en `target/site/` de cada módulo.

---

## 1. Técnicas de diseño de casos de prueba

Seguimos las técnicas de caja negra vistas en teoría. Cada clase de prueba de servicio (`*ServiceImplTest`) aplica las tres:

| Técnica | Cómo la aplicamos en el proyecto | Ejemplo |
| :--- | :--- | :--- |
| **Clases de equivalencia (CE)** | Por cada parámetro de entrada se identifican una o más clases **válidas** (camino feliz) y las clases **no válidas**: `null`, cadena vacía, cadena en blanco, valor fuera del dominio (categoría, rol, código inexistente) y rol sin permiso. Las no válidas de texto se prueban juntas con `@ParameterizedTest` + `@NullAndEmptySource` / `@ValueSource(" ")`. | CU-04: *"Registrar con una categoría no permitida lanza excepción"* |
| **Valores límite (VL)** | En los rangos numéricos y de fechas se prueba **el límite y su valor adyacente** a cada lado (límite válido y primer inválido). En los periodos de fechas se comprueba que **los extremos están incluidos** y que un rango invertido falla. | CU-06: prioridad válida **1 y 5**, inválida **0 y 6** |
| **Conjetura de errores (CdE)** | Casos que la experiencia dice que suelen fallar: mayúsculas/minúsculas y espacios sobrantes, duplicados, acceso a datos de otro usuario, fuentes que devuelven `null`, empates, listas vacías, token SSO ausente y copias defensivas de colecciones. | CU-01: *"Consultar una cita de otro paciente lanza SecurityException"* |

Además, cada operación protegida se prueba con el **rol permitido** y con **un rol no permitido**, comprobando que el intento denegado queda registrado en la auditoría (CU-25).

---

## 2. Resumen de resultados

| Módulo | Clases de prueba | Tests ejecutados | ✅ Pasan | ❌ Fallan | ⏸️ Omitidos | Cobertura sentencias (`Instructions`) | Cobertura ramas (`Branches`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `servidor` | 28 | 845 | 843 | 0 | 2 | **98 %** *(8.239 / 8.392)* | **90 %** *(1.361 / 1.502)* |
| `cliente` | 6 | 8 | 8 | 0 | 0 | **15 %** *(687 / 4.348)* | **43 %** *(59 / 135)* |
| `contratos` | – | 0 | – | – | – | *N/A (solo interfaces y DTO)* | *N/A* |
| **Total** | **34** | **853** | **851** | **0** | **2** | **70 %** *(8.926 / 12.740)* | **87 %** *(1.420 / 1.637)* |

> Los tests parametrizados cuentan una ejecución por cada valor. Los 2 omitidos son defectos encontrados por conjetura de errores y pendientes de corregir (ver §5). En `cliente`, los 5 controladores probados alcanzan el **100 %** de cobertura de sentencias; la media global del módulo baja al **15 %** porque el paquete `es.uclm.esi.iso2.cliente.ui` (17 clases de vistas) se encuentra en desarrollo dentro de ItN.

---

## 3. Resultados por caso de uso (módulo `servidor`)

Leyenda: **CE** = clases de equivalencia, **VL** = valores límite, **CdE** = conjetura de errores. Cobertura = líneas / ramas de la clase probada.

| CU | Clase de prueba | Tests | Resultado | Cobertura | CE válidas | CE no válidas | VL | CdE |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| CU-01 Gestionar citas propias | `GestorCitasPacienteServiceImplTest` | 47 | ✅ | 100 % / 95 % | Consultar citas y detalle propios; filtro de estado | Paciente nulo/vacío/blanco; filtro de estado no válido; token no PACIENTE | – | Cita de otro paciente; ID sin distinguir mayúsculas; sin token SSO |
| CU-02 Recibir notificaciones | `NotificacionesServiceImplTest` | 46 | ✅ | 100 % / 95 % | Cada tipo de aviso soportado; ADMISION y MEDICO envían | Paciente/tipo nulo, vacío o blanco; tipo no soportado; rol no permitido | – | Sin referencia → referencia vacía; normalización a mayúsculas; envío denegado auditado |
| CU-03 Consultar historial | `HistorialPruebasServiceImplTest` | 32 | ✅ | 100 % / 91 % | Pruebas realizadas ordenadas; filtro por tipo y fechas | Paciente/tipo nulo, vacío o blanco; rango invertido | Rango con **ambos extremos** incluidos; rango de **un solo día** | Prueba pendiente no aparece; auditoría opcional; tipo sin distinguir mayúsculas |
| CU-04 Comunicar incidencias y encuestas | `ComunicacionPacienteServiceImplTest` | 45 | ✅ | 97 % / 98 % | Las 4 categorías; encuesta válida | Campos nulos/vacíos/blancos; categoría no permitida | Puntuaciones **1 y 5** válidas, **0 y 6** no válidas | Sin comentarios; listar solo las del paciente; lista vacía |
| CU-05 Consultar pruebas de seguimiento | `ConsultaSeguimientoPacienteServiceImplTest` | 20 | ✅ | 96 % / 83 % | Seguimientos activos y cancelados; detalle con citas | IDs nulos/vacíos/blancos; seguimiento inexistente | – | Seguimiento de otro paciente → `SecurityException` auditada |
| CU-06 Solicitar prueba | `SolicitudPruebaServiceImplTest` | 45 | ✅ | 100 % / 98 % | Solicitud válida con datos del catálogo | Campos nulos/vacíos/blancos; prueba inexistente o dada de baja | Prioridad **1 y 5** válida, **0 y 6** no válida | Espacios sobrantes recortados |
| CU-07 Prescribir seguimiento | `PrescripcionSeguimientoServiceImplTest` | 50 | ✅ | 94 % / 93 % | Pauta válida genera citas periódicas | Paciente/médico/código nulos, vacíos o blancos | Revisiones **1 y 24** válidas, **0 y 25** no válidas; periodicidad **1** válida, **0** no válida | Primera franja ocupada → franja alternativa |
| CU-08 Gestionar solicitudes (médico) | `GestorSolicitudesMedicoServiceImplTest` | 67 | ✅ | 100 % / 95 % | Solicitudes PENDIENTES con su prioridad | Campos nulos/vacíos/blancos; prueba inexistente; sin rol MEDICO | Prioridad adyacente **0 y 6** no válida | Solo ve las suyas, no las de otro médico; sin token SSO |
| CU-09 Informes e imágenes | `InformesImagenesServiceImplTest` | 28 | ✅ | 100 % / 92 % | Informe sincronizado con HCE y estudios del PACS | Campos nulos/vacíos/blancos; informe inexistente | – | Paciente sin estudios en el PACS |
| CU-10 Registrar realización | `RegistroPruebaServiceImplTest` | 25 | ✅ | 100 % / 97 % | Con y sin incidencias (aviso a RIS / HCE) | Campos nulos/vacíos/blancos; registro inexistente | – | Incidencias en blanco no se avisan a HCE |
| CU-11 Estadísticas de solicitudes | `EstadisticasSolicitudesServiceImplTest`, `ConsultaSeguimientosMedicoTest` | 7 + 4 | ✅ | 84 % / 71 % | Tiempos de espera, uso de recursos, adherencia | Token nulo/vacío o sin rol MEDICO; rango de fechas inválido | – | Periodo sin datos → ceros y 100 % de adherencia; citas no reutilizadas; errores de colaboradores omitidos |
| CU-12 Gestionar pacientes | `GestorPacientesServiceImplTest` | 45 | ✅ | 96 % / 85 % | Alta, modificación parcial y baja | DNI/nombre/apellidos nulos, vacíos o blancos; rol no permitido | – | DNI duplicado sin distinguir mayúsculas; reutilizar DNI tras baja |
| CU-13 Gestionar citas | `GestionCitasServiceImplTest` | 60 | ✅ | 100 % / 96 % | Programar, reprogramar y cancelar con ADMISION/MEDICO | Campos nulos/vacíos/blancos; rol no permitido; sin token | – | Franja ocupada; misma franja con otro médico u otro día |
| CU-14 Configurar agendas | `GestorAgendasServiceImplTest` | 58 | ✅ | 100 % / 97 % | Agenda válida con tramos libres | Médico nulo/vacío; sin fecha u horas; rol no permitido | Hueco mínimo **5** min válido, **4** no válido; inicio **igual** al fin no válido; rango **igual** al hueco → 1 tramo | Segunda agenda abierta del mismo médico y fecha |
| CU-15 Listas de espera | `GestorListasEsperaServiceImplTest` | 52 | ✅ | 100 % / 97 % | Registrar y filtrar solicitudes | Paciente/tipo nulos, vacíos o blancos; sin prioridad | – | Duplicado sin distinguir mayúsculas; orden por prioridad y antigüedad |
| CU-16 Informes operativos | `InformesOperativosServiceImplTest`, `ConsultasPeriodoCitasAgendasTest` | 15 + 5 | ✅ | 100 % / 99 % | Ocupación, tiempos de espera, cancelaciones | Periodo nulo o invertido; rol distinto de ADMISION; sin token | Citas del periodo con **los dos extremos** incluidos | Fuentes que devuelven `null`; métodos `default` devuelven vacío |
| CU-17 Configurar parámetros | `ConfiguracionSistemaServiceImplTest` | 45 | ✅ | 99 % / 93 % | Guardar y consultar; las 4 categorías | Clave/valor/categoría/administrador nulos, vacíos o blancos; categoría no permitida | Duración estimada **1** válida, **0** no válida | Categorías sin distinguir mayúsculas; parámetro inexistente |
| CU-18 Roles y permisos | `GestorRolesServiceImplTest` | 41 (1 omitido) | ✅ | 100 % / 97 % | Extraer rol; asignar rol como administrador | Token nulo/vacío/sin rol; usuario o rol nulo | – | Rol en minúsculas; segundo rol sustituye al primero |
| CU-19 Auditar actividad | `GestorAuditoriaServiceImplTest` | 5 | ✅ | 100 % / 71 % | Consulta de trazas por ADMINISTRADOR; búsqueda filtrada | Rol no administrador | – | Intentos fallidos detectados; aislamiento entre módulos |
| CU-20 / CU-25 Auditoría de accesos | `AuditServiceImplTest` | 7 | ✅ | 100 % / 100 % | Evento correcto y fallido | Usuario nulo, vacío o blanco | – | La lista devuelta es una copia (no altera el historial) |
| CU-21 Estadísticas globales | `EstadisticasGlobalesServiceImplTest` | 17 | ✅ | 100 % / 100 % | Uso del periodo y exportación CSV | Periodo nulo o invertido; rol distinto de ADMINISTRADOR; sin token | Periodo con **extremos incluidos** | Empate de días; fuentes `null`; trazas sin fecha |
| CU-22 Autenticarse (SSO) | `AutenticacionServiceImplTest` | 30 (1 omitido) | ✅ | 93 % / 96 % | Usuario y contraseña informados | Usuario/contraseña nulos, vacíos o blancos | – | Usuario recortado en el token; login fallido auditado como ANONIMO |
| CU-23 Visor DICOM | `VisorDicomServiceImplTest` | 27 | ✅ | 100 % / 96 % | Estudio conforme; imagen con cabecera `DICM` | IDs nulos/vacíos/blancos; estudio no conforme | – | Prefijo `DICOM-` obligatorio |
| CU-24 Catálogo de pruebas | `CatalogoPruebasServiceImplTest` | 15 | ✅ | 100 % / 89 % | Listar activas; detalle; filtro por modalidad | Código o modalidad nulos/vacíos/blancos; prueba inexistente o de baja | – | Código sin distinguir mayúsculas ni espacios; modalidad sin pruebas |

### Módulo `cliente` (controladores)

| Controlador | Clase de prueba | Tests | Resultado | Cobertura |
| :--- | :--- | :---: | :---: | :---: |
| `AdminSistemaControlador` | `AdminSistemaControladorTest` | 1 | ✅ | 100 % / 71 % |
| `AdmisionCitasControlador` | `AdmisionCitasControladorTest` | 1 | ✅ | 100 % / 71 % |
| `AuditoriaAdminControlador` | `AuditoriaAdminControladorTest` | 2 | ✅ | 100 % / 92 % |
| `MedicoClinicoControlador` | `MedicoClinicoControladorTest` | 1 | ✅ | 100 % / 67 % |
| `PortalPacienteServiciosControlador` | `PortalPacienteServiciosControladorTest` | 1 | ✅ | 100 % / 64 % |
| `PortalPacienteCitasControlador` | – | 0 | ⚠️ | **0 % / 0 %** |
| `FiabilidadSistemaControlador` (CU-26) | `FiabilidadSistemaControladorTest` | 2 | ✅ | 100 % / 88 % |
| `CompatibilidadSimuladoresControlador` (CU-27) | `CompatibilidadSimuladoresControladorTest` (vacío) | 0 | ⚠️ | **0 % / 0 %** |

---

## 4. Valores límite del sistema

| CU | Variable | Dominio válido | Valores probados (válidos) | Valores probados (no válidos) |
| :--- | :--- | :--- | :--- | :--- |
| CU-04 | Puntuación de encuesta (global y atención) | 1 – 5 | 1, 5 | 0, 6 |
| CU-06 | Prioridad de la solicitud | 1 – 5 | 1, 5 | 0, 6 |
| CU-07 | Número de revisiones | 1 – 24 | 1, 24 | 0, 25 |
| CU-07 | Periodicidad (días) | ≥ 1 | 1 | 0 |
| CU-08 | Prioridad de la solicitud | 1 – 5 | – | 0, 6 |
| CU-14 | Duración del hueco (min) | ≥ 5 | 5 | 4 |
| CU-14 | Inicio / fin de la agenda | inicio < fin | rango = duración del hueco | inicio = fin |
| CU-17 | Duración estimada de una prueba (min) | ≥ 1 | 1 | 0 |
| CU-03, CU-16, CU-21 | Periodo de fechas | inicio ≤ fin | extremos incluidos; inicio = fin | fin anterior al inicio |
| CU-27 | Versión del cliente | 17 – 25 | 17, 25 | 16, 26 |
| CU-27 | Latencia del simulador (ms) | 0 – 2000 | 0, 2000 | 2001 |

---

## 5. Defectos e incidencias detectados

| # | Origen | Descripción | Estado |
| :--- | :--- | :--- | :--- |
| 1 | CdE · CU-22 | Un nombre de usuario que imita un rol (`mal-ADMINISTRADOR`) puede colar ese rol en el token. Test `generarTokenConNombreQueImitaUnRolNoOtorgaEseRol` marcado `@Disabled`. | ⏳ Pendiente de issue |
| 2 | CdE · CU-18 | Un ADMINISTRADOR no tiene acceso a las operaciones de ADMISION. Test `tieneAccesoAdministradorSobreAdmision` marcado `@Disabled`. | ⏳ Pendiente de issue |
| 3 | Cobertura · `cliente` | El archivo `PortalPacienteCitasControladorTest.java` contiene la clase `PortalPacienteServiciosControladorTest`, así que `PortalPacienteCitasControlador` no tiene ningún test (0 %). | ⏳ Pendiente |
| 4 | Cobertura · CU-11 / CU-19 | Cobertura de ramas del 71 % en `EstadisticasSolicitudesServiceImpl` y `GestorAuditoriaServiceImpl`, por debajo del resto del servidor. | ⏳ Pendiente |
| 5 | Cobertura · CU-27 `cliente` | El archivo `CompatibilidadSimuladoresControladorTest.java` está vacío (0 bytes), así que `CompatibilidadSimuladoresControlador` no tiene ningún test (0 %). | ⏳ Pendiente |

---

## 6. Pruebas de calidad (ItN) y estado pendiente

| CU | Clase de prueba | Tests | Resultado | Cobertura / Estado |
| :--- | :--- | :---: | :---: | :--- |
| **CU-26** Continuidad del servicio (fiabilidad) | `GestorFiabilidadServiceImplTest` + `FiabilidadSistemaControladorTest` | 4 + 2 | ✅ | **100 % / 87 %** (reintentos, circuito abierto a los 3 fallos y respaldo verificados) |
| **CU-27** Interoperar con sistemas hospitalarios (compatibilidad) | `GestorCompatibilidadServiceImplTest` | 3 | ✅ | Simuladores PACS/RIS/SSO: CE, VL de versión (17–25) y latencia (0–2000 ms) |
| **CU-28** Uso desde varias plataformas (portabilidad) | – | – | ⏳ Pendiente | Pruebas del cliente por plataforma |
| Interfaz de usuario (`cliente.ui`) | Issue #110 | – | 🔄 En curso | Vistas de consola/interfaz en integración final |

---

## 7. Evolución histórica por iteración

| Fecha | Iteración / Release | Tests totales | Fallos / Errores / Omitidos | Cobertura sentencias (`servidor`) | Cobertura ramas (`servidor`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 18/11/2026 | It4 (`v0.4.0`) | 69 | 0 / 0 / 0 | > 75 % | – |
| 24/11/2026 | It6 (`v0.6.0`) | 787 | 0 / 0 / 2 | > 75 % | – |
| 30/11/2026 | It7 + calidad (`v0.7.0` / `develop`) | **853** | **0 / 0 / 2** | **98 %** | **90 %** |
| 09/12/2026 | ItN (`v1.0.0`) | **868** | **0 / 0 / 2** | sin remedir | sin remedir |

---

## 8. Capturas de los informes 

<img width="761" height="83" alt="Captura de pantalla 2026-11-30 175707" src="https://github.com/user-attachments/assets/0399c9de-174b-4a51-a3ba-363dccf0e7c9" />

<img width="825" height="194" alt="Captura de pantalla 2026-11-30 175741" src="https://github.com/user-attachments/assets/7e84ce26-a590-429c-8786-8a8e2919bbf2" />
