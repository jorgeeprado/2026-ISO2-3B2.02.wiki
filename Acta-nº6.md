# Acta nº 6

**Asistentes:** Jorge Prado Novillo, Javier Gómez-Lobo Ramírez, Carlos de la Dueña Marques, Pablo Sánchez Orozco, Marcos Díaz-Pavón Romero, Inés Ballesteros Ontalba, Pedro de la Fuente Pintado.

**Título:** Integración de `CU-05` y `CU-24`, Auditoría Integral SCMP/Calidad y Sprint Final hacia el 15/12

**Fecha:** 29/11/2026

**Faltas de asistencia:** ninguna (asisten los 7 integrantes).

**Estado:** ✅ Validada por el Coordinador (Jorge Prado Novillo) el 11/12/2026 · **Versión trazable en repositorio:** [`docs/actas/Acta-06-2026-11-29.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-06-2026-11-29.md)

---

## Detalles sobre la reunión

A 16 días de la entrega final del **15 de diciembre de 2026**, realizamos una auditoría integral del repositorio, GitHub y la Wiki:

1. **Avances integrados en `develop` (`dcc0cdf`):**
   - **PR #60 (`CU-05`, Inés):** Mergeada el 27/11 con tests de dominio, repositorio, controlador y configuración de JaCoCo (≥80%).
   - **PR #61 (`CU-24`, Marcos):** Mergeada el 29/11 (`dcc0cdf`), incorporando `emitirAlertaHallazgoCritico`, endpoint REST, método en `SescamBackendGateway`, Decisión `D-033` y pruebas (alcanzando **410 tests en verde** en todo el reactor).
2. **Normalización SCMP y Wiki:**
   - Creación de las 21 etiquetas estandarizadas y los 5 Milestones (`v0.1.0` a `v1.0.0`).
   - Regularización de las 22 Issues previas (asignación completa al equipo, etiquetas, milestones, cierre trazable de `#8, #14, #21, #25, #40` y limpieza de plantillas) y creación de las 11 Issues faltantes (`#62`–`#72`: `CU-09`, `CU-03`, `CU-04`, `CU-20`, `CU-21`, `It. 0` histórica e `It. N.1`–`N.5`).
   - Actualización de referencias de grupo `3B1.01` → `3B2.02` en documentación y reconstrucción completa de la Wiki (eliminando el nombre de archivo con comillas que rompía `git checkout` en Windows).

## Ruegos y preguntas

- Se recuerda a todo el equipo completar su bloque en [Autoevaluación y experiencia](Autoevaluación-y-experiencia) y registrar las horas reales dedicadas al cerrar cada Issue.

## Realización de nuevos compromisos

- **Inés (`@Neesii`) / IDE:** Resolver conflictos de la PR #59 (`CU-07` vs PR #60 `CU-05`) en `modulo-prescripcion-seguimiento`.
- **Jorge (`@jorgeeprado`):** Implementar `CU-09` (#62, incluyendo hook `<<extend>>` hacia `CU-24` y auditoría `CU-19`) y `CU-03` (#63), además de coordinar la integración E2E (#68) y release a `main` (#72).
- **Marcos (`@marcoss66`):** Implementar `CU-04` (#64).
- **Carlos (`@carldm011`):** Completar `CU-20` (#65, supervisión de conectores e integración `IHceClient`).
- **Pedro y Pablo (`@pedrodlafuente`, `@PabloSanchezOr`):** Alinear `CU-17` (#6) a `ICatalogoConfiguracionService` con capas completas y JaCoCo.
- **Todo el equipo:** Añadir JaCoCo ≥80% en módulos restantes (#69), subir modelado Visual Paradigm `.vpp` (#70) y redactar Manual de Usuario e Imputación de Horas (#71).

## Captación de errores

- Se detectó que la PR #59 (`CU-07`) entró en conflicto con la PR #60 (`CU-05`) al crear ambas `PrescripcionRepositoryInMemoryTest` y `PrescripcionControllerTest`.
- Se detectó que `origin/main` permanece sin releases desde el 28/10/2026 (`1506c0b`) y que faltan los ficheros `.vpp` y el Manual de Usuario en el repositorio.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
