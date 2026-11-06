## Introducción

El propósito de este plan consiste en establecer una guía clara para gestionar la configuración del **Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del Servicio de Salud de Castilla-La Mancha (SESCAM)**, asegurando la integridad del producto, facilitando el control de los cambios —tanto los realizados manualmente como los asistidos por agentes de IA— y optimizando el control del sistema a lo largo de todo su ciclo de vida[cite: 1, 3, 25, 27].

---

## Alcance del Plan

Este plan abarca desde la identificación inicial de los artefactos y el control de versiones hasta la auditoría de los elementos de configuración del sistema del SESCAM, acompañando al proyecto desde su fase de Inicio (Iteración 0) y su desarrollo incremental por iteraciones, hasta su integración final en la fase de Transición (Iteración N), su despliegue y su futuro mantenimiento[cite: 1, 5, 7, 25, 27].

---

## Relación con la Organización y Otros Proyectos

El plan de CM está alineado con el estándar **IEEE 828**, con el **Proceso Unificado de Desarrollo (PUD)** (dirigido por casos de uso, iterativo e incremental, y centrado en la arquitectura) y con los objetivos académicos de Ingeniería del Software II[cite: 3, 25, 27]. Asimismo, tiene en cuenta la necesidad de diseñar un sistema preparado para integrarse de forma progresiva con otros servicios hospitalarios como el SSO corporativo, la HCE, el sistema de admisión y la plataforma RIS/PACS mediante los estándares DICOM, HL7 y FHIR[cite: 1].

---

## Términos Claves y Referencias

A lo largo del proyecto aplicamos los siguientes conceptos fundamentales[cite: 25, 27]:

* **Baseline (Línea base):** Punto de referencia aprobado para la arquitectura, los requisitos y la configuración del sistema en cada fase[cite: 3, 25, 27].
* **Branching (Git Flow):** Estrategia de ramificación utilizada para aislar el desarrollo de cada funcionalidad e integrar los cambios de forma ordenada[cite: 10, 25, 27].
* **Pull Request (PR):** Mecanismo de revisión y aprobación previo a cualquier fusión de código en las ramas principales[cite: 10].
* **Release y Semantic Versioning:** Liberación controlada de versiones de componentes y construcciones siguiendo el formato `MAJOR.MINOR.PATCH`[cite: 7, 10, 25, 27].
* **Módulo Maven:** Componente independiente desarrollado en una iteración que implementa un caso de uso con bajo acoplamiento[cite: 7, 9].
* **SDD (Spec-Driven Development):** Desarrollo guiado por especificaciones persistentes (`PLAN.md`, `CONTEXT.md`, `DECISIONS.md`) bajo supervisión humana (*man in the loop*)[cite: 3, 4, 11].
* **Auditoría de Configuración:** Revisión periódica para validar que el producto construido cumple los requisitos y guarda coherencia con la documentación[cite: 25, 26, 27].

---

## Criterios para la Identificación de los Elementos de Configuración

Aplicaremos control de configuración a todos los artefactos que evolucionan durante el proyecto[cite: 6, 25, 27]:

* **Documentación de requisitos y seguimiento:** Catálogo de requisitos funcionales y de calidad (ISO 25010), casos de uso, tablas de planificación, actas de reuniones y registros de imputación de horas[cite: 6, 10, 25, 27].
* **Ficheros de contexto y gobierno de IA:** Archivos `PLAN.md`, `CONTEXT.md` y `DECISIONS.md` alojados en el repositorio[cite: 3, 4].
* **Modelos arquitectónicos y de diseño:** Proyectos de Visual Paradigm (`.vpp`) y diagramas generados en XML / PlantUML[cite: 4, 6].
* **Código fuente y construcción:** Proyecto **Maven multimódulo** en Java (`pom.xml` padre, submódulos por componente, interfaces y clases organizadas bajo el patrón MVC)[cite: 4, 7, 9, 25, 27].
* **Activos de prueba y despliegue:** Pruebas unitarias y de integración, scripts de compilación y manuales de usuario[cite: 4, 5, 7, 25, 27].

Cada elemento quedará identificado mediante su versión semántica y vinculado directamente al *Issue* correspondiente de GitHub para mantener una trazabilidad completa[cite: 6, 10, 25, 27].

---

## Limitaciones y Suposiciones

### Limitaciones

* Presupuesto acotado para la ejecución del proyecto, partiendo de unos costes estimados en recursos humanos de 1.000 € para la Iteración 0 y de 2.000 € para la Iteración N, junto con la gestión de licencias y tokens de los modelos LLM empleados[cite: 5, 25, 28].
* Uso del stack tecnológico definido para la asignatura: lenguaje **Java**, gestión multimódulo con **Apache Maven**, modelado en **Visual Paradigm** y control del proyecto en **GitHub**[cite: 4, 6, 7].

