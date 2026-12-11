# Acta nº 3

**Asistentes:** Jorge Prado Novillo, Javier Gómez-Lobo Ramírez, Carlos de la Dueña Marques, Pablo Sánchez Orozco, Marcos Díaz-Pavón Romero, Inés Ballesteros Ontalba, Pedro de la Fuente Pintado.

**Título:** Cierre del Bloque 1 e integración de Oleadas 1 y 2 en `develop`

**Fecha:** 13/11/2026

**Faltas de asistencia:** ninguna (asisten los 7 integrantes).

**Estado:** ✅ Validada por el Coordinador (Jorge Prado Novillo) el 11/12/2026 · **Versión trazable en repositorio:** [`docs/actas/Acta-03-2026-11-13.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-03-2026-11-13.md)

---

## Detalles sobre la reunión

En esta sesión de seguimiento coincidente con la fecha de entrega del Bloque 1 (`13/11/2026`), revisamos la consolidación documental de la planificación y el fuerte avance de implementación en la rama `develop` entre el 04/11 y el 12/11:

- **Módulo 3 (Jorge):** Se integraron `CU-22` (PR #23) y `CU-10` (PR #24) con validación preventiva RN-04 y puerto `IPacsClient`.
- **Módulo 4 (Marcos):** Se integraron `CU-02.1` (PR #28) y `CU-02.2` (PR #29) con despacho desacoplado, JPA y API REST (D-009, D-010).
- **Módulos 1 y 6 (Pedro y Pablo):** Tras detectar problemas de alineación de paquetes en los PRs #30–#33, se aplicó la corrección en PR #34 y se implementaron de forma limpia `CU-14` (PR #39), `CU-15` (PR #41), `CU-13` (PR #43), `CU-01` (PR #44), `CU-08` (PR #46) y `CU-23` (PR #47), registrando las decisiones `D-011` a `D-031`.
- **Módulo 5 (Carlos):** Se integró `CU-12` (PR #45, alta, modificación y baja lógica de pacientes RN-08).
- **Módulo 7 (Javier):** Se integraron `CU-11` (PR #36, incluyendo la operación global de `CU-21`) y `CU-16` (PR #37).

## Ruegos y preguntas

- Se señaló en la revisión de PR #44 y PR #46 la necesidad de evitar ficheros de configuración locales (`.vscode/settings.json`) y estandarizar la trazabilidad de cobertura en las PRs (Issues #51 y #52).

## Realización de nuevos compromisos

- Avanzar en Módulo 2 (`CU-06`, `CU-07`) y Módulo 5 (`CU-18`, `CU-19`).
- Mantener la regla estricta de 0 acoplamiento cruzado entre módulos de negocio (`RNF-09`).

## Captación de errores

- Se detectó que las issues de GitHub debían completarse con etiquetas, hitos SemVer y asignaciones uniformes; también quedó pendiente alinear `CatalogoServiceImpl` (PR #30) con `ICatalogoConfiguracionService` (`CU-17`).

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
