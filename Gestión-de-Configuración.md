## Introducción

El propósito del plan consiste en establecer una guía para la gestión de configuración del **Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del Servicio de Salud de Castilla-La Mancha (SESCAM)**, asegurando la integridad del producto, facilitando el control de cambios (tanto humanos como asistidos por agentes de IA bajo enfoque *Spec-Driven Development*) y optimizando el control del sistema a lo largo de todo su ciclo de vida.

---

## Alcance del Plan

Este plan abarca desde la identificación y el control de versiones hasta la auditoría de los elementos de configuración del sistema de Radiodiagnóstico del SESCAM, iniciando en su fase de Inicio (Iteración 0) y desarrollo incremental por iteraciones, hasta su integración en la fase de Transición (Iteración N), mantenimiento y futura evolución.

---

## Relación con la Organización y Otros Proyectos

El plan de CM está alineado con los estándares de la **IEEE 828**, la metodología del **Proceso Unificado de Desarrollo (PUD)** (dirigido por casos de uso, iterativo e incremental, y centrado en la arquitectura) y los objetivos específicos del proyecto de Ingeniería del Software II, contemplando su integración mediante interfaces con servicios hospitalarios externos (SSO, HCE, Admisión y RIS/PACS bajo estándares DICOM, HL7 y FHIR).

---

## Términos Claves y Referencias

Se aplican términos como:

* **Baseline:** Línea base de configuración y arquitectura del sistema.
* **Branching (Git Flow):** Estrategia de ramificación para el desarrollo aislado e integración controlada.
* **Pull Request (PR):** Mecanismo obligatorio de revisión e integración de código entre ramas.
* **Release y Build:** Gestión de versiones y construcciones mediante **Semantic Versioning (SemVer)**.
* **Módulo Maven:** Componente software independiente desarrollado en cada iteración del PUD.
* **SDD (Spec-Driven Development):** Desarrollo guiado por especificaciones persistentes (`PLAN.md`, `CONTEXT.md`, `DECISIONS.md`) con supervisión humana (*man in the loop*).
* **Configuración de Auditorías:** Proceso de revisión, trazabilidad y validación antes de cada liberación.

---

## Criterios para la Identificación de los Elementos de Configuración

Se aplicará CM a todos los componentes y artefactos del sistema, incluyendo:

* **Documentos de requisitos y gestión:** Especificación de requisitos funcionales y no funcionales (ISO 25010), casos de uso, tablas de planificación, actas de reuniones y hojas de imputación de horas.
* **Artefactos de control para Agentes IA:** Ficheros `PLAN.md`, `CONTEXT.md`, `DECISIONS.md` y prompts persistentes.
* **Modelos de análisis y diseño:** Ficheros de Visual Paradigm (`.vpp`) y diagramas en formato XML / PlantUML.
* **Código fuente y construcción:** Proyecto **Maven multimódulo** en Java (`pom.xml` raíz, `pom.xml` de cada submódulo, interfaces y clases bajo arquitectura MVC).
* **Pruebas y documentación de usuario:** Pruebas unitarias y de integración (JUnit), scripts de construcción y manuales de usuario.

Los elementos de configuración serán identificados de forma única siguiendo la convención `<Módulo>-<Artefacto>-v<X.Y.Z>` y enlazados a su respectivo *Issue* en GitHub para un control y trazabilidad efectivos.

---

## Limitaciones y Suposiciones

### Limitaciones

* Recursos económicos limitados por parte del cliente y presupuesto acotado (con costes base fijados en 1.000 € para la Iteración 0 y 2.000 € para la Iteración N en recursos humanos, más el coste de licencias/uso de modelos LLM).
* Restricciones tecnológicas del entorno académico: desarrollo en **Java**, construcción mediante **Apache Maven multimódulo**, modelado con **Visual Paradigm** y gestión integral en **GitHub**.

### Suposiciones

* El equipo humano se estructura en roles especializados según las disciplinas RADIT:
  * Especialistas en requisitos y análisis.
  * Diseñadores e implementadores.
  * Testers (responsables de pruebas y calidad).
* Uso de **agentes de IA** (GitHub Copilot Chat en VS Code) como herramienta de ejecución para implementar contratos y pruebas bajo supervisión humana (*"El Ingeniero diseña las Interfaces; la IA Implementa los Contratos"*).
* Relación **1 Requisito Funcional : 1 Caso de Uso (1:1)** y **1 Caso de Uso : 1 Iteración (1:1)**, generando un componente/módulo Maven por iteración.
* Enfoque cliente-servidor multidispositivo (escritorio Windows/Linux/Mac, móvil Android/iOS/iPadOS y web con visor DICOM).

