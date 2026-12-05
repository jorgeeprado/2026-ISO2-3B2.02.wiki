# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/decisiones.svg" width="34" align="absmiddle" alt=""> Decisiones de Arquitectura y Diseño (ADR)

> **Registro completo en el repositorio (`develop`):** [`DECISIONS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md)  
> **Enfoque:** Spec-Driven Development (SDD) & Architecture-Centric Unified Process

---

## Resumen de decisiones registradas (`D-001` a `D-052`)

> Estado a 05/12/2026: **49 decisiones**. `D-053` (orden de los envíos al firmar un informe) está en revisión en la [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111). La numeración salta de `D-027` a `D-031` (no existen `D-028`–`D-030`). El texto completo, con contexto, alternativas y consecuencias, está en [`DECISIONS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md).

### Bloque Fundacional (Iteración 0 — `Acta nº 1`)
- **D-001 · Herramientas y Agentes IA:** VS Code + GitHub Copilot Chat + Gemini/Antigravity bajo enfoque *man-in-the-loop* y guardarraíles Markdown.
- **D-002 · Arquitectura Multimódulo (8+2 módulos):** 1 módulo transversal de contratos (`modulo-common-interfaces`), 7 módulos de negocio aislados en `backend/` y 0 dependencias cruzadas entre módulos de negocio (RNF-09).
- **D-003 · Stack Tecnológico Base:** Java 17 LTS, Apache Maven 3.8+, JUnit Jupiter 5.10.2, Mockito 5.11.0 y cobertura mínima ≥ 80% (RNF-10).
- **D-004 · Granularidad PUD:** Correspondencia estricta `1 RF = 1 Caso de Uso = 1 Iteración`.
- **D-005 · Separación Autogestión vs Citación (RN-02):** Separación estricta entre `CU-01` (solicitudes de paciente) y `CU-13` (consolidación administrativa exclusiva).
- **D-006 · Herencia Funcional Médico/Paciente (RN-05):** El rol `MEDICO` hereda los permisos del rol `PACIENTE` en `IUsuariosSeguridadService`.
- **D-007 · Auditoría Síncrona e Inmutable (RN-07 / RNF-06):** Registro síncrono *append-only* en `IAuditoriaService` sin operaciones `UPDATE` ni `DELETE`.
- **D-008 · Bloqueo Preventivo por Consentimiento (RN-04 / CU-22):** Bloqueo en `IRealizacionInformesService` (`CU-10`) si falta consentimiento firmado o existen contraindicaciones en el checklist.

