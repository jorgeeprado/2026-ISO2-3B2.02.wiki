<html>
<body>
<!--StartFragment--><h1 dir="ltr">6. Gestión de Configuración</h1>

<h2 dir="ltr">6.1. Introducción</h2>

<h3 dir="ltr">Propósito</h3>

<p dir="ltr">El propósito de este plan es establecer la guía para gestionar la configuración del <strong>Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM</strong>, garantizando la integridad del producto, facilitando el control de cambios y supervisando su evolución durante todo su ciclo de vida.</p>

<h3 dir="ltr">Alcance del Plan</h3>

<p dir="ltr">El alcance abarca desde la identificación inicial de los artefactos y el control de versiones hasta las auditorías finales, cubriendo desde la fase de Inicio (<strong>Iteración 0</strong>) hasta la entrega en la fase de Transición (<strong>Iteración N</strong>) y su mantenimiento.</p>

<h3 dir="ltr">Relación con la Organización y Otros Proyectos</h3>

<p dir="ltr">El documento se alinea con el estándar <strong>IEEE 828</strong> y con el <strong>Proceso Unificado de Desarrollo (PUD)</strong>, manteniendo un enfoque iterativo, incremental, dirigido por casos de uso y centrado en la arquitectura.</p>

<p dir="ltr" style="">Asimismo, contempla la integración progresiva con servicios hospitalarios centrales (SSO, HCE, admisión y RIS/PACS bajo estándares DICOM, HL7 y FHIR).</p>

<h3 dir="ltr" style="">Términos Clave y Referencias</h3>

<p dir="ltr" style="">Se aplican conceptos clave como:</p>

<ul dir="ltr" style="">
<li><strong>Baseline</strong>: Línea base de configuración.</li>
<li><strong>Branching</strong>: Estrategia de ramas.</li>
<li><strong>Pull Request</strong>: Solicitud de integración revisada.</li>
<li><strong>Release</strong>: Gestión de versiones y liberaciones.</li>
<li><strong>Auditorías de Configuración</strong>: Proceso de revisión y validación.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">6.2. Criterios para la Identificación de los Elementos de Configuración</h2>

<p dir="ltr" style="">Se aplicará control de configuración a todos los artefactos que evolucionan durante el proyecto:</p>

<ul dir="ltr" style="">
<li>Documentos de requisitos y casos de uso.</li>
<li>Actas de reuniones.</li>
<li>Hojas de imputación de horas.</li>
<li>Modelos de análisis y diseño creados en Visual Paradigm o exportados en XML/PlantUML.</li>
</ul>

<p dir="ltr" style="">Al emplear agentes de IA bajo un enfoque Spec-Driven Development (SDD), también se controlan los ficheros Markdown que restringen su comportamiento:</p>

<ul dir="ltr" style="">
<li><code dir="ltr">PLAN.md</code> (planificación)</li>
<li><code dir="ltr">CONTEXT.md</code> (contexto e interfaces)</li>
<li><code dir="ltr">DECISIONS.md</code> (suposiciones y decisiones arquitectónicas)</li>
</ul>

<p dir="ltr" style="">A nivel técnico, se gestionan:</p>

<ul dir="ltr" style="">
<li>El <code dir="ltr">pom.xml</code> raíz y cada submódulo Maven generado por iteración.</li>
<li>Interfaces y clases Java.</li>
<li>Pruebas unitarias y de integración.</li>
<li>Scripts.</li>
<li>Manuales de usuario.</li>
</ul>

<p dir="ltr" style="">Todo elemento se identificará por su versión y quedará vinculado a su Issue en GitHub.</p>

<hr style="">
<h2 dir="ltr" style="">6.3. Limitaciones y Suposiciones</h2>

<h3 dir="ltr" style="">Limitaciones</h3>

<ul dir="ltr" style="">
<li>Presupuesto ajustado, con costes base en recursos humanos de <strong>1.000 €</strong> para la Iteración 0 y de <strong>2.000 €</strong> para la Iteración N.</li>
<li>A ello se suma el coste de licencias o consumo de tokens de los modelos de IA.</li>
</ul>

<h3 dir="ltr" style="">Suposiciones</h3>

