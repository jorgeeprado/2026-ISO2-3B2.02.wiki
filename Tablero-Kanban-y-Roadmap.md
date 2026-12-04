# 📊 Tablero Kanban, Roadmap Temporal y Releases

> **Proyecto GitHub (Projects v2):** **[SESCAM · Tablero Kanban PUD (3B2.02)](https://github.com/users/jorgeeprado/projects/1)**  
> **Fecha de actualización:** 03 de diciembre de 2026 · **Entrega Final:** 15 de diciembre de 2026  
> **Última Release estable en `main`:** **[`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0)** (PR [#82](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/82), núcleo de dominio Oleada 3 sin portal web) · **Rama `develop`:** `0.5.0-SNAPSHOT` (PR [#83](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/83)) · **Portal Web + E2E (`v1.0.0`):** **[PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84)** ([Guía de Ejecución](Demo-Web-y-Ejecucion))

---

## 🔗 1. Acceso Directo a las 5 Vistas del Proyecto

El seguimiento diario de todas las tareas (**37 Issues**: **27 cerradas** y **10 abiertas**) está organizado en **5 vistas** en GitHub Projects:

| Vista | Enlace Directo | Propósito |
| :--- | :--- | :--- |
| 📋 **Tablero Kanban** | **[Abrir Tablero Kanban](https://github.com/users/jorgeeprado/projects/1/views/1)** | Flujo visual por las 5 columnas oficiales del ciclo de vida (`Product Backlog` → `Ready` → `In Progress` → `In Review` → `Done`). |
| 🗺️ **Roadmap** | **[Abrir Roadmap Temporal](https://github.com/users/jorgeeprado/projects/1/views/5)** | Cronograma real con `Fecha inicio` y `Fecha entrega` respecto a la línea roja actual (`03/12/2026`) hasta el cierre (`15/12/2026`). |
| 📦 **Backlog** | **[Abrir Backlog Completo](https://github.com/users/jorgeeprado/projects/1/views/2)** | Tabla maestra con las 37 Issues, `Status`, `Assignees`, `Milestone`, `Labels`, `Fecha inicio`, `Fecha entrega` y `Linked pull requests`. |
| 👥 **Team items** | **[Abrir Tareas Activas del Equipo](https://github.com/users/jorgeeprado/projects/1/views/3)** | Filtro `is:open` con las 10 tareas abiertas repartidas entre los 7 integrantes. |
| 🙋 **My items** | **[Abrir Mis Tareas (`@me`)](https://github.com/users/jorgeeprado/projects/1/views/4)** | Vista personal filtrada (`assignee:@me`) para que cada miembro consulte sus asignaciones. |

---

## 🔄 2. Flujo del Tablero Kanban (Estado Actual a 04/12/2026)

```mermaid
flowchart LR
    PB["Product Backlog / Ready (8)\nIt. N (#69-#72) + Entrega 2 (#76-#79)"] --> IP["In Progress (0)\nSin deuda funcional"]
    IP --> IR["In Review (1 + PR #95)\nIt.N.1 (#68 / PR #84)"]
    IR --> DN["Done (28)\nIncl. CU-17 (#6), CU-04 (#64), CU-20 (#65), CU-21 (#66)"]
```

| Columna Kanban | Cantidad | Issues Incluidas | Regla de Transición |
| :--- | :---: | :--- | :--- |
| **`Product Backlog / Ready`** | **8** | `#69, #70, #71, #72` (`Iteración N`) y `#76, #77, #78, #79` (`Entrega 2`) | Planificadas hacia el `15/12/2026` (`#69` con CI/JaCoCo en verde vía `PR #92/#93`, pendiente de cierre documental; `#70` con Fase 1 en `PR #95` y Fase 2 en `docs/fase2-estados-modulo3-y-entregas`). |
| **`In Progress`** | **0** | — *(cerrada `#6` / `CU-17` en `PR #96`)* | Todos los módulos de negocio de `develop` alineados a `modulo-common-interfaces`. |
| **`In Review`** | **1** | `#68` (`It. N.1 E2E`, PR [#84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84)) + `PR #95` (`Ref #70`) | Pull Requests con revisión y CI `build` obligatorio (`D-044`/`D-046`). |
| **`Done`** | **28** | `#6..#11, #13..#15, #20, #21, #25..#27, #40, #42, #48..#52, #56, #62..#67` | PR aprobada/mergeada en `develop` (`CU-17` PR `#96`, `CU-20` PR `#74`, `CU-21` PR `#87/#94`, `CU-04` PR `#88/#91`). |

---

## 🗺️ 3. Roadmap Visual y Plan de Entregas hasta el 15 de Diciembre

Las **10 tareas todavía abiertas** quedan escalonadas hasta el **15/12/2026**:

```mermaid
gantt
    title Roadmap Proyecto SESCAM y Entrega 2 (3B2.02)
    dateFormat  YYYY-MM-DD
    section Hitos Cerrados
    v0.1.0 It.0 Base (#67)                 :done, 2026-10-18, 2026-10-28
    v0.2.0 Cimientos (#7,#8,#9)            :done, 2026-10-29, 2026-11-21
    v0.3.0 Core Citas/Presc (#10,#40-#52)  :done, 2026-11-05, 2026-11-18
    v0.4.0 Modulo 3 y 4 (#11,#25-#27,#56)  :done, 2026-10-29, 2026-11-21
    v0.4.0 CU-09 y CU-03 (#62,#63) + main  :done, 2026-11-30, 2026-11-30
    v1.0.0 Adelantados (#13-#15,#21,#48)   :done, 2026-11-04, 2026-11-29
    section Desbloqueo Inmediato
    CU-07 Seguimiento PR #59 (#20)           :done, 2026-11-13, 2026-11-30
    CU-21 JaCoCo Mod.7 (#66)               :active, 2026-11-29, 2026-12-02
    CU-17 Alinear contrato (#6)            :done, 2026-11-29, 2026-12-03
    CU-20 Conflicto PR #74 (#65)           :active, 2026-11-28, 2026-12-03
    CU-04 Incidencias/Encuestas (#64)      :done, 2026-12-01, 2026-12-01
    section Iteracion N (SESCAM)
    It.N.1 Integracion E2E Gateway (#68)   :active, 2026-11-30, 2026-12-11
    It.N.3 Visual Paradigm .vpp (#70)      :2026-12-01, 2026-12-12
    It.N.2 JaCoCo >=80% Global y CI (#69)  :2026-12-08, 2026-12-12
    It.N.4 Manual, Horas y Autoev (#71)    :2026-12-09, 2026-12-14
    It.N.5 Release v1.0.0 a main (#72)     :2026-12-12, 2026-12-15
    section Entrega 2 (Testing)
    Pareja 1/2 y Equipo 3 (#76,#77,#78)    :2026-12-01, 2026-12-14
    Cierre ZIP y Wiki Parte Testing (#79)  :2026-12-13, 2026-12-15
```

### Desglose de Fechas de las 9 Issues Abiertas

| Bloque | Issue | Responsable(s) | Milestone | Estado Actual | Inicio → Entrega |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Desbloqueo Deuda** | **#6** `CU-17` Alinear `ICatalogoConfiguracionService` | `@pedrodlafuente`, `@PabloSanchezOr` | `v0.2.0` | ✅ Cerrada ([PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96)) | `29/11` → `03/12` |
| **Iteración N (Cierre)** | **#70** `It. N.3` Visual Paradigm `.vpp` y UML | Todo el equipo (7) | `v1.0.0` | Fase 1 (`PR #95`) + Fase 2 Estados/M3 | `01/12` → `12/12` |
| **Iteración N (Cierre)** | **#68** `It. N.1` Integración E2E Gateway y Portal Web ([PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84)) | `@jorgeeprado` | `v1.0.0` | `In Review` (rebasar) | `30/11` → `11/12` |
| **Iteración N (Cierre)** | **#69** `It. N.2` JaCoCo ≥80% global y CI (`PR #92/#93` integradas) | `@jorgeeprado`, `@javiglr` | `v1.0.0` | CI activo / falta cierre doc. | `03/12` → `12/12` |
| **Iteración N (Cierre)** | **#71** `It. N.4` Manual, Horas y Autoevaluación | Todo el equipo (7) | `v1.0.0` | En progreso | `03/12` → `14/12` |
| **Iteración N (Cierre)** | **#72** `It. N.5` Release `v1.0.0` a `main` | `@jorgeeprado` | `v1.0.0` | Planificada | `12/12` → **`15/12`** |
| **Entrega 2 (Testing)** | **#76** Pareja 1 (`Testing-P1..P3`) | `@jorgeeprado`, `@carldm011` | `v1.0.0` | Planificada | `01/12` → `14/12` |
| **Entrega 2 (Testing)** | **#77** Pareja 2 (`Testing-P1..P3`) | `@pedrodlafuente`, `@PabloSanchezOr` | `v1.0.0` | Planificada | `01/12` → `14/12` |
| **Entrega 2 (Testing)** | **#78** Equipo 3 (`Testing-P1..P3`) | `@javiglr`, `@marcoss66`, `@Neesii` | `v1.0.0` | Planificada | `01/12` → `14/12` |
| **Entrega 2 (Testing)** | **#79** Cierre ZIP Campus Virtual + Wiki | `@jorgeeprado` | `v1.0.0` | Planificada | `13/12` → **`15/12`** |

---

## 🚀 4. Estado de Milestones y Releases (`v0.4.0` única release en `main`, `D-045`)

| Milestone / Release | Estado | Issues | Detalle de Liberación |
| :--- | :---: | :---: | :--- |
| **[v0.1.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) · Hito 0** | ✅ **Cerrado** | `1 / 1` | No publicada como release en GitHub (`D-045`); consolidada en `v0.4.0`. |
| **[v0.2.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/2) · Hito 1** | ✅ **Cerrado (`4 / 4`)** | `4 / 4` | No publicada como release (`D-045`); `#6` (`CU-17`) integrada vía `PR #96` (`03/12/2026`). |
| **[v0.3.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/3) · Hito 2** | ✅ Issues cerradas | `8 / 8` | No publicada como release (`D-045`); `#20` (`CU-07`, PR #59) cerrada. |
| **[v0.4.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/4) · Hito 3** | ✅ **Cerrado y Liberado** | **`7 / 7`** | Única Release publicada en `main`: **[Release `v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0)** (`PR #82` / `97ea2ca`) y apertura `0.5.0-SNAPSHOT` en `develop` (`PR #83`). |
| **[v1.0.0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/5) · Hito Final** | 🟡 En curso | **`8 / 17`** | Cerradas `#64` (`CU-04`), `#65` (`CU-20`) y `#66` (`CU-21`). Objetivo final: **15 de diciembre de 2026**. |

---

[⬅️ Volver al Índice Principal (Home)](Home)
