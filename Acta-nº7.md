# Acta nº 7

**Asistentes:** Jorge Prado Novillo, Javier Gómez-Lobo Ramírez, Carlos de la Dueña Marques, Marcos Díaz-Pavón Romero.

**Título:** Auditoría SCMP y de Issues, estado de Pull Requests, apoyo entre módulos y organización inicial de la Entrega 2 (Testing)

**Fecha:** 30/11/2026

**Faltas de asistencia:** Inés Ballesteros Ontalba, Pedro de la Fuente Pintado, Pablo Sánchez Orozco.

---

## Detalles sobre la reunión

En esta reunión de coordinación se revisó el estado completo del repositorio y de GitHub tras la auditoría integral (`DIAGNOSTICO_SESCAM.md`), y se organizó el sprint hacia la entrega final del **15 de diciembre de 2026**:

1. **Auditoría SCMP, Issues y Tablero Kanban:**
   - Se revisó el diagnóstico completo del repositorio (`DIAGNOSTICO_SESCAM.md`) y la regularización de las 33 Issues en GitHub con sus 21 etiquetas (prioridad, módulo, tipo y fase PUD), sus 5 hitos SemVer (`v0.1.0` a `v1.0.0`) y sus asignaciones al equipo.
   - Se detectó que faltaba por registrar formalmente la Issue de `CU-21` (Javier) pese a estar implementada la lógica en `develop` (PR #36), quedando creada (#66) pendiente de verificación de JaCoCo y modelado.
   - Se acordó mantener el tablero Kanban en GitHub Projects con las 5 columnas del ciclo de vida (`Product Backlog`, `Ready`, `In Progress`, `In Review`, `Done`), vistas de `Roadmap`, `Team items`, `My items` y `Backlog`, y fechas de entrega orientadas al **15/12/2026**.

2. **Revisión de Pull Requests abiertas:**
   - **PR #59 (`CU-07`, Inés):** Continúa abierta con conflictos contra `develop` (solapamiento con `CU-05` / PR #60). Debe ser resuelta por su autora antes de poder aprobar el merge.
   - **PR #74 (`CU-20`, Carlos):** Subida para revisión por pares; se detectó que parte de una rama previa a la reestructuración Cliente-Servidor (PR #58), por lo que presenta conflictos al ubicar archivos fuera de `backend/modulo-usuarios-seguridad/`. Se mantiene la Issue #65 abierta y en `In Review` hasta su alineación y merge.

3. **Reparto de apoyo en Casos de Uso y Visual Paradigm:**
   - **Javier (`@javiglr`)** y **Marcos (`@marcoss66`)**, con sus módulos prácticamente cerrados (salvo `CU-04` y validación JaCoCo de `CU-21`), se ofrecieron a asumir o apoyar casos de uso pendientes de compañeros para equilibrar la carga antes del 15/12.
   - Respecto a **Visual Paradigm (`.vpp`)**, se repasaron incidencias previas de licencia/compatibilidad entre versiones (18.0 vs 18.1) y se acordó consultar en la próxima sesión de laboratorio si se requieren diagramas de secuencia adicionales aparte de los casos de uso y clases.

4. **Planteamiento inicial de la Entrega 2 (Segundo Ejercicio de Teoría y Prácticas — 15/12/2026):**
   - Se analizó el enunciado de la Entrega 2 (3 problemas en proyectos Maven independientes `ISO2-2026-Grupo3B2.02-Testing-P1..P3` con JUnit, JaCoCo ≥ 80% y Surefire, PDFs teóricos + ZIP en Campus Virtual, rama `develop` para código, rama `hotfix` para tests y sección `Parte Testing` en la Wiki).
   - Se definió la distribución inicial en **3 equipos** (dos parejas y un grupo de 3 personas al ser 7 integrantes):
     - **Pareja 1:** Jorge Prado y Carlos de la Dueña.
     - **Pareja 2:** Pedro de la Fuente y Pablo Sánchez.
     - **Equipo 3:** Javier Gómez-Lobo, Marcos Díaz-Pavón e Inés Ballesteros.
   - Se dejaron creadas las tareas iniciales en el Backlog y la página [Parte Testing](Parte-Testing) para detallar su arranque en la próxima reunión de esta semana.

---

## Ruegos y preguntas

- ¿Es necesario añadir diagramas de secuencia u otros diagramas UML concretos en Visual Paradigm para la entrega final? *(Se acuerda preguntarlo al profesor en la clase/laboratorio siguiente).*
- ¿Cómo se coordina el apoyo de los compañeros que ya han terminado sus casos de uso? *(Al finalizar cada módulo, se comunicará al equipo para reasignar tareas abiertas del backlog).*

---

## Realización de nuevos compromisos

- **Jorge (`@jorgeeprado`):** Integrar `DIAGNOSTICO_SESCAM.md` vía Pull Request (#75) hacia `develop`, dejar configuradas las vistas del tablero Kanban (`Tablero Kanban`, `Backlog`, `Roadmap`, `Team items`, `My items`), publicar esta acta y preparar la sección [Parte Testing](Parte-Testing); continuar con `CU-09` (#62) y `CU-03` (#63).
- **Carlos (`@carldm011`):** Alinear la rama de la PR #74 (`CU-20`, Issue #65) con la estructura `backend/modulo-usuarios-seguridad/` para permitir su revisión y merge, y coordinarse con Jorge como Pareja 1 para la Entrega 2.
- **Marcos (`@marcoss66`):** Completar `CU-04` (#64) y apoyar en casos de uso pendientes tras su cierre.
- **Javier (`@javiglr`):** Verificar JaCoCo ≥ 80% en `modulo-analitica-estadisticas` para cerrar `CU-21` (#66) y apoyar en tareas pendientes del equipo.
- **Inés (`@Neesii`):** Resolver los conflictos de la PR #59 (`CU-07`, Issue #20) contra `develop`.
- **Todo el equipo:** Convocar la próxima reunión semanal para arrancar la implementación y documentación de la Entrega 2 (repositorios `Testing-P1..P3`), completar el modelado `.vpp` en Visual Paradigm y enseñar el avance del proyecto en laboratorio.

---

## Captación de errores

- Se detectó conflicto de rutas en la PR #74 (`CU-20`) por haberse creado desde una rama anterior a la reestructuración Cliente-Servidor (`D-032` / PR #58).
- Persiste el conflicto en la PR #59 (`CU-07`) pendiente de resolución por parte de su autora.
- Se constataron problemas de compatibilidad de licencia/instalación en Visual Paradigm entre versiones 18.0 y 18.1 en parte del equipo.

---

## Anexo — Acuerdos registrados el 01/12/2026

Acuerdos que el Coordinador dejó registrados el `01/12/2026`, después de esta reunión y antes del [Acta nº 8](Acta-nº8). No fueron una reunión con asistentes: se adjuntan aquí para conservar su trazabilidad.

1. **Liberación `v0.4.0`:** validada la integración de **CU-09** (PR #80, `D-034`) y **CU-03** (PR #81, `D-035`) en `develop` y `main`: release [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (PR #82, `97ea2ca`) y apertura de `0.5.0-SNAPSHOT` en `develop` (PR #83), con 427 tests en verde.
2. **`D-036` (Gobierno SCMP):** Jorge Prado Novillo queda como Coordinador para Git Flow, aprobación de Pull Requests, releases SemVer y validación de actas.
3. **`D-037` (Prompt Maestro SDD):** prompt común del equipo para los agentes de IA (MVC en 3 capas, JaCoCo ≥ 80 %, suites `*CalidadIso25010Test`, diagramas `.puml` y actualización de `PLAN.md` y `DECISIONS.md`).
4. **Cierres asignados y su estado a 05/12/2026:** Módulo 3 con HCE resiliente (✅ PR #86), `CU-17` (✅ PR #96), `CU-04` (✅ PR #88), `CU-20` (✅ PR #74), `CU-07` (✅ PR #59), CI y JaCoCo en todos los módulos (✅ PR #92), integración E2E (✅ PR #84), `CU-01` (⏳ [#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)) y suites ISO 25010 restantes (⏳ [#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69)).

Versión en el repositorio: [`docs/actas/Acta-07-2026-11-30.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/docs/manual-usuario-y-diagnostico/docs/actas/Acta-07-2026-11-30.md) *(en revisión en la [PR #105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105))*.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
