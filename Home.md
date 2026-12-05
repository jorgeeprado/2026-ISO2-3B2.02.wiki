<p align="center"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/banner-sescam.svg" width="100%" alt="SESCAM: Sistema Integral de Radiodiagnóstico e Imagen Médica. Ingeniería del Software II, grupo 3B2.02, ESI Ciudad Real (UCLM), curso 2026/27"></p>

<p align="center"><b>Wiki oficial del proyecto SESCAM</b> · Proceso Unificado de Desarrollo (PUD) · Entrega final: <b>martes 15/12/2026</b><br><sub>Estado a 05/12/2026 · Coordinación y SCMP: Jorge Prado Novillo (<a href="https://github.com/jorgeeprado">@jorgeeprado</a>) · Profesora de prácticas: Carmen Ormeño (<a href="https://github.com/CarmenOrmeno">@CarmenOrmeno</a>)</sub></p>

> [!TIP]
> ¿Primera visita? Empieza por la [Demo Web](Demo-Web-y-Ejecucion) para ver el sistema funcionando, sigue con el [Tablero y Roadmap](Tablero-Kanban-y-Roadmap) para saber qué queda y termina en [Requisitos y casos de uso](Requisitos-y-casos-de-uso) para la trazabilidad completa.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/diagnostico.svg" width="30" align="absmiddle" alt=""> Estado del proyecto a 05/12/2026

