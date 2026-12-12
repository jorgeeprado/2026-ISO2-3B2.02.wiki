# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/carpeta.svg" width="34" align="absmiddle" alt=""> Entregables clave: Excel de horas, `SESCAM.vpp` y PDFs de las Entregas

> **Estado a:** 12/12/2026 (`main` en la release [**`v1.0.0`**](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0), [PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133); `#71`, `#72` y `#76`–`#79` cerradas) · **Grupo:** `3B2.02` · **Entrega final:** martes `15/12/2026`
> Página de acceso único para los artefactos oficiales exigidos antes del cierre `v1.0.0`: la **hoja Excel de imputaciones y calendario (`Inicio` / `Fin Previsto` / `Fin Real`)**, el proyecto descargado completo de **Visual Paradigm (`SESCAM.vpp`)** y la **lista completa de PDFs e informes de Entrega 1 y Entrega 2 (Testing)**.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 1. Hoja Excel oficial de imputación de horas y fechas (`#71`)

- **Fichero Excel oficial (`.xlsx`):** [`docs/imputaciones-horas-3B2.02.xlsx`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.xlsx)
- **Respaldo plano (`CSV`):** [`docs/imputaciones-horas-3B2.02.csv`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imputaciones-horas-3B2.02.csv)
- **Planificación sincronizada en repositorio y Wiki:** [`PLAN.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/PLAN.md) · [Planificación (PUD)](Planificación)

| Pestaña / Bloque | Qué contiene | Estado actual (`12/12/2026`) |
| :--- | :--- | :--- |
| **1 · Seguimiento por Iteración y CU** | Desglose de las **30 filas** (`It. 0`, `It. 1`–`It. 24`, `It. N.1`–`It. N.5`) con **Inicio**, **Fin Previsto**, **Fin Real**, **Versión Módulo** (`v0.1.0`–`v1.0.0` plan. vs `0.1.0-SNAPSHOT` real en `D-045`), estimación sin/con IA y horas reales | ✅ Calendario completo sincronizado en Excel/CSV, `PLAN.md` y [Planificación](Planificación) |
| **2 · Resumen por Integrante (`#71`)** | Horas reales desglosadas, nota individual (`0–10`), PRs, modelos/cuantización de IA y estado por cada uno de los `7` miembros + fila total de consenso | ✅ **`7 / 7` completos y `#71` CERRADA ([PR #132](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/132), `7ff00af`):** total **`240,5 h` reales** · nota grupal **`9 / 10`** (Jorge `85 h` [`10`], Javier `36 h` [`9`], Carlos `30,5 h` [`7`], Inés `25 h` [`8`], Marcos `23 h` [`9`], Pedro `21 h` [`7`] y Pablo `20 h` [`7`]) |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/uml.svg" width="28" align="absmiddle" alt=""> 2. Modelo completo de Visual Paradigm (`SESCAM.vpp`)

- **Archivo completo descargado de Teamwork (`SESCAM.vpp`):** [`docs/diagramas/SESCAM.vpp`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/SESCAM.vpp) (**`13.586.432` bytes / `13,59 MB`**, revisión `23` de Visual Paradigm `18.1` Teamwork, subido entero el `11/12/2026` en el commit [`7e78f44`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/commit/7e78f44) / [PR #126](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/126), cerrando `#70` y `#104`).
- **Índice de fuentes `.puml` y exportaciones `.png`:** [`docs/diagramas/README.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/README.md) · [Galería UML en Wiki](Entregas-y-Evidencias) · [Especificación de los 24 CU](Especificacion-de-casos-de-uso)

| Bloque dentro de `SESCAM.vpp` | Cantidad | Detalle y artefactos exportados en el repositorio |
| :--- | :---: | :--- |
| **Diagramas de Casos de Uso** | **25** | Diagrama maestro (`00-casos-uso/`, `24` CU, `8` actores, herencia `RN-05`, `12 <<include>>`, `2 <<extend>>`) + `1` vista por caso de uso con su especificación completa (actores, pre/postcondiciones, flujo principal y alternativos, `D-056`) |
| **Diagramas de Clases** | **59** | `11` vistas globales/modulares (`01-diseno/` sobre los tipos Java reales) + `24` de Análisis (`BCE`) + `24` de Diseño (`MVC`) repartidos en los `7` módulos |
| **Diagramas de Secuencia** | **24** | `1` secuencia por caso de uso (`modulo-*/`), alineada con los flujos del código real y las reglas `RN-01`–`RN-08` |
| **Máquinas de Estados** | **7** | Ciclo de vida de los enumerados del dominio (`02-estados/`: `EstadoCita`, `EstadoSolicitud`, `EstadoInforme`, `EstadoTurno`, `EstadoEntradaEspera`, `EstadoEnvio`, `EstadoSolicitudCambio`) |
| **TOTAL MODELADO** | **115** | Evidencia visual de VP Teamwork abierta: [`visual-paradigm-teamwork.png`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/imagenes/visual-paradigm-teamwork.png) |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/documento.svg" width="28" align="absmiddle" alt=""> 3. Lista completa de PDFs de las Entregas (Entrega 1 y Entrega 2)

### Entrega 1 — Análisis, Diseño Inicial y Planificación PUD (`ET.01`)
- **PDF oficial ET.01:** [`ISOFT2-26-27-ET.01-2026-ISO2-3B2.02.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-1/ISOFT2-26-27-ET.01-2026-ISO2-3B2.02.pdf) — carpeta [`docs/entregas/entrega-1/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas/entrega-1) (`155 KB`, entregada en Moodle el `13/11/2026`).

### Entrega 2 — Parte Testing / Teoría 2 (`15/12/2026`, `docs/entregas/entrega-2/`)

| Fichero / Recurso | Tipo | Qué contiene y dónde se entrega | Enlace directo |
| :--- | :---: | :--- | :--- |
| **Memoria única Moodle (`ISO2-2026-Grupo3B2.02-Testing.pdf`)** | **PDF (`52` págs.)** | **Único fichero oficial a subir por el coordinador** a Moodle (*Subir Trabajo Teoría 2*, `15/12/2026`): portada con los `7` usuarios de GitHub, reparto Paso 1/2/3, actas nº 9–17, descripción en texto de código/casos/supuestos, cobertura Paso 3, uso de IA en los 9 pasos y los 3 anexos completos | [`ISO2-2026-Grupo3B2.02-Testing.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.pdf) |
| **Paquete de respaldo (`ISO2-2026-Grupo3B2.02-Testing.zip`)** | **ZIP (`2,19 MB`)** | Respaldo completo con la memoria de `52` págs., los `3` PDF individuales en `resoluciones/`, los CSV/PICT/scripts de diseño en `material/` y `LEEME.txt` | [`ISO2-2026-Grupo3B2.02-Testing.zip`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.zip) |
| **P1 · Coste de aparcamiento (`ISO2-2026-Grupo3B2.02-Testing-P1.pdf`)** | PDF individual | Paso 2 diseñado por **Pareja 2** (Pedro y Pablo) · Paso 1: Pareja 1 · Paso 3: Equipo 3 (`538` tests, `100 %` inst./ramas) | [PDF en repo principal](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing-P1.pdf) · [Repo `Testing-P1`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1) · [Informe P1](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/wiki/Informe-de-pruebas) |
| **P2 · Tipología de beca (`ISO2-2026-Grupo3B2.02-Testing-P2.pdf`)** | PDF individual | Paso 2 diseñado por **Equipo 3** (Javier, Marcos e Inés) · Paso 1: Pareja 2 · Paso 3: Pareja 1 (`490` tests, `97,9 %` inst. / `100 %` ramas; actualizado con modelo IA en `#78` y `#77`) | [PDF en repo principal](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing-P2.pdf) · [Repo `Testing-P2`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2) · [Informe P2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/wiki/Informe-de-pruebas) |
| **P3 · Riego de invernaderos (`ISO2-2026-Grupo3B2.02-Testing-P3.pdf`)** | PDF individual | Paso 2 diseñado por **Pareja 1** (Jorge y Carlos) · Paso 1: Equipo 3 · Paso 3: Pareja 2 (`403` tests, `100 %` inst./ramas) | [PDF en repo principal](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing-P3.pdf) · [Repo `Testing-P3`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3) · [Informe P3](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/wiki/Informe-de-pruebas) |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/manual.svg" width="28" align="absmiddle" alt=""> 4. Documentación operativa complementaria

- **Manual de usuario del Portal Web HIS/RIS (`12/12/2026`):** [`docs/manual/manual-usuario-sescam.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/manual/manual-usuario-sescam.md) · [Capturas y guía de ejecución `:8080`](Demo-Web-y-Ejecucion)
- **Actas oficiales de reunión (`nº 1` a `nº 17`):** [Actas de reuniones](Actas-de-reuniones) · [`docs/actas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/actas)
- **Informes Surefire y JaCoCo de la práctica UDP (`650` tests en `develop`):** [Informes de pruebas](Informes-de-pruebas)
- **Autoevaluación y Diario del Proyecto:** [Autoevaluación y experiencia](Autoevaluación-y-experiencia)

[⬅️ Volver al Índice Principal (Home)](Home)
