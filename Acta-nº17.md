# Acta nº 17

**Asistentes:** Pedro de la Fuente Pintado, Pablo Sánchez Orozco (Pareja 2).

**Título:** Entrega 2 · Pareja 2 · Paso 3: pruebas JUnit, Surefire y JaCoCo del Problema 3 (Riego de invernaderos)

**Fecha:** 11/12/2026 · **Entrega:** 11/12/2026 · **Estado:** ✅ Validada por el Coordinador

**Versión trazable en repositorio:** [`docs/actas/Acta-17-2026-12-11.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-17-2026-12-11.md)

> Acta registrada el 11/12/2026. El equipo se reunió para hacer este paso, pero no se levantó acta en su momento; las fechas y los datos salen de los commits, las PR, las issues y la wiki del repositorio.

---

## Detalles sobre la reunión

Reunión de trabajo de la **Pareja 2** para el **Paso 3 · JUnit, Surefire y JaCoCo ≥ 80 % (`hotfix` y wiki)** del **Problema 3 · Riego de invernaderos** ([repositorio](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3), [wiki](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/wiki), seguimiento en [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77)).

1. **Base:** PDF y CSV de la Pareja 1 ([`adf353c`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/commit/adf353c), 07/12).
2. **11/12, 17:40:** Pedro sube a `hotfix` los tests JUnit de los casos del Paso 2 con la medición de JaCoCo ([`1945949`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/commit/1945949)) y a las 18:43 crea la página «Informe de pruebas».
3. **11/12, 19:19:** tras la revisión de la Pareja 1 (18:02), se añaden `maven-site-plugin`, el `check` de ramas ≥ 0,80 y los nombres de caso en Surefire ([`7eea15b`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/commit/7eea15b)); el informe se completa con capturas, cobertura por clase y uso de IA (20:36–20:49).
4. **11/12:** [PR #5](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/pull/5) a `develop` sin `target/`, aprobada por Pablo y fusionada a las 20:05.
5. **Resultado:** 403 tests en verde, 100 % de instrucciones (551 de 551) y 100 % de ramas (63 de 63). No apareció ningún fallo en el código del Equipo 3.

## Entrega

Plazo del grupo para el Paso 3: **14/12/2026**. Entregado el **11/12/2026**, dentro del plazo.

| Qué | Fecha | Evidencia |
| :--- | :---: | :--- |
| Paso 3 terminado | 11/12/2026 · 18:05 | Comentario en [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77); versión [`1945949`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/commit/1945949) |
| Revisión de la Pareja 1 atendida | 11/12/2026 · 20:17 | Comentario en [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77); versión [`7eea15b`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/commit/7eea15b) |

## Captación de errores

- La revisión de la Pareja 1 (18:02) detectó que faltaban `mvn site`, el umbral de ramas en JaCoCo y los nombres de caso en el informe de Surefire. Se corrigió ese mismo día.

## Realización de nuevos compromisos

- Pendiente a 11/12: pasar `develop` a `main` en el repositorio del P3.
- Pendiente a 11/12: fusionar la [PR #6](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/6) del P2, que añade el uso de IA al README.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
