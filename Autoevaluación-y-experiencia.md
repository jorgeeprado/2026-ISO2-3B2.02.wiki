# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/autoevaluacion.svg" width="34" align="absmiddle" alt=""> Autoevaluación y experiencia individual

> **Plazo:** 12/12/2026 ([#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71)) · **Requisito obligatorio de la asignatura:** Cada integrante del equipo debe redactar de forma individual su valoración personal, autocrítica técnica/organizativa y reflexión crítica sobre el uso de agentes de Inteligencia Artificial (*AI4SE*, ventajas, riesgos detectados y papel *man-in-the-loop*).

---

## 1. <img src="https://github.com/jorgeeprado.png?size=60" width="28" align="absmiddle" alt=""> Jorge Prado Novillo ([`@jorgeeprado`](https://github.com/jorgeeprado)) — Coordinador / SCMP / Módulo 3
- **Contribución principal:** Coordinación general y gobierno SCMP (`D-036`, Rulesets, Wiki, Actas y Tablero Kanban), arquitectura multimódulo y reestructuración Cliente-Servidor (`It. 0`, `D-032`), implementación integral del Módulo 3 (`CU-22`, `CU-10`, `CU-09`, `CU-03`, cierre ISO/IEC 25010 `D-038`), integración E2E Cliente-Servidor y Portal Web (`It. N.1` / `PR #84`) y consolidación del modelo maestro en Visual Paradigm 18.1 (`SESCAM.vpp` y `docs/diagramas/`).
- **Autocrítica y lecciones aprendidas:** Aunque la arquitectura desacoplada por contratos (`modulo-common-interfaces`) evitó bloqueos entre los 7 integrantes y permitió integrar los módulos sin dependencias cruzadas, cometimos tres fallos de proceso importantes detectados en la revisión del `03/12`: (1) no activar GitHub Actions (`.github/workflows/maven.yml`) desde la Iteración 0 y depender inicialmente de compilaciones Maven locales; (2) mantener el ruleset de `develop`/`main` con 0 aprobaciones requeridas permitiendo merges propios sin *Review > Approve*; y (3) no haber publicado a tiempo las tags/releases `v0.1.0–v0.3.0`. Aprendí que la gobernanza técnica (CI, rulesets estrictos, plantillas de PR y validación temprana de contratos como `CU-17`) debe automatizarse desde el día 1 y no confiarse solo a revisiones manuales al final del bloque.
- **Experiencia con Agentes de IA:** Los agentes de IA (GitHub Copilot / Antigravity / Gemini) aceleraron enormemente la generación de esqueletos MVC, adaptadores, pruebas unitarias repetitivas, auditorías de calidad ISO/IEC 25010 y la automatización reproducible de diagramas UML/XML para Visual Paradigm. Sin embargo, comprobé de primera mano el principio *man-in-the-loop*: sin guardarraíles estrictos (`CONTEXT.md`, `DECISIONS.md`, `PLAN.md`), la IA tiende a proponer dependencias directas entre módulos, omitir validaciones de seguridad/edge-cases (como el aislamiento entre pacientes en `CU-03` o la propagación real de `RN-04` en `CU-10`), o aceptar versiones heredadas desalineadas. Mantener contratos comunes claros, revisión humana de cada diff y compilación/tests obligatorios (`mvn verify`) resultó imprescindible para garantizar calidad real.

---

## 2. <img src="https://github.com/pedrodlafuente.png?size=60" width="28" align="absmiddle" alt=""> Pedro de la Fuente Pintado ([`@pedrodlafuente`](https://github.com/pedrodlafuente)) — Módulos 1 y 6
- **Contribución principal:** Diseño e implementación de agendas (`CU-14`), listas de espera (`CU-15`), citación administrativa (`CU-13`), decisiones `D-011`–`D-026` y catálogo (`CU-17`).
- **Autocrítica y lecciones aprendidas:** *(Pendiente de completar por Pedro al cierre del proyecto)*
- **Experiencia con Agentes de IA:** *(Pendiente de completar por Pedro al cierre del proyecto)*

---

## 3. <img src="https://github.com/PabloSanchezOr.png?size=60" width="28" align="absmiddle" alt=""> Pablo Sánchez Orozco ([`@PabloSanchezOr`](https://github.com/PabloSanchezOr)) — Módulos 1 y 6
- **Contribución principal:** Implementación de autogestión (`CU-01`), consulta de solicitudes/agendas (`CU-08`), reasignación <48h (`CU-23`), decisiones `D-027`–`D-031` y catálogo (`CU-17`).
- **Autocrítica y lecciones aprendidas:** *(Pendiente de completar por Pablo al cierre del proyecto)*
- **Experiencia con Agentes de IA:** *(Pendiente de completar por Pablo al cierre del proyecto)*

---

## 4. <img src="https://github.com/Neesii.png?size=60" width="28" align="absmiddle" alt=""> Inés Ballesteros Ontalba ([`@Neesii`](https://github.com/Neesii)) — Módulo 2
- **Contribución principal:** Redacción de actas iniciales (`Acta nº 1` y `Acta nº 2`) y desarrollo del módulo de prescripción y seguimiento (`CU-06`, `CU-05`, `CU-07`).
- **Autocrítica y lecciones aprendidas:** *(Pendiente de completar por Inés al cierre del proyecto)*
- **Experiencia con Agentes de IA:** *(Pendiente de completar por Inés al cierre del proyecto)*

---

## 5. <img src="https://github.com/marcoss66.png?size=60" width="28" align="absmiddle" alt=""> Marcos Díaz-Pavón Romero ([`@marcoss66`](https://github.com/marcoss66)) — Módulo 4
- **Contribución principal:** Notificaciones multicanal y API REST/JPA (`CU-02.1`, `CU-02.2`), alertas por hallazgos críticos (`CU-24`, `D-033`) e incidencias/encuestas (`CU-04`).
- **Autocrítica y lecciones aprendidas:** CU-04 era el último caso de uso de mi módulo. He aprendido a manejar mejor GitHub y la gestión de ramas.
- **Experiencia con Agentes de IA:** Mi experiencia con la IA es buena, aunque hay que guiarla muy bien.

---

## 6. <img src="https://github.com/carldm011.png?size=60" width="28" align="absmiddle" alt=""> Carlos de la Dueña Marques ([`@carldm011`](https://github.com/carldm011)) — Módulo 5
- **Contribución principal:** Gestión de pacientes con baja lógica (`CU-12`), RBAC con herencia médica (`CU-18`), auditoría clínica inmutable (`CU-19`) e integración externa (`CU-20`).
- **Autocrítica y lecciones aprendidas:** *(Pendiente de completar por Carlos al cierre del proyecto)*
- **Experiencia con Agentes de IA:** *(Pendiente de completar por Carlos al cierre del proyecto)*

---

## 7. <img src="https://github.com/javiglr.png?size=60" width="28" align="absmiddle" alt=""> Javier Gómez-Lobo Ramírez ([`@javiglr`](https://github.com/javiglr)) — Módulo 7
- **Contribución principal:** Módulo 7 (`modulo-analitica-estadisticas`): estadísticas clínicas de solicitudes y seguimiento (`CU-11`, PR #36), informes operativos de ocupación de agendas y demoras (`CU-16`, PR #37) y cuadro de mando global con su cobertura (`CU-21`, PR #87, decisiones `D-039`–`D-041`). Integración continua del repositorio: workflow `maven.yml` con Java 17, JaCoCo en todos los módulos y plantilla de PR (PR #92, primer build en verde el 03/12), y registro de las desviaciones de CI, releases y aprobaciones (PR #93). Diagramas de análisis, diseño y secuencia de `CU-11`, `CU-16` y `CU-21`, primero en PlantUML (PR #94) y después en Visual Paradigm con sus PNG (#103, PR #119). En la Parte Testing, dentro del Equipo 3: implementación del Problema 3 (Riego de invernaderos), diseño de los casos del Problema 2 y pruebas JUnit/JaCoCo del Problema 1.
- **Autocrítica y lecciones aprendidas:** Implementé `CU-11` y `CU-16` pronto (09/11), pero dejé `CU-21` y su cobertura para el final (01/12) y los diagramas para después del código, cuando lo correcto en RADIT es que el análisis y el diseño vayan por delante. Eso me obligó a ajustar los diagramas a lo ya implementado en lugar de usarlos para decidir. También montamos la CI tarde: hasta el 03/12 dependíamos de compilar en local, y al activarla salió que tres módulos no tenían JaCoCo. Lo hice yo, y la lección es que la CI y las reglas de calidad tienen que estar desde la Iteración 0, no como corrección tras la revisión. En lo organizativo, aprendí a trabajar con git flow (feature → develop por PR, release → main), a cuidar detalles como los finales de línea CRLF entre Windows y Linux y a no confiar en que `Closes #N` cierre la issue cuando la PR va a `develop`. Me quedo con la importancia de dejar escrito cada criterio en `DECISIONS.md`, porque en el Testing los casos de prueba dependían de que las decisiones del README fueran claras.
- **Experiencia con Agentes de IA:** Usé herramientas de IA para generar la estructura MVC de los casos de uso, tests repetitivos, los diagramas en PlantUML y su paso a XML para importarlos en Visual Paradigm, y para redactar documentación y descripciones de PR. Me ahorraron mucho tiempo en el trabajo mecánico, pero comprobé que hay que guiarlas y revisarlas siempre (*man-in-the-loop*): proponían decisiones de negocio que no eran las nuestras (en el Problema 3 sus propuestas no coincidían con nuestras decisiones D1–D9), daban por buenos casos límite sin comprobarlos y a veces no conocían el contexto del equipo, como las reglas del repositorio o los acuerdos de las actas. Lo que me funcionó fue darles contexto escrito (`CONTEXT.md`, `DECISIONS.md`, el README), revisar cada cambio antes de hacer commit, compilar y pasar los tests (`mvn verify`) y declarar en cada PR qué había hecho la IA y qué había revisado yo.

