# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/git.svg" width="34" align="absmiddle" alt=""> Plan de Gestión de la Configuración (SCMP)

> **Estándar de referencia:** IEEE 828-2012 · **Metodología:** Proceso Unificado de Desarrollo (PUD) & Spec-Driven Development (SDD)  
> **Grupo:** `3B2.02` · **Repositorio:** [`jorgeeprado/2026-ISO2-3B2.02`](https://github.com/jorgeeprado/2026-ISO2-3B2.02)

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/documento.svg" width="28" align="absmiddle" alt=""> 1. Introducción, Propósito y Alcance
Este plan establece la guía para gestionar la configuración del **Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM**, garantizando la integridad del producto, la trazabilidad de requisitos y el control de cambios desde la fase de Inicio (**Iteración 0**) hasta la fase de Transición (**Iteración N**, entrega final del **15 de diciembre de 2026**).

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/carpeta.svg" width="28" align="absmiddle" alt=""> 2. Elementos de Configuración Controlados (CI)
Se someten a control de configuración y trazabilidad en GitHub:
1. **Documentación y Gestión:** Actas de reuniones, matrices de requisitos/casos de uso, hoja de imputación de horas ([`docs/imputaciones-horas-3B2.02.xlsx`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.xlsx) / `.csv`), modelos Visual Paradigm (`.vpp` / UML exportado) y Manual de Usuario.
2. **Guardarraíles SDD para agentes de IA:** [`AGENTS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/AGENTS.md), `README.md`, `CONTEXT.md`, `DECISIONS.md`, `PLAN.md` y plantillas `.github/ISSUE_TEMPLATE/` y `.github/pull_request_template.md`.
3. **Código Fuente y Construcción:** `pom.xml` padre, `modulo-common-interfaces/`, `backend/` (7 submódulos de negocio), `frontend/` (Cliente), pruebas unitarias/integración (JUnit 5 + Mockito) y configuraciones JaCoCo / GitHub Actions.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="28" align="absmiddle" alt=""> 3. Organización, Autoridades y Responsabilidades
- **Equipo de proyecto (7 integrantes + 1 profesora colaboradora):** Véase el detalle completo en [Equipo y roles](Equipo-y-roles).
- **Autoridad de Gestión de Configuración (CM Authority):** Jorge Prado Novillo (`@jorgeeprado`), responsable de supervisar el repositorio, políticas de ramas, milestones, etiquetas, auditorías de calidad y liberaciones finales.
- **Control de cambios y revisión (*Man-in-the-loop*):**
  - Todo cambio funcional parte de una Issue trazada a un Caso de Uso / Iteración con estimación con y sin IA.
  - Desde la **PR #92 (`03/12/2026`, `D-044`)**, la verificación automática se ejecuta mediante **GitHub Actions** ([`.github/workflows/maven.yml`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/workflows/maven.yml), workflow *Build con Maven*, Java 17, `mvn -B verify`) en cada `push` y `Pull Request` hacia `develop` y `main`. *(El periodo sin CI del `05/10/2026` al `03/12/2026` queda registrado como desviación en `D-044`.)*
  - El repositorio protege `develop` y `main` mediante el Ruleset `Proteger main y develop`: ninguna rama se fusiona sin el check `build` en verde ni sin **1 aprobación (`Review > Approve`) de un integrante distinto del autor** (`D-046`); un *push* nuevo anula las aprobaciones anteriores (*Dismiss stale approvals*) y no hay *bypass*, cumplimentando [`.github/pull_request_template.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/pull_request_template.md) (resumen, `Closes #N`, qué hizo la IA y qué revisaron los humanos).

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/git.svg" width="28" align="absmiddle" alt=""> 4. Estrategia de Control de Versiones (Git Flow) y SemVer

### 4.1. Política de Ramas
- **`main` (rama por defecto desde el 12/12/2026, `D-062`):** Aloja únicamente versiones estables y liberaciones consolidadas (`v0.4.0` y [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0), publicada el 12/12 con [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133)). **Prohibidos los commits directos.**
- **`develop`:** Rama de integración continua donde convergen los Casos de Uso aprobados vía PR (fue la rama por defecto durante el desarrollo, `D-058`; desde `D-062` hay que elegirla como base al abrir la PR, y `Closes #N` ya no cierra la issue al fusionar aquí).
- **`feature/CUXX-descripcion`:** Ramas creadas desde `develop` para cada Caso de Uso o tarea (`1 RF = 1 CU = 1 Iteración`) con nombres cortos para evitar `MAX_PATH`.
- **`release/vX.Y.Z`:** Rama de estabilización y versionado Maven previa a la fusión en `main`.
- **`hotfix/`:** Correcciones urgentes sobre producción (`main`), con retrofusión a `develop`.
- **Conservación de ramas (`D-058`):** **Las ramas no se borran** tras fusionarlas ni al liberar `v1.0.0`, conservando toda la trazabilidad en remoto.

### 4.2. Plan de Versionado Semántico (`SemVer`) y Releases
Alineado con [`PLAN.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md) y con la desviación registrada en `D-045`:
- **`v0.1.0` (planificada 28/10/2026 — no publicada en GitHub, desviación `D-045`):** Hito 0 planificado (línea base de Iteración 0, Milestone [#1](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) ✅ Cerrado). Consolidada en `v0.4.0`.
- **`v0.2.0` (planificada 04/11/2026 — no publicada en GitHub, desviación `D-045`):** Hito 1 planificado — Oleada 1 (`CU-17`, `CU-18`, `CU-12`, `CU-14`). Consolidada en `v0.4.0` (salvo `CU-17`).
- **`v0.3.0` (planificada 13/11/2026 — no publicada en GitHub, desviación `D-045`):** Hito 2 planificado — Oleada 2 / Entrega Bloque 1 (`CU-06`, `CU-07`, `CU-15`, `CU-13`, `CU-01`, `CU-08`). Consolidada en `v0.4.0` (salvo `CU-01`, cerrado en `develop` el 05/12 con la PR #108 y que se libera en `v1.0.0`).
- **`v0.4.0` (30/11/2026 — Primera Release real liberada en `main`):** Hito 3 — Oleada 3 (`CU-22`, `CU-10`, `CU-19`, `CU-02`, `CU-09`, `CU-03`) más hitos anteriores acumulados. Consolidada mediante rama `release/v0.4.0` → PR [#82](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/82) hacia `main`, publicación del tag y **[Release `v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0)** y apertura del ciclo `0.5.0-SNAPSHOT` en `develop` (PR [#83](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/83)).
- **Ciclo `0.5.0-SNAPSHOT` en `develop` (consolidado directamente en `v1.0.0`, `D-045` / `D-061`):** Oleada 4 completa (`CU-04`, `CU-20`, `CU-21`…), cierre del Módulo 3 (`D-038`), CI y JaCoCo en todos los módulos (`PR #92`), `CU-17` alineado (`PR #96`, `D-047`–`D-050`), integración E2E y Portal Web (`PR #84`, `D-051`), UML Fase 1 y 2 (`PR #95`, `PR #97`), manual de usuario (`PR #105`), cierre de `CU-01` (`PR #108`), diagramas del Módulo 4 (`PR #109`, `D-052`), orden de los envíos al firmar un informe (`PR #111`, `D-053`), cierre del Módulo 2 con RBAC y auditoría (`PR #121`, `D-054`), diagramas por caso de uso de los 7 módulos en Visual Paradigm (`PR #120`, `PR #122`, `PR #123`, `D-055`), consolidación de `SESCAM.vpp` (115 diagramas), actas nº 9–17 y especificación de los 24 CU (`PR #126`, `D-056`, `D-057`), memoria única Testing de 52 págs., `AGENTS.md`, Excel de imputaciones y cambio a `develop` por defecto con preservación de ramas (`D-058`, [PR #128](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/128)), orden determinista M3 (`D-059`, [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129)), estación HIS/RIS (`D-060`, [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130)) y cierre de `#71` (`7/7` horas `240,5 h` y capturas `12/12` en [PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132), `7ff00af`). Conforme a `D-061`, este ciclo converge sin release intermedia en **`v1.0.0`** sin borrar ninguna rama histórica.
- **[`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) (publicada el 12/12/2026 sobre `main` `32bbb38`; entrega final el 15/12/2026):** Oleada 4 + Iteración N completas (`#68`–`#71` cerradas) con los **`12` `pom.xml` en `1.0.0`**, [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133) aprobada por `@marcoss66` y fusionada en `main`. Retrofusionada a `develop` ([PR #134](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/134)) y `#72` cerrada el 12/12.
- **Después de `v1.0.0` (`develop`, 14/12/2026, `D-063`, [PR #137](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/137)):** cada módulo tiene su propio `<version>` y el padre una propiedad por módulo (`common.version`, `citas.version`, …). `develop` vuelve a `-SNAPSHOT`: padre, agregador `backend` y `modulo-notificaciones-calidad` (permisos de la PR #136) en `1.1.0-SNAPSHOT`, y el resto de módulos, `frontend` e `integracion-e2e` en `1.0.1-SNAPSHOT`. `main` se queda en la release `v1.0.0`. Spring Boot solo lo importa el Módulo 4.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/diagnostico.svg" width="28" align="absmiddle" alt=""> 5. Auditorías de Configuración y Mantenimiento
Antes de cada liberación y de la entrega final en `main` se audita (los criterios de calidad y las métricas están en [Gestión de calidad](Gestión-de-Calidad)):
1. Coherencia entre módulos Maven (`pom.xml`), `modulo-common-interfaces` y ausencia de dependencias cruzadas entre módulos de `backend/` (`RNF-09`).
2. Cumplimiento de pruebas unitarias/integración y umbral **JaCoCo ≥ 80%** (`RNF-10`), activo desde `PR #92` en **todos los módulos con lógica de negocio** (`backend/modulo-1..7` y `frontend`) con **`650` tests en verde** mediante CI (`12/12/2026`, `release/v1.0.0` en `1.0.0` sobre `develop` `7ff00af`) (*Build con Maven*), generando únicamente informe informativo en `modulo-common-interfaces` (`D-044`). Véase [Informes de pruebas](Informes-de-pruebas).
3. Trazabilidad completa: **Acta de reunión → Issue (con etiquetas, milestone y estimación IA/no-IA) → Rama `feature/` → Commits (`#ID`) → CI en verde + Pull Request con plantilla IA y `Approve` → [Tablero Kanban y Roadmap](Tablero-Kanban-y-Roadmap) → Wiki actualizada**.
4. Este plan se revisa al cierre de cada fase PUD y cualquier desviación queda registrada en [`DECISIONS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md), en [`DIAGNOSTICO_SESCAM.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DIAGNOSTICO_SESCAM.md) y en las [Actas de reuniones](Actas-de-reuniones).

---

[⬅️ Volver al Índice Principal (Home)](Home)
