# ⚙️ Plan de Gestión de la Configuración (SCMP)

> **Estándar de referencia:** IEEE 828-2012 · **Metodología:** Proceso Unificado de Desarrollo (PUD) & Spec-Driven Development (SDD)  
> **Grupo:** `3B2.02` · **Repositorio:** [`jorgeeprado/2026-ISO2-3B2.02`](https://github.com/jorgeeprado/2026-ISO2-3B2.02)

---

## 1. Introducción, Propósito y Alcance
Este plan establece la guía para gestionar la configuración del **Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM**, garantizando la integridad del producto, la trazabilidad de requisitos y el control de cambios desde la fase de Inicio (**Iteración 0**) hasta la fase de Transición (**Iteración N**, entrega final del **15 de diciembre de 2026**).

---

## 2. Elementos de Configuración Controlados (CI)
Se someten a control de configuración y trazabilidad en GitHub:
1. **Documentación y Gestión:** Actas de reuniones, matrices de requisitos/casos de uso, hojas de imputación de horas, modelos Visual Paradigm (`.vpp` / UML exportado) y Manual de Usuario.
2. **Guardarraíles SDD para agentes de IA:** `README.md`, `CONTEXT.md`, `DECISIONS.md`, `PLAN.md` y plantillas `.github/ISSUE_TEMPLATE/`.
3. **Código Fuente y Construcción:** `pom.xml` padre, `modulo-common-interfaces/`, `backend/` (7 submódulos de negocio), `frontend/` (Cliente), pruebas unitarias/integración (JUnit 5 + Mockito) y configuraciones JaCoCo / GitHub Actions.

---

## 3. Organización, Autoridades y Responsabilidades
- **Equipo de proyecto (7 integrantes + 1 profesora colaboradora):** Véase el detalle completo en [Equipo y roles](Equipo-y-roles).
- **Autoridad de Gestión de Configuración (CM Authority):** Jorge Prado Novillo (`@jorgeeprado`), responsable de supervisar el repositorio, políticas de ramas, milestones, etiquetas, auditorías de calidad y liberaciones finales.
- **Control de cambios y revisión (*Man-in-the-loop*):**
  - Todo cambio funcional parte de una Issue trazada a un Caso de Uso / Iteración con estimación con y sin IA.
  - Ninguna rama se integra en `develop` ni en `main` sin Pull Request revisada por pares y verificación de compilación/tests (`mvn test`).

---

## 4. Estrategia de Control de Versiones (Git Flow) y SemVer

### 4.1. Política de Ramas
- **`main`:** Aloja únicamente versiones estables y liberaciones consolidadas (`v0.1.0`..`v1.0.0`). **Prohibidos los commits directos.**
- **`develop`:** Rama principal de integración continua donde convergen los Casos de Uso aprobados vía PR.
- **`feature/CUXX-descripcion`:** Ramas creadas desde `develop` para cada Caso de Uso o tarea (`1 RF = 1 CU = 1 Iteración`).
- **`release/vX.Y.Z`:** Rama de estabilización y versionado Maven previa a la fusión en `main`.
- **`hotfix/`:** Correcciones urgentes sobre producción (`main`), con retrofusión a `develop`.

### 4.2. Plan de Versionado Semántico (`SemVer`) y Releases
Alineado con [`PLAN.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md):
- **`v0.1.0` (28/10/2026):** Línea base de Iteración 0 (Milestone [#1](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestone/1) ✅ Cerrado).
- **`v0.2.0` (04/11/2026):** Hito 1 — Oleada 1 (`CU-17`, `CU-18`, `CU-12`, `CU-14`).
- **`v0.3.0` (13/11/2026):** Hito 2 — Oleada 2 / Entrega Bloque 1 (`CU-06`, `CU-07`, `CU-15`, `CU-13`, `CU-01`, `CU-08`).
- **`v0.4.0` (30/11/2026 — Liberada en `main`):** Hito 3 — Oleada 3 (`CU-22`, `CU-10`, `CU-19`, `CU-02`, `CU-09`, `CU-03`). Consolidada mediante rama `release/v0.4.0` → PR [#82](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/82) hacia `main`, limpieza de ficheros residuales de plantilla en `main`, publicación del tag y **[Release `v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0)** (`427/427` tests Maven en verde) y apertura del ciclo `0.5.0-SNAPSHOT` en `develop` (PR [#83](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/83)).
- **`v1.0.0` (15/12/2026):** Hito Final — Oleada 4 (`CU-23`, `CU-24`, `CU-05`, `CU-04`, `CU-20`, `CU-11`, `CU-16`, `CU-21`) + Iteración N (integración E2E, cobertura ≥80%, Visual Paradigm y Manual de Usuario).

---

## 5. Auditorías de Configuración y Mantenimiento
Antes de cada liberación y de la entrega final en `main` se audita:
1. Coherencia entre módulos Maven (`pom.xml`), `modulo-common-interfaces` y ausencia de dependencias cruzadas entre módulos de `backend/` (`RNF-09`).
2. Cumplimiento de pruebas unitarias/integración y umbral **JaCoCo ≥ 80%** (`RNF-10`), ya activo en Módulos 1, 2, 3 (`95,35%`) y 4.
3. Trazabilidad completa: **Acta de reunión → Issue (con etiquetas, milestone y estimación IA/no-IA) → Rama `feature/` → Commits (`#ID`) → Pull Request revisada → [Tablero Kanban y Roadmap](Tablero-Kanban-y-Roadmap) → Wiki actualizada**.
4. Este plan se revisa al cierre de cada fase PUD y cualquier desviación queda registrada en [`DECISIONS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md), en [`DIAGNOSTICO_SESCAM.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DIAGNOSTICO_SESCAM.md) y en las [Actas de reuniones](Actas-de-reuniones).

---

[⬅️ Volver al Índice Principal (Home)](Home)
