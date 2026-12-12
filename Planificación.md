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
| **[v1.0.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/5) · Hito Final (Oleada 4 + It. N + Ent. 2)** | 15/12/2026 | `CU-23`, `CU-24`, `CU-05`, `CU-04`, `CU-20`, `CU-11`, `CU-16`, `CU-21` + Iteración N (#68–#72) + Entrega 2 (#76–#79). | 🟡 **`25/31` cerradas**: Oleada 4, integración E2E y testing (#68, #69), diagramas y especificación en Visual Paradigm (#70, #98–#104, [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126)) y `CU-01` (#106). Fusionadas [PR #128](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/128) (`AGENTS.md`, Excel/CSV de imputaciones, `develop` por defecto `D-058`, memoria Testing `52` págs.), [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129) (`D-059`, M3) y [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130) (`D-060`, estación web HIS/RIS y manual), quedando `develop` (`1b205d8`) con **650 tests en verde**. En [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71) ya figuran Jorge (`85 h`, `10/10`), Pedro (`21 h`, `7/10`), Javier (`36 h`, `9/10`) e Inés (`25 h`, `8/10`); faltan nota de Pablo (`8 h`), cierre de Carlos y Marcos, release `v1.0.0` ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)) y entrega Moodle ([#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)). Ver [Tablero Kanban y Roadmap](Tablero-Kanban-y-Roadmap). |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="28" align="absmiddle" alt=""> 3. Desglose de Iteraciones por Oleadas

### Oleada 1 — Configuración, Usuarios y Catálogo (v0.2.0)
- **It. 1 (`CU-17`):** Configurar catálogo de pruebas y salas (`modulo-catalogo-configuracion`, Pedro / Pablo)
- **It. 2 (`CU-18`):** Gestionar roles y permisos RBAC (`modulo-usuarios-seguridad`, Carlos)
- **It. 3 (`CU-12`):** Gestionar alta, modificación y baja lógica de pacientes (`modulo-usuarios-seguridad`, Carlos)
- **It. 4 (`CU-14`):** Gestionar agendas diarias de médicos y salas (`modulo-citas-agendas`, Pedro / Pablo)

### Oleada 2 — Flujo Core de Prescripción y Citación (v0.3.0)
- **It. 5 (`CU-06`):** Prescribir prueba diagnóstica puntual (`modulo-prescripcion-seguimiento`, Inés)
- **It. 6 (`CU-07`):** Prescribir seguimiento periódico automatizado (`modulo-prescripcion-seguimiento`, Inés)
- **It. 7 (`CU-15`):** Gestionar listas de espera, prioridades y huecos (`modulo-citas-agendas`, Pedro / Pablo)
- **It. 8 (`CU-13`):** Asignar, reprogramar y cancelar citas definitivamente (`modulo-citas-agendas`, Pedro / Pablo)
- **It. 9 (`CU-01`):** Consultar y autogestionar citas por paciente (`modulo-citas-agendas`, Pedro / Pablo)
- **It. 10 (`CU-08`):** Consultar estado de solicitudes y agendas disponibles (`modulo-citas-agendas`, Pedro / Pablo)

### Oleada 3 — Realización Clínica, DICOM, Auditoría e Informes (v0.4.0)
- **It. 11 (`CU-22`):** Firmar consentimiento informado y checklist seguridad (`modulo-realizacion-informes-dicom`, Jorge)
- **It. 12 (`CU-10`):** Registrar realización de prueba e incidencias (`modulo-realizacion-informes-dicom`, Jorge)
- **It. 13 (`CU-19`):** Auditar actividades y accesos a datos clínicos (`modulo-usuarios-seguridad`, Carlos)
- **It. 14 (`CU-02`):** Emitir y consultar notificaciones y recordatorios (`modulo-notificaciones-calidad`, Marcos)
- **It. 15 (`CU-09`):** Crear y consultar informes clínicos y visor DICOM (`modulo-realizacion-informes-dicom`, Jorge)
- **It. 16 (`CU-03`):** Consultar historial de pruebas realizadas (`modulo-realizacion-informes-dicom`, Jorge)

### Oleada 4 — Valor Añadido, Analítica e Interoperabilidad Externa (v1.0.0)
- **It. 17 (`CU-23`):** Reasignación inteligente de huecos liberados <48h (`modulo-citas-agendas`, Pedro / Pablo)
- **It. 18 (`CU-24`):** Emitir alerta clínica por hallazgo radiológico crítico (`modulo-notificaciones-calidad`, Marcos)
- **It. 19 (`CU-05`):** Consultar información de seguimiento periódico (`modulo-prescripcion-seguimiento`, Inés)
- **It. 20 (`CU-04`):** Comunicar incidencias y encuestas de satisfacción (`modulo-notificaciones-calidad`, Marcos)
- **It. 21 (`CU-20`):** Gestionar integración con sistemas externos SSO/HCE/PACS (`modulo-usuarios-seguridad`, Carlos)
- **It. 22 (`CU-11`):** Consultar estadísticas de prescripción médica (`modulo-analitica-estadisticas`, Javier)
- **It. 23 (`CU-16`):** Generar informes operativos de ocupación y demoras (`modulo-analitica-estadisticas`, Javier)
- **It. 24 (`CU-21`):** Generar estadísticas globales y cuadros de mando (`modulo-analitica-estadisticas`, Javier)

### Cierre del Proyecto — Fase de Transición (v1.0.0)
- **It. N (`#68` a `#72`, `#98`–`#104`, `#106`):** Integración global E2E (`frontend` + `backend`, ✅ PR #84 el 04/12), pruebas T4/T5, cobertura JaCoCo ≥ 80 % y CI (✅ PR #92), modelado Visual Paradigm (Fase 1 y 2 ✅; diagramas por caso de uso de los 7 módulos ✅ el 09/12, PR #120 y #122, `D-055`; `115` diagramas en `SESCAM.vpp`), especificación de los 24 casos de uso en la wiki y en VP (✅ `11/12`, `D-056`, PR #126; `#104` y `#70` cerradas), manual de usuario (PR #105, actualizado al `12/12` en [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130)), cierre de `CU-01` (✅ PR #108, 05/12), [Autoevaluación](Autoevaluación-y-experiencia) (PR #127), ajuste SCMP (`PR #128`, `23cf57e`: `AGENTS.md`, `D-058`, hoja `.xlsx`/`.csv`, memoria `52` págs.) y cierre de orden M3 + estación HIS/RIS ya **fusionados en `develop` (`1b205d8`)** ([PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129) y [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130), `D-059`–`D-060`). Queda completar las imputaciones restantes en `#71` (Pablo, Marcos y Carlos) y liberar `v1.0.0` en `main` (`#72`, 13/12).

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 4. Control de fechas (`Fin Previsto` vs `Fin Real`), versión del módulo e imputación de horas (`#71`)

- **Hoja exportable oficial (`Excel` + `CSV`):** [`docs/imputaciones-horas-3B2.02.xlsx`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.xlsx) y [`docs/imputaciones-horas-3B2.02.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.csv) — recogen las **30 filas** (`It. 0` a `It. N.5`) con `Inicio`, `Fin Previsto`, `Fin Real`, `Versión Módulo` (planificada por hito frente a `0.1.0-SNAPSHOT` real en `pom.xml` según `D-045`), estimación con/sin IA y horas reales, además del resumen por integrante.
- **Control rápido por oleada (`Fin Previsto` vs `Fin Real`):**
  - **It. 0 (`#67`):** Previsto `02/11/2026` → Real `29/11/2026` (consolidación Cliente-Servidor `PR #58`, `D-032`) · Plan. `v0.1.0` / `0.1.0-SNAPSHOT` · Est. `80 h / 40 h` → `40 h` fase (`14 h` efectivas Jorge).
  - **Oleada 1 (`#6`–`#9`, It. 1–4):** Previsto `16/11–18/11` → Real `10/11–03/12` (`CU-17` alineada el 03/12 en `PR #96`) · Plan. `v0.2.0` / `0.1.0-SNAPSHOT`.
  - **Oleada 2 (`#10`, `#20`, `#40`–`#50`, It. 5–10):** Previsto `25/11` → Real `23/11–30/11` (cierre `CU-01` `#106` el `05/12`) · Plan. `v0.3.0` / `0.1.0-SNAPSHOT`.
  - **Oleada 3 (`#11`, `#25`, `#26/#27`, `#56`, `#62`, `#63`, It. 11–16):** Previsto `02/12` → Real `04/11–30/11` (liberada en `main` como **`v0.4.0`**).
  - **Oleada 4 (`#13`–`#15`, `#21`, `#48`, `#64`–`#66`, It. 17–24):** Previsto `04/12` → Real `23/11–03/12` (RBAC M2 el `09/12`) · Plan. `v1.0.0` / `0.1.0-SNAPSHOT`.
  - **Iteración N (`#68`–`#72`, It. N.1–N.5):** Previsto `08/12–13/12` (entrega `15/12`) · `#68`–`#70` cerradas `05/12–11/12` · `#71` y `#72` en curso hacia **`v1.0.0`**.

| Integrante | Módulos / Rol | Horas reales imputadas (`#71` e issues) | Nota individual (Wiki) |
| :--- | :--- | :---: | :---: |
| **Jorge Prado Novillo** (`@jorgeeprado`) | Coord. SCMP · Mód. 3 · E2E/CI/VP/E2 | **85 h** (`23 h` Mód. 3 + `32 h` Arq./E2E/CI + `19 h` VP/Wiki/SCMP + `11 h` Testing E2) | **10 / 10** |
| **Pedro de la Fuente Pintado** (`@pedrodlafuente`) | Módulos 1 y 6 | **21 h** (`7 h` CU, `4 h` código M1/P2, `3 h` diagramas, `5 h` testing, `2 h` reuniones) | **7 / 10** *(actualizado en `#71` el 12/12)* |
| **Pablo Sánchez Orozco** (`@PabloSanchezOr`) | Módulos 1 y 6 | **8 h** (`3 h` código, `1,5 h` diagramas, `2,5 h` testing, `1 h` reuniones) | Pendiente |
| **Javier Gómez-Lobo Ramírez** (`@javiglr`) | Módulo 7 y CI | **36 h** (`22 h` Mód. 7, `5 h` diagramas, `3 h` CI/JaCoCo, `5 h` Testing E3, `1 h` revisiones/reuniones) | **9 / 10** *(actualizado en `#71` el 12/12)* |
| **Carlos de la Dueña Marques** (`@carldm011`) | Módulo 5 | **6 h** en `#101` *(faltan horas de CU-12/18/19/20 y Testing en `#71`)* | Pendiente |
| **Marcos Díaz-Pavón Romero** (`@marcoss66`) | Módulo 4 | **2 h** en `#64` *(faltan horas de CU-02/24, diagramas y Testing en `#71`)* | Pendiente |
| **Inés Ballesteros Ontalba** (`@Neesii`) | Módulo 2 | **25 h** (`9 h` Mód. 2, `5 h` RBAC/ISO 25010, `6 h` diagramas VP, `3 h` Testing E3, `2 h` reuniones/PRs) | **8 / 10** *(completo en `#71` y Wiki el 12/12)* |

---

[⬅️ Volver al Índice Principal (Home)](Home)
