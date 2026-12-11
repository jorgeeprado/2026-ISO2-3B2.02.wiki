# Acta nº 5

**Asistentes:** Jorge Prado Novillo, Javier Gómez-Lobo Ramírez, Carlos de la Dueña Marques, Pablo Sánchez Orozco, Marcos Díaz-Pavón Romero, Inés Ballesteros Ontalba, Pedro de la Fuente Pintado.

**Título:** Reestructuración física Cliente-Servidor (`frontend` / `backend`, D-032) e integración de Módulo 5

**Fecha:** 22/11/2026

**Faltas de asistencia:** ninguna (asisten los 7 integrantes).

**Estado:** ✅ Validada por el Coordinador (Jorge Prado Novillo) el 11/12/2026 · **Versión trazable en repositorio:** [`docs/actas/Acta-05-2026-11-22.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/actas/Acta-05-2026-11-22.md)

---

## Detalles sobre la reunión

Sesión de hito arquitectónico para cumplir explícitamente el requisito `RNF-11` (Arquitectura Cliente-Servidor) y consolidar el módulo de seguridad:

1. **Integración de Módulo 5:** Se resolvieron los conflictos entre `CU-12`, `CU-18` y `CU-19`, fusionando las PR #54 (`CU-18`, commit `7a6e91b`) y PR #55 (`CU-19`, commit `de7a958`) con 112 tests unitarios y de integración en verde.
2. **Reestructuración Cliente-Servidor (`D-032` / PR #58):** Se aprobó y ejecutó la reorganización física en tres capas Maven:
   - `modulo-common-interfaces/` en la raíz como capa transversal compartida.
   - `backend/` como contenedor POM de los 7 módulos de negocio del servidor.
   - `frontend/` como capa Cliente desacoplada (`SescamBackendGateway` y `SescamClientView`), dependiente exclusivamente de `modulo-common-interfaces` (`RNF-09`).
   - Se eliminó el fichero vacío huérfano `EstadoDetalleSolicitudDTO.java` y se verificó la compilación completa de los 11 proyectos del reactor Maven.

## Ruegos y preguntas

- ¿Afecta el cambio de rutas físicas (`backend/<modulo>`) a los paquetes Java internos? Se confirmó que los paquetes `es.uclm.esi.iso2.sescam.*` permanecen intactos.

## Realización de nuevos compromisos

- Continuar el desarrollo de los casos de uso pendientes (`CU-05`, `CU-07`, `CU-24`, `CU-09`, `CU-03`, `CU-04`, `CU-20`) partiendo de la nueva estructura en `develop`.

## Captación de errores

- La PR #57 abierta erróneamente hacia `main` presentó conflictos debido a que `main` no contenía las iteraciones previas; se cerró la PR #57 y se integró correctamente contra `develop` mediante la PR #58.

---

[⬅️ Volver al Índice de Actas](Actas-de-reuniones)