---

## Responsabilidades y Autoridades del Plan

### Autoridades y Aprobaciones

* **Autoridad de CM (Coordinador/a del Proyecto):** Encargado/a de evaluar y aprobar cambios en la configuración global, gestionar el repositorio y autorizar las fusiones finales en la rama principal.
* **Aprobación de Requisitos:** Los **Especialistas en Requisitos y Análisis**, junto con el Coordinador/a del proyecto en las reuniones de equipo, aprueban formalmente los requisitos y casos de uso antes de cada iteración.
* **Responsabilidad de cada Componente:** Cada módulo Maven tiene asignado un **Diseñador/Implementador responsable**, registrado nominalmente en el *Issue* correspondiente de GitHub tras la reunión de planificación de la iteración.
* **Aprobación de Componentes:** Todo componente desarrollado requiere superar una doble revisión en su *Pull Request* antes de integrarse:
  1. **Validación de Pruebas y Diseño:** Aprobación por parte de los **Testers** (superación de pruebas unitarias/integración y criterios *Definition of Done*) y revisión de código por otro diseñador (cumplimiento de interfaces y principios SOLID).
  2. **Aprobación de Integración:** Fusión (*merge*) autorizada por el Coordinador/a de CM.

### Matriz de Responsabilidades y Aprobación

| Elemento / Actividad | Responsable de Realización | Responsable de Aprobación | Evidencia en GitHub |
| :--- | :--- | :--- | :--- |
| **Requisitos y Casos de Uso** | Especialistas en Requisitos y Análisis | Líder de Requisitos y Coordinador/a | Actas de reunión, Wiki y `CONTEXT.md` |
| **Diseño de Interfaces y Arquitectura** | Diseñadores de Software | Equipo de Diseño y Coordinador/a | Diagramas VP, `DECISIONS.md` e interfaces Java |
| **Componente (Módulo Maven)** | Diseñador asignado + Agente IA | Testers (Pruebas) + Diseñador revisor | Cierre de Issue y aprobación de *Pull Request* |
| **Liberación de Construcción (Release)** | Equipo completo | Coordinador/a del Proyecto (CM Authority) | Merge a `main` y Tag SemVer (`vX.Y.Z`) |

### Responsables

El equipo de trabajo será responsable de:

* Seguir estrictamente el plan de gestión de configuración y la estrategia Git Flow.
* Mantener la trazabilidad entre actas de reuniones, *Issues*, ramas, *commits*, *Pull Requests* y el tablero Kanban.
* Auditar y validar todo el código generado por los agentes de IA antes de abrir un *Pull Request*.

---

## Organización del Proyecto

El equipo se organiza de acuerdo con los roles descritos en el documento de planificación (Requisitos/Análisis, Diseño/Implementación y Pruebas), con la asignación de horas, costes e iteraciones detallada en las tablas de planificación y monitorizada mediante el tablero **Kanban** de GitHub Projects y la sección **Insights**.

---

## Responsabilidades de CM

### Control de Versiones y Ramificación (Git Flow)

Se utilizará el sistema **Git Flow** para el control de ramas y versiones del código, **prohibiendo los commits directos en la rama `main`** y gestionando toda integración mediante **Pull Requests (PR)**:

* **`main`:** Rama principal con las versiones estables y definitivas del producto. Solo recibe código mediante *Pull Request* desde ramas `release/*` o `hotfix/*`.
* **`develop`:** Rama de integración donde se fusionan mediante *Pull Request* los módulos Maven completados en cada iteración.
* **`feature/ItX-CDUY-<modulo>`:** Ramas creadas desde `develop` para desarrollar el componente/módulo Maven correspondiente a cada iteración (ej. `feature/It1-CDU1-catalogo-pruebas`).
* **`release/vX.Y.Z`:** Ramas para preparar la liberación de un conjunto integrado de componentes y realizar las pruebas de integración previas al paso a `main`.
* **`hotfix/vX.Y.Z-<fix>`:** Ramas nacidas desde `main` para solventar fallos críticos en versiones ya liberadas.

### Auditoría

Se realizarán reuniones y auditorías de configuración antes de cada liberación (*release*) para verificar que se cumplan los requisitos preestablecidos, que los criterios de aceptación (*Definition of Done*) de los *Issues* estén satisfechos y que la documentación de la Wiki y los ficheros `PLAN.md`, `CONTEXT.md` y `DECISIONS.md` estén sincronizados con el código.