### Suposiciones

* El equipo humano está formado por 6 integrantes organizados por perfiles: 2 especialistas en requisitos y análisis, 2 diseñadores e implementadores, y 2 testers, apoyados por agentes de IA bajo supervisión humana[cite: 4, 25, 28].
* Se adopta una correspondencia inicial **1 Requisito Funcional : 1 Caso de Uso : 1 Iteración**, donde cada iteración da lugar a un componente gestionado como un módulo Maven[cite: 5, 7, 9].
* Se aplica una programación orientada a interfaces (*"El Ingeniero diseña las Interfaces; la IA Implementa los Contratos"*) sobre una arquitectura cliente-servidor multidispositivo (escritorio, móvil y web con soporte DICOM)[cite: 1, 9, 25, 28].

---

## Responsabilidades y Autoridades del Plan

### Autoridades y Criterios de Aprobación

* **Autoridad de CM (Coordinador/a del Proyecto):** Es la persona encargada de administrar el repositorio, velar por el cumplimiento del plan de configuración y autorizar las fusiones finales y liberaciones en la rama principal[cite: 6, 10, 26, 28].
* **¿Quién aprueba los requisitos?:** Los **especialistas en requisitos y análisis**, junto con el Coordinador/a tras las reuniones de equipo, validan y aprueban los requisitos y casos de uso antes de iniciar su desarrollo, registrándolo en las actas y en `DECISIONS.md`[cite: 3, 4, 6, 10].
* **¿Quién se responsabiliza de cada componente?:** Cada módulo Maven tiene asignado un **diseñador/implementador responsable**, cuya asignación se acuerda en reunión y queda reflejada nominalmente en el *Issue* de GitHub de esa iteración[cite: 6, 7, 10].
* **¿Quién aprueba los componentes?:** Para aprobar un componente e integrarlo mediante *Pull Request*, debe superar la validación de los **testers** (ejecución exitosa de pruebas y cumplimiento de los criterios de aceptación) y la revisión de diseño de otro compañero, antes de recibir el visto bueno final del **Coordinador/a**[cite: 4, 6, 10, 26].

| Activo / Entregable | Responsable de Elaboración | Autoridad de Aprobación | Evidencia en el Repositorio |
| :--- | :--- | :--- | :--- |
| **Requisitos y Casos de Uso** | Especialistas en Requisitos y Análisis[cite: 4, 25] | Equipo de Requisitos y Coordinador/a[cite: 10, 26] | Actas de reunión, Wiki y `CONTEXT.md`[cite: 4, 6] |
| **Interfaces y Arquitectura** | Diseñadores del Sistema[cite: 4, 9, 25] | Equipo de Diseño y Coordinador/a[cite: 9, 10, 26] | Diagramas VP, `DECISIONS.md` e interfaces Java[cite: 3, 6, 9] |
| **Componente (Módulo Maven)** | Diseñador asignado + Agente IA[cite: 4, 6, 7, 10] | Testers + Diseñador revisor[cite: 4, 10, 25] | *Pull Request* revisado y cierre del *Issue*[cite: 6, 10] |
| **Construcciones y Releases** | Equipo completo[cite: 7, 10, 26] | Coordinador/a del Proyecto[cite: 10, 26] | Merge a `main` y etiqueta SemVer[cite: 7, 10] |

### Compromisos del Equipo

Todo el equipo de trabajo es responsable de seguir este plan, respetar la prohibición de hacer commits directos en `main`, auditar el código sugerido por los agentes de IA y mantener al día la trazabilidad entre reuniones, *Issues* y el tablero Kanban[cite: 4, 6, 10, 26, 28].

---

## Organización del Proyecto

El equipo se organiza siguiendo los roles y disciplinas del PUD reflejados en el documento de planificación, donde se detallan las horas y costes por iteración[cite: 5, 6, 26, 28]. El progreso real del trabajo se coordina y monitoriza de forma continua a través del tablero **Kanban** de GitHub Projects y la sección de **Insights** del repositorio[cite: 6].

---

## Responsabilidades de CM

### Control de Versiones con Git Flow

Utilizamos la estrategia **Git Flow** para organizar las ramas del repositorio, gestionando todas las integraciones mediante **Pull Requests** y evitando cualquier commit directo sobre `main`[cite: 10, 26, 28]:

