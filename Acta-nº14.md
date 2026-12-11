# Acta nº 14

**Asistentes:** Jorge Prado Novillo, Carlos de la Dueña Marques (Pareja 1).

**Título:** Entrega 2 · Pareja 1 · Paso 3: pruebas JUnit, Surefire y JaCoCo del Problema 2 (Tipología de beca)

**Fecha:** 08/12/2026 · **Entrega:** 08/12/2026 · **Estado:** ✅ Validada por el Coordinador

**Versión trazable en repositorio:** [`docs/actas/Acta-14-2026-12-08.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-14-2026-12-08.md)

> Acta registrada el 11/12/2026. El equipo se reunió para hacer este paso, pero no se levantó acta en su momento; las fechas y los datos salen de los commits, las PR, las issues y la wiki del repositorio.

---

## Detalles sobre la reunión

Reunión de trabajo de la **Pareja 1** para el **Paso 3 · JUnit, Surefire y JaCoCo ≥ 80 % (`hotfix` y wiki)** del **Problema 2 · Tipología de beca** ([repositorio](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2), [wiki](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/wiki), seguimiento en [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)).

1. **07/12 (noche):** rama `hotfix` con Maven Wrapper, Surefire, JaCoCo (umbral del 80 %) y `mvn site`, una clase común que compara con las tablas del PDF y el test de la consola.
2. **08/12:** revisión y aprobación de la [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) del Equipo 3 (`NaN`), que fusiona Carlos.
3. **08/12, 19:15–19:19:** tests de combinatoria, *each use*, *pairwise*, cobertura de decisiones y MC/DC, e informes de Surefire y JaCoCo versionados en `target/` ([`c9ecca9`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/commit/c9ecca9)).
4. **08/12, 20:21:** página «Informe de pruebas» en la wiki del P2: 490 tests en verde, 97,9 % de instrucciones y 100 % de ramas.
5. **10/12:** [PR #5](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/5) para llevar a `develop` el código y los tests sin `target/`; se fusiona el 11/12.

## Entrega

Plazo del grupo para el Paso 3: **14/12/2026**. Entregado el **08/12/2026**, dentro del plazo.

| Qué | Fecha | Evidencia |
| :--- | :---: | :--- |
| Paso 3 terminado | 08/12/2026 · 19:22 | Comentarios en [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76) y [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79); versión [`c9ecca9`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/commit/c9ecca9) |
| Código y tests en `develop` del P2 | 11/12/2026 · 20:43 | [PR #5](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/5) |

## Realización de nuevos compromisos

- Pendiente a 11/12: pasar `develop` a `main` en el repositorio del P2.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