---

## Políticas Aplicables, Directivas y Procedimientos

Aplicaremos procedimientos basados en el estándar **IEEE 828-2012** para:

* Auditoría física y funcional de configuración.
* Control de cambios trazado mediante **GitHub Issues** (con plantilla de objetivos, disciplinas RADIT, contratos/interfaces, criterios de aceptación y estimación de horas con y sin IA) y **Pull Requests**.
* Liberación de versiones y empaquetado multimódulo con **Apache Maven**.

### Plan de Versiones de Componentes y Construcciones (Semantic Versioning)

Se utilizará **Semantic Versioning (`MAJOR.MINOR.PATCH`)** (http://semver.org/) tanto para cada componente individual (módulo Maven) como para las construcciones globales del sistema:

* **MAJOR (`X.0.0`):** Cambios arquitectónicos o de interfaces incompatibles con versiones anteriores, o liberación de la versión completa del producto.
* **MINOR (`X.Y.0`):** Adición de un nuevo módulo/componente funcional en una iteración manteniendo compatibilidad con las interfaces existentes (ej. `v1.3.0` al integrar el módulo de gestión de citas).
* **PATCH (`X.Y.Z`):** Corrección de defectos (*bugfixes*) o refactorizaciones internas sin alterar las interfaces del componente.

| Fase / Hito | Elemento Versionado | Versión Asignada | Descripción del Alcance |
| :--- | :--- | :--- | :--- |
| **Iteración 0 (Inicio)** | Proyecto Raíz / Documentación | `v0.1.0` | Configuración inicial del repositorio, `pom.xml` padre, `PLAN.md`, `CONTEXT.md`, `DECISIONS.md` y planificación base. |
| **Desarrollo en Iteración $i$** | Submódulo Maven en rama `feature/*` | `0.1.0-SNAPSHOT` | Desarrollo en curso del caso de uso de la iteración (interfaces + implementación asistida por IA + tests unitarios). |
| **Cierre de Iteración $i$** | Submódulo Maven validado | `1.0.0` (y sucesivas `1.Y.Z`) | Componente aprobado tras superar el *Pull Request* e integrarse en `develop`. |
| **Construcciones (Builds)** | Sistema Integrado en `develop` | `v0.2.0` ... `v1.X.0` | Incremento menor por cada iteración/módulo integrado (Pacientes, Médicos, Admisión, Administración). |
| **Iteración N (Transición)** | Release Final en `main` | `v1.0.0` (Release Final) | Integración total de todos los módulos Maven, pruebas de integración superadas, empaquetado y manual de usuario. |

---

## Actividades Planificadas, Agenda y Recursos

### Agenda

* **Iteración 0 (Fase de Inicio):** Centrada en la planificación del proyecto, definición de requisitos, creación del repositorio y estructura multimódulo Maven, y configuración del tablero Kanban.
* **Iteraciones $1 \dots N-1$ (Fases de Elaboración y Construcción):** Desarrollo incremental de cada módulo Maven siguiendo Git Flow, revisiones de *Pull Requests* y etiquetado SemVer de componentes.
* **Iteración N (Fase de Transición):** Integración final de todos los componentes, pruebas de integración, despliegue y cierre del proyecto.

### Recursos de CM

Las principales herramientas serán:

* **Git y GitHub:**
  * Control de versiones con estrategia Git Flow y *Pull Requests*.
  * Documentación centralizada del proyecto en la **Wiki**.
  * Organización y trazabilidad del flujo de trabajo mediante **Issues**, **Projects (Kanban)** e **Insights**.
* **Apache Maven:** Gestión de dependencias, compilación y empaquetado multimódulo.
* **Visual Paradigm y PlantUML:** Modelado y trazabilidad de casos de uso y arquitectura orientada a interfaces.
* **VS Code / Eclipse + Agentes IA (GitHub Copilot Chat):** Entorno de desarrollo asistido bajo reglas de *Spec-Driven Development*.

---

## Mantenimiento del Plan de CM

Actualizaciones continuas del plan según posibles cambios en los requisitos, desviaciones de la planificación y ajustes durante cada iteración. Se establecerán revisiones periódicas del plan al inicio de cada fase del PUD y en las reuniones de seguimiento del equipo, registrando cualquier decisión en las actas y en el fichero `DECISIONS.md` para asegurar la integridad y viabilidad de los cambios aplicados.