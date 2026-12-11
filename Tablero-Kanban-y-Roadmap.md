# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="34" align="absmiddle" alt=""> Tablero Kanban, Roadmap y Releases

> **Proyecto en GitHub Projects:** [SESCAM · Tablero Kanban PUD (3B2.02)](https://github.com/users/jorgeeprado/projects/1) · **Estado a:** 11/12/2026 · **Entrega final:** 15/12/2026
> **Release estable en `main`:** [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) · **`develop`:** `0.5.0-SNAPSHOT`, 647 tests en verde · **Siguiente release:** `v1.0.0`, prevista el 13/12 ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72))

> [!NOTE]
> El proyecto de GitHub es público: cualquiera puede abrir sus vistas. Esta página resume su estado con los mismos datos (estado, prioridad, fecha de inicio y fecha de entrega de cada tarjeta).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 1. Las 5 vistas del proyecto

| Vista | Para qué sirve |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="20" align="absmiddle" alt=""> **[Tablero Kanban](https://github.com/users/jorgeeprado/projects/1/views/1)** | Flujo por las 5 columnas del ciclo de vida: `Product Backlog` → `Ready` → `In Progress` → `In Review` → `Done` |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="20" align="absmiddle" alt=""> **[Roadmap](https://github.com/users/jorgeeprado/projects/1/views/5)** | Cronograma con `Fecha inicio` y `Fecha entrega`, agrupado por hito, hasta el 15/12/2026 |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="20" align="absmiddle" alt=""> **[Backlog](https://github.com/users/jorgeeprado/projects/1/views/2)** | Tabla con las 67 tarjetas: estado, prioridad, responsables, hito, etiquetas y fechas |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="20" align="absmiddle" alt=""> **[Team items](https://github.com/users/jorgeeprado/projects/1/views/3)** | Tareas abiertas repartidas entre los 7 integrantes |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/autoevaluacion.svg" width="20" align="absmiddle" alt=""> **[My items](https://github.com/users/jorgeeprado/projects/1/views/4)** | Las tareas de quien la abre (`assignee:@me`) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="28" align="absmiddle" alt=""> 2. Flujo del tablero a 11/12/2026

**67 tarjetas:** 46 issues y 21 Pull Requests. No queda nada en *Product Backlog* ni en *Ready*; de las 21 PR, 20 están fusionadas y la [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126) está en revisión.

```mermaid
flowchart LR
    PB["Product Backlog · 0"] --> RD["Ready · 0"]
    RD --> IP["In Progress · 7<br/>#70-#72 · #77-#79 · #104"]
    IP --> IR["In Review · 2<br/>#76 · PR #126"]
    IR --> DN["Done · 58<br/>38 issues cerradas + 20 PR fusionadas"]
    classDef pend fill:#f1f5f9,stroke:#334155,color:#0f172a
    classDef curso fill:#e0e7ff,stroke:#3730A3,color:#1e1b4b
    classDef hecho fill:#dcfce7,stroke:#166534,color:#052e16
    class PB,RD pend
    class IP,IR curso
    class DN hecho
```

| Columna | Tarjetas | Qué hay | Regla para pasar a la siguiente |
| :--- | :---: | :--- | :--- |
| **Product Backlog** | 0 | — | Se planifica cuando hay fecha de inicio |
| **Ready** | 0 | — | Alguien la empieza y crea su rama desde `develop` |
| **In Progress** | 7 | Visual Paradigm y especificación ([#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70), [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104): especificación ya en la wiki y en VP; `SESCAM.vpp` en la [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126)), horas y autoevaluaciones ([#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71)), release ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)) y Entrega 2 ([#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77), [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78), [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)) | Se abre la PR con `Closes #N` o se entrega el trabajo |
| **In Review** | 2 | [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76): la Pareja 1 tiene hechos los tres pasos y los tests del P2 ya están en `develop` (PR #5, 11/12); falta pasar `develop` a `main` en el P2. [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126): `SESCAM.vpp` con la especificación y documentación a 11/12 (cierra #104 y #70) | Se aprueba, se fusiona y se cierra la issue |
| **Done** | 58 | Los 24 casos de uso, las iteraciones N.1 y N.2 ([#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68), [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69)), la alerta de `CU-24` ([#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)), los diagramas por módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)) y las 20 PR del tablero, las últimas [PR #120](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/120), [PR #122](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/122), [PR #124](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/124) y [PR #125](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/125) (fusionadas el 10/12 y el 11/12) | — |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="28" align="absmiddle" alt=""> 3. Roadmap hasta el 15 de diciembre

Fechas de inicio y entrega tal como están en el tablero. Las barras de los hitos cerrados van desde la primera fecha de inicio hasta la última entrega de sus issues.

```mermaid
gantt
    title Roadmap SESCAM 3B2.02 - estado a 11/12/2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Hitos cerrados
    v0.1.0 Iteración 0 (#67)                 :done, 2026-10-18, 2026-10-28
    v0.2.0 Oleada 1 (#6-#9)                  :done, 2026-10-29, 2026-12-03
    v0.3.0 Oleada 2 (#10, #20, #40-#52)      :done, 2026-11-05, 2026-11-30
    v0.4.0 Oleada 3 y release en main        :done, 2026-10-29, 2026-11-30
    v1.0.0 Oleada 4 cerrada (8 issues)       :done, 2026-11-04, 2026-12-03
    section Documentación fusionada
    PR #120 y #122 diagramas de VP          :done, 2026-12-09, 2026-12-11
    PR #124 y #125 copias de entrega-2      :done, 2026-12-10, 2026-12-11
    section En revisión
    PR #126 SESCAM.vpp y estado a 11/12      :active, 2026-12-11, 2026-12-12
    section Iteración N
    E2E y Portal Web (#68)                   :done, 2026-11-30, 2026-12-13
    CU-01 cierre funcional (#106, PR #108)   :done, 2026-12-04, 2026-12-08
    Alerta de CU-24 (#110, PR #111)          :done, 2026-12-05, 2026-12-07
    Testing ISO 25010 y JaCoCo (#69)         :done, 2026-12-04, 2026-12-11
    Diagramas por módulo (#98-#103)          :done, 2026-12-04, 2026-12-09
    Visual Paradigm (#70)                    :active, 2026-12-01, 2026-12-11
    Especificación de los 24 CU (#104)       :active, 2026-12-04, 2026-12-11
    Manual, horas y autoevaluación (#71)     :active, 2026-12-04, 2026-12-12
    Release v1.0.0 en main (#72)             :active, 2026-12-04, 2026-12-13
    section Entrega 2 (Testing)
    Pareja 1 (#76)                           :crit, 2026-12-01, 2026-12-14
    Pareja 2 (#77)                           :crit, 2026-12-01, 2026-12-14
    Equipo 3 (#78)                           :crit, 2026-12-01, 2026-12-14
    Paso 1 - repositorios creados            :milestone, done, 2026-12-07, 0d
    Paso 2 - los 3 PDF                       :milestone, done, 2026-12-10, 0d
    Paso 3 del P2 (Pareja 1)                 :milestone, done, 2026-12-08, 0d
    Paso 3 del P1 (Equipo 3)                 :milestone, done, 2026-12-11, 0d
    Paso 3 del P3 (Pareja 2)                 :milestone, done, 2026-12-11, 0d
    ZIP y wiki Parte Testing (#79)           :crit, 2026-12-13, 2026-12-15
    Entrega final                            :milestone, crit, 2026-12-15, 0d
```

### Las 9 tarjetas abiertas

| Tarjeta | Qué es | Responsable(s) | Estado | Prioridad | Inicio → Entrega |
| :--- | :--- | :--- | :---: | :---: | :---: |
| [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126) | `SESCAM.vpp` con la especificación de los 24 CU, maestro reexportado, captura de VP y documentación a 11/12; cierra #104 y #70 | `@jorgeeprado` | In Review | Alta | 11/12 → 12/12 |
| [#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70) | It. N.3: modelo completo en Visual Paradigm (115 diagramas) con la especificación de [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104) importada; se cierra con la [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126) | Todo el equipo | In Progress | Alta | 01/12 → 11/12 |
| [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104) | Especificación de los 24 CU hecha en la [wiki](Especificacion-de-casos-de-uso) y en VP (`D-056`); `SESCAM.vpp` en `docs/diagramas/` con la [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126), en revisión | `@jorgeeprado` | In Progress | Alta | 04/12 → 11/12 |
| [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71) | It. N.4: horas reales y autoevaluaciones (el manual de usuario ya está publicado) | Todo el equipo | In Progress | Media | 04/12 → 12/12 |
| [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72) | It. N.5: rama `release/v1.0.0`, versiones Maven, PR a `main`, tag y GitHub Release | `@jorgeeprado` | In Progress | Alta | 04/12 → 13/12 |
| [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76) | Entrega 2 · Pareja 1: los tres pasos hechos ([actas nº 9, 12 y 14](Actas-de-reuniones)); tests del P2 en `develop` (PR #5) y PDF del P3 revisado (PR #7, 11/12); falta fusionar la [PR #8 del P2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/8) a `main` | `@jorgeeprado`, `@carldm011` | In Review | Crítica | 01/12 → 14/12 |
| [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77) | Entrega 2 · Pareja 2: los tres pasos hechos ([actas nº 10, 15 y 17](Actas-de-reuniones); Paso 3 del P3: 403 tests, JaCoCo 100 %); la PR #6 del P2 entró con la #7 (11/12); falta fusionar la [PR #6 del P3](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/pull/6) a `main` y que Pablo invite a Carmen al P2 | `@pedrodlafuente`, `@PabloSanchezOr` | In Progress | Crítica | 01/12 → 14/12 |
| [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) | Entrega 2 · Equipo 3: los tres pasos hechos ([actas nº 11, 13 y 16](Actas-de-reuniones); Paso 3 del P1: 538 tests, JaCoCo 100 %); tests en `develop` (PR #3) y en `main` (PR #4), issue #2 cerrada (11/12) | `@javiglr`, `@marcoss66`, `@Neesii` | In Progress | Crítica | 01/12 → 14/12 |
| [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) | Entrega 2 · Cierre: memoria única (51 págs.) y ZIP preparados en `docs/entregas/entrega-2/` (11/12); subida al Campus Virtual el 15/12 | `@jorgeeprado` | In Progress | Crítica | 13/12 → **15/12** |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="28" align="absmiddle" alt=""> 4. Hitos y releases

| Hito | Estado | Issues | Detalle |
| :--- | :---: | :---: | :--- |
| [`v0.1.0` · Hito 0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) | ✅ Cerrado | 1 / 1 | Iteración 0. Sin release publicada (`D-045`): queda consolidada en `v0.4.0` |
| [`v0.2.0` · Hito 1](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/2) | ✅ Cerrado (05/12) | 4 / 4 | Oleada 1 (`CU-12`, `CU-14`, `CU-17`, `CU-18`). `CU-17` se integró con la [PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96) el 03/12. Sin release (`D-045`) |
| [`v0.3.0` · Hito 2](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/3) | ✅ Cerrado (05/12) | 8 / 8 | Oleada 2 (`CU-01`, `CU-06`, `CU-07`, `CU-08`, `CU-13`, `CU-15`). El cierre funcional de `CU-01` se completó el 05/12 con la [PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108) ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)). Sin release (`D-045`) |
| [`v0.4.0` · Hito 3](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/4) | ✅ Cerrado y publicado | 7 / 7 | Única release en `main`: [**`v0.4.0`**](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (PR #82, `97ea2ca`, 30/11) y apertura de `0.5.0-SNAPSHOT` en `develop` (PR #83) |
| [`v1.0.0` · Hito final](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/5) | 🟡 En curso | 23 / 31 | Cerradas la Oleada 4, `CU-01` ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)), las iteraciones N.1 y N.2 ([#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68), [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69)), la alerta de `CU-24` ([#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)) y los diagramas por módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)). Abiertas: [#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70), [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71), [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72), [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) y [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104). Release prevista el 13/12 |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="28" align="absmiddle" alt=""> 5. Cómo mantener el tablero al día

1. Toda issue nueva entra en el proyecto con **prioridad**, **fecha de inicio** y **fecha de entrega**.
2. Al crear la rama, la tarjeta pasa a **In Progress**; al abrir la PR, a **In Review**.
3. Al fusionar una PR con `Closes #N`, la issue se cierra y la tarjeta pasa sola a **Done**. Con `Ref #N` la issue sigue abierta: hay que moverla a mano cuando el trabajo termine.
4. Si una tarjeta acaba en *Done* con la issue abierta, se devuelve a su columna (así pasó con #69 el 05/12).
