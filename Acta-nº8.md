# Acta nº 8

**Asistentes:** Jorge Prado Novillo, Javier Gómez-Lobo Ramírez, Marcos Díaz-Pavón Romero, Carlos de la Dueña Marques *(validada por el Coordinador tras revisión asíncrona del equipo)*.

**Título:** Revisión de la profesora (`03/12/2026`), desviaciones del SCMP (`D-044`–`D-046`), CI en `develop`, protección de ramas y plan de cierre `v1.0.0`

**Fecha:** 03/12/2026

**Versión trazable en repositorio:** [`docs/actas/Acta-08-2026-12-03.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/docs/diagramas-arquitectura-y-acta8/docs/actas/Acta-08-2026-12-03.md) *(en revisión mediante PR #95)*

---

## Detalles sobre la reunión / revisión

Tras la revisión oficial del repositorio por parte de la profesora (`CarmenOrmeno`, `03/12/2026`) y las integraciones realizadas entre el `01/12` y el `03/12/2026`, se adoptan y documentan formalmente los siguientes puntos:

1. **Revisión de la profesora (`03/12/2026`) y desviaciones del SCMP:**
   - **Integración continua (`D-044`):** El repositorio no tuvo CI desde el inicio (`05/10/2026`) hasta el `03/12/2026`. La verificación dependía de que cada integrante lanzara `mvn` en local, aunque el SCMP exige compilación y tests en cada PR. Se añadió `.github/workflows/maven.yml` (*"Build con Maven"*, Java 17, `mvn -B verify`) junto a JaCoCo en los módulos que faltaban mediante la **PR #92**, aprobada por Marcos (`@marcoss66`). Hay CI activo desde el `03/12/2026` a las `~20:50` (`700e643`), verificando `560/560` tests en verde. `develop` y `main` quedan protegidas en *Settings > Rules > Rulesets* (`Proteger main y develop`): hace falta el check `build` en verde y **1 aprobación** (*Dismiss stale approvals* activo y sin bypass).
   - **Releases (`D-045`):** Las releases `v0.1.0` (`28/10/2026`), `v0.2.0` (`04/11/2026`) y `v0.3.0` (`13/11/2026`) no se publicaron. Por indicación de la profesora, no se crean a posteriori y quedan registradas como desviación en `DECISIONS.md` (`PR #93`), `PLAN.md` y en [Gestión de Configuración](Gestión-de-Configuración).
   - **Aprobación y plantilla de PR (`D-046`):** Hasta el `03/12/2026` casi ninguna PR tenía aprobación registrada en GitHub. Desde la PR #92, toda PR la aprueba alguien distinto del autor (incluidas las de Jorge), indica qué hizo la IA y qué revisaron los humanos en `.github/pull_request_template.md`, enlaza su issue con `Closes #N` / `Ref #N` y mueve la tarjeta del tablero al terminar.

2. **Integraciones completadas en `develop` (`01/12` – `03/12`):**
   - `CU-21` (`PR #87`), `CU-04` (`PR #88`, `PR #90`, `PR #91` / `D-042`, `D-043`) y `CU-20` (`PR #74` con adaptadores externos y JaCoCo en Módulo 5), quedando **`22/24` Casos de Uso completados** en `develop`.
   - Diagramas PlantUML detallados de `CU-04` (`docs/diagramas/modulo-notificaciones-calidad/`) y del Módulo 7 completo `CU-11`, `CU-16`, `CU-21` (`docs/diagramas/modulo-analitica-estadisticas/`, `PR #94`).
   - Fase 1 global generada en Visual Paradigm 18.1 (`SESCAM.vpp`) y exportada en `.puml`/`.png` bajo `docs/diagramas/00-casos-uso/` y `docs/diagramas/01-diseno/` (`174` tipos Java reales, **PR #95** con check `build` en verde a la espera de *Approve*).

---

## Pendiente para todo el equipo hasta el 15/12/2026

- **Autoevaluaciones en la Wiki:** Completar la propia en [Autoevaluación y experiencia](Autoevaluación-y-experiencia) (actualmente pendiente en 6 de los 7 integrantes).
- **Diagramas de análisis, diseño, secuencia y estados restantes (`#70`):** Completar los `.puml` detallados por Caso de Uso en **Módulos 1, 2, 3 (Jorge), 4 (`CU-02`, `CU-24`, análisis de `CU-04` y actualización `D-043`), 5 y 6**, además de las máquinas de estados y la consolidación final en `SESCAM.vpp`.
- **Pruebas y calidad documental (`S.04.01` / `S.04.02`):** Mantener actualizada la página [Informes de pruebas](Informes-de-pruebas) con la tabla de diseño de casos (técnicas y estrategia de combinación) y métricas Surefire/JaCoCo tras el cierre de `CU-01`, `CU-17` y `PR #84` (`#68`, E2E).

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
