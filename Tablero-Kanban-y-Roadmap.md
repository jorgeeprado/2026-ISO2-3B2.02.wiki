# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="34" align="absmiddle" alt=""> Tablero Kanban, Roadmap y Releases

> **Proyecto en GitHub Projects:** [SESCAM · Tablero Kanban PUD (3B2.02)](https://github.com/users/jorgeeprado/projects/1) · **Estado a:** 05/12/2026 · **Entrega final:** 15/12/2026
> **Release estable en `main`:** [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) · **`develop`:** `0.5.0-SNAPSHOT`, 605 tests en verde · **Siguiente release:** `v1.0.0`, prevista el 13/12 ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72))

> [!NOTE]
> El proyecto de GitHub es público: cualquiera puede abrir sus vistas. Esta página resume su estado con los mismos datos (estado, prioridad, fecha de inicio y fecha de entrega de cada tarjeta).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 1. Las 5 vistas del proyecto

| Vista | Para qué sirve |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="20" align="absmiddle" alt=""> **[Tablero Kanban](https://github.com/users/jorgeeprado/projects/1/views/1)** | Flujo por las 5 columnas del ciclo de vida: `Product Backlog` → `Ready` → `In Progress` → `In Review` → `Done` |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="20" align="absmiddle" alt=""> **[Roadmap](https://github.com/users/jorgeeprado/projects/1/views/5)** | Cronograma con `Fecha inicio` y `Fecha entrega`, agrupado por hito, hasta el 15/12/2026 |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="20" align="absmiddle" alt=""> **[Backlog](https://github.com/users/jorgeeprado/projects/1/views/2)** | Tabla con las 52 tarjetas: estado, prioridad, responsables, hito, etiquetas y fechas |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="20" align="absmiddle" alt=""> **[Team items](https://github.com/users/jorgeeprado/projects/1/views/3)** | Tareas abiertas repartidas entre los 7 integrantes |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/autoevaluacion.svg" width="20" align="absmiddle" alt=""> **[My items](https://github.com/users/jorgeeprado/projects/1/views/4)** | Las tareas de quien la abre (`assignee:@me`) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="28" align="absmiddle" alt=""> 2. Flujo del tablero a 05/12/2026

**52 tarjetas:** 46 issues y 6 Pull Requests.

```mermaid
flowchart LR
    PB["Product Backlog · 1<br/>#79"] --> RD["Ready · 10<br/>#76-#78 · #98-#104"]
    RD --> IP["In Progress · 4<br/>#69 · #70 · #71 · #72"]
    IP --> IR["In Review · 6<br/>#68 · #110 · PR #107 · PR #111-#113"]
    IR --> DN["Done · 31<br/>29 issues cerradas + PR #97 y #105"]
    classDef pend fill:#f1f5f9,stroke:#334155,color:#0f172a
    classDef curso fill:#e0e7ff,stroke:#3730A3,color:#1e1b4b
    classDef hecho fill:#dcfce7,stroke:#166534,color:#052e16
    class PB,RD pend
    class IP,IR curso
    class DN hecho
```

| Columna | Tarjetas | Qué hay | Regla para pasar a la siguiente |
| :--- | :---: | :--- | :--- |
| **Product Backlog** | 1 | [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) ZIP y wiki de la Entrega 2 (empieza el 13/12) | Se planifica cuando hay fecha de inicio |
| **Ready** | 10 | Entrega 2 ([#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78)) y diagramas por módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104)) | Alguien la empieza y crea su rama desde `develop` |
| **In Progress** | 4 | Testing ISO 25010 ([#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69)), Visual Paradigm ([#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70)), manual y horas ([#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71)), release `v1.0.0` ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)) | Se abre la Pull Request con `Closes #N` o `Ref #N` |
| **In Review** | 6 | [#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68) (E2E, PR #84 ya fusionada; se cierra con la release), [#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110) con su [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111), [PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107), [PR #112](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/112) y [PR #113](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/113) | CI `build` en verde y 1 aprobación de otra persona (`D-046`) |
| **Done** | 31 | Los casos de uso cerrados (el último, `CU-01`, con [#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106) el 05/12), It. 0, la Oleada 4 y las PR [#97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97) y [#105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105) | — |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="28" align="absmiddle" alt=""> 3. Roadmap hasta el 15 de diciembre

Fechas de inicio y entrega tal como están en el tablero. Las barras de los hitos cerrados van desde la primera fecha de inicio hasta la última entrega de sus issues.

```mermaid
gantt
    title Roadmap SESCAM 3B2.02 - estado a 05/12/2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Hitos cerrados
    v0.1.0 Iteración 0 (#67)                 :done, 2026-10-18, 2026-10-28
    v0.2.0 Oleada 1 (#6-#9)                  :done, 2026-10-29, 2026-12-03
    v0.3.0 Oleada 2 (#10, #20, #40-#52)      :done, 2026-11-05, 2026-11-30
    v0.4.0 Oleada 3 y release en main        :done, 2026-10-29, 2026-11-30
    v1.0.0 Oleada 4 cerrada (8 issues)       :done, 2026-11-04, 2026-12-03
    section En revisión
    E2E y Portal Web (#68)                   :active, 2026-11-30, 2026-12-13
    PR #107 estudio DICOM no válido          :active, 2026-12-04, 2026-12-07
    PR #111 alerta de CU-24 (#110)           :active, 2026-12-05, 2026-12-07
    PR #112 y #113 enlaces y README          :active, 2026-12-05, 2026-12-07
    section Iteración N
    CU-01 cierre funcional (#106, PR #108)   :done, 2026-12-04, 2026-12-05
    Diagramas por módulo (#98-#103)          :2026-12-04, 2026-12-09
    Visual Paradigm (#70)                    :active, 2026-12-01, 2026-12-11
    Especificación de los 24 CU (#104)       :2026-12-04, 2026-12-11
    Testing ISO 25010 y JaCoCo (#69)         :active, 2026-12-04, 2026-12-11
    Manual, horas y autoevaluación (#71)     :active, 2026-12-04, 2026-12-12
    Release v1.0.0 en main (#72)             :active, 2026-12-04, 2026-12-13
    section Entrega 2 (Testing)
    Pareja 1 (#76)                           :crit, 2026-12-01, 2026-12-14
    Pareja 2 (#77)                           :crit, 2026-12-01, 2026-12-14
    Equipo 3 (#78)                           :crit, 2026-12-01, 2026-12-14
    Paso 1 - repositorios creados            :milestone, crit, 2026-12-07, 0d
    Paso 2 - los 3 PDF                       :milestone, crit, 2026-12-10, 0d
    ZIP y wiki Parte Testing (#79)           :crit, 2026-12-13, 2026-12-15
    Entrega final                            :milestone, crit, 2026-12-15, 0d
```

### Las 21 tarjetas abiertas

| Tarjeta | Qué es | Responsable(s) | Estado | Prioridad | Inicio → Entrega |
| :--- | :--- | :--- | :---: | :---: | :---: |
| [PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107) | Un estudio DICOM no válido devuelve 400 en vez de 500 | `@jorgeeprado` | In Review | Media | 04/12 → 07/12 |
| [#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110) | `CU-24`: la alerta por hallazgo crítico no salía si fallaba el aviso al paciente (`RN-06`) | `@jorgeeprado` | In Review | Alta | 05/12 → 07/12 |
| [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111) | La alerta de `CU-24` sale antes y no depende del aviso al paciente (`D-053`) | `@jorgeeprado` | In Review | Alta | 05/12 → 07/12 |
| [PR #112](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/112) | Revisión de enlaces y estado del repositorio a 05/12 (`develop`) | `@jorgeeprado` | In Review | Media | 05/12 → 07/12 |
| [PR #113](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/113) | README de `main` con el estado a 05/12 y CI en `main` (*hotfix*) | `@jorgeeprado` | In Review | Media | 05/12 → 07/12 |
| [#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98) | Diagramas UML del Módulo 1 (`CU-01`, `CU-08`, `CU-13`, `CU-14`, `CU-15`, `CU-23`) | `@pedrodlafuente`, `@PabloSanchezOr` | Ready | Alta | 04/12 → 09/12 |
| [#99](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/99) | Diagramas UML del Módulo 2 (`CU-05`, `CU-06`, `CU-07`) | `@Neesii` | Ready | Alta | 04/12 → 09/12 |
| [#100](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/100) | Diagramas UML del Módulo 4 (`CU-02`, `CU-24` y completar `CU-04`): en PlantUML con la [PR #109](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/109); falta importarlos en VP | `@marcoss66` | Ready | Alta | 04/12 → 09/12 |
| [#101](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/101) | Diagramas UML del Módulo 5 (`CU-12`, `CU-18`, `CU-19`, `CU-20`) | `@carldm011` | Ready | Alta | 04/12 → 09/12 |
| [#102](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/102) | Diagramas UML del Módulo 6 (`CU-17`) | `@pedrodlafuente`, `@PabloSanchezOr` | Ready | Alta | 04/12 → 09/12 |
| [#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103) | Módulo 7: importar en VP y exportar PNG de `CU-11`, `CU-16` y `CU-21` | `@javiglr` | Ready | Alta | 04/12 → 09/12 |
| [#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70) | It. N.3: modelo completo en Visual Paradigm y exportación UML | Todo el equipo | In Progress | Alta | 01/12 → 11/12 |
| [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104) | Especificación de los 24 CU, *Project Management* en VP y `.vpp` versionado | `@jorgeeprado` | Ready | Alta | 04/12 → 11/12 |
| [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69) | It. N.2: suites ISO 25010 de M1, M2, M5 y M6, JaCoCo global y CI | `@jorgeeprado` | In Progress | Media | 04/12 → 11/12 |
| [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71) | It. N.4: manual de usuario por roles e imputación de horas reales | Todo el equipo | In Progress | Media | 04/12 → 12/12 |
| [#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68) | It. N.1: integración E2E y Portal Web (PR #84 fusionada el 04/12) | `@jorgeeprado` | In Review | Media | 30/11 → 13/12 |
| [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72) | It. N.5: rama `release/v1.0.0`, versiones Maven, PR a `main`, tag y GitHub Release | `@jorgeeprado` | In Progress | Alta | 04/12 → 13/12 |
| [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76) | Entrega 2 · Pareja 1: implementar P1, teoría de P3 y JUnit de P2 | `@jorgeeprado`, `@carldm011` | Ready | Crítica | 01/12 → 14/12 |
| [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77) | Entrega 2 · Pareja 2: implementar P2, teoría de P1 y JUnit de P3 | `@pedrodlafuente`, `@PabloSanchezOr` | Ready | Crítica | 01/12 → 14/12 |
| [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) | Entrega 2 · Equipo 3: implementar P3, teoría de P2 y JUnit de P1 | `@javiglr`, `@marcoss66`, `@Neesii` | Ready | Crítica | 01/12 → 14/12 |
| [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) | Entrega 2 · Cierre: ZIP en el Campus Virtual, repositorios y wiki | `@jorgeeprado` | Product Backlog | Crítica | 13/12 → **15/12** |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="28" align="absmiddle" alt=""> 4. Hitos y releases

| Hito | Estado | Issues | Detalle |
| :--- | :---: | :---: | :--- |
| [`v0.1.0` · Hito 0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) | ✅ Cerrado | 1 / 1 | Iteración 0. Sin release publicada (`D-045`): queda consolidada en `v0.4.0` |
| [`v0.2.0` · Hito 1](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/2) | ✅ Cerrado (05/12) | 4 / 4 | Oleada 1 (`CU-12`, `CU-14`, `CU-17`, `CU-18`). `CU-17` se integró con la [PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96) el 03/12. Sin release (`D-045`) |
| [`v0.3.0` · Hito 2](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/3) | ✅ Cerrado (05/12) | 8 / 8 | Oleada 2 (`CU-01`, `CU-06`, `CU-07`, `CU-08`, `CU-13`, `CU-15`). El cierre funcional de `CU-01` se completó el 05/12 con la [PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108) ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)). Sin release (`D-045`) |
| [`v0.4.0` · Hito 3](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/4) | ✅ Cerrado y publicado | 7 / 7 | Única release en `main`: [**`v0.4.0`**](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (PR #82, `97ea2ca`, 30/11) y apertura de `0.5.0-SNAPSHOT` en `develop` (PR #83) |
| [`v1.0.0` · Hito final](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/5) | 🟡 En curso | 9 / 26 | Cerradas la Oleada 4 (`CU-04`, `CU-05`, `CU-11`, `CU-16`, `CU-20`, `CU-21`, `CU-23`, `CU-24`) y `CU-01` ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)). Abiertas: Iteración N, Entrega 2, diagramas por módulo y la alerta de `CU-24` ([#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)). Release el 13/12, entrega el 15/12 |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="28" align="absmiddle" alt=""> 5. Cómo mantener el tablero al día

1. Toda issue nueva entra en el proyecto con **prioridad**, **fecha de inicio** y **fecha de entrega**.
2. Al crear la rama, la tarjeta pasa a **In Progress**; al abrir la PR, a **In Review**.
3. Al fusionar una PR con `Closes #N`, la issue se cierra y la tarjeta pasa sola a **Done**. Con `Ref #N` la issue sigue abierta: hay que moverla a mano cuando el trabajo termine.
4. Si una tarjeta acaba en *Done* con la issue abierta, se devuelve a su columna (así pasó con #69 el 05/12).
