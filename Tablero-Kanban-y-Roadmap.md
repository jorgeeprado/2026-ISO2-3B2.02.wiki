# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="34" align="absmiddle" alt=""> Tablero Kanban, Roadmap y Releases

> **Proyecto en GitHub Projects:** [SESCAM · Tablero Kanban PUD (3B2.02)](https://github.com/users/jorgeeprado/projects/1) · **Estado a:** 12/12/2026 · **Entrega final:** 15/12/2026
> **Release en `main` (rama por defecto, `D-062`):** [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) (12/12, [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133), `32bbb38`) · **Anterior:** [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) · **`develop`:** `7ff00af`, **650 tests en verde** ([PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132) aprobada por `@marcoss66`, `#71` cerrada el 12/12) · **Pendiente:** retrofusión `main` → `develop` en [PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134), después de [PR #135](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/135) (`#72`)

> [!NOTE]
> El proyecto de GitHub es público: cualquiera puede abrir sus vistas. Esta página resume su estado con los mismos datos (estado, prioridad, fecha de inicio y fecha de entrega de cada tarjeta).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 1. Las 5 vistas del proyecto

| Vista | Para qué sirve |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="20" align="absmiddle" alt=""> **[Tablero Kanban](https://github.com/users/jorgeeprado/projects/1/views/1)** | Flujo por las 5 columnas del ciclo de vida: `Product Backlog` → `Ready` → `In Progress` → `In Review` → `Done` |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="20" align="absmiddle" alt=""> **[Roadmap](https://github.com/users/jorgeeprado/projects/1/views/5)** | Cronograma con `Fecha inicio` y `Fecha entrega`, agrupado por hito, hasta el 15/12/2026 |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="20" align="absmiddle" alt=""> **[Backlog](https://github.com/users/jorgeeprado/projects/1/views/2)** | Tabla con las 74 tarjetas: estado, prioridad, responsables, hito, etiquetas y fechas |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="20" align="absmiddle" alt=""> **[Team items](https://github.com/users/jorgeeprado/projects/1/views/3)** | Tareas abiertas repartidas entre los 7 integrantes |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/autoevaluacion.svg" width="20" align="absmiddle" alt=""> **[My items](https://github.com/users/jorgeeprado/projects/1/views/4)** | Las tareas de quien la abre (`assignee:@me`) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="28" align="absmiddle" alt=""> 2. Flujo del tablero a 12/12/2026

**76 tarjetas:** 46 issues y 30 Pull Requests (todas completas con prioridad, fechas y hito). No queda nada en *Product Backlog* ni en *Ready*; **28 PR** ya están fusionadas (incluidas [PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132), que cerró `#71`, y [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133), la release `v1.0.0`), y [PR #135](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/135) (`main` por defecto, `D-062`) y [PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134) (retrofusión a `develop`) están en *In Review* esperando la aprobación de un compañero.

```mermaid
flowchart LR
    PB["Product Backlog · 0"] --> RD["Ready · 0"]
    RD --> IP["In Progress · 3<br/>#77 · #78 · #79"]
    IP --> IR["In Review · 4<br/>#76 · #72 · PR #134 · PR #135"]
    IR --> DN["Done · 69<br/>41 issues cerradas + 28 PR fusionadas"]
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
| **In Progress** | 3 | Entrega 2 ([#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77), [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78), [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)) pendientes de cierre definitivo el 15/12 | Se abre la PR o se cierra en la entrega final |
| **In Review** | 4 | [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76) (Pareja 1 con los 3 pasos terminados, se cierra el 15/12), [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72) (release `v1.0.0` publicada; falta la retrofusión), [PR #135](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/135) (`main` por defecto, `D-062`) y [PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134) (retrofusión `main` → `develop`), las dos esperando `Approve` | Se aprueba, se fusiona a `main`, se crea tag `v1.0.0` y se retrofusiona a `develop` (`Closes #72`) |
| **Done** | 69 | Los 24 casos de uso, las iteraciones N.1–N.4 ([#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68)–[#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71), [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104) cerradas), la alerta de `CU-24` ([#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)), los diagramas por módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)) y las **27 PR** cerradas en `develop` (incluida [PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132)) | — |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="28" align="absmiddle" alt=""> 3. Roadmap hasta el 15 de diciembre

Fechas de inicio y entrega tal como están en el tablero. Las barras de los hitos cerrados van desde la primera fecha de inicio hasta la última entrega de sus issues.

```mermaid
gantt
    title Roadmap SESCAM 3B2.02 - estado a 12/12/2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Hitos cerrados
    v0.1.0 Iteración 0 (#67)                 :done, 2026-10-18, 2026-10-28
    v0.2.0 Oleada 1 (#6-#9)                  :done, 2026-10-29, 2026-12-03
    v0.3.0 Oleada 2 (#10, #20, #40-#52)      :done, 2026-11-05, 2026-11-30
    v0.4.0 Oleada 3 y release en main        :done, 2026-10-29, 2026-11-30
    v1.0.0 Oleada 4 cerrada (8 issues)       :done, 2026-11-04, 2026-12-03
    section Documentación fusionada y en revisión
    PR #120 y #122 diagramas de VP          :done, 2026-12-09, 2026-12-11
    PR #124-#127 cierre 11/12 y entrega-2   :done, 2026-12-10, 2026-12-11
    PR #128 cierre SCMP y memoria (52 p.)    :done, 2026-12-11, 2026-12-12
    PR #129 y #130 M3 + Portal HIS/RIS      :done, 2026-12-12, 2026-12-12
    PR #131 docs Inés y 650 tests            :done, 2026-12-12, 2026-12-12
    PR #132 capturas HIS/RIS y horarios      :done, 2026-12-12, 2026-12-12
    PR #133 release v1.0.0 a main   :done, 2026-12-12, 2026-12-12
    PR #135 y #134 main por defecto y retrofusión :active, 2026-12-12, 2026-12-13
    section Iteración N
    E2E y Portal Web (#68)                   :done, 2026-11-30, 2026-12-13
    CU-01 cierre funcional (#106, PR #108)   :done, 2026-12-04, 2026-12-08
    Alerta de CU-24 (#110, PR #111)          :done, 2026-12-05, 2026-12-07
    Testing ISO 25010 y JaCoCo (#69)         :done, 2026-12-04, 2026-12-11
    Diagramas por módulo (#98-#103)          :done, 2026-12-04, 2026-12-09
    Visual Paradigm (#70)                    :done, 2026-12-01, 2026-12-11
    Especificación de los 24 CU (#104)       :done, 2026-12-04, 2026-12-11
    Manual, horas y autoevaluación (#71)     :done, 2026-12-04, 2026-12-12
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
    Memoria PDF Moodle y Parte Testing (#79) :crit, 2026-12-13, 2026-12-15
    Entrega final                            :milestone, crit, 2026-12-15, 0d
```

### Las 6 tarjetas abiertas (`5` issues en curso/revisión · `1` PR de release en revisión)

| Tarjeta | Qué es | Responsable(s) | Estado | Prioridad | Inicio → Entrega |
| :--- | :--- | :--- | :---: | :---: | :---: |
| [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133) | Corte final `release/v1.0.0` → `main` (`12` `pom.xml` en `1.0.0`, `D-061`), aprobada por `@marcoss66` y fusionada; release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) publicada | `@jorgeeprado` | Done | Alta | 12/12 → 12/12 |
| [PR #135](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/135) | `main` como rama por defecto tras `v1.0.0` (`D-062`, solo documentación) | `@jorgeeprado` | In Review | Alta | 12/12 → 13/12 |
| [PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134) | Retrofusión `main` → `develop` tras `v1.0.0` (se fusiona después de la #135; luego se cierra `#72`) | `@jorgeeprado` | In Review | Alta | 12/12 → 13/12 |
| [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72) | It. N.5: rama `release/v1.0.0`, versiones Maven a `1.0.0`, PR a `main`, tag/Release `v1.0.0` y retrofusión a `develop` | `@jorgeeprado` | In Review | Alta | 04/12 → 13/12 |
| [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76) | Entrega 2 · Pareja 1: los tres pasos hechos ([actas nº 9, 12 y 14](Actas-de-reuniones)); P2 en `main` ([PR #8](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/8), 11/12); lista para cerrar el 15/12 | `@jorgeeprado`, `@carldm011` | In Review | Crítica | 01/12 → 14/12 |
| [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77) | Entrega 2 · Pareja 2: los tres pasos hechos ([actas nº 10, 15 y 17](Actas-de-reuniones); P3 en `main` [PR #6](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/pull/6), 11/12). Invitación enviada a Carmen en P2 confirmada por Pablo (pendiente de aceptar) | `@pedrodlafuente`, `@PabloSanchezOr` | In Progress | Crítica | 01/12 → 14/12 |
| [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) | Entrega 2 · Equipo 3: los tres pasos y todas las casillas completados ([actas nº 11, 13 y 16](Actas-de-reuniones); P1 en `main` PR #4, issue #2 cerrada; modelo IA `Claude Opus y Sonnet` confirmado), lista para cerrar el 15/12 | `@javiglr`, `@marcoss66`, `@Neesii` | In Progress | Crítica | 01/12 → 14/12 |
| [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) | Entrega 2 · Cierre: memoria única PDF (`52` págs.) y ZIP actualizados en `docs/entregas/entrega-2/` ([PR #127](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/127) y [PR #128](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/128)); pendiente subida a Moodle y correo final el 15/12 | `@jorgeeprado` | In Progress | Crítica | 13/12 → **15/12** |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="28" align="absmiddle" alt=""> 4. Hitos y releases

| Hito | Estado | Issues | Detalle |
| :--- | :---: | :---: | :--- |
| [`v0.1.0` · Hito 0](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) | ✅ Cerrado | 1 / 1 | Iteración 0. Sin release publicada (`D-045`): queda consolidada en `v0.4.0` |
| [`v0.2.0` · Hito 1](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/2) | ✅ Cerrado (05/12) | 4 / 4 | Oleada 1 (`CU-12`, `CU-14`, `CU-17`, `CU-18`). `CU-17` se integró con la [PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96) el 03/12. Sin release (`D-045`) |
| [`v0.3.0` · Hito 2](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/3) | ✅ Cerrado (05/12) | 8 / 8 | Oleada 2 (`CU-01`, `CU-06`, `CU-07`, `CU-08`, `CU-13`, `CU-15`). El cierre funcional de `CU-01` se completó el 05/12 con la [PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108) ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)). Sin release (`D-045`) |
| [`v0.4.0` · Hito 3](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/4) | ✅ Cerrado y publicado | 7 / 7 | Única release en `main`: [**`v0.4.0`**](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (PR #82, `97ea2ca`, 30/11) y apertura de `0.5.0-SNAPSHOT` en `develop` (PR #83) |
| [`v1.0.0` · Hito final](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/5) | 🟡 `v1.0.0` publicada, hito abierto hasta el 15/12 | 21 / 26 issues | Cerradas la Oleada 4, `CU-01` ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)), las iteraciones N.1–N.4 ([#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68)–[#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71), [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104)), la alerta de `CU-24` ([#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)) y los diagramas por módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)) (`70` elementos cerrados entre issues y PRs, con la release [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133)). Abiertas: [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72) (retrofusión en [PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134)) y [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79) (Entrega 2 `15/12`) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="28" align="absmiddle" alt=""> 5. Cómo mantener el tablero al día

1. Toda issue nueva entra en el proyecto con **prioridad**, **fecha de inicio** y **fecha de entrega**.
2. Al crear la rama, la tarjeta pasa a **In Progress**; al abrir la PR, a **In Review**.
3. Al fusionar una PR con `Closes #N`, la issue se cierra y la tarjeta pasa sola a **Done**. Con `Ref #N` la issue sigue abierta: hay que moverla a mano cuando el trabajo termine.
4. Si una tarjeta acaba en *Done* con la issue abierta, se devuelve a su columna (así pasó con #69 el 05/12).
