# Acta nº 4

**Asistentes:** Jorge Prado Novillo, Javier Gómez-Lobo Ramírez, Carlos de la Dueña Marques, Pablo Sánchez Orozco, Marcos Díaz-Pavón Romero, Inés Ballesteros Ontalba, Pedro de la Fuente Pintado.

**Título:** Consolidación de Módulo 2 (`CU-06`) y desarrollo de seguridad y auditoría (Módulo 5)

**Fecha:** 18/11/2026

**Faltas de asistencia:** ninguna (asisten los 7 integrantes).

**Estado:** ✅ Validada por el Coordinador (Jorge Prado Novillo) el 11/12/2026 · **Versión trazable en repositorio:** [`docs/actas/Acta-04-2026-11-18.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-04-2026-11-18.md)

---

## Detalles sobre la reunión

Revisamos el avance de la Fase de Construcción sobre la rama `develop`:

- **Módulo 2 (`CU-06`):** Se validó e integró la PR #53 (`feature/CU06-prescripcion-pruebas`, Inés), incorporando `PrescripcionService`, `PrescripcionController`, `PrescripcionRepositoryInMemory` y la suite de pruebas unitarias con validación de pacientes vía `IUsuariosSeguridadService`.
- **Módulo 5 (`CU-18` y `CU-19`):** Carlos completó la implementación de RBAC con herencia funcional médica (`RN-05`) y validación SSO (`ISsoClient`) en `feature/CU-18-gestionar-roles-permisos` (PR #54), así como el servicio síncrono e inmutable de auditoría (`RN-07`, `RNF-06`) en `feature/CU-19-auditar-actividades-acceso-datos` (PR #55).

## Ruegos y preguntas

- Se revisaron los requisitos de arquitectura física Cliente-Servidor (`RNF-11`) comentados en prácticas para garantizar que la estructura del repositorio reflejara explícitamente `frontend` y `backend`.

## Realización de nuevos compromisos

- Resolver los conflictos entre `CU-12`, `CU-18` y `CU-19` en `modulo-usuarios-seguridad` antes de fusionar PR #54 y PR #55 en `develop`.
- Preparar la reestructuración física del proyecto en `modulo-common-interfaces`, `backend/` y `frontend/`.

## Captación de errores

- Se observó que varias ramas de características compartían ediciones en `UsuariosSeguridadService.java`, requiriendo integración cuidadosa al unificar `CU-12`, `CU-18` y `CU-19`.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
