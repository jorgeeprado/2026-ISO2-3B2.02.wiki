<p align="center"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/banner-sescam.svg" width="100%" alt="SESCAM: Sistema Integral de Radiodiagnóstico e Imagen Médica. Ingeniería del Software II, grupo 3B2.02, ESI Ciudad Real (UCLM), curso 2026/27"></p>

# 📚 Proyecto SESCAM — Ingeniería del Software II (ISO2)

**Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica (SESCAM)**  
**Grado en Ingeniería Informática | Escuela Superior de Informática (UCLM, Ciudad Real) | Curso 2026/27 | Grupo 3B2.02**

Bienvenidos a la Wiki oficial del proyecto. Esta página actúa como **guía de lectura principal** y punto de entrada único hacia toda la documentación de planificación, arquitectura, seguimiento, calidad, configuración y cierre generada durante el Proceso Unificado de Desarrollo (PUD).

---

## 📊 Acceso Rápido: Tablero Kanban, Roadmap y Última Release (`v0.4.0`)

- 📋 **[Tablero Kanban del Proyecto (GitHub Projects)](https://github.com/users/jorgeeprado/projects/1/views/1)** · 🗺️ **[Roadmap Temporal (hasta 15/12/2026)](https://github.com/users/jorgeeprado/projects/1/views/5)** · 📦 **[Backlog (45 issues)](https://github.com/users/jorgeeprado/projects/1/views/2)** · 👥 **[Team items](https://github.com/users/jorgeeprado/projects/1/views/3)** · 🙋 **[My items](https://github.com/users/jorgeeprado/projects/1/views/4)**
- 📖 **[Ver resumen visual del Tablero Kanban, Roadmap y Releases en la Wiki](Tablero-Kanban-y-Roadmap)**
- 🚀 **Última Release estable en `main`:** **[`v0.4.0` — Hito 3 (PR #82)](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0)** (`427/427` tests Maven en verde, Módulo 3 completo al 100% con JaCoCo `95,35%`, sin interfaz web aún). **`develop` (`04/12/2026`):** `CU-17` ya integrada mediante **[PR #96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96)**.
- 🌐 **Integración E2E y Portal Web (`v1.0.0`, integrada en `develop` el 04/12):** **[PR #84 (`#68`)](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84)** — `SescamBackendGateway` cableado a los 7 módulos + `SescamWebPortalServer` (`http://127.0.0.1:8080`) + `integracion-e2e` (`599` tests Maven en verde). 👉 **[Ver guía paso a paso de arranque y demo Web](Demo-Web-y-Ejecucion)**
- 📦 **Modelado UML, Entregas PDF y Evidencias Visuales:** 👉 **[Entregas y Evidencias (`docs/entregas/`, `docs/diagramas/`, `docs/imagenes/`)](Entregas-y-Evidencias)**

---

## 🗂️ Guía de Lectura y Documentación Obligatoria

0. 📊 **[Tablero Kanban, Roadmap y Releases](Tablero-Kanban-y-Roadmap)**  
   Enlaces directos a las 5 vistas de GitHub Projects (`Tablero Kanban`, `Roadmap`, `Backlog`, `Team items`, `My items`), diagramas visuales de estado/cronograma y trazabilidad de la Release `v0.4.0` en `main`.
0b. 🌐 **[Demo Web Cliente-Servidor y Guía de Ejecución](Demo-Web-y-Ejecucion)**  
   Instrucciones paso a paso para levantar el Portal Web interactivo (`http://127.0.0.1:8080`), datos precargados y endpoints `/api/*` incluidos en la PR #84 (`Iteración N.1` / `v1.0.0`).
0c. 📦 **[Entregas, Modelado y Evidencias Visuales](Entregas-y-Evidencias)**  
   Repositorio separado de PDFs oficiales (**Entrega 1** y **Entrega 2**), galería de capturas (`docs/imagenes/`) e inventario completo de los `35` diagramas UML en Visual Paradigm (`SESCAM.vpp`), `.puml` y `.png`.
1. 👥 **[Equipo y roles](Equipo-y-roles)**  
   Composición de los 7 integrantes, profesora de prácticas (`CarmenOrmeno`), reparto modular, roles PUD/RADIT y matriz de revisión por pares (*Code Review*).
2. 📅 **[Planificación y ejecución del proyecto](Planificación)**  
   Presupuesto (15.000,00 €), comparativa de esfuerzo con/sin agente de IA (600 h vs 1.420 h), calendario de liberaciones SemVer (`v0.1.0` a `v1.0.0`) y desglose de las 26 iteraciones.
3. 🔍 **[Requisitos y casos de uso](Requisitos-y-casos-de-uso)**  
   Actores del sistema, Reglas de Negocio (`RN-01` a `RN-08`), Requisitos No Funcionales ISO/IEC 25010 (`RNF-01` a `RNF-11`) y matriz completa de trazabilidad de los **24 Casos de Uso** con código, Issues y Pull Requests.
4. ⚙️ **[Gestión de Configuración (SCMP)](Gestión-de-Configuración)**  
   Plan conforme a IEEE 828-2012, estrategia Git Flow (`main`, `develop`, `feature/`, `release/`, `hotfix/`), plan de versiones SemVer, responsabilidades y auditorías de configuración.
5. ⚖️ **[Decisiones de Arquitectura y Diseño (ADR)](Decisiones)**  
   Resumen e índice de las decisiones arquitectónicas `D-001` a `D-046` y enlace al registro completo en el repositorio.
6. 📝 **[Actas de las reuniones de coordinación](Actas-de-reuniones)**  
   Índice histórico de todas las reuniones, decisiones, incidencias detectadas y compromisos trazables (`Acta nº 1` a `Acta nº 8`).
7. 📘 **[Guía de Buenas Prácticas y Flujo Git](Guia-Buenas-Practicas-y-Flujo-Git)**  
   Directrices técnicas del equipo: aislamiento de contratos (`modulo-common-interfaces`), persistencia, trazabilidad en GitHub, modelado en Visual Paradigm y calendario hacia la entrega final del 15/12/2026.
8. 🧠 **[Autoevaluación y experiencia](Autoevaluación-y-experiencia)**  
   Valoración individual y autocrítica de cada uno de los 7 miembros sobre su aprendizaje, el trabajo en equipo y la experiencia crítica con agentes de IA (AI4SE).
9. 📊 **[Informes de pruebas, Casos y Cobertura (S.04.02)](Informes-de-pruebas)**  
   Resultados reales de **Maven Surefire (`560/560` tests)** y **JaCoCo (`90,39 %` agregado en módulos con lógica)** ejecutados por CI (*Build con Maven*), junto con la tabla de diseño de casos (técnicas y estrategia de combinación).
10. 🧪 **[Parte Testing (Entrega 2 — 15/12/2026)](Parte-Testing)**  
   Reparto por parejas/equipos, matriz rotativa de pasos (Maven, casos de prueba PDF y JUnit/JaCoCo ≥ 80% en `hotfix`) y enlaces a los repositorios `ISO2-2026-Grupo3B2.02-Testing-P1..P3`.

---

## 📂 Documentación Guardarraíl y Artefactos del Repositorio (`develop`)

- 📄 **[README.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/README.md)** — Visión general, árbol Cliente-Servidor (`modulo-common-interfaces`, `backend/`, `frontend/`) y comandos Maven.
- 📄 **[CONTEXT.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/CONTEXT.md)** — Contexto hospitalario SESCAM, catálogo de actores, `RN-01..08` y `RNF-01..11`.
- 📄 **[DECISIONS.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md)** — Registro completo de Architecture Decision Records (`D-001` a `D-046`).
- 📄 **[DIAGNOSTICO_SESCAM.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DIAGNOSTICO_SESCAM.md)** — Auditoría integral SCMP, trazabilidad de los 24 CUs y hoja de ruta al 15/12.
- 📄 **[PLAN.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md)** — Planificación PUD detallada, oleadas funcionales y estimación económica.
- 🎫 **[Issues](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues)** · 🔀 **[Pull Requests](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pulls)** · 🎯 **[Milestones](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestones)** · 🏷️ **[Releases](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases)** · ⚙️ **[Actions CI](https://github.com/jorgeeprado/2026-ISO2-3B2.02/actions)**
- 📐 **Modelado UML (`docs/diagramas/`):** Módulo 4 (`CU-04`, `PR #88`), Módulo 7 (`CU-11`, `CU-16`, `CU-21`, `PR #94`), **Fase 1 Global** (`12` diagramas en [PR #95](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/95)) y **Fase 2** (`7` máquinas de estados en `02-estados/` + `16` diagramas del Módulo 3 en [`docs/diagramas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas), `35` diagramas totales en `SESCAM.vpp`); entregas PDF en [`docs/entregas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas) y capturas en [`docs/imagenes/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/imagenes); Manual e Imputación en [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71).

---

## 🏗️ Arquitectura y Tecnologías
- **Stack Base:** Java 17 LTS, Apache Maven 3.8+ (proyecto multimódulo Cliente-Servidor con 12 artefactos en el reactor tras PR #84), JUnit 5 (`5.10.2`), Mockito (`5.11.0`) y JaCoCo (`0.8.12`, umbral ≥ 80%).
- **Desacoplamiento estricto (RNF-09 / RNF-11):** La capa Cliente (`frontend`) y los 7 módulos de negocio de `backend/` dependen exclusivamente de `modulo-common-interfaces`.
- **Control de Versiones y Releases:** Estrategia **Git Flow** con integración continua vía *Pull Requests* hacia `develop` y liberaciones estables hacia `main` bajo **Semantic Versioning** (`v0.1.0` a `v1.0.0`).