* **`main`:** Contiene exclusivamente las versiones estables y auditadas del sistema[cite: 10].
* **`develop`:** Rama central de integración donde confluyen los módulos Maven completados en cada iteración[cite: 7, 10].
* **`feature/ItX-CDUY-<modulo>`:** Ramas creadas desde `develop` para desarrollar el componente asignado en cada iteración[cite: 7, 10].
* **`release/vX.Y.Z`:** Ramas destinadas a preparar las entregas, realizar las pruebas de integración y empaquetar el sistema antes de fusionarlo en `main`[cite: 5, 7, 10].
* **`hotfix/vX.Y.Z-<fix>`:** Ramas nacidas desde `main` para resolver incidencias críticas detectadas en versiones ya liberadas[cite: 10].

### Auditoría

Antes de cada liberación realizaremos reuniones de auditoría para comprobar que los componentes cumplen los requisitos establecidos, que superan las pruebas definidas y que la Wiki y los ficheros de contexto (`PLAN.md`, `CONTEXT.md`, `DECISIONS.md`) reflejan fielmente el estado del software[cite: 3, 4, 6, 26, 28].

---

## Políticas Aplicables, Directivas y Procedimientos

Nuestros procedimientos toman como referencia el estándar **IEEE 828-2012** para la gestión de cambios, las auditorías y la liberación de versiones[cite: 26, 29]. Cada tarea se registra en un **Issue de GitHub** con una plantilla que detalla sus objetivos, las disciplinas RADIT implicadas, las interfaces afectadas, los criterios de aceptación (*Definition of Done*) y la estimación de esfuerzo humano frente al asistido por IA[cite: 6].

### Plan de Versiones de Componentes y Construcciones (Semantic Versioning)

Tanto los módulos Maven individuales como las construcciones integradas del sistema se etiquetan siguiendo **Semantic Versioning (`MAJOR.MINOR.PATCH`)**[cite: 7, 10, 26, 29]:

* **Iteración 0 (Fase de Inicio — `v0.1.0`):** Línea base con la planificación, el proyecto Maven padre y los documentos iniciales de especificación[cite: 3, 4, 5, 7].
* **Evolución de cada Componente (Módulo Maven):** Cada componente comienza en su rama `feature/*` como `0.1.0-SNAPSHOT` y pasa a `1.0.0` al aprobarse su *Pull Request* e integrarse en `develop`[cite: 7, 10]. Las ampliaciones posteriores compatibles aumentan la versión menor (`1.1.0`, `1.2.0`) y las correcciones de errores incrementan el parche (`1.0.1`)[cite: 10].
* **Evolución de las Construcciones Globales (*Builds*):** Con cada iteración superada e integrada en `develop`, la construcción general del sistema incrementa su versión menor (`v1.1.0`, `v1.2.0`, `v1.3.0`, etc.) reflejando la incorporación progresiva de los módulos de pacientes, médicos, admisión y administración[cite: 2, 6, 7, 10].
* **Iteración N (Fase de Transición — Release Final):** Integración de todos los componentes, ejecución de las pruebas de integración globales, empaquetado final y entrega del manual de usuario en la rama `main`[cite: 5, 7, 10].

---

## Actividades Planificadas, Agenda y Recursos

### Agenda

* **Iteración 0:** Planificación inicial, definición y aprobación de requisitos base, y configuración del repositorio multimódulo en GitHub[cite: 5, 6, 7, 26, 29].
* **Iteraciones de Elaboración y Construcción:** Desarrollo incremental de cada módulo Maven en su rama correspondiente, revisión de *Pull Requests* y control de versiones por componente[cite: 7, 10, 26, 29].
* **Iteración N (Transición):** Integración final de los módulos, pruebas de integración, despliegue y redacción del manual de usuario[cite: 5, 7].

### Recursos de CM

Nuestra herramienta principal es **Git junto con GitHub**, que utilizamos para el control de versiones, la organización del flujo de trabajo en el tablero Kanban y la documentación centralizada en esta Wiki[cite: 6, 26, 29]. Esto se complementa con **Apache Maven** para la gestión multimódulo, **Visual Paradigm / PlantUML** para el diseño arquitectónico y **VS Code con GitHub Copilot Chat** para el desarrollo asistido[cite: 4, 6, 7].

---

## Mantenimiento del Plan de CM

Este plan se actualizará de forma continua a lo largo de las iteraciones para adaptarse a posibles cambios en los requisitos o ajustes en la planificación del equipo[cite: 6, 26, 29]. Al comienzo de cada nueva fase del PUD revisaremos el documento y dejaremos constancia de cualquier cambio relevante en las actas de reunión y en el fichero `DECISIONS.md` para asegurar la viabilidad e integridad del proyecto[cite: 3, 6, 26, 29].