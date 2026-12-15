# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/calidad.svg" width="34" align="absmiddle" alt=""> Plan de Gestión de la Calidad

> **Proyecto:** Sistema de Gestión Radiológica del SESCAM · Grupo `3B2.02` · **Responsable de calidad:** Jorge Prado Novillo (`@jorgeeprado`, coordinador, `D-036`) · **Actualizado:** 15/12/2026
>
> Esta página reúne todo lo relativo a la calidad, que antes estaba repartido entre *Requisitos*, *Informes de pruebas*, *Gestión de configuración* y la *Guía de buenas prácticas*. Junto al [Plan de Gestión de la Configuración](Gestión-de-Configuración), completa la gestión del proyecto.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/documento.svg" width="28" align="absmiddle" alt=""> 1. Propósito, alcance y responsables

- **Qué cubre:** la calidad del **producto** (modelo ISO/IEC 25010) y la del **proceso** (revisiones, integración continua, trazabilidad y mejora continua) durante todo el ciclo PUD, desde la It. 0 hasta la release [`v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0).
- **Responsables:**

| Rol | Quién | Responsabilidad |
| :--- | :--- | :--- |
| Responsable de calidad y de configuración | Jorge Prado Novillo | Define los criterios, vigila el CI y los umbrales, audita antes de cada release y registra las desviaciones en [`DECISIONS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/DECISIONS.md) |
| Responsables de módulo | Pedro, Pablo, Inés, Jorge, Marcos, Carlos y Javier | Tests JUnit de sus CU, cobertura ≥ 80 % y casos límite de su módulo |
| Revisores | Matriz cruzada de [Equipo y roles](Equipo-y-roles) | Aprobar cada PR (`Review > Approve`) comprobando el código, los tests y la declaración de uso de IA |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="28" align="absmiddle" alt=""> 2. Calidad del producto: modelo ISO/IEC 25010

