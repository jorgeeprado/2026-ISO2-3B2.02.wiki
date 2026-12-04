# 📦 Entregas, Modelado y Evidencias Visuales

> **Última actualización:** `04/12/2026` · **Grupo:** `3B2.02` · **Coordinación / SCMP:** Jorge Prado Novillo (`@jorgeeprado`)  
> Esta página centraliza los documentos PDF de entregas oficiales, la galería visual de capturas del proyecto y el acceso al modelado UML maestro (`SESCAM.vpp` + PlantUML + PNGs) separado del código fuente Java.

---

## 📁 1. Estructura Documental en el Repositorio (`docs/`)

| Carpeta / Archivo | Propósito | Estado (`04/12/2026`) |
| :--- | :--- | :--- |
| **[`docs/entregas/entrega-1/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/docs/fase2-estados-modulo3-y-entregas/docs/entregas/entrega-1)** | Memoria oficial PDF de la **Entrega 1** ([`ISOFT2-26-27-ET.01-2026-ISO2-3B2.02.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/docs/fase2-estados-modulo3-y-entregas/docs/entregas/entrega-1/ISOFT2-26-27-ET.01-2026-ISO2-3B2.02.pdf)) | ✅ Subida (`ET.01`) |
| **[`docs/entregas/entrega-2/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/docs/fase2-estados-modulo3-y-entregas/docs/entregas/entrega-2)** | Paquete ZIP y PDFs teóricos de la **Entrega 2 — Testing** (`P1`, `P2`, `P3`, fecha límite `15/12/2026`) | ⏳ Planificada ([Parte Testing](Parte-Testing)) |
| **[`docs/imagenes/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/docs/fase2-estados-modulo3-y-entregas/docs/imagenes)** | Capturas visuales: `github-actions-ci-verde.png`, `jacoco-cobertura-resumen.png`, `ruleset-ramas-protegidas.png` y `tablero-kanban-github.png` *(pendientes VP Teamwork y Portal `:8080`)* | ✅ `4 / 6` subidas |
| **[`docs/diagramas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/docs/fase2-estados-modulo3-y-entregas/docs/diagramas)** | Modelado UML completo (`35` diagramas en Visual Paradigm 18.1 `SESCAM.vpp` + `.puml` + `.png`) | ✅ Fase 1 + Fase 2 (Estados y Módulo 3) |
| **[`docs/actas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/actas)** | Actas oficiales de reuniones (`Acta nº 1` a `Acta nº 8`) | ✅ Actualizadas (`03/12/2026`) |

*(Nota: los enlaces temporales a la rama `docs/fase2-estados-modulo3-y-entregas` pasarán a `develop` tras completar su PR y aprobación por pares).*

---

## 🎨 2. Inventario del Modelado UML (`docs/diagramas/`)

| Bloque | Carpeta | Contenido y Trazabilidad |
| :--- | :--- | :--- |
| **Casos de Uso Globales** | `docs/diagramas/00-casos-uso/` | Diagrama maestro de los `24` CDUs (`CU-01`–`CU-24`), `8` actores, herencia `RN-05`, `12` `<<include>>`, `2` `<<extend>>` |
| **Arquitectura y Diseño Modular** | `docs/diagramas/01-diseno/` | `11` diagramas de diseño sobre los `174` tipos Java reales en `develop` (Cliente-Servidor, `common.interfaces`, DTOs/Enums, `frontend` y `7` módulos backend) |
| **Máquinas de Estados** | `docs/diagramas/02-estados/` | `7` diagramas de estados reales: `EstadoCita`, `EstadoSolicitud`, `EstadoInforme`, `EstadoTurno`, `EstadoEntradaEspera`, `EstadoEnvio`, `EstadoSolicitudCambio` |
| **Módulo 3 (Realización, Informes y DICOM)** | `docs/diagramas/modulo-realizacion-informes-dicom/` | `16` diagramas por caso de uso (`CU-22`, `CU-10`, `CU-09`, `CU-03`): Casos de Uso, Análisis (`BCE`), Diseño (`MVC`) y Secuencia |
| **Módulo 7 (Analítica y Estadísticas)** | [`docs/diagramas/modulo-analitica-estadisticas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-analitica-estadisticas) | `12` `.puml` completos de `CU-11`, `CU-16` y `CU-21` (`PR #87`, `PR #94`) |
| **Módulo 4 (Notificaciones y Calidad)** | [`docs/diagramas/modulo-notificaciones-calidad/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas/modulo-notificaciones-calidad) | `3` `.puml` iniciales de `CU-04` (`PR #88`, `D-042`; pendientes `CU-02`, `CU-24` y actualización `D-043`) |

---

## 📋 3. Checklist de Subida (Entrega 1 y Capturas Visuales)

1. Copiar los PDFs definitivos de la **Entrega 1** en `docs/entregas/entrega-1/` (en la rama activa del proyecto).
2. Guardar las capturas de pantalla clave (Portal Web en `127.0.0.1:8080`, CI verde en GitHub Actions, Rulesets, Kanban y reportes JaCoCo) en `docs/imagenes/`.
3. Añadir la tabla resumen de PDFs e imágenes incrustadas aquí y en el `README.md` raíz del repositorio.
4. Para la **Entrega 2 (`15/12/2026`)**, guardar los 3 PDFs (`P1`, `P2`, `P3`) y el ZIP oficial en `docs/entregas/entrega-2/` y enlazarlos también en **[Parte Testing](Parte-Testing)**.

---

[⬅️ Volver al Índice Principal (Home)](Home) · [Ver Informes de Pruebas](Informes-de-pruebas) · [Ver Parte Testing](Parte-Testing)
