# 📊 Informes de Pruebas, Diseño de Casos y Cobertura (Surefire & JaCoCo)

> **Prácticas de referencia:** S.02.07 (Integración Continua con Maven) · S.04.01 (Diseño de pruebas JUnit & CI) · S.04.02 (Informes Maven Surefire y JaCoCo)  
> **Grupo:** `3B2.02` · **Última verificación medida:** `03/12/2026` sobre `develop` (`mvn -B verify`, Java 17 LTS en CI y verificación local)  
> **Workflow CI oficial:** [`.github/workflows/maven.yml` (*Build con Maven*)](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/workflows/maven.yml) · **Entrega rotativa 2:** [Parte Testing](Parte-Testing)

---

## 1. Integración Continua y Cómo Generar / Consultar los Informes (S.04.02)

Desde la **PR #92 (`03/12/2026`, `D-044`)**, cada `push` y cada `Pull Request` hacia `develop` y `main` ejecuta automáticamente en GitHub Actions (`ubuntu-latest`, **Java 17 Temurin**):

```bash
mvn -B verify
```

Los informes locales generados tras la ejecución se ubican por submódulo en:
- **Informes de ejecución Surefire (JUnit 5):** `<módulo>/target/surefire-reports/*.txt` y `TEST-*.xml`
- **Informes HTML y CSV de cobertura JaCoCo (`0.8.12`):** `<módulo>/target/site/jacoco/index.html` y `<módulo>/target/site/jacoco/jacoco.csv`
- **En GitHub Actions:** pestaña [**Actions → Build con Maven**](https://github.com/jorgeeprado/2026-ISO2-3B2.02/actions/workflows/maven.yml) (check obligatorio **`build`** exigido por el Ruleset de `develop` y `main`).

---

## 2. Resumen Real de Ejecución Surefire y Cobertura JaCoCo por Módulo (`560 / 560` Tests en Verde)

Resultados medidos directamente de los informes `Surefire` y `target/site/jacoco/jacoco.csv` sobre la rama `develop` (`03/12/2026`, `0` fallos, `0` errores, `0` pruebas saltadas):

| Módulo Maven | Tests (`Surefire`) | Fallos / Saltados | Cobertura Instrucciones (`JaCoCo`) | Cobertura Ramas (`Branch`) | Líneas Cubiertas | Métodos Cubiertos | Umbral `pom.xml` (`≥ 80%`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `modulo-common-interfaces` | `3` | `0 / 0` | `7,49 %` (`165 / 2.204`) | `0,00 %` (`0 / 80`) | `51 / 615` | `16 / 347` | Solo informe *(DTOs/interfaces sin lógica)* |
| `backend/modulo-citas-agendas` | `150` | `0 / 0` | **`85,20 %`** (`3.120 / 3.662`) | `84,13 %` (`265 / 315`) | `647 / 772` | `181 / 215` | ✅ Activo (`test`, ≥ 80 %) |
| `backend/modulo-prescripcion-seguimiento` | `26` | `0 / 0` | **`98,73 %`** (`700 / 709`) | `79,17 %` (`57 / 72`) | `171 / 173` | `51 / 51` | ✅ Activo (`test`, ≥ 80 %) |
| `backend/modulo-realizacion-informes-dicom` | `68` | `0 / 0` | **`92,96 %`** (`2.232 / 2.401`) | `81,21 %` (`268 / 330`) | `528 / 571` | `131 / 142` | ✅ Activo (`test`, ≥ 80 %) |
| `backend/modulo-notificaciones-calidad` | `138` | `0 / 0` | **`97,70 %`** (`2.039 / 2.087`) | `89,32 %` (`184 / 206`) | `478 / 487` | `128 / 130` | ✅ Activo (`test`, ≥ 80 %) |
| `backend/modulo-usuarios-seguridad` | `126` | `0 / 0` | **`86,69 %`** (`5.028 / 5.800`) | `68,29 %` (`588 / 861`) | `1.096 / 1.257` | `216 / 242` | ✅ Activo (`test`, ≥ 80 %) |
| `backend/modulo-catalogo-configuracion` | `8` | `0 / 0` | **`100,00 %`** (`65 / 65`) | `100,00 %` (`8 / 8`) | `15 / 15` | `6 / 6` | ✅ Activo (`verify`, ≥ 80 %) |
| `backend/modulo-analitica-estadisticas` | `30` | `0 / 0` | **`97,13 %`** (`1.488 / 1.532`) | `81,90 %` (`95 / 116`) | `344 / 351` | `68 / 68` | ✅ Activo (`verify`, ≥ 80 %) |
| `frontend` | `11` | `0 / 0` | **`98,15 %`** (`266 / 271`) | `78,95 %` (`15 / 19`) | `52 / 53` | `30 / 30` | ✅ Activo (`verify`, ≥ 80 %) |
| **TOTAL MÓDULOS CON LÓGICA (8 módulos)** | **`557`** | **`0 / 0`** | **`90,39 %`** (`14.938 / 16.527`) | **`76,80 %`** (`1.480 / 1.927`) | **`3.331 / 3.679`** | **`811 / 884`** | ✅ **Todos ≥ 80 %** |
| **TOTAL GLOBAL REACTOR (11 artefactos)** | **`560`** | **`0 / 0`** | **Cobertura global verificada** | — | — | — | ✅ **`BUILD SUCCESS`** (`49,7 s` CI) |

---

## 3. Estrategia de Diseño de Casos de Prueba y Técnicas Aplicadas

### 3.1. Criterio de Estrategia de Combinación
Dado que combinar de forma cartesiana (*All-Combinations*) todos los parámetros clínicos, roles, prioridades, contraindicaciones y estados provocaría explosión combinatoria sin aportar cobertura útil adicional, el proyecto aplica dos criterios complementarios:
1. **Combinación *Each-Choice* / *Pair-wise* (por pares) en casos nominales y REST:** garantiza probar al menos una vez cada valor válido de dominio (`RolUsuario`, `TipoIncidencia`, `Prioridad`, `ModalidadPrueba`, paginación) y los pares significativos de interacción (p.ej., `rol × pacientePropio/ajeno`, `contraste/RM × consentimiento`).
2. **Aislamiento de fronteras críticas (*One-Factor-at-a-Time* + *Error Guessing*):** para condiciones de seguridad clínica (`RN-04`), autorización (`RN-05`, `RNF-05`), auditoría (`RN-07`), tolerancia a fallos (`RNF-07`) y rendimientos (`RNF-01`/`RNF-02`), cada parámetro inválido o caída de puerto externo se aísla individualmente para comprobar rechazo controlado (`400`/`401`/`403`/`503` o excepción de dominio) sin efectos laterales en persistencia.

### 3.2. Tabla Consolidada de Casos de Prueba por Técnicas (S.04.01 / S.04.02)

| ID | Caso de Uso / Regla | Técnica Principal | Entradas / Particiones y Valores Límite (AVL) / Estados | Resultado Esperado | Implementado y Verificado en (`*Test.java`) |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **CP-01** | `CU-04` · Puntuación encuesta (`RF-04`) | **Clases de equivalencia + Valores límite (AVL)** | Clases inválidas (`0`, `6`, `"cinco"`, `null` sin `tipo`); válidas (`1..5`, frontera `4`, `5`); comentarios `<= 2000` chars (`LONGITUD_MAXIMA_DESCRIPCION`) | HTTP `400` sin persistir cuando está fuera de `[1..5]` o sin `citaId`; HTTP `201` y persistencia en `[1..5]`; `400` si se intenta repetir encuesta en la misma cita (`D-043`) | `ModuloNotificacionesCalidadIso25010Test` (`@ParameterizedTest` `@ValueSource`), `GestionIncidenciasServiceTest`, `IncidenciasIntegracionTest` |
| **CP-02** | `CU-04` · Autorización incidencias (`RN-05`) | **Tabla de decisión (RBAC + Error Guessing)** | Matriz `X-Usuario-Id` × `propio/ajeno` × `tipo`: `paciente-2`, `admision-1`, `desconocido`, `medico-1`, `paciente-1`, sin cabecera (`null`) | Sin cabecera → `401`; `paciente-2`/`admision-1`/`desconocido` sobre otro paciente → `403`; `paciente-1` (propio) y `medico-1` (`RN-05`) → `201`; encuesta sobre ajeno → `403` | `ModuloNotificacionesCalidadIso25010Test` (`@CsvSource`), `IncidenciaRestControllerTest` |
| **CP-03** | `CU-22` / `CU-10` · Bloqueo preventivo (`RN-04`) | **Tabla de decisión + AVL clínico** | Combinaciones de `checklistCompletado` (`true`/`false`), `firmado`, `firmaDigitalHash`, `alergiaContrasteYodado` (`true`/`false`), `portaMarcapasos` (`true`/`false`), `filtradoGlomerular` (límite `< 30.0`: ej. `24.5` vs `80.0`/`90.0`) + `contraste`/`RM` | `validarConsentimientoPrevio(...)` devuelve `false` y `CU-10` bloquea la prueba si falta firma/hash, alergia a yodo, marcapasos o filtrado `< 30,0`; `true` + registro permitido si todo apto | `ConsentimientoServiceTest`, `RealizacionPruebasServiceTest` |
| **CP-04** | `CU-09` · Ciclo de vida de informes (`D-034`) | **Transición de estados** | `EstadoInforme`: `BORRADOR` → `PENDIENTE_FIRMA` → `FIRMADO` → `ENMENDADO`; transición inválida o informe inexistente | Solo informes `FIRMADO`/`ENMENDADO` visibles en historial (`CU-03`); hallazgo crítico en firma dispara alerta síncrona `CU-24`; fallo HCE encóla reintento | `InformeClinicoServiceTest`, `ModuloRealizacionInformesCalidadIso25010Test` |
| **CP-05** | `CU-03` · Aislamiento y resiliencia HCE (`RNF-05`/`07`) | **Partición de equivalencia + Inyección de fallos** | `PACIENTE` propio (`PAC-1`/`USU-PAC-1`), `PACIENTE` ajeno (`USU-PAC-2`), `MEDICO` (`RN-05`), `ADMINISTRATIVO`; `IHceClient` operativo vs excepción | `PACIENTE` ajeno y administrativo lanzan `SecurityException`; `MEDICO` hereda consulta; caída de HCE degrada de forma segura (`"HCE_NO_DISPONIBLE"`) sin romper lectura y registra auditoría | `ModuloRealizacionInformesCalidadIso25010Test`, `InformeClinicoServiceTest` |
| **CP-06** | `CU-03`/`CU-09`/`CU-10` · Desempeño DICOM (`RNF-01`/`02`) | **Carga y valores límite temporales** | `200` hilos concurrentes (registro+informe+consulta); serie DICOM exacta de `50 MB` (`50 * 1024 * 1024` bytes) | `P95 <= 1.500 ms` sin condiciones de carrera ni pérdida de trazas `RN-07`; carga de `50 MB` `<= 3.000 ms` con auditoría síncrona | `ModuloRealizacionInformesCalidadIso25010Test` |
| **CP-07** | `CU-15` · Orden determinista lista espera (`RN-01`) | **Partición multicriterio + Pair-wise** | Niveles `URGENTE` > `PREFERENTE` > `ORDINARIO`; misma prioridad con distinta `fechaPrescripcion`; empate de prescripción por `fechaInscripcion` e ID; lista vacía/unitaria | Orden determinista estricto (`URGENTE` reciente > `PREFERENTE` > `ORDINARIO` antigua; a igual prioridad FIFO por `fechaPrescripcion`) | `OrdenListaEsperaTest`, `ListaEsperaServiceImplMockTest` |
| **CP-08** | `CU-23` · Reasignación `< 48h` (`D-031`) | **Valores límite temporales (AVL) + Estados** | Turnos en frontera exacta `AHORA + 48h` (excluido), turno pasado (`09:00` vs `10:00`), turno `< 48h` `LIBRE` con `SOL-CANCELADA` excluida; `EstadoTurno` (`LIBRE`/`OCUPADO`/`BLOQUEADO`) | Frontera `>= 48h` o turno pasado no reasignado (`Optional.empty()`); hueco `< 48h` asigna primer candidato elegible vía `CU-13` | `ReasignacionHuecosServiceImplTest` |
| **CP-09** | `CU-13` / `CU-14` · Citas, solapes y compensación (`D-024`) | **AVL de intervalos + Transición + Compensación** | Franjas adyacentes vs solapadas; cita que falla al persistir tras ocupar turno; cancelación y reprogramación (`EstadoCita`) | Intervalos semiabiertos rechazan solapes; fallo intermedio revierte ocupación de turno (compensación inversa); transiciones coherentes | `AgendaServiceImplMockTest`, `CitacionServiceImplMockTest`, `CitacionFlujoTest` |
| **CP-10** | `CU-12`/`18`/`19`/`20` · Seguridad, baja lógica y conectores | **Partición + Error Guessing (timeouts)** | Baja lógica (`activo=false` `RN-08`); matriz RBAC `RN-05`; intento `UPDATE`/`DELETE` sobre auditoría `RN-07`; timeout/caída SSO (`300 ms`), HCE, PACS, Admisión | Prohibido borrado físico; prohibida mutación de auditoría; fallo/timeout de conector devuelve `EstadoIntegracionDTO` no disponible sin corrupción | `PacienteServiceTest`, `UsuariosSeguridadServiceTest`, `AuditoriaServiceTest`, `IntegracionSistemasServiceTest` |
| **CP-11** | `CU-11`/`16`/`21` · Analítica y cuadro global (`D-040`) | **AVL fechas + RBAC + Carga** | `fechaInicio > fechaFin`, nulos; permiso `EXPORTAR_ESTADISTICAS` (`true`/`false`); volumen `100.000` `SolicitudPruebaDTO` | `fechaInicio > fechaFin` rechazado (`IllegalArgumentException`); sin permiso → `SecurityException` sin tocar repo; `100.000` solicitudes procesadas en `<= 1.500 ms` | `AnaliticaEstadisticasServiceImplTest`, `AnaliticaEstadisticasCalidadIso25010Test` |
| **CP-12** | Capa Cliente (`frontend`) · Aislamiento y Gateway | **Pruebas de contrato y frontera (`RNF-09`/`11`)** | Inyección de los 7 servicios vía constructor; validación de argumentos/nulos en `SescamBackendGateway`; delegación por caso de uso | Cero imports a `backend/*`; respuestas coherentes por contrato común `modulo-common-interfaces` | `SescamBackendGatewayTest` |

---

## 4. Trazabilidad y Brechas Restantes de Testing
- **Código y CI en `develop`:** Todos los módulos ejecutan Surefire + JaCoCo en cada PR mediante `.github/workflows/maven.yml` (`560/560` tests en verde).
- **Pendiente para cerrar `v0.5.0` / `v1.0.0`:**
  - Añadir controlador MVC y suite de cobertura unitaria/integración (`≥ 80 %`) específica de **`CU-01`** y alinear **`CU-17`** (`ICatalogoConfiguracionService` + `persistencia`/`presentacion`), a cargo de `@pedrodlafuente` y `@PabloSanchezOr`.
  - Añadir tests de **`SescamClientViewTest`** y ampliar las suites explícitas `*CalidadIso25010Test.java` en los módulos que todavía no cuentan con clase dedicada (Módulos 1, 2, 5, 6 y `frontend`).
  - Integrar JaCoCo y validar los tests E2E de `integracion-e2e` en la actualización de la PR `#84`.

---

[⬅️ Volver al Índice Principal (Home)](Home) · [🧪 Ver Parte Testing (Entrega 2)](Parte-Testing)