Siguiendo el enfoque de calidad del proyecto ([`CONTEXT.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/CONTEXT.md) §5, `D-038` y `D-054`), se eligen **3 características de ISO/IEC 25010** adaptadas al entorno hospitalario del SESCAM. Para cada una se indican la justificación, el requisito medible, cómo se comprueba automáticamente y en qué iteraciones y tareas entra en el proyecto.

Siguiendo el enfoque de calidad del proyecto (`CONTEXT.md` §5, `DECISIONS.md` `D-038`/`D-054`), se seleccionan **3 características ISO/IEC 25010** adaptadas al entorno hospitalario del SESCAM:

| Característica · Subcaracterística | Justificación en un sistema sanitario | Requisito no funcional medible | Cómo se comprueba automáticamente | Cuándo entra (iteraciones, tareas y fecha real) |
| :--- | :--- | :--- | :--- | :--- |
| **Seguridad · Confidencialidad y No repudio** | Garantiza que historias clínicas, consentimientos e imágenes DICOM solo sean accesibles según rol autorizado y que todo acceso deje rastro inmutable médico-legal. | `RNF-05`, `RNF-06`, `RN-05`, `RN-07`: **100 %** de operaciones sensibles con control RBAC (`SecurityException` / HTTP `401`/`403`) y auditoría síncrona *append-only*. | Suites de autorización, herencia médica (`RN-05`) e inmutabilidad en `*CalidadIso25010Test` y tests de servicio ejecutados en CI (`mvn -B verify`). | **It. 11** `CU-22` (28/10–04/11): firma con *hash* del consentimiento (`RN-04`) · **It. 3** `CU-18` (18/11): matriz RBAC con herencia médica (`RN-05`) · **It. 16** `CU-19` (18–19/11): auditoría *append-only* · [PR #121](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/121) (09/12): RBAC y auditoría en el Módulo 2 · [PR #136](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/136) (12/12): permisos en la API de notificaciones · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) (14/12): caja negra de `CU-18`. |
| **Fiabilidad · Tolerancia a fallos** | Evita que caídas puntuales de sistemas hospitalarios externos (HCE, PACS o canales de mensajería) bloqueen la asistencia clínica ni corrompan el estado guardado. | `RNF-07`, `D-034`, `D-053`, `D-054`: degradación controlada, cola de reintentos en `IHceClient` y preservación de informe firmado aunque falle un envío secundario. | Tests con dobles `@Mock` que simulan excepciones y *timeouts* en conectores externos comprobando consistencia y auditoría de fallos. | **It. 15** `CU-02` (07/11) y **It. 20** `CU-24` (27–29/11): envío por canal con estado `PARCIAL` / `FALLIDA` (`D-043`) · **It. 12** `CU-10` (04–29/11): validación del estudio en el PACS · **It. 13** `CU-09` (30/11): cola de reintentos de `IHceClient` · [PR #111](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/111) (05/12): el informe firmado se conserva aunque falle un aviso (`D-053`) · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) (14/12): caja negra de `CU-10` y `CU-24`. |
| **Adecuación funcional / Mantenibilidad · Corrección y Modularidad** | Permite evolucionar en paralelo 7 módulos asistenciales sin dependencias cruzadas, validando cada caso límite y valor frontera sin regresiones. | `RNF-09`, `RNF-10`, `RNF-11`: **0 dependencias** cruzadas entre módulos `backend/` y cobertura JaCoCo **≥ 80 %** de instrucciones en todos los módulos con lógica. | GitHub Actions (*Build con Maven*, `mvn -B verify`: `650` en `v1.0.0`, `655` tras `PR #136`, `814` con `PR #138` en revisión) + `check` automático de JaCoCo (`8 / 8` en verde). | **It. 0** (05/10–29/11): contratos comunes y módulos independientes; [PR #58](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/58) (21/11): separación cliente-servidor (`D-032`) · cada CU con sus tests JUnit al integrarse (It. 1–24) · **It. N.2** (03–05/12): JaCoCo ≥ 80 % y CI · [PR #137](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/137) (14/12): versión propia por módulo (`D-063`) · [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138) (14/12): clases de equivalencia, valores límite y pairwise en `CU-10`, `CU-18`, `CU-23` y `CU-24`. |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/ci.svg" width="28" align="absmiddle" alt=""> 3. Aseguramiento de la calidad del proceso

| Práctica | Cómo se aplica | Desde | Referencia |
| :--- | :--- | :---: | :--- |
| **Revisión por pares** | Ninguna PR entra en `develop` ni en `main` sin la aprobación de alguien distinto del autor. Si se suben commits nuevos, la aprobación se descarta | 03/12/2026 | Ruleset `Proteger main y develop`, `D-044`–`D-046`, [Equipo y roles](Equipo-y-roles) |
| **Integración continua** | GitHub Actions ejecuta `mvn -B verify` (tests y JaCoCo) en cada PR; el check `build` es obligatorio | 03/12/2026 ([PR #92](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/92)) | [`maven.yml`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/workflows/maven.yml), [Informes de pruebas §1](Informes-de-pruebas) |
| **Umbral de cobertura** | JaCoCo ≥ 80 % de instrucciones en los 8 módulos con lógica; si no se llega, el build falla | 03/12/2026 | `RNF-10` |
| **Arquitectura verificada** | Los 7 módulos de `backend/` solo dependen de `modulo-common-interfaces`: 0 dependencias cruzadas | It. 0 · [PR #58](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/58) | `RNF-09`, `RNF-11`, `D-032` |
| **Uso de IA controlado (*man-in-the-loop*)** | La plantilla de PR obliga a declarar qué hizo la IA y qué revisaron los humanos; [`AGENTS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/AGENTS.md) fija las reglas para los agentes | It. 0 | `D-037`, [plantilla de PR](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/pull_request_template.md) |
| **Trazabilidad** | Acta → issue (etiquetas, milestone y estimación con y sin IA) → rama `feature/` → commits (`#ID`) → PR con CI y aprobación → tablero → wiki | It. 0 | [Gestión de configuración §5](Gestión-de-Configuración), [Tablero y Roadmap](Tablero-Kanban-y-Roadmap) |
| **Decisiones y desviaciones registradas** | Cada cambio de criterio o desviación del plan se registra como decisión (`D-001`…`D-064`) y, si procede, en un acta | It. 0 | [Decisiones](Decisiones), [Actas](Actas-de-reuniones) |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/cobertura.svg" width="28" align="absmiddle" alt=""> 4. Métricas y resultados

| Métrica | Objetivo | Resultado | Dónde se ve |
| :--- | :---: | :---: | :--- |
| Tests en verde | 100 % | ✅ 650 en `v1.0.0` y **814** en `develop` (0 fallos, 0 errores, 0 omitidos) | [Informes de pruebas §2](Informes-de-pruebas) |
| Cobertura JaCoCo (instrucciones) | ≥ 80 % por módulo con lógica | ✅ 8 de 8 checks cumplidos | [Informes de pruebas §2](Informes-de-pruebas) |
| Dependencias cruzadas entre módulos `backend/` | 0 | ✅ 0 | `pom.xml` de cada módulo |
| PR fusionadas con CI en verde y aprobación ajena | 100 % desde el Ruleset | ✅ | Historial de [PR](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pulls?q=is%3Apr+is%3Amerged) |
| Diseño de pruebas de caja negra en los CU principales | Clases de equivalencia, valores límite y combinación justificada | ✅ `CU-10`, `CU-18`, `CU-23` y `CU-24` (159 casos) | [Informes de pruebas §3.3](Informes-de-pruebas) |
| Fallos detectados | Registrados y cerrados o asumidos | ✅ Ver issues de bugs y brechas | [Informes de pruebas §4](Informes-de-pruebas) |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/diagnostico.svg" width="28" align="absmiddle" alt=""> 5. Mejora continua

- **Revisiones externas:** la revisión de la profesora del 14/12 ([Acta nº 18](Acta-nº18)) llevó a la versión propia por módulo (`D-063`), a registrar el inicio real y las horas reales (`D-064`) y al diseño de caja negra de 4 CU ([PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138)). En la presentación pidió reunir la gestión de la calidad en una sola página, que es esta.
- **Defectos encontrados al probar:** se registran como brechas o mejoras en [Informes de pruebas §4](Informes-de-pruebas) aunque no se corrijan en `v1.0.0`.
- **Autoevaluación:** lecciones aprendidas en [Autoevaluación y experiencia](Autoevaluación-y-experiencia).

### 5.1. Refactorización asistida por IA: antes y después ([PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129), `D-059`, 12/12)

- **Problema:** `ConsentimientoRepositoryInMemory` (Módulo 3, `CU-22` / `RN-04`) guardaba las firmas en un `ConcurrentHashMap`. Ese mapa no conserva el orden de inserción, así que `buscarPorPacienteYPrueba` (que se queda con la última firma) podía devolver una firma anterior. Se detectó en las pruebas del Portal Web: una firma nueva y válida (eGFR 88,5) podía quedar tapada por otra anterior.
- **IA usada:** Antigravity / Gemini localizó la causa y propuso el cambio de estructura. Jorge Prado revisó el diff, lo reprodujo en el servidor local y pasó `mvn -B -o clean verify` (649 tests en verde, 8/8 checks de JaCoCo).
- **Qué se refactoriza:** solo la estructura interna del repositorio. La interfaz `IConsentimientoRepository` y sus llamadas no cambian.

| Antes | Después |
| :--- | :--- |
| `Map<String, ConsentimientoDTO> storage = new ConcurrentHashMap<>();` | `Map<String, ConsentimientoDTO> storage = new LinkedHashMap<>();` |
| `storage.put(copia.getId(), copia);` | `synchronized (storage) { storage.remove(copia.getId()); storage.put(copia.getId(), copia); }` (al actualizar una firma pasa al final) |
| `storage.values().stream().filter(...).reduce((a, b) -> b)` → orden de *hash*, la «última» es arbitraria | El mismo *stream* dentro de `synchronized (storage)` → orden de inserción, la última es la firma más reciente |
| Lecturas y `clear()` sin bloque común | Todas las operaciones en `synchronized (storage)`, así sigue siendo seguro entre hilos |

- **Pruebas que lo cubren:** `ConsentimientoRepositoryInMemoryTest#testUltimaFirmaPrevaleceSobreAnteriores` y `ConsentimientoServiceTest#testUltimaFirmaPrevaleceEnValidacionSecuencial` (+2 tests en el Módulo 3). En la [PR #138](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/138), el caso `REFIRMADO` de `CU-10` vuelve a comprobarlo.
- **Característica ISO 25010:** adecuación funcional (corrección) y mantenibilidad. El cambio queda aislado en una clase, sin tocar los contratos.

---

[⬅️ Volver al Índice Principal (Home)](Home)
