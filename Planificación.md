# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/calendario.svg" width="34" align="absmiddle" alt=""> Planificación y ejecución del proyecto (PUD)

> **Documento fuente:** [`PLAN.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md) · **Grupo:** `3B2.02`  
> **Directriz Metodológica:** `1 Requisito Funcional = 1 Caso de Uso = 1 Iteración`  
> **Entrega Bloque 1:** 13 de Noviembre de 2026 · **Entrega Bloque 2 (Final):** 15 de Diciembre de 2026

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 1. Parámetros Económicos y Comparativa IA vs. Desarrollo Tradicional

- **Jornada laboral humana:** 40 horas/semana por consultor junior (`25 €/hora`).
- **Coste fijo Iteración 0 (Inicio):** 1.000,00 €.
- **Coste fijo Iteración N (Transición / Cierre):** 2.000,00 €.
- **Coste de Licencias IA:** 0,00 € adicionales (entornos empleados con licencias académicas y planes personales de los miembros: Claude Sonnet/Opus, Claude Code, Gemini/Gemini CLI, Codex GPT y GitHub Copilot).
- **Reducción de esfuerzo estimada con IA:** ~60%–70% en generación repetitiva (esqueletos MVC, DTOs, repositorios en memoria y plantillas de test), manteniendo el 30%–40% de esfuerzo humano en diseño de contratos, auditoría *man-in-the-loop*, reglas de negocio, pruebas Mockito y revisión de PRs.

### Presupuesto Global por Fases PUD

| Fase PUD | Iteraciones | Horas (con IA) | Horas (sin IA) | Coste Económico (RR. HH.) |
| :--- | :--- | :---: | :---: | :---: |
| **Fase 1: Inicio** | Iteración 0 | 40 h | 80 h | 1.000,00 € (Fijo) |
| **Fase 2: Elaboración** | Iteraciones 1 a 6 (Oleada 1) | 120 h | 280 h | 3.000,00 € |
| **Fase 3: Construcción** | Iteraciones 7 a 20 (Oleadas 2 y 3) | 280 h | 700 h | 7.000,00 € |
| **Fase 3: Construcción** | Iteraciones 21 a 24 (Oleada 4) | 80 h | 200 h | 2.000,00 € |
| **Fase 4: Transición** | Iteración N (Integración y Cierre) | 80 h | 160 h | 2.000,00 € (Fijo) |
| **TOTALES** | **26 Iteraciones** | **600 h** | **1.420 h** | **15.000,00 €** |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="28" align="absmiddle" alt=""> 2. Calendario de Liberaciones (Releases SemVer y Milestones GitHub)

| Milestone / Release | Fecha Objetivo | Alcance Funcional | Estado a 12/12/2026 |
| :--- | :---: | :--- | :--- |
| **[v0.1.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) · Hito 0 (Inicio)** | 28/10/2026 *(plan.)* | Esqueleto multimódulo Maven, contratos compartidos, DTOs y guardarraíles SDD (`It. 0`). | ✅ **Cerrado (`1/1`)** — No publicada como release en GitHub (`D-045`); consolidada en `v0.4.0`. |
| **[v0.2.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/2) · Hito 1 (Oleada 1)** | 04/11/2026 *(plan.)* | `CU-17` (Catálogo), `CU-18` (RBAC), `CU-12` (Pacientes) y `CU-14` (Agendas diarias). | ✅ **Hito cerrado (`4/4`)** el 05/12 — No publicada como release (`D-045`); `CU-17` (`#6`) integrada en `develop` vía [PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96) el 03/12. |
| **[v0.3.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/3) · Hito 2 (Oleada 2 - Bloque 1)** | 13/11/2026 *(plan.)* | `CU-06`, `CU-07` (Prescripción), `CU-15` (Listas espera), `CU-13` (Citación), `CU-01` y `CU-08`. | ✅ **Hito cerrado (`8/8`)** el 05/12 — No publicada como release (`D-045`); consolidada en `v0.4.0`. El cierre funcional de `CU-01` sigue en [#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106). |
| **[v0.4.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/4) · Hito 3 (Oleada 3)** | 27/11/2026 *(30/11)* | `CU-22`, `CU-10` (Realización), `CU-19` (Auditoría), `CU-02` (Notificaciones), `CU-09` (Informes/DICOM) y `CU-03` (Historial). | ✅ **Primera Release real liberada en `main`** — **[Release `v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0)** (PR #80, #81, #82). |
| **[v1.0.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/5) · Hito Final (Oleada 4 + It. N + Ent. 2)** | 15/12/2026 | `CU-23`, `CU-24`, `CU-05`, `CU-04`, `CU-20`, `CU-11`, `CU-16`, `CU-21` + Iteración N (#68–#72) + Entrega 2 (#76–#79). | ✅ **`26 / 26` issues cerradas, hito cerrado el 12/12** (`69` elementos cerrados en el hito entre issues y PRs): **`#71` ya cerrada** al fusionarse la [PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132) (`@marcoss66`, `7ff00af`: `7/7` integrantes, **`240,5 h`**, consenso **`9 / 10`**, capturas HIS/RIS `12/12` y `650` tests en verde). Release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) publicada en `main` el 12/12 ([PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133), `12` `pom.xml` en `1.0.0`, `D-061`, consolidando `0.5.0-SNAPSHOT` según `D-045`) y `main` como rama por defecto (`D-062`). Retrofusión a `develop` hecha ([PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134)) y `#72` y `#76`–`#79` cerradas el 12/12; solo falta subir el PDF a Moodle antes del 15/12 ([#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)). Ver [Entregables clave](Entregables-Clave-Excel-VPP-PDFs) y [Tablero Kanban](Tablero-Kanban-y-Roadmap). |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="28" align="absmiddle" alt=""> 3. Desglose de Iteraciones y Horarios (`Inicio previsto` · `Inicio real` · `Fin Previsto` · `Fin Real` · `Horas reales`)

Todas las fechas proceden de [`PLAN.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md) y la hoja [`docs/imputaciones-horas-3B2.02.xlsx`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.xlsx) (accesible también desde [Entregables clave](Entregables-Clave-Excel-VPP-PDFs)).

> **Cómo leer las tablas (revisión de la profesora del 14/12, [`D-063`](Decisiones) y [`D-064`](Decisiones), [Acta nº 18](Acta-nº18)):**
> - **Inicio previsto** y **Fin Previsto** son los de la planificación original y no se han tocado.
> - **Inicio real** es la fecha del primer commit de la primera PR del caso de uso (sacada del historial de GitHub). **Fin Real** es la fecha en que quedó integrado en `develop`.
> - **Trabajo en paralelo (`D-064`):** las iteraciones se planificaron en serie, pero cada módulo tenía su responsable y solo dependía de `modulo-common-interfaces` (`RNF-09`), así que los 7 módulos avanzaron a la vez. Por eso casi todas tienen el mismo inicio previsto (28/10, reparto del trabajo) y algunas acaban antes que otras que iban antes en el plan: la It. 11 (`CU-22`, Módulo 3) terminó el 04/11 y la It. 1 (`CU-17`, Módulo 6) el 03/12, porque `CU-17` se tuvo que rehacer para alinearla con el contrato común (`PR #96`).
> - **Horas reales** salen de lo que cada integrante imputó en [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71) y suman las **240,5 h** del equipo. Las que llevan «≈» las imputó su responsable en bloque para todo su módulo y aquí se reparten a partes iguales entre sus casos de uso. La It. N.3 junta los diagramas de los 7 integrantes y la N.4 la Parte Testing, la wiki, las actas y las reuniones.
> - **Versión del módulo (`D-063`):** cada módulo tiene su propia versión en su `pom.xml`, que sube un `0.1.0` cada vez que se integra un caso de uso suyo (en el orden real de integración). En la release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) se publicaron todos como `1.0.0`. En `develop` siguen con `-SNAPSHOT`: `modulo-notificaciones-calidad` en `1.1.0-SNAPSHOT` (control de permisos de la [PR #136](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/136)) y el resto en `1.0.1-SNAPSHOT`. Hasta `v1.0.0` todos los `pom` heredaban la versión del padre (`0.1.0-SNAPSHOT` → `0.5.0-SNAPSHOT` → `1.0.0`): la columna muestra la versión que corresponde a cada módulo con este criterio.

### Fase Inicio (Hito 0 · `v0.1.0`)
| Iteración | Caso de Uso / Alcance | Issue | Módulo | Responsable | Inicio previsto | Inicio real | Fin Previsto | Fin Real | Horas reales | Versión del módulo (pom) |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **It. 0** | Planificación PUD, arquitectura multimódulo, contratos comunes y separación Cliente-Servidor (`D-032`) | `#67` | Transversal / `common` + `frontend` + padre | Jorge Prado (Coord.) + Equipo | `05/10/2026` | `05/10/2026` | `02/11/2026` | `29/11/2026` | 14 h | `common` 0.1.0 |

### Oleada 1 — Configuración, Usuarios y Catálogo (`v0.2.0`)
| Iteración | Caso de Uso | Issue | Módulo | Responsable | Inicio previsto | Inicio real | Fin Previsto | Fin Real | Horas reales | Versión del módulo (pom) |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **It. 1** | **CU-17:** Configurar catálogo de pruebas y salas | `#6` | `modulo-catalogo-configuracion` | Pedro / Pablo | `28/10/2026` | `08/11/2026` | `16/11/2026` | `03/12/2026` | ≈4,5 h | `catalogo` 0.1.0 |
| **It. 2** | **CU-12:** Alta, modificación y baja lógica de pacientes | `#9` | `modulo-usuarios-seguridad` | Carlos | `28/10/2026` | `09/11/2026` | `16/11/2026` | `10/11/2026` | ≈3,4 h | `usuarios` 0.1.0 |
| **It. 3** | **CU-18:** Gestionar roles y permisos RBAC | `#7` | `modulo-usuarios-seguridad` | Carlos | `28/10/2026` | `18/11/2026` | `18/11/2026` | `18/11/2026` | ≈3,4 h | `usuarios` 0.2.0 |
| **It. 4** | **CU-14:** Agendas diarias de médicos y salas | `#8` | `modulo-citas-agendas` | Pedro / Pablo | `28/10/2026` | `10/11/2026` | `18/11/2026` | `29/11/2026` | ≈2,25 h | `citas` 0.5.0 |

### Oleada 2 — Flujo Core de Prescripción y Citación (`v0.3.0`)
| Iteración | Caso de Uso | Issue | Módulo | Responsable | Inicio previsto | Inicio real | Fin Previsto | Fin Real | Horas reales | Versión del módulo (pom) |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **It. 5** | **CU-06:** Prescribir prueba diagnóstica puntual | `#10` | `modulo-prescripcion-seguimiento` | Inés | `28/10/2026` | `17/11/2026` | `25/11/2026` | `25/11/2026` *(D-054 `09/12`)* | ≈3 h | `prescripcion` 0.1.0 |
| **It. 6** | **CU-07:** Prescribir seguimiento periódico | `#20` | `modulo-prescripcion-seguimiento` | Inés | `04/11/2026` | `25/11/2026` | `25/11/2026` | `30/11/2026` *(D-054 `09/12`)* | ≈3 h | `prescripcion` 0.3.0 |
| **It. 7** | **CU-15:** Listas de espera, prioridades y huecos | `#40` | `modulo-citas-agendas` | Pedro / Pablo | `10/11/2026` | `10/11/2026` | `25/11/2026` | `29/11/2026` | ≈2,25 h | `citas` 0.6.0 |
| **It. 8** | **CU-13:** Asignar, reprogramar y cancelar citas | `#42` | `modulo-citas-agendas` | Pedro / Pablo | `10/11/2026` | `10/11/2026` | `25/11/2026` | `23/11/2026` | ≈2,25 h | `citas` 0.1.0 |
| **It. 9** | **CU-08:** Consultar solicitudes y agendas disponibles | `#49` | `modulo-citas-agendas` | Pedro / Pablo | `12/11/2026` | `11/11/2026` | `25/11/2026` | `23/11/2026` | ≈2,25 h | `citas` 0.2.0 |
| **It. 10** | **CU-01:** Consultar y autogestionar citas (+ `#106`) | `#50` / `#106` | `modulo-citas-agendas` | Pedro / Pablo | `12/11/2026` | `10/11/2026` | `25/11/2026` | `23/11/2026` *(fix `05/12`)* | ≈2,25 h | `citas` 0.3.0 |

### Oleada 3 — Realización Clínica, DICOM, Auditoría e Informes (`v0.4.0` en `main`)
| Iteración | Caso de Uso | Issue | Módulo | Responsable | Inicio previsto | Inicio real | Fin Previsto | Fin Real | Horas reales | Versión del módulo (pom) |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **It. 11** | **CU-22:** Consentimiento informado y checklist `RN-04` | `#11` | `modulo-realizacion-informes-dicom` | Jorge | `28/10/2026` | `28/10/2026` | `02/12/2026` | `04/11/2026` | 4 h | `informes` 0.1.0 |
| **It. 12** | **CU-10:** Registro de realización de prueba | `#25` | `modulo-realizacion-informes-dicom` | Jorge | `04/11/2026` | `04/11/2026` | `02/12/2026` | `29/11/2026` | 6 h | `informes` 0.2.0 |
| **It. 13** | **CU-09:** Informes radiológicos y visor DICOM (+ `#110`) | `#62` / `#110` | `modulo-realizacion-informes-dicom` | Jorge | `29/11/2026` | `30/11/2026` | `02/12/2026` | `30/11/2026` *(fix `05/12`)* | 9 h | `informes` 0.3.0 |
| **It. 14** | **CU-03:** Historial longitudinal de pruebas realizadas | `#63` | `modulo-realizacion-informes-dicom` | Jorge | `29/11/2026` | `30/11/2026` | `02/12/2026` | `30/11/2026` | 4 h | `informes` 0.4.0 |
| **It. 15** | **CU-02 (`02.1`/`02.2`):** Notificaciones y recordatorios | `#26` / `#27` | `modulo-notificaciones-calidad` | Marcos | `04/11/2026` | `07/11/2026` | `02/12/2026` | `07/11/2026` | 7 h | `notificaciones` 0.1.0 |
| **It. 16** | **CU-19:** Auditoría clínico-legal inmutable `RN-07` | `#56` | `modulo-usuarios-seguridad` | Carlos | `19/11/2026` | `18/11/2026` | `02/12/2026` | `19/11/2026` | ≈3,4 h | `usuarios` 0.3.0 |

### Oleada 4 — Valor Añadido, Analítica e Interoperabilidad Externa (`v1.0.0`)
| Iteración | Caso de Uso | Issue | Módulo | Responsable | Inicio previsto | Inicio real | Fin Previsto | Fin Real | Horas reales | Versión del módulo (pom) |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **It. 17** | **CU-23:** Reasignación inteligente de huecos `<48h` | `#48` | `modulo-citas-agendas` | Pedro / Pablo | `12/11/2026` | `12/11/2026` | `04/12/2026` | `23/11/2026` | ≈2,25 h | `citas` 0.4.0 |
| **It. 18** | **CU-05:** Seguimiento periódico (consulta + RBAC `#99`) | `#21` | `modulo-prescripcion-seguimiento` | Inés | `04/11/2026` | `25/11/2026` | `04/12/2026` | `29/11/2026` *(D-054 `09/12`)* | ≈8 h | `prescripcion` 0.2.0 |
| **It. 19** | **CU-04:** Incidencias y encuestas de satisfacción | `#64` | `modulo-notificaciones-calidad` | Marcos | `29/11/2026` | `01/12/2026` | `04/12/2026` | `03/12/2026` | 2 h | `notificaciones` 0.3.0 |
| **It. 20** | **CU-24:** Alerta clínica por hallazgo crítico `RN-06` | `#13` | `modulo-notificaciones-calidad` | Marcos | `28/10/2026` | `27/11/2026` | `04/12/2026` | `29/11/2026` | 3 h | `notificaciones` 0.2.0 |
| **It. 21** | **CU-20:** Integración externa (SSO/HCE/PACS/Admisión) | `#65` | `modulo-usuarios-seguridad` | Carlos | `29/11/2026` | `29/11/2026` | `04/12/2026` | `03/12/2026` | ≈3,3 h | `usuarios` 0.4.0 |
| **It. 22** | **CU-11:** Estadísticas clínicas de prescripción | `#15` | `modulo-analitica-estadisticas` | Javier | `28/10/2026` | `08/11/2026` | `04/12/2026` | `23/11/2026` | 7 h | `analitica` 0.1.0 |
| **It. 23** | **CU-16:** Informes de ocupación de agendas y demoras | `#14` | `modulo-analitica-estadisticas` | Javier | `28/10/2026` | `09/11/2026` | `04/12/2026` | `29/11/2026` | 8 h | `analitica` 0.2.0 |
| **It. 24** | **CU-21:** Estadísticas globales y cuadros de mando | `#66` | `modulo-analitica-estadisticas` | Javier | `29/11/2026` | `01/12/2026` | `04/12/2026` | `03/12/2026` | 7 h | `analitica` 0.3.0 |

### Fase de Transición — Iteración N (`v1.0.0`)
| Subiteración | Alcance | Issue | Responsable | Inicio previsto | Inicio real | Fin Previsto | Fin Real | Horas reales | Versión del módulo (pom) | Estado a `14/12/2026` |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **It. N.1** | Integración E2E Cliente-Servidor y Portal Web HTTP | `#68` | Jorge Prado | `29/11/2026` | `30/11/2026` | `08/12/2026` | `05/12/2026` | 10 h | `frontend` y `integracion-e2e` 0.1.0 | ✅ `PR #84` (`D-051`) + estación HIS/RIS `PR #130` (`D-060`) |
| **It. N.2** | Testing T4/T5, JaCoCo ≥ 80 % (`650` tests) y CI GitHub Actions | `#69` | Jorge (+ Javier CI `PR #92`) | `29/11/2026` | `03/12/2026` | `08/12/2026` | `05/12/2026` | 11 h | sin cambio de versión | ✅ CI verde en `develop` (`7ff00af`) / `release/v1.0.0` y `8/8` checks JaCoCo |
| **It. N.3** | Modelado UML (`SESCAM.vpp` `115` diagramas, `.puml`, `.png`, `24` CU) | `#70`, `#98`–`#104` | Jorge + Todo el equipo | `29/11/2026` | `03/12/2026` | `11/12/2026` | `11/12/2026` | 36 h | sin cambio de versión | ✅ `PR #120`, `#122`, `#123` y `#126` (`D-055`, `D-056`) |
| **It. N.4** | Manual de usuario (`12/12`), Autoevaluación Wiki, Excel `#71` y Entrega 2 | `#71`, `#76`–`#79` | Todo el equipo (Coord. Jorge) | `29/11/2026` | `04/12/2026` | `12/12/2026` | `12/12/2026` *(cierre `#71`)* | 67 h | sin cambio de versión | ✅ **`#71` CERRADA** ([PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132), aprobada por `@marcoss66`, `7ff00af`): `7/7` completos (`240,5 h`, nota grupo `9/10`), Excel `.xlsx`/`.csv`, manual `12/12` y capturas HIS/RIS; resta subida Moodle `15/12` |
| **It. N.5** | Liberación SemVer `1.0.0`, rama `release/v1.0.0` → `main` y entrega final | `#72` | Jorge Prado (Coord.) | `29/11/2026` | `12/12/2026` | `13/12/2026` *(ent. `15/12`)* | `12/12/2026` *(release publicada)* | incl. en N.4 | todos a `1.0.0` (release `v1.0.0`) | ✅ Release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) en `main` ([PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133) fusionada, tag sobre `32bbb38`, `D-061`) y `main` como rama por defecto (`D-062`); retrofusión a `develop` ([PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134), sin borrar ramas, `D-058`) y `#72` cerrada |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 4. Control de fechas (`Fin Previsto` vs `Fin Real`), versión del módulo e imputación de horas (`#71`)

- **Hoja exportable oficial (`Excel` + `CSV`):** [`docs/imputaciones-horas-3B2.02.xlsx`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.xlsx) y [`docs/imputaciones-horas-3B2.02.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.csv) (también enlazados en [Entregables clave](Entregables-Clave-Excel-VPP-PDFs)) — recogen las **30 filas** (`It. 0` a `It. N.5`) con `Inicio Previsto`, `Inicio Real` (`D-064`), `Fin Previsto`, `Fin Real`, `Versión del Módulo (pom)` (`D-063`: evolución incremental en código y `-SNAPSHOT` en `develop` tras `v1.0.0`), estimación con/sin IA y horas reales, además del **resumen consolidado de los `7 / 7` integrantes (`240,5 h` totales exactas · nota grupal `9 / 10`)** y la fila total de equipo (`#71` cerrada en `PR #132`, redondeo `D-064` actualizado en `PR #137`).
- **Control rápido por oleada (`Fin Previsto` vs `Fin Real`):**
  - **It. 0 (`#67`):** Previsto `02/11/2026` → Real `29/11/2026` (consolidación Cliente-Servidor `PR #58`, `D-032`) · `common` 0.1.0 (`D-063`) · Est. `80 h / 40 h` → `40 h` fase (`14 h` efectivas Jorge).
  - **Oleada 1 (`#6`–`#9`, It. 1–4):** Previsto `16/11–18/11` → Real `10/11–03/12` (`CU-17` alineada el 03/12 en `PR #96`) · Módulos: `usuarios` 0.1.0–0.2.0, `citas` 0.5.0 y `catalogo` 0.1.0 (`D-063`).
  - **Oleada 2 (`#10`, `#20`, `#40`–`#50`, It. 5–10):** Previsto `25/11` → Real `23/11–30/11` (cierre `CU-01` `#106` el `05/12`) · Módulos: `prescripcion` 0.1.0–0.3.0 y `citas` 0.1.0–0.6.0 (`D-063`).
  - **Oleada 3 (`#11`, `#25`, `#26/#27`, `#56`, `#62`, `#63`, It. 11–16):** Previsto `02/12` → Real `04/11–30/11` (liberada en `main` como **`v0.4.0`**).
  - **Oleada 4 (`#13`–`#15`, `#21`, `#48`, `#64`–`#66`, It. 17–24):** Previsto `04/12` → Real `23/11–03/12` (RBAC M2 el `09/12`) · Módulos: `analitica` 0.1.0–0.3.0, `notificaciones` 0.2.0–0.3.0, `usuarios` 0.4.0, `prescripcion` 0.2.0 y `citas` 0.4.0 (`D-063`).
  - **Iteración N (`#68`–`#72`, It. N.1–N.5):** Previsto `08/12–13/12` (entrega `15/12`) · `#68`–`#71` ✅ cerradas (`05/12–12/12`) · Release **[`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0)** publicada en `main` el 12/12 ([PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133)); retrofusión a `develop` en [PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134) (`#72`).

| Integrante | Módulos / Rol | Horas reales imputadas (`#71` e issues) | Nota individual (Wiki) |
| :--- | :--- | :---: | :---: |
| **Jorge Prado Novillo** (`@jorgeeprado`) | Coord. SCMP · Mód. 3 · E2E/CI/VP/E2 | **85 h** (`23 h` Mód. 3 + `32 h` Arq./E2E/CI + `19 h` VP/Wiki/SCMP + `11 h` Testing E2) | **10 / 10** *(conforme `9 / 10` grupal)* |
| **Javier Gómez-Lobo Ramírez** (`@javiglr`) | Módulo 7 y CI | **36 h** (`22 h` Mód. 7, `5 h` diagramas, `3 h` CI/JaCoCo, `5 h` Testing E3, `1 h` revisiones/reuniones) | **9 / 10** *(propone `9,25 / 10` grupal)* |
| **Carlos de la Dueña Marques** (`@carldm011`) | Módulo 5 | **30,5 h** (`13,5 h` Mód. 5, `6 h` VP `#101`, `11 h` Testing P1/P2/P3) | **7 / 10** *(apoya `9 / 10` grupal)* |
| **Inés Ballesteros Ontalba** (`@Neesii`) | Módulo 2 | **25 h** (`9 h` Mód. 2, `5 h` RBAC/ISO 25010, `6 h` diagramas VP, `3 h` Testing E3, `2 h` reuniones/PRs) | **8 / 10** *(apoya `9 / 10` grupal)* |
| **Marcos Díaz-Pavón Romero** (`@marcoss66`) | Módulo 4 | **23 h** (`11 h` Mód. 4, `1 h` PR `#91`, `3 h` diagramas, `6 h` Testing E3, `2 h` reuniones/PR) | **9 / 10** *(conforme `8,75` / acepta `9`)* |
| **Pedro de la Fuente Pintado** (`@pedrodlafuente`) | Módulos 1 y 6 | **21 h** (`7 h` CU, `4 h` código M1/P2, `3 h` diagramas, `5 h` testing, `2 h` reuniones) | **7 / 10** *(conforme `8,75 / 10` grupal)* |
| **Pablo Sánchez Orozco** (`@PabloSanchezOr`) | Módulos 1 y 6 | **20 h** (`6 h` CU, `5 h` código M1/M6/P2, `3 h` diagramas, `4 h` Testing, `2 h` reuniones/PR) | **7 / 10** *(apoya `9 / 10` grupal)* |
| **TOTAL EQUIPO (`7 / 7`)** | **Todos los módulos + E2E + Testing E2** | **`240,5 h` reales consolidadas** | **Nota grupal consensuada: `9 / 10`** |

---

[⬅️ Volver al Índice Principal (Home)](Home)
