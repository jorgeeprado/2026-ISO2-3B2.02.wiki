# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/tests.svg" width="34" align="absmiddle" alt=""> Informes de pruebas, diseño de casos y cobertura (Surefire y JaCoCo)

> **Prácticas de referencia:** S.02.07 (integración continua con Maven) · S.04.01 (diseño de pruebas JUnit y CI) · S.04.02 (informes Surefire y JaCoCo)
> **Última build verificada:** `12/12/2026` en `v1.0.0` (`main`, `PR #133`): **650 tests en verde** · `14/12/2026` en `develop` (`PR #136`, `PR #137`): **655 tests** (`+5` RBAC M4) · con [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) en revisión (`+159` `@CsvSource`): **814 tests** (`0` fallos, `0` omitidos y `8/8` checks JaCoCo)  
> **Medición completa de cobertura por módulo (`corte v1.0.0`):** `12/12/2026` con `mvn -B -o clean verify` (Java 17): **`91,92 %`** de instrucciones, **`77,66 %`** de ramas y **`92,03 %`** de líneas en los 8 módulos con lógica (superado en todos los módulos con lógica en `develop` y `PR #138`)
> **Workflow de CI:** [`.github/workflows/maven.yml` (*Build con Maven*)](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/workflows/maven.yml) · **Entrega 2:** [Parte Testing](Parte-Testing)

<table>
<tr>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/tests.svg" width="40" alt=""><br><b>650 / 655 / 814</b><br><sub>tests en verde (<code>v1.0.0</code> / <code>develop</code> / <code>PR #138</code>)</sub></td>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="40" alt=""><br><b>91,92 %</b><br><sub>instrucciones cubiertas (corte <code>v1.0.0</code>)</sub></td>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/codigo.svg" width="40" alt=""><br><b>77,66 %</b><br><sub>ramas cubiertas (corte <code>v1.0.0</code>)</sub></td>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/ci.svg" width="40" alt=""><br><b>8 / 8</b><br><sub>módulos sobre el umbral del 80 %</sub></td>
</tr>
</table>

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/ci.svg" width="28" align="absmiddle" alt=""> 1. Integración continua y cómo consultar los informes

Desde la **PR #92 (03/12/2026, `D-044`)**, cada `push` y cada Pull Request hacia `develop` y `main` ejecuta en GitHub Actions (`ubuntu-latest`, **Java 17 Temurin**):

```bash
mvn -B verify
```

En local, para medir desde cero (sin clases de compilaciones anteriores en `target/`):

```bash
mvn -B clean verify
```

