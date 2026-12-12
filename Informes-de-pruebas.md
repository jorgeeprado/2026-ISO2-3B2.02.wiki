# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/tests.svg" width="34" align="absmiddle" alt=""> Informes de pruebas, diseño de casos y cobertura (Surefire y JaCoCo)

> **Prácticas de referencia:** S.02.07 (integración continua con Maven) · S.04.01 (diseño de pruebas JUnit y CI) · S.04.02 (informes Surefire y JaCoCo)
> **Última build verificada:** `12/12/2026` sobre `release/v1.0.0` (`1.0.0`, base `develop` `7ff00af` tras fusionar [PR #128](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/128)–[PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132)): **650 tests en verde** (`0` fallos, `0` errores, `0` omitidos) y el `check` de JaCoCo cumplido en los 8 módulos con lógica  
> **Última medición completa de cobertura:** `12/12/2026` sobre `release/v1.0.0` (`1.0.0`) con `mvn -B -o clean verify` (Java 17): **`91,92 %`** de instrucciones, **`77,66 %`** de ramas y **`92,03 %`** de líneas en los 8 módulos con lógica
> **Workflow de CI:** [`.github/workflows/maven.yml` (*Build con Maven*)](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/workflows/maven.yml) · **Entrega 2:** [Parte Testing](Parte-Testing)

<table>
<tr>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/tests.svg" width="40" alt=""><br><b>650</b><br><sub>tests en verde (<code>1.0.0</code>)</sub></td>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="40" alt=""><br><b>91,92 %</b><br><sub>instrucciones cubiertas (12/12)</sub></td>
<td align="center" width="25%"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/codigo.svg" width="40" alt=""><br><b>77,66 %</b><br><sub>ramas cubiertas (12/12)</sub></td>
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

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 2. Resultados por módulo (650 en `release/v1.0.0`, 12/12/2026)

Medición completa sobre `release/v1.0.0` (`1.0.0`, base `develop` `7ff00af` tras fusionar [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129)–[PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132)) ejecutada con `mvn -B -o clean verify` (`0` fallos, `0` errores, `0` omitidos) leyendo los `jacoco.csv` de cada artefacto:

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

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="28" align="absmiddle" alt=""> 4. Brechas conocidas de testing (cerradas o asumidas en `v1.0.0`)

| Brecha | Dónde | Referencia | Responsable | Estado |
| :--- | :--- | :---: | :--- | :---: |
| Suites `*CalidadIso25010Test` en M1, M5 y M6, y `SescamClientViewTest` | Esos módulos y `frontend` | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (cerrada) | Responsables de módulo | ✅ Asumida: mejora opcional tras `v1.0.0` |
| Ramas por debajo del 80 % en M5 y `frontend` | Esos dos módulos | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (cerrada) | Responsables de módulo | ✅ Asumida: el check del 80 % se cumple en instrucciones; mejora opcional |
| JaCoCo en `integracion-e2e` | `integracion-e2e` | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) (cerrada) | Jorge | ✅ Asumida: opcional |
| `CU-13` no envía el recordatorio de cita de `CU-02`: no hay test que lo cubra porque el código no lo hace | M1 y M4 | `D-057` | Responsables del Módulo 1 y coordinador | ✅ Asumida y documentada en `D-057`: se entrega así |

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