| Indicador | Valor | Detalle |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="20" align="absmiddle" alt=""> Casos de uso | **24 de 24** completos | El último, `CU-01`, se cerró el 05/12 con la [PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108) ([#106](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/106)): `AutogestionCitasController`, 6 tests y `listarCitasPorPaciente` corregido |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/tests.svg" width="20" align="absmiddle" alt=""> Tests Maven en `develop` | **605 en verde, 0 fallos** | `mvn -B clean verify` sobre los 12 artefactos del reactor · [Informes de pruebas](Informes-de-pruebas) |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="20" align="absmiddle" alt=""> Cobertura JaCoCo | **91,47 %** instrucciones · **77,37 %** ramas | 8 módulos con lógica, todos por encima del umbral del 80 % de instrucciones |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/ci.svg" width="20" align="absmiddle" alt=""> Integración continua | ✅ *Build con Maven* en cada PR | `main` y `develop` protegidas: check `build` + 1 aprobación de otra persona (`D-044`, `D-046`) |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="20" align="absmiddle" alt=""> Tablero Kanban | **52** elementos | 31 *Done* · 6 *In Review* · 4 *In Progress* · 10 *Ready* · 1 *Backlog* |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="20" align="absmiddle" alt=""> GitHub | **46** issues · **66** PR | 29 issues cerradas y 17 abiertas · 59 PR fusionadas, 3 cerradas sin fusionar y 4 en revisión ([#107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107), [#111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111), [#112](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/112) y [#113](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/113)) |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="20" align="absmiddle" alt=""> Releases | [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) en `main` | Hitos `v0.1.0`–`v0.4.0` cerrados · `v1.0.0`: 9 de 26 issues cerradas, release prevista el 13/12 ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)) |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/uml.svg" width="20" align="absmiddle" alt=""> Modelado UML | **35** diagramas en `SESCAM.vpp` | Fase 1 ([PR #95](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/95)) y Fase 2 ([PR #97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97)) en `develop` · diagramas por módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104)) hasta el 09/12; los 12 del Módulo 4 ya están en PlantUML ([PR #109](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/109)) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="30" align="absmiddle" alt=""> Guía de lectura

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Tablero-Kanban-y-Roadmap"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Tablero-Kanban-y-Roadmap">Tablero Kanban y Roadmap</a></b><br><sub>Las 5 vistas del proyecto, Gantt con las fechas reales hasta el 15/12 y estado de hitos y releases.</sub></td>
<td width="33%" valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Demo-Web-y-Ejecucion"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/portal.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Demo-Web-y-Ejecucion">Demo Web y ejecución</a></b><br><sub>Cómo arrancar el Portal Web en <code>:8080</code>, capturas por perfil y endpoints <code>/api/*</code>.</sub></td>
<td width="33%" valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Entregas-y-Evidencias"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/carpeta.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Entregas-y-Evidencias">Entregas y evidencias</a></b><br><sub>PDF de las entregas, galería de diagramas UML de <code>develop</code> y capturas.</sub></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Informes-de-pruebas"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/tests.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Informes-de-pruebas">Informes de pruebas (S.04.02)</a></b><br><sub>605 tests, cobertura JaCoCo por módulo y tabla de diseño de casos de prueba.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Parte-Testing"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/testing.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Parte-Testing">Parte Testing (Entrega 2)</a></b><br><sub>Parejas, rotación de los 3 problemas, calendario y repositorios <code>Testing-P1..P3</code>.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Requisitos-y-casos-de-uso"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Requisitos-y-casos-de-uso">Requisitos y casos de uso</a></b><br><sub>Actores, <code>RN-01</code>–<code>RN-08</code>, RNF ISO/IEC 25010 y matriz de los 24 CU con issues y PR.</sub></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Planificación"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/calendario.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Planificación">Planificación</a></b><br><sub>Presupuesto de 15.000 €, esfuerzo con y sin IA, calendario SemVer y 26 iteraciones.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Gestión-de-Configuración"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/git.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Gestión-de-Configuración">Gestión de configuración (SCMP)</a></b><br><sub>Plan IEEE 828-2012, Git Flow, SemVer, protección de ramas y auditorías.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Decisiones"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/decisiones.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Decisiones">Decisiones (ADR)</a></b><br><sub>Resumen de <code>D-001</code> a <code>D-052</code> y enlace al registro completo.</sub></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Equipo-y-roles"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Equipo-y-roles">Equipo y roles</a></b><br><sub>Los 7 integrantes, sus módulos y la matriz de revisión por pares.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Actas-de-reuniones"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/actas.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Actas-de-reuniones">Actas de reuniones</a></b><br><sub>Actas nº 1 a nº 8, con decisiones, compromisos y errores detectados.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Guia-Buenas-Practicas-y-Flujo-Git"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Guia-Buenas-Practicas-y-Flujo-Git">Buenas prácticas y flujo Git</a></b><br><sub>Contratos comunes, flujo de una PR paso a paso y modelado en Visual Paradigm.</sub></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Autoevaluación-y-experiencia"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/autoevaluacion.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Autoevaluación-y-experiencia">Autoevaluación</a></b><br><sub>Valoración individual de cada integrante y experiencia con agentes de IA.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/manual/manual-usuario-sescam.md"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/manual.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/manual/manual-usuario-sescam.md">Manual de usuario</a></b><br><sub>Uso del portal por perfil, con capturas reales. En <code>develop</code> desde la <a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105">PR #105</a>.</sub></td>
<td valign="top"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DIAGNOSTICO_SESCAM.md"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/diagnostico.svg" width="44" alt=""></a><br><b><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DIAGNOSTICO_SESCAM.md">Diagnóstico del proyecto</a></b><br><sub>Auditoría SCMP, trazabilidad de los 24 CU y hoja de ruta hasta el 15/12.</sub></td>
</tr>
</table>

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/calendario.svg" width="30" align="absmiddle" alt=""> Próximas fechas

| Fecha | Qué hay que cerrar | Responsable |
| :---: | :--- | :--- |
| **07/12** | Revisar y fusionar las PR [#107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107) (DICOM no válido → 400), [#111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111) (alerta de `CU-24`, [#110](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/110)), [#112](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/112) (enlaces y estado a 05/12) y [#113](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/113) (README de `main`). Entrega 2, Paso 1: los 3 repositorios creados ([#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78)) | Revisores (Marcos y Javier) · Pareja 1, Pareja 2 y Equipo 3 |
| **09/12** | Diagramas UML por caso de uso de cada módulo ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)) | Responsables de módulo |
| **10/12** | Entrega 2, Paso 2: los 3 PDF de diseño de casos de prueba, enlazados en la wiki de cada repositorio ([#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78)) | Pareja 1, Pareja 2 y Equipo 3 |
| **11/12** | Modelo en Visual Paradigm ([#70](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/70)), especificación de los 24 CU ([#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104)) y testing ISO 25010 ([#69](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/69)) | Todo el equipo · Jorge |
| **12/12** | Manual de usuario, horas reales y autoevaluaciones ([#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71)) | Todo el equipo |
| **13/12** | Release `v1.0.0` en `main` ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)) y cierre de la integración E2E ([#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68)) | Jorge |
| **14/12** | Entrega 2, Paso 3: tests JUnit en `hotfix`, JaCoCo ≥ 80 % e informe en la wiki de cada repositorio ([#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76)–[#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78)) | Pareja 1, Pareja 2 y Equipo 3 |
| **15/12** | ZIP en el Campus Virtual y wiki de la Parte Testing ([#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)) | Jorge |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/documento.svg" width="30" align="absmiddle" alt=""> Documentos del repositorio (`develop`)

| Documento | Para qué sirve |
| :--- | :--- |
| [`README.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/README.md) | Visión general, estructura Cliente-Servidor, comandos Maven y capturas |
| [`CONTEXT.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/CONTEXT.md) | Contexto hospitalario, actores, `RN-01`–`RN-08` y `RNF-01`–`RNF-11` |
| [`DECISIONS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md) | Registro completo de decisiones de arquitectura (`D-001`–`D-052`) |
| [`DIAGNOSTICO_SESCAM.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DIAGNOSTICO_SESCAM.md) | Auditoría SCMP, trazabilidad de los 24 CU y deuda abierta |
| [`PLAN.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md) | Planificación PUD, oleadas funcionales y estimación económica |
| [`docs/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs) | Diagramas UML, actas, entregas PDF e imágenes |

<p>
<a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="18" align="absmiddle" alt=""> Issues</a> ·
<a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/pulls"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/git.svg" width="18" align="absmiddle" alt=""> Pull requests</a> ·
<a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/milestones?state=closed"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/calendario.svg" width="18" align="absmiddle" alt=""> Hitos</a> ·
<a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="18" align="absmiddle" alt=""> Releases</a> ·
<a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/actions"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/ci.svg" width="18" align="absmiddle" alt=""> Actions</a> ·
<a href="https://github.com/users/jorgeeprado/projects/1"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/kanban.svg" width="18" align="absmiddle" alt=""> Proyecto</a>
</p>

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/arquitectura.svg" width="30" align="absmiddle" alt=""> Arquitectura y tecnologías

- **Stack:** Java 17 LTS, Apache Maven 3.8+ (12 artefactos en el reactor), JUnit 5.10.2, Mockito 5.11.0 y JaCoCo 0.8.12 con umbral ≥ 80 %.
- **Cliente-Servidor (`RNF-11`):** `frontend/` (`SescamBackendGateway`, `SescamWebPortalServer`) habla con los 7 módulos de `backend/` solo a través de `modulo-common-interfaces`; `integracion-e2e/` es la raíz de composición que los ensambla (`D-032`, `D-051`).
- **Desacoplamiento (`RNF-09`):** ningún módulo de negocio importa clases de otro; toda comunicación usa interfaces, DTO y enumerados comunes.
- **Control de versiones:** Git Flow con PR hacia `develop`, releases hacia `main` mediante ramas `release/vX.Y.Z` y versionado SemVer.

```mermaid
flowchart LR
    NAV["Navegador<br/>127.0.0.1:8080"] --> WEB["frontend<br/>SescamWebPortalServer"]
    WEB --> GW["SescamBackendGateway"]
    GW --> COM["modulo-common-interfaces<br/>contratos, DTO y enumerados"]
    COM --> B["backend: 7 módulos de negocio<br/>citas · prescripción · informes DICOM · notificaciones<br/>usuarios · catálogo · analítica"]
    E2E["integracion-e2e<br/>raíz de composición"] -. ensambla .-> WEB
    E2E -. ensambla .-> B
```
