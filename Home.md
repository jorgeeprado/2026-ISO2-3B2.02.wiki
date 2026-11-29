# 📚 Proyecto SESCAM — Ingeniería del Software II (ISO2)

**Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica (SESCAM)**  
**Grado en Ingeniería Informática | Escuela Superior de Informática (UCLM, Ciudad Real) | Curso 2026/27 | Grupo 3B2.02**

Bienvenidos a la Wiki oficial del proyecto. Esta página actúa como **guía de lectura principal** y punto de entrada único hacia toda la documentación de planificación, arquitectura, seguimiento, calidad, configuración y cierre generada durante el Proceso Unificado de Desarrollo (PUD).

---

## 🗂️ Guía de Lectura y Documentación Obligatoria

1. 👥 **[Equipo y roles](Equipo-y-roles)**  
   Composición de los 7 integrantes, profesora de prácticas (`CarmenOrmeno`), reparto modular, roles PUD/RADIT y matriz de revisión por pares (*Code Review*).
2. 📅 **[Planificación y ejecución del proyecto](Planificación)**  
   Presupuesto (15.000,00 €), comparativa de esfuerzo con/sin agente de IA (600 h vs 1.420 h), calendario de liberaciones SemVer (`v0.1.0` a `v1.0.0`) y desglose de las 26 iteraciones.
3. 🔍 **[Requisitos y casos de uso](Requisitos-y-casos-de-uso)**  
   Actores del sistema, Reglas de Negocio (`RN-01` a `RN-08`), Requisitos No Funcionales ISO/IEC 25010 (`RNF-01` a `RNF-11`) y matriz completa de trazabilidad de los **24 Casos de Uso** con código, Issues y Pull Requests.
4. ⚙️ **[Gestión de Configuración (SCMP)](Gestión-de-Configuración)**  
   Plan conforme a IEEE 828-2012, estrategia Git Flow (`main`, `develop`, `feature/`, `release/`, `hotfix/`), plan de versiones SemVer, responsabilidades y auditorías de configuración.
5. ⚖️ **[Decisiones de Arquitectura y Diseño (ADR)](Decisiones)**  
   Resumen e índice de las decisiones arquitectónicas `D-001` a `D-033` y enlace al registro completo en el repositorio.
6. 📝 **[Actas de las reuniones de coordinación](Actas-de-reuniones)**  
   Índice histórico de todas las reuniones, decisiones, incidencias detectadas y compromisos trazables (`Acta nº 1` a `Acta nº 7`).
7. 📘 **[Guía de Buenas Prácticas y Flujo Git](Guia-Buenas-Practicas-y-Flujo-Git)**  
   Directrices técnicas del equipo: aislamiento de contratos (`modulo-common-interfaces`), persistencia, trazabilidad en GitHub, modelado en Visual Paradigm y calendario hacia la entrega final del 15/12/2026.
8. 🧠 **[Autoevaluación y experiencia](Autoevaluación-y-experiencia)**  
   Valoración individual y autocrítica de cada uno de los 7 miembros sobre su aprendizaje, el trabajo en equipo y la experiencia crítica con agentes de IA (AI4SE).
9. 🧪 **[Parte Testing (Entrega 2 — 15/12/2026)](Parte-Testing)**  
   Reparto por parejas/equipos, matriz rotativa de pasos (Maven, casos de prueba PDF y JUnit/JaCoCo ≥ 80% en `hotfix`) y enlaces a los repositorios `ISO2-2026-Grupo3B2.02-Testing-P1..P3`.

---

## 📂 Documentación Guardarraíl y Artefactos del Repositorio (`develop`)

- 📄 **[README.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/README.md)** — Visión general, árbol Cliente-Servidor (`modulo-common-interfaces`, `backend/`, `frontend/`) y comandos Maven.
- 📄 **[CONTEXT.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/CONTEXT.md)** — Contexto hospitalario SESCAM, catálogo de actores, `RN-01..08` y `RNF-01..11`.
- 📄 **[DECISIONS.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md)** — Registro completo de Architecture Decision Records (`D-001` a `D-033`).
- 📄 **[PLAN.md](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md)** — Planificación PUD detallada, oleadas funcionales y estimación económica.
- 🎫 **[Issues](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues)** · 🔀 **[Pull Requests](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pulls)** · 🎯 **[Milestones](https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestones)**
- 📐 **Modelado Visual Paradigm (`.vpp` / UML), Hojas de Imputación de Horas y Manual de Usuario:** Planificados en las Issues [#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70) y [#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71) (Fase de Transición — Iteración N).

---

## 🏗️ Arquitectura y Tecnologías
- **Stack Base:** Java 17 LTS, Apache Maven 3.8+ (proyecto multimódulo Cliente-Servidor con 11 artefactos en el reactor), JUnit 5 (`5.10.2`), Mockito (`5.11.0`) y JaCoCo (`0.8.12`, umbral ≥ 80%).
- **Desacoplamiento estricto (RNF-09 / RNF-11):** La capa Cliente (`frontend`) y los 7 módulos de negocio de `backend/` dependen exclusivamente de `modulo-common-interfaces`.
- **Control de Versiones y Releases:** Estrategia **Git Flow** con integración continua vía *Pull Requests* hacia `develop` y liberaciones estables hacia `main` bajo **Semantic Versioning** (`v0.1.0` a `v1.0.0`).