<ul dir="ltr" style="">
<li>Tecnología: desarrollo en Java mediante un proyecto multimódulo en Maven, Visual Paradigm para modelado, GitHub (cuenta UCLM) para gestión colaborativa y VS Code con GitHub Copilot Chat como entorno asistido.</li>
<li>El equipo estará compuesto por <strong>6 personas</strong>:
<ul dir="ltr">
<li>2 especialistas en requisitos y análisis.</li>
<li>2 diseñadores e implementadores.</li>
<li>2 testers.</li>
</ul>

</li>
<li>Relación 1:1: cada requisito funcional equivale a un caso de uso y se aborda en una única iteración que produce un módulo Maven independiente.</li>
<li>Arquitectura cliente-servidor multicapa (MVC) orientada a interfaces para clientes de escritorio (Windows, Linux, Mac), móviles (Android, iOS, iPadOS) y web con visor DICOM.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">6.4. Responsabilidades y Autoridades del Plan</h2>

<p dir="ltr" style="">Para asegurar que los ingenieros humanos mantengamos siempre el control (<em>man in the loop</em>), definimos quién responde por cada activo y quién lo aprueba.</p>

<h3 dir="ltr" style="">Autoridades</h3>

<p dir="ltr" style="">El/La <strong>Coordinador/a</strong> actúa como autoridad de configuración (<strong>CM Authority</strong>), supervisando el repositorio y las liberaciones.</p>

<p dir="ltr" style="">Los especialistas en requisitos y análisis, junto con el coordinador en las reuniones, aprueban el catálogo de requisitos y casos de uso antes de cada iteración, registrándolo en actas y en <code dir="ltr">DECISIONS.md</code>.</p>

<h3 dir="ltr" style="">Responsables</h3>

<p dir="ltr" style="">Cada módulo Maven se asigna a un diseñador/implementador en la reunión de iteración mediante un Issue en GitHub, siendo responsable de diseñar sus interfaces y guiar al agente de IA.</p>

<p dir="ltr" style="">Ningún componente se integra sin superar un doble filtro en su Pull Request:</p>

<ul dir="ltr" style="">
<li>La validación de los testers (pruebas y criterios <em>Definition of Done</em>).</li>
<li>La revisión de otro diseñador (interfaces y SOLID).</li>
<li>La aprobación final de fusión del Coordinador/a.</li>
</ul>

<div dir="ltr" style="">
Activo del Proyecto | Responsable de Elaboración | Encargado de Aprobación | Registro y Evidencia
-- | -- | -- | --
Requisitos y Casos de Uso | Especialistas en Requisitos y Análisis | Equipo de Requisitos y Coordinador/a | Actas, Wiki y CONTEXT.md
Arquitectura e Interfaces | Diseñadores del Sistema | Equipo de Diseño y Coordinador/a | Visual Paradigm y DECISIONS.md
Módulo Maven (Componente) | Diseñador asignado + Agente IA | Testers y Diseñador revisor | Pull Request aprobado e Issue
Construcciones y Releases | Equipo completo | Coordinador/a (CM Authority) | Merge en main y tag SemVer

</div>

<hr style="">
<h2 dir="ltr" style="">6.5. Organización del Proyecto</h2>

<p dir="ltr" style="">El equipo trabaja según las disciplinas del PUD (Requisitos, Análisis, Diseño, Implementación y Pruebas, <strong>RADIT</strong>), repartiendo horas y costes en las tablas de planificación.</p>

<p dir="ltr" style="">El análisis del dominio, la priorización, el diseño de interfaces con bajo acoplamiento y el diseño de pruebas recaen en los estudiantes, mientras que los agentes de IA aceleran la implementación de contratos y la ejecución de tests.</p>

<p dir="ltr" style="">El avance se monitoriza en el tablero Kanban de GitHub Projects y en Insights, incorporando al profesor como <em>contributor</em>.</p>

<hr style="">
<h2 dir="ltr" style="">6.6. Responsabilidades de CM</h2>

<h3 dir="ltr" style="">Control de Versiones</h3>

<p dir="ltr" style="">Se utilizará la estrategia <strong>Git Flow</strong> para el control de ramas y versiones del código, prohibiendo terminantemente los commits directos en la rama <code dir="ltr">main</code> y gestionando toda integración mediante Pull Requests revisados.</p>

