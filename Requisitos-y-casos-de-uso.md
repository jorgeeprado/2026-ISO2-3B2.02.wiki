# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="34" align="absmiddle" alt=""> Requisitos, reglas de negocio y trazabilidad de los 24 casos de uso

> **Documento fuente:** [`CONTEXT.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/CONTEXT.md) · **Planificación:** [Planificación](Planificación) · **Seguimiento:** [Tablero Kanban y Roadmap](Tablero-Kanban-y-Roadmap)

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="28" align="absmiddle" alt=""> 1. Catálogo de actores

### Actores Principales (Humanos)
1. **Paciente (`PACIENTE`):** Autogestión de citas (`CU-01`), firma de consentimiento y checklist (`CU-22`), recepción de avisos (`CU-02`), consulta de historial (`CU-03`) e incidencias/encuestas (`CU-04`).
2. **Médico (`MEDICO`, hereda de `PACIENTE` según RN-05):** Prescripción puntual y periódica (`CU-06`, `CU-07`), consulta de seguimiento/agendas (`CU-05`, `CU-08`), realización técnica (`CU-10`), visor DICOM e informes (`CU-09`), alertas críticas (`CU-24`) y estadísticas clínicas (`CU-11`).
3. **Personal Administrativo / Admisión (`ADMINISTRATIVO_ADMISION`):** Citación formal (`CU-13`), agendas diarias (`CU-14`), listas de espera (`CU-15`), reasignación <48h (`CU-23`), censo de pacientes (`CU-12`) e informes operativos (`CU-16`).
4. **Administrador del Sistema (`ADMIN_SISTEMA`):** Catálogo de pruebas (`CU-17`), RBAC (`CU-18`), auditoría médico-legal (`CU-19`), integraciones externas (`CU-20`) y cuadro de mando global (`CU-21`).

### Actores Secundarios (Sistemas Externos)
5. **SSO Corporativo (`ISsoClient`):** OIDC / SAML 2.0 / JWT.
6. **Historia Clínica Electrónica (`IHceClient`):** HL7 v2/v3 y FHIR R4.
7. **SisAdmision (`ISisAdmisionClient`):** Censo maestro de pacientes (HL7 ADT / FHIR).
8. **Plataforma RIS/PACS (`IPacsClient`):** DICOM 3.0 (WADO-RS / QIDO-RS) y HL7 ORM/ORU.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/decisiones.svg" width="28" align="absmiddle" alt=""> 2. Reglas de Negocio (`RN-01` a `RN-08`) y RNF (`ISO/IEC 25010`)

- **RN-01:** Orden estricto de lista de espera (`URGENTE` > `PREFERENTE` > `ORDINARIO`, desempate FIFO por fecha de prescripción).
- **RN-02:** Potestad administrativa exclusiva para asignar, reprogramar o cancelar citas definitivamente.
- **RN-03:** Autogeneración de la siguiente solicitud en seguimientos periódicos al completar un ciclo.
- **RN-04:** Bloqueo preventivo de realización de pruebas con contraste o RM si no consta consentimiento firmado y checklist de seguridad apto.
- **RN-05:** Herencia funcional del rol `MEDICO` sobre las capacidades del rol `PACIENTE`.
- **RN-06:** Alerta prioritaria síncrona multicanal al prescriptor ante hallazgos radiológicos críticos.
- **RN-07:** Auditoría síncrona e inmutable (*append-only*, prohibidos `UPDATE` y `DELETE`) de todo acceso clínico/DICOM.
- **RN-08:** Baja lógica obligatoria de pacientes (`activo = false`), prohibido el borrado físico.

Resumen de Requisitos No Funcionales clave: **RNF-01/02** (desempeño transaccional ≤1.5s y visor DICOM ≤3s), **RNF-03** (HL7/FHIR/DICOM), **RNF-04/05/06** (SSO ≤300ms, TLS 1.3/AES-256, RBAC y no repudio), **RNF-07** (disponibilidad ≥99.9%), **RNF-08** (WCAG 2.1 AA), **RNF-09** (0 dependencias entre módulos backend; 100% contratos en `modulo-common-interfaces`), **RNF-10** (cobertura ≥80%, Mockito, Git Flow) y **RNF-11** (arquitectura Cliente-Servidor).

### Características prioritarias ISO/IEC 25010 (justificación sanitaria y verificación automática)

Siguiendo el enfoque de calidad del proyecto (`CONTEXT.md` §5, `DECISIONS.md` `D-038`/`D-054`), se seleccionan **3 características ISO/IEC 25010** adaptadas al entorno hospitalario del SESCAM:

| Característica · Subcaracterística | Justificación en un sistema sanitario | Requisito no funcional medible | Cómo se comprueba automáticamente | Cuándo entra (iteraciones, tareas y fecha real) |
| :--- | :--- | :--- | :--- | :--- |
| **Seguridad · Confidencialidad y No repudio** | Garantiza que historias clínicas, consentimientos e imágenes DICOM solo sean accesibles según rol autorizado y que todo acceso deje rastro inmutable médico-legal. | `RNF-05`, `RNF-06`, `RN-05`, `RN-07`: **100 %** de operaciones sensibles con control RBAC (`SecurityException` / HTTP `401`/`403`) y auditoría síncrona *append-only*. | Suites de autorización, herencia médica (`RN-05`) e inmutabilidad en `*CalidadIso25010Test` y tests de servicio ejecutados en CI (`mvn -B verify`). | **It. 11** `CU-22` (28/10–04/11): firma con *hash* del consentimiento (`RN-04`) · **It. 3** `CU-18` (18/11): matriz RBAC con herencia médica (`RN-05`) · **It. 16** `CU-19` (18–19/11): auditoría *append-only* · [PR #121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121) (09/12): RBAC y auditoría en el Módulo 2 · [PR #136](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/136) (12/12): permisos en la API de notificaciones · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) (14/12): caja negra de `CU-18`. |
| **Fiabilidad · Tolerancia a fallos** | Evita que caídas puntuales de sistemas hospitalarios externos (HCE, PACS o canales de mensajería) bloqueen la asistencia clínica ni corrompan el estado guardado. | `RNF-07`, `D-034`, `D-053`, `D-054`: degradación controlada, cola de reintentos en `IHceClient` y preservación de informe firmado aunque falle un envío secundario. | Tests con dobles `@Mock` que simulan excepciones y *timeouts* en conectores externos comprobando consistencia y auditoría de fallos. | **It. 15** `CU-02` (07/11) y **It. 20** `CU-24` (27–29/11): envío por canal con estado `PARCIAL` / `FALLIDA` (`D-043`) · **It. 12** `CU-10` (04–29/11): validación del estudio en el PACS · **It. 13** `CU-09` (30/11): cola de reintentos de `IHceClient` · [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111) (05/12): el informe firmado se conserva aunque falle un aviso (`D-053`) · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) (14/12): caja negra de `CU-10` y `CU-24`. |
| **Adecuación funcional / Mantenibilidad · Corrección y Modularidad** | Permite evolucionar en paralelo 7 módulos asistenciales sin dependencias cruzadas, validando cada caso límite y valor frontera sin regresiones. | `RNF-09`, `RNF-10`, `RNF-11`: **0 dependencias** cruzadas entre módulos `backend/` y cobertura JaCoCo **≥ 80 %** de instrucciones en todos los módulos con lógica. | GitHub Actions (*Build con Maven*, `mvn -B verify`: `650` en `v1.0.0`, `655` tras `PR #136`, `814` con `PR #138` en revisión) + `check` automático de JaCoCo (`8 / 8` en verde). | **It. 0** (05/10–29/11): contratos comunes y módulos independientes; [PR #58](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/58) (21/11): separación cliente-servidor (`D-032`) · cada CU con sus tests JUnit al integrarse (It. 1–24) · **It. N.2** (03–05/12): JaCoCo ≥ 80 % y CI · [PR #137](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/137) (14/12): versión propia por módulo (`D-063`) · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) (14/12): clases de equivalencia, valores límite y pairwise en `CU-10`, `CU-18`, `CU-23` y `CU-24`. |

#### Refactorización asistida por IA: antes y después ([PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129), `D-059`, 12/12)

- **Problema:** `ConsentimientoRepositoryInMemory` (Módulo 3, `CU-22` / `RN-04`) guardaba las firmas en un `ConcurrentHashMap`. Ese mapa no conserva el orden de inserción, así que `buscarPorPacienteYPrueba` (que se queda con la última firma) podía devolver una firma anterior. Se detectó en las pruebas del Portal Web: una firma nueva y válida (eGFR 88,5) podía quedar tapada por otra anterior.
- **IA usada:** Antigravity / Gemini localizó la causa y propuso el cambio de estructura. Jorge Prado revisó el diff, lo reprodujo en el servidor local y pasó `mvn -B -o clean verify` (649 tests en verde, 8/8 checks de JaCoCo).
- **Qué se refactoriza:** solo la estructura interna del repositorio. La interfaz `IConsentimientoRepository` y sus llamadas no cambian.

| Antes | Después |
| :--- | :--- |
| `Map<String, ConsentimientoDTO> storage = new ConcurrentHashMap<>();` | `Map<String, ConsentimientoDTO> storage = new LinkedHashMap<>();` |
| `storage.put(copia.getId(), copia);` | `synchronized (storage) { storage.remove(copia.getId()); storage.put(copia.getId(), copia); }` (al actualizar una firma pasa al final) |
| `storage.values().stream().filter(...).reduce((a, b) -> b)` → orden de *hash*, la «última» es arbitraria | El mismo *stream* dentro de `synchronized (storage)` → orden de inserción, la última es la firma más reciente |
| Lecturas y `clear()` sin bloque común | Todas las operaciones en `synchronized (storage)`, así sigue siendo seguro entre hilos |

- **Pruebas que lo cubren:** `ConsentimientoRepositoryInMemoryTest#testUltimaFirmaPrevaleceSobreAnteriores` y `ConsentimientoServiceTest#testUltimaFirmaPrevaleceEnValidacionSecuencial` (+2 tests en el Módulo 3). En la [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138), el caso `REFIRMADO` de `CU-10` vuelve a comprobarlo.
- **Característica ISO 25010:** adecuación funcional (corrección) y mantenibilidad. El cambio queda aislado en una clase, sin tocar los contratos.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="28" align="absmiddle" alt=""> 3. Matriz completa de trazabilidad (24 casos de uso + It. 0 / It. N)

**Resumen a 12/12/2026:** los 24 casos de uso están completos e integrados en `develop`. `CU-01` se cerró el 05/12 con la PR #108 (#106), y el 09/12 el Módulo 2 añadió RBAC, auditoría y su suite ISO 25010 a `CU-05`, `CU-06` y `CU-07` (PR #121, `D-054`). La especificación textual de cada uno (actores, precondiciones, flujo principal, flujos alternativos y postcondiciones) está en [Especificación de los 24 casos de uso](Especificacion-de-casos-de-uso). Las fechas reales, `Fin Previsto` vs `Fin Real`, versiones e imputaciones figuran en [`docs/imputaciones-horas-3B2.02.xlsx`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.xlsx) y [Planificación](Planificación).

| CU | Iteración | Caso de Uso | Módulo Maven | Responsable | Milestone | Issue | PR | Estado (`12/12/2026`) |
| :-: | :-: | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **It. 0** | It. 0 | Arquitectura Multimódulo y Cliente-Servidor | `common`, `backend`, `frontend` | `@jorgeeprado` | `v0.1.0` | [#67](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/67) | #19, #58 | ✅ Cerrada / Integrada en `develop` |
| **CU-01** | It. 9 | Consultar y autogestionar citas por paciente | `modulo-citas-agendas` | `@PabloSanchezOr` / `@pedrodlafuente` | `v0.3.0` | [#50](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/50), [#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106) | #44, #108 | ✅ Cerrada / Integrada en `develop` (05/12: `AutogestionCitasController`, 6 tests y `listarCitasPorPaciente` corregido) |
| **CU-02** | It. 14 | Emitir y consultar notificaciones (`02.1` y `02.2`) | `modulo-notificaciones-calidad` | `@marcoss66` | `v0.4.0` | [#26](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/26), [#27](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/27) | #28, #29 | ✅ Cerradas / Integradas en `develop` |
| **CU-03** | It. 16 | Consultar historial de pruebas realizadas | `modulo-realizacion-informes-dicom` | `@jorgeeprado` | `v0.4.0` | [#63](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/63) | [#81](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/81) ✅ | ✅ Cerrada / Integrada en `develop` y `main` (`v0.4.0`) |
| **CU-04** | It. 20 | Comunicar incidencias y encuestas satisfacción | `modulo-notificaciones-calidad` | `@marcoss66` | `v1.0.0` | [#64](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/64) | [#88](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/88) ✅ | ✅ Cerrada / Integrada en `develop` |
| **CU-05** | It. 19 | Consultar información de seguimiento periódico | `modulo-prescripcion-seguimiento` | `@Neesii` | `v1.0.0` | [#21](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/21) | #60 | ✅ Cerrada / Integrada en `develop` (09/12: RBAC, auditoría e ISO 25010, [#121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121), `D-054`) |
| **CU-06** | It. 5 | Prescribir prueba diagnóstica puntual | `modulo-prescripcion-seguimiento` | `@Neesii` | `v0.3.0` | [#10](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/10) | #53 | ✅ Cerrada / Integrada en `develop` (09/12: RBAC, auditoría e ISO 25010, [#121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121), `D-054`) |
| **CU-07** | It. 6 | Prescribir seguimiento periódico automatizado | `modulo-prescripcion-seguimiento` | `@Neesii` | `v0.3.0` | [#20](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/20) | [#59](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/59) ✅ | ✅ Cerrada / Integrada en `develop` (09/12: RBAC, auditoría e ISO 25010, [#121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121), `D-054`) |
| **CU-08** | It. 10 | Consultar solicitudes y agendas disponibles | `modulo-citas-agendas` | `@PabloSanchezOr` / `@pedrodlafuente` | `v0.3.0` | [#49](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/49) | #46 | ✅ Cerrada / Integrada en `develop` |
| **CU-09** | It. 15 | Crear/consultar informes clínicos y visor DICOM | `modulo-realizacion-informes-dicom` | `@jorgeeprado` | `v0.4.0` | [#62](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/62) | [#80](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/80) ✅ | ✅ Cerrada / Integrada en `develop` y `main` (`v0.4.0`) |
| **CU-10** | It. 12 | Registrar realización de prueba e incidencias | `modulo-realizacion-informes-dicom` | `@jorgeeprado` | `v0.4.0` | [#25](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/25) | #24 | ✅ Cerrada / Integrada en `develop` |
| **CU-11** | It. 22 | Consultar estadísticas de prescripción médica | `modulo-analitica-estadisticas` | `@javiglr` | `v1.0.0` | [#15](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/15) | #36 | ✅ Cerrada / Integrada en `develop` |
| **CU-12** | It. 3 | Alta, modificación y baja lógica de pacientes | `modulo-usuarios-seguridad` | `@carldm011` | `v0.2.0` | [#9](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/9) | #45 | ✅ Cerrada / Integrada en `develop` |
| **CU-13** | It. 8 | Asignar, reprogramar y cancelar citas | `modulo-citas-agendas` | `@pedrodlafuente` / `@PabloSanchezOr` | `v0.3.0` | [#42](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/42) | #43 | ✅ Cerrada / Integrada en `develop` (sin el recordatorio de `CU-02`, desviación `D-057`) |
| **CU-14** | It. 4 | Administrar agendas diarias de médicos y salas | `modulo-citas-agendas` | `@PabloSanchezOr` / `@pedrodlafuente` | `v0.2.0` | [#8](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/8) | #39 | ✅ Cerrada / Integrada en `develop` |
| **CU-15** | It. 7 | Gestionar listas de espera, prioridades y huecos | `modulo-citas-agendas` | `@pedrodlafuente` / `@PabloSanchezOr` | `v0.3.0` | [#40](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/40) | #41 | ✅ Cerrada / Integrada en `develop` |
| **CU-16** | It. 23 | Generar informes operativos ocupación/demoras | `modulo-analitica-estadisticas` | `@javiglr` | `v1.0.0` | [#14](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/14) | #37 | ✅ Cerrada / Integrada en `develop` |
| **CU-17** | It. 1 | Configurar catálogo de pruebas y parámetros | `modulo-catalogo-configuracion` | `@pedrodlafuente` / `@PabloSanchezOr` | `v0.2.0` | [#6](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/6) | #30, [#96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96) ✅ | ✅ Cerrada / Integrada en `develop` (`39` tests, JaCoCo ≥ 80%, `D-047`..`D-050`) |
| **CU-18** | It. 2 | Gestionar roles y permisos de usuarios (RBAC) | `modulo-usuarios-seguridad` | `@carldm011` | `v0.2.0` | [#7](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/7) | #54 | ✅ Cerrada / Integrada en `develop` |
| **CU-19** | It. 13 | Auditar actividades y accesos a datos clínicos | `modulo-usuarios-seguridad` | `@carldm011` | `v0.4.0` | [#56](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/56) | #55 | ✅ Cerrada / Integrada en `develop` |
| **CU-20** | It. 21 | Gestionar integración externa (SSO/HCE/PACS) | `modulo-usuarios-seguridad` | `@carldm011` | `v1.0.0` | [#65](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/65) | [#74](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/74) ✅ | ✅ Cerrada / Integrada en `develop` (JaCoCo ≥ 80%) |
| **CU-21** | It. 24 | Generar estadísticas globales y cuadro de mando | `modulo-analitica-estadisticas` | `@javiglr` | `v1.0.0` | [#66](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/66) | [#87](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/87), [#94](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/94) ✅ | ✅ Cerrada / Integrada en `develop` (JaCoCo 97,13% + `.puml`) |
| **CU-22** | It. 11 | Firmar consentimiento y checklist seguridad | `modulo-realizacion-informes-dicom` | `@jorgeeprado` | `v0.4.0` | [#11](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/11) | #23 | ✅ Cerrada / Integrada en `develop` |
| **CU-23** | It. 17 | Reasignación inteligente de huecos (<48h) | `modulo-citas-agendas` | `@PabloSanchezOr` / `@pedrodlafuente` | `v1.0.0` | [#48](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/48) | #47 | ✅ Cerrada / Integrada en `develop` |
| **CU-24** | It. 18 | Emitir alerta por hallazgo radiológico crítico | `modulo-notificaciones-calidad` | `@marcoss66` | `v1.0.0` | [#13](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/13) | #61 | ✅ Cerrada / Integrada en `develop` (conectada desde `CU-09`) |
| **It. N.1** | It. N.1 | Integración E2E Cliente-Servidor y Portal Web | `frontend`, `integracion-e2e` | `@jorgeeprado` | `v1.0.0` | [#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68) | [#84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84) ✅ | ✅ Cerrada: integrada en `develop` el 04/12 y publicada en `main` con la release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) (12/12) |
| **It. N** | It. N | Testing/JaCoCo global, CI, VP, Manual, Releases | Transversal | Todo el equipo (`@jorgeeprado`) | `v1.0.0` | [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69)–[#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72) | [#75](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/75), [#92](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/92), [#93](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/93), [#95](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/95), [#97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97), [#105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105), [#126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126), [#132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132), [#133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133) | ✅ Cerradas (#69–#72): CI y JaCoCo ≥ 80 % en todos los módulos (`D-044`–`D-046`), `SESCAM.vpp` con 115 diagramas y la especificación de los 24 CU (PR #126), manual de usuario (PR #105), horas y autoevaluación (PR #132) y release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) en `main` (PR #133, 12/12) |
| **Ent. 2** | Ext. | Parte Testing (3 repositorios Maven + JUnit + JaCoCo ≥80% + PDFs) | `Testing-P1..P3` | 3 equipos (P1, P2, Eq. 3) | `v1.0.0` | [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) | [#124](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/124), [#125](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/125), [#126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126), [#127](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/127) | ✅ Cerrada (12/12): los tres repos con `main` completo (código, tests, enunciado y PDF) y la memoria única en PDF en `docs/entregas/entrega-2/`, lista para subir a Moodle el 15/12 |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/uml.svg" width="28" align="absmiddle" alt=""> 4. Análisis y modelado en Visual Paradigm (`docs/diagramas/`)

**Estado a 12/12/2026.** `SESCAM.vpp` (Teamwork) tiene **115 diagramas**: el maestro de casos de uso, 24 de casos de uso por CU, 24 de clases de análisis (BCE), 24 de clases de diseño MVC, 24 de secuencia, 11 de diseño y 7 máquinas de estados. Cada CU tiene sus 4 diagramas y la pestaña *Project Management* completa (fase, iteración, autor, disciplina, estado y prioridad). Desde el 11/12, la descripción, las precondiciones y las postcondiciones de cada caso de uso llevan su especificación (`D-056`), y la copia del proyecto está versionada en `develop` en `docs/diagramas/SESCAM.vpp` ([PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126)). Cada carpeta guarda el `.puml` y el `.png` de cada diagrama y un `README` con la tabla CU / iteración / diagramas; el índice completo está en [`docs/diagramas/README.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/README.md).

| Bloque | Carpeta | CU | Diagramas | PR | Estado |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Maestro y diseño** | [`00-casos-uso/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/00-casos-uso), [`01-diseno/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/01-diseno) | Los 24 | 1 + 11 | [#95](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/95) | ✅ En `develop` |
| **Máquinas de estados** | [`02-estados/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/02-estados) | — | 7 | [#97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97) | ✅ En `develop` |
| **Módulo 1** · Citas y agendas | [`modulo-citas-agendas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-citas-agendas) | `CU-01`, `CU-08`, `CU-13`, `CU-14`, `CU-15`, `CU-23` | 24 | [#118](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/118) | ✅ [#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98) · PNG de VP en [#122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122) |
| **Módulo 2** · Prescripción y seguimiento | [`modulo-prescripcion-seguimiento/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-prescripcion-seguimiento) | `CU-05`, `CU-06`, `CU-07` | 12 | [#121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121), [#123](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/123) | ✅ [#99](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/99) |
| **Módulo 3** · Informes y visor DICOM | [`modulo-realizacion-informes-dicom/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-realizacion-informes-dicom) | `CU-03`, `CU-09`, `CU-10`, `CU-22` | 16 | [#97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97) | ✅ En `develop` |
| **Módulo 4** · Notificaciones y calidad | [`modulo-notificaciones-calidad/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-notificaciones-calidad) | `CU-02`, `CU-04`, `CU-24` | 12 | [#88](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/88), [#109](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/109) | ✅ [#100](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/100) · PNG de VP en [#122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122) |
| **Módulo 5** · Usuarios y seguridad | [`modulo-usuarios-seguridad/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-usuarios-seguridad) | `CU-12`, `CU-18`, `CU-19`, `CU-20` | 16 | [#115](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/115) | ✅ [#101](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/101) · PNG de VP en [#122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122) |
| **Módulo 6** · Catálogo y configuración | [`modulo-catalogo-configuracion/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-catalogo-configuracion) | `CU-17` | 4 | [#117](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/117) | ✅ [#102](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/102) · PNG de VP en [#122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122) |
| **Módulo 7** · Analítica y estadísticas | [`modulo-analitica-estadisticas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-analitica-estadisticas) | `CU-11`, `CU-16`, `CU-21` | 12 | [#87](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/87), [#119](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/119) | ✅ [#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103) · índice y PNG de VP en [#120](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/120) y [#122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122) |
| **Especificación de los 24 CU** | [Especificación de los 24 casos de uso](Especificacion-de-casos-de-uso) y [`SESCAM.vpp`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/SESCAM.vpp) | Los 24 | — | [#126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126) | ✅ [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104): en la wiki y en las descripciones de VP (11/12, `D-056`) |

Galería de los diagramas exportados: [Entregas y Evidencias](Entregas-y-Evidencias). Casos de prueba y cobertura: [Informes de pruebas](Informes-de-pruebas).

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 5. Trazabilidad detallada del Módulo 4 (`modulo-notificaciones-calidad`)

Responsable: Marcos Díaz-Pavón Romero. Documento fuente: [`docs/trazabilidad-modulo4.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/trazabilidad-modulo4.md). El PR [#91](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/91) (`D-043`) está integrado en `develop` desde el 03/12/2026.

| Caso de uso | Requisito | Issue | PR | Decisiones | Operaciones | Pruebas |
|---|---|---|---|---|---|---|
| CU-02.1 Emitir notificaciones | RF-02.1 | #26 | #28 | D-009, D-043 | `enviarRecordatorioCita`, `notificarInformeDisponible` | `NotificacionesCalidadServiceTest`, `ModuloNotificacionesTest`, `NotificacionesAlertasCalidadIso25010Test` |
| CU-02.2 Consultar notificaciones | RF-02.2 | #27 | #29 | D-010, D-043 | `GET /api/notificaciones`, `PUT /api/notificaciones/{id}/leida` | `NotificacionesCalidadConsultaTest`, `NotificacionRestControllerTest`, `NotificacionRepositoryJpaTest`, `NotificacionRepositoryJpaIntegrationTest`, `NotificacionRepositoryInMemoryTest` |
| CU-04 Incidencias y encuestas | RF-04 | #64 | #88 | D-042, D-043 | `POST` y `GET /api/notificaciones/incidencias` | `GestionIncidenciasServiceTest`, `IncidenciaRestControllerTest`, `IncidenciasIntegracionTest`, `ModuloNotificacionesCalidadIso25010Test` |
| CU-24 Alerta por hallazgo crítico | RF-24 | #13 | #61 | D-033, D-043 | `POST /api/notificaciones/alertas-hallazgo-critico` | `NotificacionesCalidadServiceTest`, `NotificacionRestControllerTest`, `NotificacionesAlertasCalidadIso25010Test` |

### Verificación

`mvn clean verify` (JDK 21): 138 pruebas del módulo sin fallos; cobertura JaCoCo del 97,7 % en instrucciones y 89,3 % en ramas.

### Lo que quedaba pendiente el 11/12 y cómo se cerró (12/12)

| Elemento | Casos de uso | Situación |
|---|---|---|
| Diagramas UML | CU-02, CU-24 | ✅ Hechos en la PR [#109](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/109), junto con el diagrama que faltaba de CU-04 y su actualización a `D-043`; están en `SESCAM.vpp` y sus PNG de Visual Paradigm entraron con la PR [#122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122) |
| Especificación en Visual Paradigm | CU-02.1, CU-02.2, CU-04 | ✅ *Project Management* y especificación (descripción, precondiciones y postcondiciones) en `SESCAM.vpp` el 11/12 ([#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104), `D-056`) |
| RBAC en consulta, marcado y alerta | CU-02.2, CU-24 | ✅ Hecho en la PR [#136](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/136) (12/12, `@marcoss66`): cada usuario solo consulta su buzón (403), solo el destinatario marca su notificación (404 si es ajena) y emitir una alerta exige `EMITIR_ALERTA_CRITICA` (503 si no se puede comprobar). Está en `develop`, posterior a la release `v1.0.0` |
| Recordatorio de cita al asignarla | CU-02, CU-13 | ✅ Cerrado como brecha conocida y documentada (`D-057`): `CU-13` no llama a `enviarRecordatorioCita` y se entrega así; la autoevaluación del grupo lo cuenta entre lo que resta respecto al 10 |

---

[⬅️ Volver al Índice Principal (Home)](Home)