### Bloque Notificaciones y Calidad (`Módulo 4` — Marcos Díaz-Pavón)
- **D-009 · Despacho desacoplado (`CU-02.1`):** `NotificacionesCalidadService` despacha mediante `ICanalNotificacion` con estados `PENDIENTE`, `ENVIADA`, `PARCIAL` o `FALLIDA`.
- **D-010 · Consulta y persistencia JPA (`CU-02.2`):** API REST con Spring Web y Spring Data JPA (H2 en tests), conservando `INotificacionRepository` y adaptador en memoria.
- **D-033 · Alerta por Hallazgo Crítico (`CU-24` / RN-06):** Envío síncrono multicanal (`POST /api/notificaciones/alertas-hallazgo-critico`) y contrato de extensión `<<extend>>` desde `CU-09`.
- **D-042 · Incidencias y encuestas de satisfacción (`CU-04` / RN-05):** Sin cambios en el contrato común (la encuesta es un `IncidenciaDTO` sin `tipo`, con puntuación de 1 a 5 y cita). API REST `POST`/`GET /api/notificaciones/incidencias` con RBAC mediante `IUsuariosSeguridadService`, cita verificada con `ConsultaCitasService`, auditoría de incidencias clínicas y persistencia JPA con adaptador en memoria. El método del contrato común no aplica RBAC.
- **D-043 · Correcciones y trazabilidad del Módulo 4 (`CU-02`, `CU-04` y `CU-24`):** El fallo imprevisto de un canal ya no impide intentar los demás; una sola encuesta por paciente y cita (la repetida se rechaza con 400); `GET /api/notificaciones` admite `pagina` y `tamano` opcionales; nuevas pruebas ISO/IEC 25010 de `CU-02` y `CU-24` (PR [#91](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/91)). Limitaciones: la paginación no reduce la consulta a base de datos, la unicidad de la encuesta se garantiza por instancia y la consulta, el marcado y la alerta no aplican RBAC todavía.

### Bloque Citas y Agendas (`Módulo 1` — Pedro de la Fuente y Pablo Sánchez)
- **D-011 a D-016 · Agendas diarias y turnos (`CU-14`):** Reutilización segura de `AgendaMedicaDTO` con `TipoRecurso { MEDICO, SALA }`, contratos ISP (`GestionAgendaService`, `DisponibilidadAgendaService`), intervalos semiabiertos sin solapes, integridad frente a turnos ocupados, motivos obligatorios de bloqueo, DAO en memoria y JaCoCo 0.8.12 ≥ 80%.
- **D-017 a D-021 · Listas de espera (`CU-15`):** Copia inmutable en `EntradaListaEsperaDTO`, comparador determinista `OrdenListaEspera` (RN-01), separación ISP (`GestionListaEsperaService` / `CandidatosListaEsperaService`), reutilización de huecos de CU-14 y persistencia en memoria con `Clock`.
- **D-022 a D-026 · Citación administrativa (`CU-13`):** Contratos segregados (`CitacionAdministrativaService`, `ConsultaCitasService`) frente a heredados, `CitaRegistro`, orquestación con compensación inversa, ciclo de estados y registro de saltos de orden.
- **D-027 · Consulta de solicitudes y agendas (`CU-08`):** `ConsultaSolicitudesAgendasServiceImpl` delega en `IPrescripcionService` y `DisponibilidadAgendaService`.
- **D-031 · Reasignación de huecos <48h (`CU-23`):** Ventana temporal estricta `(ahora, ahora + 48h)` con `Clock` inyectado, exclusión de solicitud cancelada y delegación obligatoria en `CitacionAdministrativaService`. *(Nota: numeración salta de D-027 a D-031 en `DECISIONS.md` histórico).*

### Bloque Arquitectura Global, Módulo 3 y Gobierno SCMP (`Iteraciones 15, 16 y transversal` — Jorge Prado)
- **D-032 · Reestructuración Física Cliente-Servidor (`RNF-11` / `RNF-09`):** Organización en `modulo-common-interfaces/` (raíz), `backend/` (7 módulos servidor) y `frontend/` (`SescamBackendGateway`, `SescamClientView`) con 0 dependencias entre Cliente y las implementaciones de Backend.
- **D-034 · Informes Clínicos, Visor DICOM y Firma Digital (`CU-09`):** Persistencia en memoria thread-safe con copias defensivas (`InformeRadiologicoRepositoryInMemory`), validación de `StudyInstanceUID` en `IPacsClient`, visor DICOM (`cargarSerieDicomVisor`), auditoría síncrona (`RN-07`), publicación en `IHceClient`, aviso en `INotificacionesCalidadService` y disparo síncrono `<<extend>>` hacia `CU-24` (`D-033`) en hallazgos críticos; activado JaCoCo ≥ 80% en Módulo 3 (`95,35%`).
- **D-035 · Historial Longitudinal de Pruebas (`CU-03` / `RN-05` / `RN-07`):** Filtrado estricto de informes validados (`FIRMADO` / `ENMENDADO`), ordenación cronológica descendente, verificación RBAC `CONSULTAR_HISTORIAL` mediante `IUsuariosSeguridadService` y registro síncrono de auditoría (`HISTORIA_CLINICA:<pacienteId>`).
- **D-036 · Coordinación del proyecto, gobierno de PR y versiones (SCMP):** Jorge Prado Novillo asume la coordinación y la gestión de configuración: Git Flow estricto (sin commits directos en `main` ni merges sin revisión en `develop`), ramas `feature/`, `fix/`, `docs/` y `chore/` ligadas a su issue, releases con ramas `release/vX.Y.Z` y validación de actas y wiki ([Acta nº 7, anexo del 01/12](Acta-nº7)).
- **D-037 · Prompt Maestro SDD Persistente del Equipo:** Estandarización obligatoria de 7 guardarraíles SDD para agentes IA (`CONTEXT.md`/`DECISIONS.md`, aislamiento `RNF-09`, MVC en 3 capas, JaCoCo ≥ 80%, suites `*CalidadIso25010Test`, modelado `.puml` en `docs/diagramas/` y trazabilidad en `PLAN.md`).
- **D-038 · Cierre ISO/IEC 25010 del Módulo 3 (`CU-03`, `CU-09`, `CU-10`, `CU-22`):** Propagación explícita del usuario en `CU-03` (`PAC-*` ↔ `USU-*`, bloqueo `SecurityException`), consulta y cola de reintentos resiliente sobre `IHceClient` (`RNF-07`), validación de alergia a yodo y auditoría en `CU-22`, copias defensivas y `ModuloRealizacionInformesCalidadIso25010Test` (`PR #86`).

### Bloque Analítica, CI y Desviaciones del SCMP (`Módulo 7` + `Iteración N` — Javier y Equipo)
- **D-039 · Cobertura JaCoCo del Módulo 7 en fase `verify` (`CU-21` / `PR #87`):** Configuración de JaCoCo 0.8.12 (`>= 80 %` instrucciones) ligado a `<phase>verify</phase>` en `modulo-analitica-estadisticas` para validar en `mvn verify`.
- **D-040 · Control de Acceso RBAC en `CU-21` (`generarCuadroMandoGlobal`):** Sobrecarga con `usuarioSolicitanteId` y permiso `EXPORTAR_ESTADISTICAS` verificado en dominio vía `IUsuariosSeguridadService`.
- **D-041 · Diagramas PlantUML Versionados (`docs/diagramas/`):** Convención de diagramas `.puml` editables y revisables en Git separados de los módulos Maven (`modulo-analitica-estadisticas` para `CU-11`, `CU-16`, `CU-21` en `PR #87` y `PR #94`; ampliada a Fase 1 global en `PR #95`).
- **D-044 · Desviación SCMP — Ausencia de CI hasta el `03/12/2026` (`#69` / `PR #92`, `PR #93`):** Registro del periodo sin GitHub Actions (`05/10`–`03/12/2026`); incorporación de `.github/workflows/maven.yml` (*Build con Maven*, Java 17, `mvn -B verify`) y JaCoCo en todos los módulos restantes, más protección de `develop`/`main` exigiendo el check `build`.
- **D-045 · Desviación — Releases `v0.1.0`, `v0.2.0` y `v0.3.0` no publicadas (`PR #93`):** Siguiendo revisión de la profesora (`03/12/2026`), no se crean releases retroactivas; las tres versiones quedan documentadas como hitos planificados consolidados en `v0.4.0` (`97ea2ca`).
- **D-046 · Desviación — Aprobaciones de PR y Plantilla IA (`PR #92`, `PR #93`):** Registro histórico de PRs fusionadas antes del `03/12` sin *Approve* ni trazabilidad IA; implantación obligatoria de `.github/pull_request_template.md` (*Uso de IA* y `Closes #N`) y Ruleset con 1 aprobación por pares distinta del autor.

### Bloque Catálogo de Pruebas (`Módulo 6`, `CU-17` — Pedro de la Fuente y Pablo Sánchez, PR [#96](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/96))
- **D-047 · `CU-17` implementa `ICatalogoConfiguracionService`:** `CatalogoConfiguracionServiceImpl` implementa por fin el contrato oficial que ya consumían el Módulo 7 y el `frontend`, sobre un `ITipoPruebaRepository` en memoria (`ConcurrentHashMap`) que guarda registros inmutables. El contrato antiguo `CatalogoService` queda como heredado, sin implementación ni borrado (`RNF-09`). Cierra la desalineación de la issue #6.
- **D-048 · Validación del catálogo y `RN-04`:** `id`, `codigo`, `nombre` y `modalidad` son obligatorios; la duración va de 1 a 480 minutos; toda prueba de RM o con contraste debe exigir consentimiento informado; el código es único.
- **D-049 · Baja lógica de tipos de prueba:** desactivar marca `activa = false` y nunca borra, para que la analítica (`CU-11`) conserve el histórico; `obtenerTipoPrueba` devuelve también los inactivos.
- **D-050 · Alcance de `CU-17`:** solo el catálogo de tipos de prueba del contrato; sin catálogo de salas ni parámetros globales, que exigirían cambiar `modulo-common-interfaces`.

### Bloque Integración Cliente-Servidor (`Iteración N.1`, #68 — Jorge Prado, PR [#84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84))
- **D-051 · Raíz de composición, `SescamBackendGateway` completo y Portal Web HTTP:** el `frontend` conserva el constructor de 7 servicios y añade un `Builder` con las interfaces segregadas del Módulo 1 e `IAuditoriaService`; `SescamWebPortalServer` (`HttpServer` del JDK, sin dependencias) sirve el portal HTML5 y `/api/*` sin duplicar lógica de negocio; el módulo `integracion-e2e/` ensambla los 7 módulos reales (incluidos `CU-17` y `CU-04`, ya sin adaptadores puente) y `SescamEndToEndIntegrationTest` recorre el flujo clínico completo sin mocks internos. Integrada en `develop` el 04/12/2026.

### Bloque Diagramas por caso de uso (`Iteración N.3`, #100 — Marcos Díaz-Pavón, PR [#109](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/109))
- **D-052 · Diagramas por caso de uso del Módulo 4 (`CU-02`, `CU-04` y `CU-24`):** describen el código de `develop` en `docs/diagramas/modulo-notificaciones-calidad/` y actualizan los de `CU-04` con la encuesta única por cita (`D-043`). Los PNG son preliminares (PlantUML 1.2024.7) hasta exportarlos desde Visual Paradigm 18.1; la #100 sigue abierta hasta importarlos en `SESCAM.vpp`. Al revisarlos se detectó que la alerta de `CU-24` dependía del aviso al paciente (`RN-06`), tratado en #110.
