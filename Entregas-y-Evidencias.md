# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/carpeta.svg" width="34" align="absmiddle" alt=""> Entregas, modelado y evidencias visuales

> **Estado a:** 05/12/2026 · **Grupo:** `3B2.02` · **Coordinación / SCMP:** Jorge Prado Novillo (`@jorgeeprado`)
> Esta página reúne los PDF de las entregas, la galería de diagramas UML exportados de `SESCAM.vpp` y las capturas del proyecto. Todo vive en [`docs/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs), separado del código Java.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/carpeta.svg" width="28" align="absmiddle" alt=""> 1. Estructura de `docs/` en el repositorio

| Carpeta | Contenido | Estado |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/documento.svg" width="20" align="absmiddle" alt=""> [`docs/entregas/entrega-1/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas/entrega-1) | Memoria de la **Entrega 1** ([`ISOFT2-26-27-ET.01-2026-ISO2-3B2.02.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-1/ISOFT2-26-27-ET.01-2026-ISO2-3B2.02.pdf)) | ✅ Subida |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/testing.svg" width="20" align="absmiddle" alt=""> [`docs/entregas/entrega-2/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas/entrega-2) | PDF teóricos `P1`–`P3` y ZIP de la **Entrega 2 · Testing** (15/12/2026) | ⏳ En curso ([Parte Testing](Parte-Testing)) |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/uml.svg" width="20" align="absmiddle" alt=""> [`docs/diagramas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas) | `SESCAM.vpp` + `.puml` + `.png`: casos de uso, diseño, estados y diagramas por caso de uso | ✅ Fase 1 y 2 · 🟡 por módulo hasta el 09/12 |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/imagenes.svg" width="20" align="absmiddle" alt=""> [`docs/imagenes/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/imagenes) | Capturas: CI en verde, JaCoCo, Ruleset y tablero Kanban | ✅ 4 de 6 en `develop` · la del portal en la [PR #105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105) · Visual Paradigm al final |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/manual.svg" width="20" align="absmiddle" alt=""> `docs/manual/` | Manual de usuario del Portal Web por perfil, con 6 capturas reales | 🟡 En la [PR #105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105) |
| <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/actas.svg" width="20" align="absmiddle" alt=""> [`docs/actas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/actas) | Actas nº 1 a nº 8 | ✅ Al día (Acta nº 7 corregida en la PR #105) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/uml.svg" width="28" align="absmiddle" alt=""> 2. Inventario del modelado UML

| Bloque | Carpeta | Contenido | Estado |
| :--- | :--- | :--- | :--- |
| **Casos de uso globales** | `00-casos-uso/` | Diagrama maestro de los 24 CU, 8 actores, herencia `RN-05`, 12 `<<include>>` y 2 `<<extend>>` | ✅ [PR #95](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/95) |
| **Diseño** | `01-diseno/` | 11 diagramas sobre los 174 tipos Java de `develop` | ✅ [PR #95](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/95) |
| **Máquinas de estados** | `02-estados/` | 7 diagramas de los enumerados de estado reales | ✅ [PR #97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97) |
| **Módulo 3** | `modulo-realizacion-informes-dicom/` | 16 diagramas: casos de uso, análisis (BCE), diseño (MVC) y secuencia de `CU-22`, `CU-10`, `CU-09` y `CU-03` | ✅ [PR #97](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/97) |
| **Módulo 7** | `modulo-analitica-estadisticas/` | 12 `.puml` de `CU-11`, `CU-16` y `CU-21` | 🟡 Faltan los PNG ([#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)) |
| **Módulo 4** | `modulo-notificaciones-calidad/` | 3 `.puml` de `CU-04` | 🟡 Faltan `CU-02` y `CU-24` ([#100](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/100)) |
| **Módulos 1, 2, 5 y 6** | — | Diagramas por caso de uso | ⏳ [#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98), [#99](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/99), [#101](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/101), [#102](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/102) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/imagenes.svg" width="28" align="absmiddle" alt=""> 3. Galería de diagramas UML de `develop`

Pulsa una miniatura para abrir el PNG a tamaño completo. Las imágenes se cargan directamente de `develop`, así que la galería se actualiza sola cuando se fusionan diagramas nuevos.

### Casos de uso del sistema

<p align="center"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/00-casos-uso/casos-de-uso-sescam.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/00-casos-uso/casos-de-uso-sescam.png" width="720" alt="Diagrama de casos de uso de SESCAM: 24 casos de uso y 8 actores"></a></p>

### Diseño: arquitectura y módulos (11 diagramas)

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/01-diseno-global-arquitectura.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/01-diseno-global-arquitectura.png" width="260" alt="Arquitectura global Cliente-Servidor"></a><br><sub>Arquitectura global Cliente-Servidor</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/02-diseno-common-interfaces-puertos.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/02-diseno-common-interfaces-puertos.png" width="260" alt="Contratos comunes y puertos"></a><br><sub>Contratos comunes y puertos</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/03-diseno-common-dtos-enums.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/03-diseno-common-dtos-enums.png" width="260" alt="DTO y enumerados comunes"></a><br><sub>DTO y enumerados comunes</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/04-diseno-frontend-cliente.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/04-diseno-frontend-cliente.png" width="260" alt="Frontend (cliente)"></a><br><sub>Frontend (cliente)</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/05-diseno-mod01-citas-agendas.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/05-diseno-mod01-citas-agendas.png" width="260" alt="Módulo 1 · Citas y agendas"></a><br><sub>Módulo 1 · Citas y agendas</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/06-diseno-mod02-prescripcion-seguimiento.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/06-diseno-mod02-prescripcion-seguimiento.png" width="260" alt="Módulo 2 · Prescripción y seguimiento"></a><br><sub>Módulo 2 · Prescripción y seguimiento</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/07-diseno-mod03-informes-dicom.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/07-diseno-mod03-informes-dicom.png" width="260" alt="Módulo 3 · Informes y DICOM"></a><br><sub>Módulo 3 · Informes y DICOM</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/08-diseno-mod04-notificaciones-calidad.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/08-diseno-mod04-notificaciones-calidad.png" width="260" alt="Módulo 4 · Notificaciones y calidad"></a><br><sub>Módulo 4 · Notificaciones y calidad</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/09-diseno-mod05-usuarios-seguridad.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/09-diseno-mod05-usuarios-seguridad.png" width="260" alt="Módulo 5 · Usuarios y seguridad"></a><br><sub>Módulo 5 · Usuarios y seguridad</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/10-diseno-mod06-catalogo-configuracion.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/10-diseno-mod06-catalogo-configuracion.png" width="260" alt="Módulo 6 · Catálogo y configuración"></a><br><sub>Módulo 6 · Catálogo y configuración</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/11-diseno-mod07-analitica-estadisticas.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/01-diseno/11-diseno-mod07-analitica-estadisticas.png" width="260" alt="Módulo 7 · Analítica y estadísticas"></a><br><sub>Módulo 7 · Analítica y estadísticas</sub></td>
</tr>
</table>

### Máquinas de estados (7 diagramas)

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/01-estado-cita.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/01-estado-cita.png" width="260" alt="EstadoCita"></a><br><sub>EstadoCita</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/02-estado-solicitud-prueba.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/02-estado-solicitud-prueba.png" width="260" alt="EstadoSolicitud"></a><br><sub>EstadoSolicitud</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/03-estado-informe-radiologico.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/03-estado-informe-radiologico.png" width="260" alt="EstadoInforme"></a><br><sub>EstadoInforme</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/04-estado-turno-agenda.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/04-estado-turno-agenda.png" width="260" alt="EstadoTurno"></a><br><sub>EstadoTurno</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/05-estado-entrada-espera.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/05-estado-entrada-espera.png" width="260" alt="EstadoEntradaEspera"></a><br><sub>EstadoEntradaEspera</sub></td>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/06-estado-envio-notificacion.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/06-estado-envio-notificacion.png" width="260" alt="EstadoEnvio"></a><br><sub>EstadoEnvio</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/07-estado-solicitud-cambio.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/02-estados/07-estado-solicitud-cambio.png" width="260" alt="EstadoSolicitudCambio"></a><br><sub>EstadoSolicitudCambio</sub></td>
</tr>
</table>

<details>
<summary><b>Módulo 3 · Realización, informes y DICOM (16 diagramas)</b></summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-casos-uso.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-casos-uso.png" width="190" alt="CU-22 · casos de uso"></a><br><sub>CU-22 · casos de uso</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-clases-analisis.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-clases-analisis.png" width="190" alt="CU-22 · análisis (BCE)"></a><br><sub>CU-22 · análisis (BCE)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-clases-mvc.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-clases-mvc.png" width="190" alt="CU-22 · diseño (MVC)"></a><br><sub>CU-22 · diseño (MVC)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-secuencia-consentimiento.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-secuencia-consentimiento.png" width="190" alt="CU-22 · secuencia"></a><br><sub>CU-22 · secuencia</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-casos-uso.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-casos-uso.png" width="190" alt="CU-10 · casos de uso"></a><br><sub>CU-10 · casos de uso</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-clases-analisis.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-clases-analisis.png" width="190" alt="CU-10 · análisis (BCE)"></a><br><sub>CU-10 · análisis (BCE)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-clases-mvc.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-clases-mvc.png" width="190" alt="CU-10 · diseño (MVC)"></a><br><sub>CU-10 · diseño (MVC)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-secuencia-realizacion-prueba.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-secuencia-realizacion-prueba.png" width="190" alt="CU-10 · secuencia"></a><br><sub>CU-10 · secuencia</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-casos-uso.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-casos-uso.png" width="190" alt="CU-09 · casos de uso"></a><br><sub>CU-09 · casos de uso</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-clases-analisis.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-clases-analisis.png" width="190" alt="CU-09 · análisis (BCE)"></a><br><sub>CU-09 · análisis (BCE)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-clases-mvc.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-clases-mvc.png" width="190" alt="CU-09 · diseño (MVC)"></a><br><sub>CU-09 · diseño (MVC)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-secuencia-informe-visor-alerta.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-secuencia-informe-visor-alerta.png" width="190" alt="CU-09 · secuencia"></a><br><sub>CU-09 · secuencia</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-casos-uso.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-casos-uso.png" width="190" alt="CU-03 · casos de uso"></a><br><sub>CU-03 · casos de uso</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-clases-analisis.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-clases-analisis.png" width="190" alt="CU-03 · análisis (BCE)"></a><br><sub>CU-03 · análisis (BCE)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-clases-mvc.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-clases-mvc.png" width="190" alt="CU-03 · diseño (MVC)"></a><br><sub>CU-03 · diseño (MVC)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-secuencia-consultar-historial.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-secuencia-consultar-historial.png" width="190" alt="CU-03 · secuencia"></a><br><sub>CU-03 · secuencia</sub></td>
</tr>
</table>

</details>

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/evidencias.svg" width="28" align="absmiddle" alt=""> 4. Capturas del proyecto

<table>
<tr>
<td align="center" width="50%"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/github-actions-ci-verde.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/imagenes/github-actions-ci-verde.png" width="380" alt="Workflow Build con Maven en verde en GitHub Actions"></a><br><sub>CI <i>Build con Maven</i> en verde</sub></td>
<td align="center" width="50%"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/jacoco-cobertura-resumen.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/imagenes/jacoco-cobertura-resumen.png" width="380" alt="Informe HTML de cobertura JaCoCo del Módulo 3"></a><br><sub>Cobertura JaCoCo del Módulo 3</sub></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/ruleset-ramas-protegidas.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/imagenes/ruleset-ramas-protegidas.png" width="380" alt="Ruleset que protege main y develop"></a><br><sub>Ruleset de <code>main</code> y <code>develop</code></sub></td>
<td align="center"><a href="https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/tablero-kanban-github.png"><img src="https://raw.githubusercontent.com/jorgeeprado/2026-ISO2-3B2.02/develop/docs/imagenes/tablero-kanban-github.png" width="380" alt="Tablero Kanban de GitHub Projects"></a><br><sub>Tablero Kanban <i>(se repetirá al cierre)</i></sub></td>
</tr>
</table>

Las capturas del Portal Web están en [Demo Web y ejecución](Demo-Web-y-Ejecucion#capturas-del-portal). La de Visual Paradigm y la nueva del tablero se harán al final, cuando el modelo y el tablero estén cerrados.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="28" align="absmiddle" alt=""> 5. Lista de comprobación de las entregas

- [x] PDF de la **Entrega 1** en `docs/entregas/entrega-1/`.
- [x] Capturas de CI, JaCoCo, Ruleset y tablero en `docs/imagenes/`.
- [x] Diagramas de la Fase 1 y la Fase 2 en `docs/diagramas/` (PR #95 y PR #97).
- [x] Captura del portal y manual de usuario (PR #105, fusionada el 05/12).
- [ ] Diagramas por módulo (#98–#104) y especificación de los 24 CU (09/12–11/12). Los del Módulo 4 ya están en PlantUML (PR #109).
- [ ] Capturas finales de Visual Paradigm y del tablero, al cerrar el proyecto.
- [ ] **Entrega 2 (15/12/2026):** los 3 PDF (`P1`, `P2`, `P3`) y el ZIP en `docs/entregas/entrega-2/`, enlazados también desde [Parte Testing](Parte-Testing).
