# Acta nº 16

**Asistentes:** Javier Gómez-Lobo Ramírez, Marcos Díaz-Pavón Romero, Inés Ballesteros Ontalba (Equipo 3).

**Título:** Entrega 2 · Equipo 3 · Paso 3: pruebas JUnit, Surefire y JaCoCo del Problema 1 (Coste de un aparcamiento)

**Fecha:** 11/12/2026 · **Entrega:** 11/12/2026 · **Estado:** ✅ Validada por el Coordinador

**Versión trazable en repositorio:** [`docs/actas/Acta-16-2026-12-11.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-16-2026-12-11.md)

> Acta registrada el 11/12/2026. El equipo se reunió para hacer este paso, pero no se levantó acta en su momento; las fechas y los datos salen de los commits, las PR, las issues y la wiki del repositorio.

---

## Detalles sobre la reunión

Reunión de trabajo de la **Equipo 3** para el **Paso 3 · JUnit, Surefire y JaCoCo ≥ 80 % (`hotfix` y wiki)** del **Problema 1 · Coste de un aparcamiento** ([repositorio](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1), [wiki](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/wiki), seguimiento en [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78)).

1. **11/12, 17:36–17:37:** Marcos sube a `hotfix` los tests de los apartados 5 a 9, del conversor y de la consola ([`9224656`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/commit/9224656)), y los informes de Surefire y JaCoCo en `target/` ([`0269d8f`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/commit/0269d8f)).
2. **11/12, 18:39:** página «Informe de pruebas» en la wiki del P1: 538 tests en verde, 100 % de instrucciones (422 de 422) y 100 % de ramas (28 de 28).
3. **11/12:** [PR #3](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/pull/3) a `develop` sin `target/`, aprobada por Jorge (18:02) y fusionada por Javier (20:43).

## Entrega

Plazo del grupo para el Paso 3: **14/12/2026**. Entregado el **11/12/2026**, dentro del plazo.

| Qué | Fecha | Evidencia |
| :--- | :---: | :--- |
| Paso 3 terminado | 11/12/2026 · 17:41 | Comentario en [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78); versión [`0269d8f`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/commit/0269d8f) |
| Código y tests en `develop` del P1 | 11/12/2026 · 20:43 | [PR #3](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/pull/3) |

## Captación de errores

- El caso X-01 (de `LocalDateTime.MIN` a `MAX`) no terminaba porque `TarifaEstandar` recorría los días uno a uno. Se abrió la [issue #2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) y se corrigió en `hotfix` con un cambio de 2 líneas ([`7cbe12f`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/commit/7cbe12f)).

## Realización de nuevos compromisos

- Pendiente a 11/12: cerrar la [issue #2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) del P1 y pasar `develop` a `main`.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