<h3 dir="ltr" style="">Auditoría</h3>

<p dir="ltr" style="">Antes de cada liberación se realizarán auditorías de configuración para verificar que:</p>

<ul dir="ltr" style="">
<li>Los módulos Maven coinciden con el diseño.</li>
<li>La Wiki y los ficheros de contexto de la IA están actualizados.</li>
<li>Existe trazabilidad completa entre actas de reunión, Issues, ramas, commits, Pull Requests y tablero Kanban.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">6.7. Políticas Aplicables, Directivas y Procedimientos</h2>

<p dir="ltr" style="">Aplicamos el estándar <strong>IEEE 828-2012</strong> junto con <strong>Semantic Versioning</strong> (<code dir="ltr">MAJOR.MINOR.PATCH</code>) tanto para cada componente como para las construcciones globales, articulado mediante cinco tipos de ramas en Git Flow.</p>

<h3 dir="ltr" style="">Estrategia de ramas</h3>

<ul dir="ltr" style="">
<li><code dir="ltr">main</code> aloja solo versiones estables.</li>
<li><code dir="ltr">develop</code> centraliza la integración de las iteraciones.</li>
<li><code dir="ltr">feature/</code>: para cada caso de uso se crea una rama desde <code dir="ltr">develop</code> hasta abrir su Pull Request.</li>
<li><code dir="ltr">release/</code> prepara la entrega e integración final hacia <code dir="ltr">main</code>.</li>
<li><code dir="ltr">hotfix/</code> corrige fallos críticos en producción.</li>
</ul>

<h3 dir="ltr" style="">Plan de versiones</h3>

<ul dir="ltr" style="">
<li>En la <strong>Iteración 0</strong> se fija la línea base y el proyecto Maven padre como <code dir="ltr">v0.1.0</code>.</li>
<li>En cada iteración, el módulo Maven nace en su rama como <code dir="ltr">0.1.0-SNAPSHOT</code> y pasa a <code dir="ltr">1.0.0</code> al aprobarse su Pull Request (subiendo a <code dir="ltr">1.1.0</code> si amplía funciones o a <code dir="ltr">1.0.1</code> por correcciones).</li>
<li>A la vez, la construcción global en <code dir="ltr">develop</code> suma versiones menores por iteración (<code dir="ltr">v1.1.0</code>, <code dir="ltr">v1.2.0</code>, <code dir="ltr">v1.3.0</code>...) hasta la <strong>Iteración N</strong> de transición, donde se empaqueta la release final en <code dir="ltr">main</code>.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">6.8. Actividades Planificadas, Agenda y Recursos</h2>

<h3 dir="ltr" style="">Agenda</h3>

<ul dir="ltr" style="">
<li><strong>Iteración 0</strong>: se configura el repositorio, el proyecto Maven multimódulo, la Wiki y las plantillas de Issues (con objetivos, disciplinas RADIT, interfaces, criterios de aceptación y horas estimadas con y sin IA).</li>
<li><strong>Iteraciones intermedias</strong>: se desarrollan y auditan las ramas por componente.</li>
<li><strong>Iteración N</strong>: se integran todos los módulos, se ejecutan las pruebas globales y se entrega el manual de usuario.</li>
</ul>

<h3 dir="ltr" style="">Recursos de CM</h3>

<ul dir="ltr" style="">
<li>Git y GitHub (Wiki, Issues, Kanban, Insights).</li>
<li>Apache Maven.</li>
<li>Visual Paradigm con PlantUML.</li>
<li>VS Code con GitHub Copilot Chat.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">6.9. Mantenimiento del Plan de CM</h2>

<p dir="ltr" style="">Este plan se revisará al inicio de cada fase del PUD y al cierre de las iteraciones.</p>

<p dir="ltr" style="">Cualquier desviación en fechas, ajuste en los requisitos o cambio en el uso de los agentes de IA se analizará en reunión y se actualizará tanto en este documento como en <code dir="ltr">DECISIONS.md</code> y en la Wiki del repositorio.</p><!--EndFragment-->
</body>
</html>