Dónde quedan los informes:
- **Surefire (JUnit `5.10.2`, `D-003`):** `<módulo>/target/surefire-reports/*.txt` y `TEST-*.xml`.
- **JaCoCo 0.8.12:** `<módulo>/target/site/jacoco/index.html` y `jacoco.csv` (y opcionalmente `mvn -B clean verify site` para el sitio Maven integrado).
- **GitHub Actions:** [Actions → Build con Maven](https://github.com/jorgeeprado/2026-ISO2-3B2.02/actions/workflows/maven.yml). Es el check obligatorio **`build`** del Ruleset de `develop` y `main`.

<table>
<tr>
<td align="center" width="50%"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/github-actions-ci-verde.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/ci.svg" width="16" align="absmiddle" alt=""> <img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/imagenes/github-actions-ci-verde.png" width="380" alt="Workflow Build con Maven en verde en GitHub Actions"></a><br><sub>Ejecución en verde de <i>Build con Maven</i> en GitHub Actions</sub></td>
<td align="center" width="50%"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/jacoco-cobertura-resumen.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/imagenes/jacoco-cobertura-resumen.png" width="380" alt="Informe HTML de cobertura JaCoCo del Módulo 3"></a><br><sub>Informe HTML generado por JaCoCo (Módulo 3)</sub></td>
</tr>
</table>

> [!IMPORTANT]
> Mide siempre con `clean`. Sin él, Surefire puede ejecutar tests ya borrados del código que siguen compilados en `target/`: el 04/12 un build sin `clean` dio 607 tests porque seguía ejecutando un test antiguo del catálogo (`CatalogoServiceImplTest`). La cifra real ese día era **599**.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 2. Resultados por módulo (650 en `v1.0.0` · 655 en `develop` · 814 con `PR #138`)

Medición base sobre `v1.0.0` (`1.0.0`, `main`, [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133)) ejecutada con `mvn -B -o clean verify` (`0` fallos, `0` errores, `0` omitidos) leyendo los `jacoco.csv` de cada artefacto; las ampliaciones posteriores del `14/12` en `develop` (`PR #136`: `+5` RBAC en M4 -> `655`) y `PR #138` (`+159` parametrizados -> `814`) se detallan debajo de la tabla:

| Módulo Maven | Tests | Instrucciones (JaCoCo) | Ramas | Líneas | Métodos | Umbral ≥ 80 % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `modulo-common-interfaces` | 3 | 7,49 % (165 / 2.204) | 0,00 % (0 / 80) | 51 / 615 | 16 / 347 | Solo informe *(DTO e interfaces sin lógica)* |
| `backend/modulo-citas-agendas` (M1) | 156 | **87,36 %** (3.312 / 3.791) | 86,02 % (283 / 329) | 695 / 803 | 194 / 226 | ✅ |
| `backend/modulo-prescripcion-seguimiento` (M2) | 62 | **97,87 %** (966 / 987) | 84,69 % (83 / 98) | 230 / 233 | 67 / 67 | ✅ *(09/12, [PR #121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121), `D-054`)* |
| `backend/modulo-realizacion-informes-dicom` (M3) | **75** | **93,32 %** (2.334 / 2.501) | **81,36 %** (275 / 338) | 551 / 594 | 135 / 145 | ✅ *(12/12, [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129), `D-059`: repo `99,02 %`)* |
| `backend/modulo-notificaciones-calidad` (M4) | 139 | **97,71 %** (2.050 / 2.098) | 89,32 % (184 / 206) | 481 / 490 | 129 / 131 | ✅ |
| `backend/modulo-usuarios-seguridad` (M5) | 126 | **86,69 %** (5.028 / 5.800) | 68,29 % (588 / 861) | 1.096 / 1.257 | 216 / 242 | ✅ |
| `backend/modulo-catalogo-configuracion` (M6) | 39 | **100,00 %** (391 / 391) | 100,00 % (34 / 34) | 73 / 73 | 26 / 26 | ✅ |
| `backend/modulo-analitica-estadisticas` (M7) | 30 | **97,13 %** (1.488 / 1.532) | 81,90 % (95 / 116) | 344 / 351 | 68 / 68 | ✅ |
| `frontend` | **16** | **97,24 %** (2.712 / 2.789) | 75,21 % (88 / 117) | 488 / 500 | 143 / 148 | ✅ *(12/12, [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130), `D-060`)* |
| `integracion-e2e` | 4 | — | — | — | — | Sin JaCoCo *(suite E2E)* |
| **Total de los 8 módulos con lógica** | **643** | **91,92 %** (18.281 / 19.889) | **77,66 %** (1.630 / 2.099) | **92,03 %** (3.958 / 4.301) | 978 / 1.053 | ✅ **8 de 8** checks aprobados |
| **Total del reactor (12 artefactos)** | **650** | — | — | — | — | ✅ `BUILD SUCCESS` (`release/v1.0.0` `1.0.0`) |

**Cambios del 12/12 (647 → 650 tests, ya fusionados en `develop`):** corrección del orden cronológico en `ConsentimientoRepositoryInMemory` (+2 tests en M3, [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129), `D-059`) y nuevos endpoints, activos `/assets/*`, validación obligatoria de indicación y guardarraíl `X-Portal-Rol` en `SescamWebPortalServerTest` (+1 test en `frontend`, [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130), `D-060`), aprobadas por `@Neesii`.

**Cambios del 14/12 (`develop`):** 655 tests tras los permisos de la API de notificaciones (PR #136) y **814** con el diseño de caja negra de `CU-10`, `CU-23`, `CU-24` y `CU-18` ([PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138), apartado 3.3). En los dos casos hay 0 fallos y los 8 checks de JaCoCo se cumplen.

**Cambios desde el 05/12 (605 → 647 tests):** cierre de `CU-05`, `CU-06` y `CU-07` en el Módulo 2 con RBAC, auditoría y la suite `PrescripcionSeguimientoCalidadIso25010Test` (de 26 a 62 tests, [PR #121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121), `D-054`); alerta de `CU-24` antes del aviso al paciente (+4 en M3, [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111), `D-053`); estudio DICOM no válido → 400 (+1 en M3 y +1 E2E HTTP, [PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107)).

**Cambios del 05/12 (599 → 605 tests):** cierre de `CU-01` en el Módulo 1 ([PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108)): +6 tests de `AutogestionCitasServiceImpl` y el nuevo `AutogestionCitasController`. En `frontend`, el portal ya no compensa `listarCitasPorPaciente` (25 instrucciones menos). La [PR #109](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/109) solo añade diagramas.

**Cambios desde la medición del 03/12 (560 tests):** `CU-17` reescrito en el Módulo 6 (de 8 a 39 tests, [PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96)), integración E2E y Portal Web (+4 en `frontend` y 3 en `integracion-e2e`, [PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84)) y una prueba más en el Módulo 4.

**Lectura de las ramas:** el umbral del `pom.xml` se aplica a instrucciones. M2 ya supera el 80 % en ramas (84,69 %). Siguen por debajo M5 (68,29 %) y `frontend` (75,21 %); es mejora opcional tras la release, porque el criterio del curso (instrucciones ≥ 80 %) se cumple.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="28" align="absmiddle" alt=""> 3. Estrategia de Diseño de Casos de Prueba y Técnicas Aplicadas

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

### 3.3. Diseño de caja negra de los casos de uso principales (revisión del 14/12, [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138))

La tabla 3.2 resume 12 casos para 24 CU. Para los 4 CU con más lógica de decisión se ha hecho el diseño completo: **clases de equivalencia (CE)**, **valores límite (VL)** y **conjetura de errores (CdE)**. Los valores válidos se combinan con **pairwise**; los no válidos van con **each use**, uno por caso sobre una base válida, porque la validación se corta en el primer error y uno taparía al otro. Cada CU tiene su CSV de casos y un test `@ParameterizedTest(name = "{0}")` + `@CsvFileSource` que ejecuta una fila por caso. GitHub muestra los CSV como tablas.

| CU | Método probado | CSV de casos | Test parametrizado | Casos (pairwise + each use + CdE) | Combinatoria completa | Resultado |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `CU-10` Registrar realización (`RN-04`) · M3 | `RealizacionPruebasServiceImpl.registrarRealizacion` | [`cu10-casos.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/backend/modulo-realizacion-informes-dicom/src/test/resources/cu10-casos.csv) | `Cu10RealizacionParametrizadoTest` | 51 (40 + 11) | 6.912 (solo válidos) | ✅ 51/51 |
| `CU-23` Reasignar hueco liberado (`D-031`) · M1 | `ReasignacionHuecosServiceImpl.reasignarHuecoLiberado` | [`cu23-casos.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/backend/modulo-citas-agendas/src/test/resources/cu23-casos.csv) | `Cu23ReasignacionParametrizadoTest` | 36 (27 + 9) | 486 (solo válidos) | ✅ 36/36 |
| `CU-24` Alerta por hallazgo crítico (`RN-06`) · M4 | `NotificacionesCalidadService.emitirAlertaHallazgoCritico` | [`cu24-casos.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/backend/modulo-notificaciones-calidad/src/test/resources/cu24-casos.csv) | `Cu24AlertaParametrizadoTest` | 35 (25 + 10) | 1.200 | ✅ 35/35 |
| `CU-18` Roles y permisos (`RN-05`) · M5 | `UsuariosSeguridadService.verificarPermiso` | [`cu18-casos.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/backend/modulo-usuarios-seguridad/src/test/resources/cu18-casos.csv) | `Cu18RbacParametrizadoTest` | 37 (20 + 10 + 7) | 3.680 | ✅ 37/37 |

Con estos 159 casos el reactor pasa de 655 a **814 tests**, con 0 fallos y los 8 checks de JaCoCo cumplidos. En cada CU se comprobó con un script que los casos pairwise cubren todos los pares de valores.

#### `CU-10` · Registrar la realización de una prueba (Módulo 3)

`ConsentimientoService` y los repositorios en memoria son los reales, así que `RN-04` se evalúa de verdad. Solo el PACS es un *mock*, y reconoce un único estudio. Resultados posibles: `REGISTRADA`, `REGISTRADA_RN04` (consentimiento apto), `BLOQUEADA_RN04` (`ConsentimientoRequeridoException`), `ERROR_DICOM` (`EstudioDicomNoValidoException`) y `ERROR_DATOS` (`IllegalArgumentException`).

| Variable | Clases válidas | Clases no válidas | Valores límite y conjetura de errores |
| :--- | :--- | :--- | :--- |
| `citaId`, `medicoRadiologoId` | No vacíos (`CITA-1`, `MED-1`) | `null`; solo espacios | — |
| `studyInstanceUID` | Registrado en el PACS | Vacío; no registrado (`ERROR_DICOM`) | Longitud 0 |
| `dosisMgy` | ≥ 0 | < 0 | `0.0`, `0.01`, `-0.01` |
| `tipoPruebaId` | No RM (`TAC-ABDOMEN`); RM por el nombre (`RM-CEREBRAL`, `PRU-RM-RODILLA`) | — | `pru_rm_lumbar` (minúsculas); `null` con RM; `""` sin RM |
| `contraste`, `esRM` | `true` / `false` | — | — |
| `pacienteId` | Informado (`PAC-1`) | Vacío cuando aplica `RN-04` | `null` sin `RN-04` |
| Consentimiento | `FIRMADO`; `REFIRMADO` (manda la última firma, `D-059`) | `AUSENTE`, `NO_FIRMADO`, `CHECKLIST_INCOMPLETO`, `SIN_HASH` | `OTRA_PRUEBA`, `OTRO_PACIENTE` |
| Alergia al yodo, marcapasos | `false` | `true` | — |
| eGFR (mL/min/1,73 m²) | `0` (no informado), ≥ 30 | (0, 30) | `0.0`, `0.01`, `29.99`, `30.0`, `30.01` y `88.5` |

**Estrategia:** las 8 variables que llegan a la decisión de `RN-04` dan 6.912 combinaciones y 308 pares. Con *each use* bastarían 6 casos, pero la regla depende de interacciones (contraste o RM × consentimiento, firma × eGFR en el límite). Se usa **pairwise**: 11 casos semilla fijan cada límite por separado y un algoritmo voraz tipo AETG completa hasta **40 casos** (el mínimo teórico es 36). Los valores no válidos o especiales van en **11 casos** más, uno por valor. Reparto: 34 `BLOQUEADA_RN04`, 8 `REGISTRADA_RN04`, 4 `REGISTRADA`, 4 `ERROR_DATOS` y 1 `ERROR_DICOM`.

#### `CU-23` · Reasignación de huecos liberados (Módulo 1)

Se usan los servicios reales de agendas (`CU-14`), lista de espera (`CU-15`) y citación (`CU-13`) sobre repositorios en memoria, con un reloj fijo. El turno empieza el 01/01/2027 a las 10:00, así que la ventana de 48 h cruza el cambio de año (conjetura de errores). Resultados: hueco sin reasignar (`VACIO`), cita para una solicitud concreta (`CITA:<id>`), `IllegalArgumentException` o `IllegalStateException`.

| Variable | Clases válidas | Clases no válidas | Valores límite y conjetura de errores |
| :--- | :--- | :--- | :--- |
| `idTurno` | Turno existente | `null`, `""`, solo espacios, turno inexistente (`IllegalArgumentException`) | — |
| `idSolicitudCancelada` | Informada | `null`, `""`, solo espacios (`IllegalArgumentException`) | — |
| Estado del turno | `LIBRE` | `OCUPADO`, `BLOQUEADO` (`IllegalStateException`) | — |
| Antelación (inicio del turno − ahora) | (0, 48 h): se reasigna | ≤ 0 o ≥ 48 h: no se reasigna | `-23 h`, `-1 s`, `0`, `1 s`, `24 h`, `47:59:59`, `48:00:00`, `48:00:01`, `72 h` |
| Posición de la solicitud cancelada en la lista | Primera, última, ausente | — | Nunca debe volver a recibir el hueco |
| Prueba de la franja | `TAC`, sin prueba | — | — |
| Otros candidatos en espera | 0, 1, 3 | — | 0 = lista vacía; con 3 gana la prioridad y, a igual prioridad, la prescripción más antigua |
| Entrada urgente adicional | Ninguna, de otra prueba, retirada | — | Una urgente de otra prueba no puede entrar en una franja de `TAC`; una retirada no cuenta |

**Estrategia:** **pairwise** sobre las 5 variables válidas (3 × 9 × 2 × 3 × 3 = 486 combinaciones): **27 casos**, que es el mínimo (9 × 3) y cubren los 144 pares. Los 9 valores no válidos van con **each use**. Total: **36 casos**.

#### `CU-24` · Alerta clínica por hallazgo crítico (Módulo 4)

Se usan Mockito para el repositorio y los canales `correo` y `sms`, y un reloj fijo. El permiso `EMITIR_ALERTA_CRITICA` se comprueba antes, en la API REST ([PR #136](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/136)), y ya lo prueba `NotificacionRestControllerTest`. Resultados: `ENVIADA`, `PARCIAL` o `FALLIDA` (estas dos con `NotificacionDispatchException`), detalle íntegro o recortado, `IllegalArgumentException("<campo> es obligatorio")` sin guardar nada, o `IllegalStateException` si no hay canales.

| Variable | Clases válidas | Clases no válidas | Valores límite y conjetura de errores |
| :--- | :--- | :--- | :--- |
| `medicoPrescriptorId`, `informeId` | Texto con algún carácter no blanco | `null`; `""`; solo blancos | Longitud 1 (`m`, `i`); longitud 0 |
| `detalleAlerta` | 1–2000 caracteres (íntegro); > 2000 (recortado a 1999 + `…`) | `null`; `""`; solo blancos | 1, 2000 y 2001 caracteres; blancos en los extremos que no cuentan para el límite |
| Canales | Los dos entregan; uno solo y entrega; uno falla; error inesperado en un canal (`D-043`); fallan todos | 0 canales | Mínimo 1 canal |

**Estrategia:** **pairwise** sobre los valores válidos (2 × 2 × 5 × 5 = 100 combinaciones): **25 casos**, que es el mínimo porque detalle × canales ya tiene 25 pares, y cubren los 69 pares. Hace falta pairwise para comprobar, por ejemplo, que un detalle recortado se guarda bien aunque el envío falle. Los 10 valores no válidos van con **each use**. Total: **35 casos** de 1.200.

#### `CU-18` · Roles y permisos, RBAC con herencia médica (Módulo 5)

Un repositorio en memoria con un solo usuario, con el rol y el estado de cada fila. Resultados: `PERMITIDO`, `DENEGADO` o `EXCEPCION` (servicio sin repositorio).

| Variable | Clases válidas | Clases no válidas | Valores límite y conjetura de errores |
| :--- | :--- | :--- | :--- |
| Servicio | Con `IUsuarioRepository` | Sin repositorio | — |
| `usuarioId` | ID; *username* | `null`; no registrado | `""`, solo blancos, ID con blancos en los extremos, *username* en mayúsculas |
| Estado de la cuenta | Activa | Dada de baja | La baja prevalece incluso en `ADMIN_SISTEMA` |
| Rol | `PACIENTE`, `MEDICO`, `ADMINISTRATIVO_ADMISION`, `ADMIN_SISTEMA` | Sin rol | — |
| Acción | De paciente (`MEDICO` la hereda, `RN-05`), médica, de admisión, de administración, fuera del catálogo | `null` | `""`, solo blancos, `X` (longitud 1), minúsculas, blancos en los extremos, `CONSULTAR_CIT`, `CONSULTAR_CITAS`, `CONSULTAR CITA` |

**Estrategia:** **pairwise** sobre rol (4) × tipo de acción (5) × forma de identificar al usuario (3) × formato de la acción (3) = 180 combinaciones: **20 casos**, que cubren los 83 pares y la matriz RBAC completa (4 × 5). Con *each use* bastarían 5 casos y no se probaría, por ejemplo, que la herencia `MEDICO` → `PACIENTE` no es recíproca. Además van **10 casos each use** y **7 de conjetura de errores**. Total: **37 casos** de 3.680.

**Posibles defectos encontrados con la conjetura de errores:** no se han metido en los CSV ni se han corregido. Están en el apartado 4.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="28" align="absmiddle" alt=""> 4. Brechas conocidas de testing (cerradas o asumidas en `v1.0.0`)

| Brecha | Dónde | Referencia | Responsable | Estado |
| :--- | :--- | :---: | :--- | :---: |
| Suites `*CalidadIso25010Test` en M1, M5 y M6, y `SescamClientViewTest` | Esos módulos y `frontend` | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (cerrada) | Responsables de módulo | ✅ Asumida: mejora opcional tras `v1.0.0` |
| Ramas por debajo del 80 % en M5 y `frontend` | Esos dos módulos | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (cerrada) | Responsables de módulo | ✅ Asumida: el check del 80 % se cumple en instrucciones; mejora opcional |
| JaCoCo en `integracion-e2e` | `integracion-e2e` | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (cerrada) | Jorge | ✅ Asumida: opcional |
| `CU-13` no envía el recordatorio de cita de `CU-02`: no hay test que lo cubra porque el código no lo hace | M1 y M4 | `D-057` | Responsables del Módulo 1 y coordinador | ✅ Asumida y documentada en `D-057`: se entrega así |
| `CU-10`: se acepta una dosis `NaN`; un eGFR negativo o `NaN` cuenta como «no informado» y da apto; un *hash* de firma vacío (`""`) también da apto | M3 | 3.3 · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) | Responsable del Módulo 3 | 📝 Registrado el 14/12: mejora tras `v1.0.0` |
| `CU-24`: los identificadores con blancos en los extremos no se recortan y la alerta no aparece en el buzón del médico; el recorte a 1999 caracteres puede partir un emoji | M4 | 3.3 · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) | Responsable del Módulo 4 | 📝 Registrado el 14/12: mejora tras `v1.0.0` |
| `CU-18`: `ADMIN_SISTEMA` tiene permiso para cualquier acción, incluida `ASIGNAR_CITA` (choca con `RN-02`), aunque `obtenerPermisosDeUsuario` devuelve una lista cerrada | M5 | 3.3 · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) | Responsable del Módulo 5 | 📝 Registrado el 14/12: el comportamiento es intencionado (lo usa `InformeClinicoServiceImpl`); el equipo decide si se restringe |

Cerradas desde el 05/12: alerta de `CU-24` antes del aviso al paciente, con 4 tests ([PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111), [#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)); estudio DICOM no válido → 400 en el portal, con un test unitario y otro E2E HTTP ([PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107)); suite ISO 25010, RBAC y auditoría del Módulo 2 ([PR #121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121)). La issue [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (testing, cobertura y CI) se cerró el 05/12.

Ya cerradas desde el 03/12: alineación de `CU-17` con `ICatalogoConfiguracionService` ([PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96)) y suite E2E dentro del CI ([PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84)). El 05/12 se cerró `CU-01`: controlador, tests y `listarCitasPorPaciente` corregido ([PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108), [#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)).

### Trazabilidad de fallos detectados y cerrados (issues de bugs)

| Proyecto | Issue | Fallo detectado por las pruebas | Resolución verificada |
| :--- | :---: | :--- | :--- |
| **SESCAM (Módulo 1 · `CU-01`)** | [#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106) | Faltaba `AutogestionCitasController` y `listarCitasPorPaciente` requería corrección | ✅ Cerrada el `05/12` en [PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108) (+6 tests) |
| **SESCAM (Módulo 3 · `CU-09`/`CU-24`)** | [#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110) | La alerta crítica de `CU-24` no se enviaba si fallaba el aviso previo `CU-02` (`RN-06`) | ✅ Cerrada el `05/12` en [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111) (`D-053`, +4 tests) |
| **SESCAM (Módulo 3 · `CU-22` / `RN-04`)** | — | `ConcurrentHashMap` hacía que firmas sucesivas con UUID (`CONS-...`) no conservaran orden cronológico | ✅ Resuelto el `12/12` en [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129) (`D-059`, `LinkedHashMap` sincronizado, +2 tests) |
| **SESCAM (`frontend` / M3)** | — | Estudio DICOM inválido en portal devolvía error no controlado en lugar de `400` | ✅ Resuelto en [PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107) (+2 tests M3/E2E) |
| **SESCAM (`frontend` · Portal Web)** | — | Estación web sin guardarraíl `X-Portal-Rol`, paciente censo/PACIENTE intercambiables, visor sin marca de ejemplo e indicación vacía | ✅ Resuelto el `12/12` en [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130) (`D-060`, +1 test `frontend` hasta `97,24 %`) |
| **Entrega 2 · Testing P1** | [P1 #2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) | Discrepancia en el caso `X-01` al cruzar franjas/tarifas de aparcamiento | ✅ Cerrada tras verificación en `develop` / `main` |
| **Entrega 2 · Testing P2** | [P2 #2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/issues/2) | Entrada `Double.NaN` en notas/rentas no lanzaba validación esperada | ✅ Cerrada mediante [PR #4 del P2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) |
