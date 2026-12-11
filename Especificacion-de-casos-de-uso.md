# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="34" align="absmiddle" alt=""> Especificación de los 24 casos de uso

> **Estado a 11/12/2026.** Especificación textual de los 24 CU de SESCAM: actores, precondiciones, flujo principal, flujos alternativos, postcondiciones, reglas de negocio y trazabilidad. Está escrita a partir del código de `develop` y de los diagramas de secuencia de [`docs/diagramas/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/diagramas); la misma especificación está en la descripción de cada caso de uso de `SESCAM.vpp`.
>
> **Relacionado:** [Requisitos y casos de uso](Requisitos-y-casos-de-uso) (actores, reglas `RN-01`–`RN-08`, RNF y matriz de trazabilidad) · Issue [#104](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/104)

**Cómo leer cada ficha.** Los pasos del flujo principal están numerados. Cada flujo alternativo indica el paso en el que se desvía, por ejemplo **A2 (paso 3)**, y la excepción o respuesta con la que termina. Los nombres de clases y métodos son los reales del código. Los actores son los del [catálogo de actores](Requisitos-y-casos-de-uso): el Médico hereda las capacidades del Paciente (RN-05), y la auditoría de CU-19 es síncrona e inmutable (RN-07) en todos los casos que la incluyen.

| Módulo | Casos de uso |
| :--- | :--- |
| `modulo-citas-agendas` | [CU-01](#cu-01--consultar-y-autogestionar-citas-por-paciente) · [CU-08](#cu-08--consultar-estado-de-solicitudes-y-agendas-disponibles) · [CU-13](#cu-13--asignar-reprogramar-y-cancelar-citas-definitivamente) · [CU-14](#cu-14--administrar-agendas-diarias-de-médicos-y-salas) · [CU-15](#cu-15--gestionar-listas-de-espera-prioridades-y-huecos) · [CU-23](#cu-23--reasignación-inteligente-de-huecos-liberados--48-h) |
| `modulo-prescripcion-seguimiento` | [CU-05](#cu-05--consultar-información-de-seguimiento-periódico) · [CU-06](#cu-06--prescribir-prueba-diagnóstica-puntual) · [CU-07](#cu-07--prescribir-seguimiento-periódico-automatizado) |
| `modulo-realizacion-informes-dicom` | [CU-03](#cu-03--consultar-historial-de-pruebas-realizadas) · [CU-09](#cu-09--crear-y-consultar-informes-clínicos-y-visor-dicom) · [CU-10](#cu-10--registrar-realización-de-prueba-e-incidencias) · [CU-22](#cu-22--firmar-consentimiento-informado-y-checklist-de-seguridad) |
| `modulo-notificaciones-calidad` | [CU-02](#cu-02--emitir-y-consultar-notificaciones-y-recordatorios) · [CU-04](#cu-04--comunicar-incidencias-y-encuestas-de-satisfacción) · [CU-24](#cu-24--emitir-alerta-clínica-por-hallazgo-radiológico-crítico) |
| `modulo-usuarios-seguridad` | [CU-12](#cu-12--alta-modificación-y-baja-lógica-de-pacientes) · [CU-18](#cu-18--gestionar-roles-y-permisos-de-usuarios-rbac) · [CU-19](#cu-19--auditar-actividades-y-accesos-a-datos-clínicos) · [CU-20](#cu-20--gestionar-integración-con-sistemas-externos-ssohcepacs) |
| `modulo-catalogo-configuracion` | [CU-17](#cu-17--configurar-catálogo-de-pruebas-y-parámetros-del-sistema) |
| `modulo-analitica-estadisticas` | [CU-11](#cu-11--consultar-estadísticas-de-prescripción-médica) · [CU-16](#cu-16--generar-informes-operativos-de-ocupación-y-demoras) · [CU-21](#cu-21--generar-estadísticas-globales-y-cuadros-de-mando) |

---

## CU-01 · Consultar y autogestionar citas por paciente

| | |
| :--- | :--- |
| **Actor principal** | Paciente (y Médico, por RN-05) |
| **Módulo · responsables · iteración** | `modulo-citas-agendas` · `@PabloSanchezOr`, `@pedrodlafuente` · It. 9 |
| **Reglas** | RN-02 (solo Admisión cambia citas de forma definitiva), RN-05 |
| **Relaciones** | Consulta las citas de CU-13; sus solicitudes las resuelve Admisión en CU-13 |

**Precondiciones.** El usuario está autenticado con rol `PACIENTE` o `MEDICO` y tiene al menos una cita asignada.

**Flujo principal** (solicitar la cancelación de una cita)
1. El paciente pide ver sus citas.
2. El sistema recupera las solicitudes del paciente en el servicio de prescripción y devuelve las citas de cada una (`listarCitasPorPaciente`).
3. El paciente elige una cita y pide cancelarla indicando el motivo.
4. El sistema comprueba que el identificador y el motivo no están vacíos, recupera la cita y comprueba que sigue activa.
5. El sistema guarda una `SolicitudCambioRegistro` de tipo `CANCELACION` en estado `PENDIENTE`.
6. El sistema confirma al paciente que la solicitud ha quedado registrada. La cita no cambia hasta que Admisión la resuelva en CU-13.

**Flujos alternativos**
- **A1 (paso 2):** el paciente no existe → `IllegalArgumentException` («No existe el paciente»).
- **A2 (paso 3):** el paciente pide un **cambio** de fecha en vez de una cancelación → además de estar activa, la cita debe ser futura; se guarda una solicitud de tipo `CAMBIO` en estado `PENDIENTE` (`solicitarCambioCita`).
- **A3 (paso 3):** el paciente **confirma su asistencia** → `confirmarCita` devuelve `true` y no se crea ninguna solicitud.
- **A4 (paso 4):** la cita no existe → `IllegalArgumentException`; motivo vacío → `IllegalArgumentException`.
- **A5 (paso 4):** la cita está cancelada o ya realizada → `IllegalStateException`.
- **A6:** se intenta asignar, reprogramar, cancelar de forma definitiva o reasignar huecos desde la autogestión → `UnsupportedOperationException`; esas operaciones son exclusivas de Admisión (RN-02, CU-13).

**Postcondiciones.** Las citas del paciente se han mostrado y, si lo pidió, hay una solicitud de cambio o cancelación `PENDIENTE` para Admisión.

**Trazabilidad.** `AutogestionCitasServiceImpl` (`listarCitasPorPaciente`, `solicitarCancelacionCita`, `solicitarCambioCita`, `confirmarCita`) · `AutogestionCitasController` · `AutogestionCitasServiceImplTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-citas-agendas/cu01-secuencia-autogestion-cancelacion-cita.png)

---

## CU-02 · Emitir y consultar notificaciones y recordatorios

| | |
| :--- | :--- |
| **Actor principal** | Paciente (consulta su buzón); el aviso de informe lo dispara CU-09 |
| **Módulo · responsables · iteración** | `modulo-notificaciones-calidad` · `@marcoss66` · It. 14 |
| **Reglas** | RN-05, RNF-07 (envío desacoplado y tolerante a fallos), D-009, D-010 |
| **Relaciones** | Incluido por CU-09 (informe disponible). El recordatorio de cita (`enviarRecordatorioCita`) está en el contrato `INotificacionesCalidadService` y en `NotificacionController`, pero CU-13 todavía no lo llama |

**Precondiciones.** Hay un evento clínico (cita asignada o informe firmado) o un paciente que consulta su buzón. Hay al menos un canal de envío configurado.

**Flujo principal**
1. CU-09 pide avisar al paciente de que su informe está disponible (`notificarInformeDisponible`); el recordatorio de una cita se pide igual con `enviarRecordatorioCita`.
2. El sistema valida los identificadores del paciente y del informe o la cita.
3. El sistema guarda la notificación en estado `PENDIENTE`.
4. El sistema envía una copia por cada canal configurado (correo, SMS y push).
5. El sistema marca la notificación como `ENVIADA` y devuelve el `NotificacionDTO`.
6. Más tarde, el paciente abre su buzón (`GET /api/notificaciones`) con filtros opcionales: leída, fechas, página y tamaño.
7. El sistema devuelve sus notificaciones filtradas y, si se pidió, paginadas.
8. El paciente marca una notificación como leída (`PUT /api/notificaciones/{id}/leida`) y el sistema la actualiza.

**Flujos alternativos**
- **A1 (paso 3):** no hay canales configurados → `IllegalStateException`.
- **A2 (paso 4):** falla algún canal → la notificación queda guardada como `PARCIAL` o `FALLIDA` y se lanza `NotificacionDispatchException`.
- **A3 (paso 6):** página o tamaño fuera de rango, o fecha desde posterior a fecha hasta → respuesta 400 con el mensaje de error.
- **A4 (paso 8):** la notificación no existe → `NotificacionNoEncontradaException` y respuesta 404.

**Postcondiciones.** La notificación queda guardada con su estado de envío y el paciente puede consultarla y marcarla como leída.

**Trazabilidad.** `NotificacionesCalidadService` (`notificarInformeDisponible`, `enviarRecordatorioCita`, `consultarNotificacionesPorUsuario`, `marcarComoLeida`) · `NotificacionController` · `NotificacionesCalidadServiceTest`, `NotificacionesCalidadConsultaTest`, `NotificacionRestControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-notificaciones-calidad/cu02-secuencia-emitir-consultar-notificaciones.png)

---

## CU-03 · Consultar historial de pruebas realizadas

| | |
| :--- | :--- |
| **Actor principal** | Paciente o Médico · **Secundario:** Historia Clínica Electrónica (`IHceClient`) |
| **Módulo · responsables · iteración** | `modulo-realizacion-informes-dicom` · `@jorgeeprado` · It. 16 |
| **Reglas** | RN-05, RN-07, RNF-05 (aislamiento entre pacientes), RNF-07 |
| **Relaciones** | «include» CU-19 (auditoría); usa el RBAC de CU-18 |

**Precondiciones.** El usuario está autenticado y tiene el permiso `CONSULTAR_HISTORIAL`.

**Flujo principal**
1. El usuario pide el historial de pruebas de un paciente.
2. El sistema comprueba el permiso `CONSULTAR_HISTORIAL` (CU-18).
3. Si el usuario no tiene rol clínico (no tiene `CREAR_INFORME`), el sistema comprueba que el historial es el suyo: coincide su identificador, CIP, DNI o correo.
4. El sistema recupera los informes del paciente, se queda con los `FIRMADO` y `ENMENDADO` y los ordena del más reciente al más antiguo por fecha de firma.
5. El sistema completa el historial con los antecedentes y alergias de la HCE.
6. El sistema audita el acceso con la acción `LECTURA` (CU-19).
7. El sistema devuelve el historial ordenado.

**Flujos alternativos**
- **A1 (paso 1):** falta el identificador del paciente o del usuario → `IllegalArgumentException`.
- **A2 (paso 2):** el usuario no tiene permiso → `SecurityException` (RNF-05).
- **A3 (paso 3):** un paciente pide el historial de otro → `SecurityException`.
- **A4 (paso 5):** la HCE no responde → el historial se devuelve sin esos datos y el caso sigue (RNF-07).

**Postcondiciones.** Se devuelve el historial ordenado y el acceso queda auditado.

**Trazabilidad.** `InformeClinicoServiceImpl.consultarHistorialPruebas` · `InformesDicomController` · `InformeClinicoServiceImplTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu03-secuencia-consultar-historial.png)

---

## CU-04 · Comunicar incidencias y encuestas de satisfacción

| | |
| :--- | :--- |
| **Actor principal** | Paciente o Médico |
| **Módulo · responsables · iteración** | `modulo-notificaciones-calidad` · `@marcoss66` · It. 20 |
| **Reglas** | RN-05, RN-07 (auditoría de incidencias clínicas), D-042, D-043 |
| **Relaciones** | «include» CU-18 (permisos); «extend» CU-19 en incidencias clínicas; comprueba la cita en CU-13 |

**Precondiciones.** El usuario se identifica (cabecera `X-Usuario-Id`) y tiene permiso. Para una encuesta, ha tenido una cita.

**Flujo principal** (registrar una incidencia)
1. El usuario envía una incidencia (`POST /api/notificaciones/incidencias`) con tipo, descripción y, si procede, la cita.
2. El sistema identifica al usuario y valida los datos.
3. El sistema comprueba su permiso (CU-18).
4. Si se indica una cita, el sistema comprueba que existe y que es del paciente (CU-13).
5. El sistema asigna identificador y fecha de registro.
6. Si la incidencia es de tipo `CLINICA` o `REACCION_ADVERSA_CONTRASTE`, el sistema la audita con la acción `CREACION` (CU-19).
7. El sistema guarda la incidencia y responde 201 con el `IncidenciaDTO`.

**Flujos alternativos**
- **A1 (paso 1):** el usuario envía una **encuesta** (puntuación de 1 a 5 y cita) → en el paso 7 el sistema comprueba antes de guardar que no hay otra encuesta para esa cita; la comprobación y el guardado van sincronizados (D-043).
- **A2 (paso 2):** no hay usuario identificado → `UsuarioNoIdentificadoException` (401).
- **A3 (paso 2):** datos no válidos: sin tipo ni puntuación, con los dos a la vez, descripción vacía, puntuación fuera de 1–5 o cita obligatoria ausente → `IllegalArgumentException` (400).
- **A4 (paso 3):** sin permiso → `AccesoDenegadoException` (403).
- **A5 (paso 4):** la cita no existe o es de otro paciente → `IllegalArgumentException` (400).
- **A6 (paso 7 de A1):** ya hay una encuesta para esa cita → `IllegalArgumentException` (400).
- **A7 (pasos 3–4):** el servicio de seguridad o el de citas no responde → `ServicioNoDisponibleException`.

**Postcondiciones.** La incidencia, o la única encuesta de esa cita, queda guardada; las incidencias clínicas quedan auditadas.

**Trazabilidad.** `GestionIncidenciasService.registrar` · API REST de incidencias · `GestionIncidenciasServiceTest`, `IncidenciaRestControllerTest`, `IncidenciasIntegracionTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-notificaciones-calidad/cu04-secuencia-registrar-incidencia.png)

---

## CU-05 · Consultar información de seguimiento periódico

| | |
| :--- | :--- |
| **Actor principal** | Paciente o Médico |
| **Módulo · responsables · iteración** | `modulo-prescripcion-seguimiento` · `@Neesii` · It. 19 |
| **Reglas** | RN-03, RN-05, RN-08, RNF-05 |
| **Relaciones** | Consulta las pautas creadas en CU-07; valida al paciente con CU-12; audita con CU-19 |

**Precondiciones.** El usuario está autenticado. El paciente consultado existe.

**Flujo principal**
1. El usuario pide los seguimientos periódicos de un paciente.
2. El sistema valida los identificadores.
3. El sistema comprueba el permiso `CONSULTAR_HISTORIAL_CLINICO`. Si no lo tiene y consulta sus propios datos, comprueba `CONSULTAR_HISTORIAL`.
4. El sistema obtiene el paciente (CU-12) y comprueba que está activo.
5. El sistema lista las prescripciones del paciente, se queda con los seguimientos activos y los ordena por prioridad, fecha e identificador.
6. El sistema audita la consulta con la acción `CONSULTAR_SEGUIMIENTO`.
7. El sistema devuelve los seguimientos con su intervalo y la próxima fecha prevista.

**Flujos alternativos**
- **A1 (paso 3):** acceso denegado → el sistema audita `ACCESO_DENEGADO_CONSULTAR_SEGUIMIENTO` y lanza `SecurityException` (RNF-05).
- **A2 (paso 4):** el paciente no existe → `PacienteNoEncontradoException`.
- **A3 (paso 4):** el paciente está dado de baja (RN-08) → `IllegalStateException`.
- **A4 (paso 5):** el paciente no tiene seguimientos activos → se devuelve una lista vacía.

**Postcondiciones.** Se devuelve el listado de seguimientos y la consulta queda auditada.

**Trazabilidad.** `PrescripcionService.consultarSeguimientoPaciente` · `PrescripcionController` · `PrescripcionServiceAutorizadaTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-prescripcion-seguimiento/cu05-secuencia-consultar-seguimiento.png)

---

## CU-06 · Prescribir prueba diagnóstica puntual

| | |
| :--- | :--- |
| **Actor principal** | Médico · **Secundario:** Historia Clínica Electrónica |
| **Módulo · responsables · iteración** | `modulo-prescripcion-seguimiento` · `@Neesii` · It. 5 |
| **Reglas** | RN-01 (prioridad clínica), RN-08, RNF-06 (no repudio), RNF-07 |
| **Relaciones** | Valida al paciente con CU-12; usa el catálogo de CU-17; alimenta la lista de espera de CU-15; audita con CU-19 |

**Precondiciones.** El médico está autenticado con el permiso `PRESCRIBIR_PRUEBA`. El paciente está activo.

**Flujo principal**
1. El médico rellena la solicitud: paciente, tipo de prueba del catálogo, prioridad y justificación clínica.
2. El sistema comprueba el permiso `PRESCRIBIR_PRUEBA` (CU-18).
3. El sistema comprueba que el médico prescriptor de la solicitud es el propio usuario.
4. El sistema valida la solicitud.
5. El sistema obtiene el paciente (CU-12) y comprueba que está activo.
6. El sistema crea la prescripción con identificador `PRES-<UUID>` en estado `PENDIENTE_CITACION`.
7. El sistema audita la acción `PRESCRIBIR_PRUEBA` (CU-19).
8. El sistema guarda la prescripción y devuelve el `SolicitudPruebaDTO`. La solicitud ya puede entrar en lista de espera (CU-15).

**Flujos alternativos**
- **A1 (paso 2):** el usuario no puede prescribir (Paciente, Personal administrativo, Administrador) → el sistema audita `ACCESO_DENEGADO_PRESCRIBIR_PRUEBA` y lanza `SecurityException`.
- **A2 (paso 3):** el médico intenta prescribir en nombre de otro → `SecurityException` (RNF-06).
- **A3 (paso 4):** solicitud nula o sin prioridad → `IllegalArgumentException`.
- **A4 (paso 5):** el paciente no existe → `PacienteNoEncontradoException`; está dado de baja → `IllegalStateException`.
- **A5 (paso 7):** falla la auditoría → el error se propaga y no se guarda nada (RNF-07).

**Postcondiciones.** La solicitud queda guardada en `PENDIENTE_CITACION` y auditada.

**Trazabilidad.** `PrescripcionService.prescribirPrueba` · `PrescripcionController` · `PrescripcionServiceTest`, `PrescripcionServiceAutorizadaTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-prescripcion-seguimiento/cu06-secuencia-prescribir-prueba.png)

---

## CU-07 · Prescribir seguimiento periódico automatizado

| | |
| :--- | :--- |
| **Actor principal** | Médico · **Secundario:** el propio sistema, al cerrar cada ciclo |
| **Módulo · responsables · iteración** | `modulo-prescripcion-seguimiento` · `@Neesii` · It. 6 |
| **Reglas** | RN-03 (siguiente solicitud automática), RN-08, RNF-06, RNF-07 |
| **Relaciones** | «include» CU-06 (misma base de prescripción) |

**Precondiciones.** El médico está autenticado con el permiso `PRESCRIBIR_SEGUIMIENTO`. El intervalo en meses es mayor que cero.

**Flujo principal**
1. El médico rellena la solicitud igual que en CU-06 e indica cada cuántos meses se repite.
2. El sistema comprueba el permiso `PRESCRIBIR_SEGUIMIENTO`, que el prescriptor es el propio usuario y que la solicitud es válida.
3. El sistema comprueba que los meses son mayores que cero.
4. El sistema obtiene el paciente (CU-12) y comprueba que está activo.
5. El sistema crea la prescripción como seguimiento periódico (`PRES-<UUID>`, `PENDIENTE_CITACION`) con su periodicidad.
6. El sistema audita la acción `PRESCRIBIR_SEGUIMIENTO`, guarda la prescripción y la devuelve.
7. Cuando un ciclo se completa, el sistema pide el siguiente (`autogenerarSiguienteCicloSeguimiento`).
8. El sistema comprueba que la solicitud original existe, es periódica, está `COMPLETADA` y tiene una periodicidad válida.
9. El sistema calcula la fecha siguiente (fecha de solicitud + meses) y comprueba que ese ciclo no existe todavía.
10. El sistema crea y guarda la nueva solicitud en `PENDIENTE_CITACION` (RN-03).

**Flujos alternativos**
- **A1 (paso 2):** igual que A1–A3 de CU-06, con la acción `ACCESO_DENEGADO_PRESCRIBIR_SEGUIMIENTO`.
- **A2 (paso 3):** meses menor o igual que cero → `IllegalArgumentException`.
- **A3 (paso 4):** paciente inexistente → `PacienteNoEncontradoException`; dado de baja → `IllegalStateException`.
- **A4 (paso 6):** falla la auditoría → no se guarda nada (RNF-07).
- **A5 (paso 8):** la solicitud original no existe → `PrescripcionNoEncontradaException`.
- **A6 (paso 8):** no es periódica, no está completada o su periodicidad no es válida → `SeguimientoNoValidoException`.
- **A7 (paso 9):** el siguiente ciclo ya existe → `SeguimientoNoValidoException` (la operación es idempotente).

**Postcondiciones.** La pauta periódica queda registrada y cada ciclo completado genera la solicitud del siguiente.

**Trazabilidad.** `PrescripcionService` (`prescribirSeguimientoPeriodico`, `autogenerarSiguienteCicloSeguimiento`) · `PrescripcionController` · `PrescripcionServiceTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-prescripcion-seguimiento/cu07-secuencia-prescribir-seguimiento.png)

---

## CU-08 · Consultar estado de solicitudes y agendas disponibles

| | |
| :--- | :--- |
| **Actor principal** | Médico |
| **Módulo · responsables · iteración** | `modulo-citas-agendas` · `@PabloSanchezOr`, `@pedrodlafuente` · It. 10 |
| **Reglas** | D-027 (consulta agregada de prescripciones y huecos libres) |
| **Relaciones** | Consulta las prescripciones de CU-06/CU-07 y los turnos libres de CU-14 |

**Precondiciones.** El médico está autenticado.

**Flujo principal**
1. El médico pide el estado de sus solicitudes.
2. El sistema valida su identificador y obtiene sus solicitudes del servicio de prescripción.
3. El sistema devuelve una copia de cada solicitud con su estado.
4. El médico consulta los huecos de un recurso (médico o sala) en una fecha.
5. El sistema valida el tipo de recurso, el recurso y la fecha, y obtiene los turnos `LIBRE` de la agenda (CU-14).
6. El sistema devuelve la lista de huecos libres, que no se puede modificar.

**Flujos alternativos**
- **A1 (paso 2):** identificador del médico vacío → `IllegalArgumentException`.
- **A2 (paso 2):** el servicio de prescripción devuelve una lista nula → `IllegalStateException`.
- **A3 (paso 5):** falta el tipo de recurso o la fecha → `IllegalArgumentException`.
- **A4 (paso 5):** no hay huecos ese día → se devuelve una lista vacía.

**Postcondiciones.** El médico conoce el estado de sus solicitudes y la disponibilidad aproximada; no se modifica nada.

**Trazabilidad.** `ConsultaSolicitudesAgendasServiceImpl` · `ConsultaSolicitudesAgendasController` · `ConsultaSolicitudesAgendasServiceImplTest`, `ConsultaSolicitudesAgendasControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-citas-agendas/cu08-secuencia-consulta-solicitudes-agendas.png)

---

## CU-09 · Crear y consultar informes clínicos y visor DICOM

| | |
| :--- | :--- |
| **Actor principal** | Médico radiólogo · **Secundarios:** RIS/PACS (`IPacsClient`), Historia Clínica Electrónica (`IHceClient`) |
| **Módulo · responsables · iteración** | `modulo-realizacion-informes-dicom` · `@jorgeeprado` · It. 15 |
| **Reglas** | RN-06, RN-07, RNF-02 (visor DICOM), RNF-07 (cola de reintentos HCE) |
| **Relaciones** | «include» CU-19 y CU-02; «extend» CU-24 si hay hallazgo crítico |

**Precondiciones.** El radiólogo está autenticado. El estudio tiene un `studyInstanceUID` válido en el PACS.

**Flujo principal**
1. El radiólogo crea el borrador del informe de un estudio.
2. El sistema valida el estudio en el PACS.
3. El sistema consulta los antecedentes y alergias del paciente en la HCE.
4. El sistema guarda el informe como borrador pendiente de firma y audita la acción `CREACION`.
5. El radiólogo abre el estudio en el visor. El sistema valida el estudio, recupera la serie del PACS y audita `LECTURA_DICOM`.
6. El radiólogo escribe los hallazgos y la conclusión y firma con su hash de firma digital.
7. El sistema recupera el informe, lo marca `FIRMADO` con fecha de firma y hash SHA-256, lo guarda y audita `FIRMA`.
8. El sistema publica el informe en la HCE y audita `PUBLICACION_HCE`.
9. El sistema avisa al paciente de que el informe está disponible (CU-02).
10. El sistema devuelve el informe firmado.

**Flujos alternativos**
- **A1 (pasos 2 y 5):** el `studyInstanceUID` no es válido → `EstudioDicomNoValidoException`.
- **A2 (pasos 1 y 6):** falta el paciente, el radiólogo, el informe o el hash → `IllegalArgumentException`.
- **A3 (paso 7):** el informe ya está firmado → `IllegalStateException`; no tiene hallazgos ni conclusión → `IllegalStateException`.
- **A4 (paso 7):** el informe tiene un hallazgo crítico → antes de publicarlo se emite la alerta al médico prescriptor (CU-24, RN-06).
- **A5 (paso 8):** la HCE no está disponible → el informe se encola para reintentarlo, se audita `SYNC_PENDIENTE_HCE` y el caso sigue (RNF-07).

**Postcondiciones.** El informe queda firmado, auditado y notificado al paciente, y publicado en la HCE o en la cola de reintentos.

**Trazabilidad.** `InformeClinicoServiceImpl` (`crearInforme`, `cargarSerieDicomVisor`, `firmarInformeDigitalmente`) · `InformesDicomController` · `InformeClinicoServiceImplTest`, `ModuloRealizacionInformesCalidadIso25010Test` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu09-secuencia-informe-visor-alerta.png)

---

## CU-10 · Registrar realización de prueba e incidencias

| | |
| :--- | :--- |
| **Actor principal** | Médico o técnico responsable · **Secundario:** RIS/PACS |
| **Módulo · responsables · iteración** | `modulo-realizacion-informes-dicom` · `@jorgeeprado` · It. 12 |
| **Reglas** | RN-04 (bloqueo de contraste o RM sin consentimiento), RN-07, RNF-03 |
| **Relaciones** | «include» CU-22 (validación del consentimiento); audita con CU-19 |

**Precondiciones.** La prueba está citada. Si lleva contraste o es una RM, el paciente ha firmado un consentimiento apto (CU-22).

**Flujo principal**
1. El responsable registra la ejecución: cita, responsable, `studyInstanceUID`, dosis de radiación, uso de contraste e incidencias técnicas.
2. El sistema comprueba los datos obligatorios y que la dosis no es negativa.
3. El sistema valida el estudio en el PACS.
4. Si hay contraste o es una RM, el sistema valida el consentimiento previo (CU-22) y lo marca como validado.
5. El sistema genera el identificador `REG-*` y la fecha y hora de ejecución, y guarda el registro.
6. El sistema audita la acción `CREACION` (CU-19).
7. El sistema devuelve el `RegistroRealizacionDTO`.

**Flujos alternativos**
- **A1 (paso 2):** registro nulo, falta la cita, el responsable o el UID, o la dosis es negativa → `IllegalArgumentException`.
- **A2 (paso 3):** el estudio no es válido en el PACS → `EstudioDicomNoValidoException`.
- **A3 (paso 4):** no hay consentimiento apto → `ConsentimientoRequeridoException` y la prueba no se registra (RN-04).

**Postcondiciones.** El registro queda guardado con la dosis, las incidencias técnicas y el UID DICOM, y queda auditado.

**Trazabilidad.** `RealizacionPruebasServiceImpl.registrarRealizacion` · `RealizacionPruebasController` · `RealizacionPruebasServiceTest`, `RealizacionPruebasControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu10-secuencia-realizacion-prueba.png)

---

## CU-11 · Consultar estadísticas de prescripción médica

| | |
| :--- | :--- |
| **Actor principal** | Médico |
| **Módulo · responsables · iteración** | `modulo-analitica-estadisticas` · `@javiglr` · It. 22 |
| **Reglas** | RNF-01 (respuesta ≤ 1,5 s) |
| **Relaciones** | Usa las modalidades del catálogo de CU-17 |

**Precondiciones.** El médico está autenticado.

**Flujo principal**
1. El médico pide las estadísticas de sus prescripciones.
2. El sistema valida su identificador y recupera sus solicitudes.
3. El sistema separa las solicitudes en espera (`PENDIENTE_CITACION` o `CITADA`) y calcula la espera media y la espera por prioridad.
4. El sistema cuenta las solicitudes por prioridad.
5. El sistema obtiene la modalidad de cada tipo de prueba en el catálogo (CU-17).
6. El sistema calcula la adherencia al seguimiento: seguimientos completados entre seguimientos totales.
7. El sistema devuelve las métricas.

**Flujos alternativos**
- **A1 (paso 2):** identificador vacío → `IllegalArgumentException`.
- **A2 (paso 3):** una solicitud en espera no tiene fecha o la tiene en el futuro → `IllegalStateException`.
- **A3 (paso 5):** no se puede obtener la modalidad de un tipo de prueba → `IllegalStateException`.

**Postcondiciones.** Se devuelven las métricas agregadas por prioridad, modalidad y tiempos de espera.

**Trazabilidad.** `AnaliticaEstadisticasServiceImpl.consultarEstadisticasPrescripcionMedico` · `AnaliticaEstadisticasController` · `AnaliticaEstadisticasServiceImplTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-analitica-estadisticas/cu11-secuencia-estadisticas-prescripcion.png)

---

## CU-12 · Alta, modificación y baja lógica de pacientes

| | |
| :--- | :--- |
| **Actor principal** | Personal administrativo · **Secundario:** Sistema de admisión (`ISisAdmisionClient`) |
| **Módulo · responsables · iteración** | `modulo-usuarios-seguridad` · `@carldm011` · It. 3 |
| **Reglas** | RN-07, RN-08 (baja lógica, nunca borrado físico) |
| **Relaciones** | «include» CU-19; CU-05, CU-06 y CU-07 validan pacientes con este caso |

**Precondiciones.** El personal administrativo está autenticado.

**Flujo principal** (alta)
1. El administrativo introduce los datos del paciente: nombre, apellidos, DNI, fecha de nacimiento y, si lo tiene, CIP.
2. El sistema valida los datos.
3. El sistema comprueba que el DNI no existe. Si se indica CIP, comprueba que tampoco existe; si no, genera un CIP del SESCAM.
4. El sistema marca al paciente como activo y le asigna un identificador `PAC-…`.
5. El sistema guarda al paciente y audita la acción `CREACION` (CU-19).
6. El sistema devuelve el `PacienteDTO`.

**Flujos alternativos**
- **A1 (paso 2):** nombre o apellidos vacíos, o fecha de nacimiento futura → `PacienteInvalidoException`.
- **A2 (paso 3):** el DNI o el CIP ya existen → `PacienteYaExisteException`.
- **A3 (modificación):** el administrativo cambia datos de un paciente buscado por identificador o CIP → el sistema guarda y audita `MODIFICACION`. Sin identificador ni CIP → `PacienteInvalidoException`; paciente inexistente → `PacienteNoEncontradoException`; DNI o CIP nuevo ya usado → `PacienteYaExisteException`.
- **A4 (baja):** el administrativo da de baja a un paciente → el sistema pone `activo = false`, guarda y audita (RN-08). Si el paciente no existe devuelve `false`. Nunca se borra el registro.
- **A5 (consulta):** el paciente no está en la base local → el sistema lo trae del Sistema de admisión, lo guarda y audita su creación.

**Postcondiciones.** El paciente queda creado, actualizado o dado de baja lógica, y la operación queda auditada.

**Trazabilidad.** `PacienteService` (`darAltaPaciente`, `modificarPaciente`, `darBajaLogicaPaciente`, `obtenerPaciente`) · `PacienteController` · `PacienteServiceTest`, `PacienteControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-usuarios-seguridad/cu12-secuencia.png)

---

## CU-13 · Asignar, reprogramar y cancelar citas definitivamente

| | |
| :--- | :--- |
| **Actor principal** | Personal administrativo |
| **Módulo · responsables · iteración** | `modulo-citas-agendas` · `@pedrodlafuente`, `@PabloSanchezOr` · It. 8 |
| **Reglas** | RN-01 (orden de la lista de espera), RN-02 (potestad exclusiva de Admisión), D-022–D-026 (compensación) |
| **Relaciones** | «include» CU-14 (ocupar y liberar turnos) y CU-15 (lista de espera); extendido por CU-23. El recordatorio de CU-02 está previsto pero todavía no se llama desde aquí |

**Precondiciones.** El personal administrativo está autenticado. La solicitud está en la lista de espera y el turno está libre y es futuro.

**Flujo principal** (asignar una cita)
1. El administrativo elige una solicitud y un turno.
2. El sistema obtiene los candidatos de ese turno en el orden de RN-01 (CU-15).
3. El sistema comprueba que la solicitud está entre los candidatos.
4. El sistema obtiene el turno y comprueba que no ha pasado.
5. El sistema ocupa el turno (CU-14) y marca la solicitud como citada (CU-15).
6. El sistema guarda la cita en estado `PROGRAMADA` y la devuelve.

**Flujos alternativos**
- **A1 (paso 3):** la solicitud no es candidata para el turno → `IllegalStateException`.
- **A2 (paso 3):** la solicitud no es la primera candidata y no se da motivo → `IllegalArgumentException`; para saltarse el orden de RN-01 hace falta justificarlo.
- **A3 (paso 4):** el turno no existe, no está libre o ya ha pasado → `IllegalArgumentException` o `IllegalStateException`.
- **A4 (pasos 5–6):** falla marcar la solicitud o guardar la cita → el sistema deshace lo hecho (libera el turno y devuelve la solicitud a la lista) y relanza el error.
- **A5 (reprogramar):** con motivo obligatorio y un turno nuevo distinto, libre, futuro y compatible, el sistema ocupa el turno nuevo, libera el antiguo y guarda la cita; si algo falla, deshace los cambios.
- **A6 (cancelar):** con motivo obligatorio, el sistema marca la cita `CANCELADA`, libera el turno y devuelve la solicitud a la lista de espera. Si el hueco queda libre a menos de 48 h, se puede reasignar con CU-23.

**Postcondiciones.** La cita queda asignada, reprogramada o cancelada, y los turnos y la lista de espera quedan coherentes con ella.

**Trazabilidad.** `CitacionServiceImpl` (`asignarCita`, `reprogramarCita`, `cancelarCita`) · `CitacionController` · `CitacionServiceImplMockTest`, `CitacionFlujoTest`, `CitacionControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-citas-agendas/cu13-secuencia-asignar-cita.png)

---

## CU-14 · Administrar agendas diarias de médicos y salas

| | |
| :--- | :--- |
| **Actor principal** | Personal administrativo |
| **Módulo · responsables · iteración** | `modulo-citas-agendas` · `@PabloSanchezOr`, `@pedrodlafuente` · It. 4 |
| **Reglas** | D-011–D-015 (franjas sin solapes, motivo obligatorio para bloquear) |
| **Relaciones** | Sus turnos los usan CU-08, CU-13, CU-15 y CU-23 |

**Precondiciones.** El personal administrativo está autenticado. El recurso (médico o sala) existe.

**Flujo principal** (dar de alta una franja)
1. El administrativo define la franja: recurso, fecha, hora de inicio y de fin, e intervalo de cada turno.
2. El sistema valida la franja y el tipo de recurso.
3. El sistema comprueba que no existe ya una franja con ese identificador.
4. El sistema comprueba que no se solapa con otra franja del mismo recurso ese día.
5. El sistema guarda la franja y genera sus turnos en estado `LIBRE`.
6. El sistema devuelve el `AgendaMedicaDTO`.

**Flujos alternativos**
- **A1 (paso 2):** franja o fecha nulas, sin tipo de recurso, intervalo menor o igual que cero, o la franja no admite ni un turno completo → `IllegalArgumentException`.
- **A2 (paso 3):** la franja ya existe → `IllegalArgumentException`.
- **A3 (paso 4):** se solapa con otra franja → `IllegalStateException`.
- **A4 (modificar o eliminar):** la franja tiene turnos ocupados por citas → `IllegalStateException`.
- **A5 (bloquear o desbloquear):** el motivo es obligatorio; solo se bloquean turnos `LIBRE` y solo se desbloquean turnos `BLOQUEADO`; si no, `IllegalStateException`. También se puede bloquear una franja entera.

**Postcondiciones.** La franja queda creada con sus turnos, o los turnos quedan bloqueados o desbloqueados.

**Trazabilidad.** `AgendaServiceImpl` (`crearFranja`, `modificarFranja`, `bloquearTurno`, `desbloquearTurno`, `bloquearFranja`) · `AgendaController` · `AgendaServiceImplTest`, `GestionAgendaFlujoTest`, `AgendaControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-citas-agendas/cu14-secuencia-alta-franja-agenda.png)

---

## CU-15 · Gestionar listas de espera, prioridades y huecos

| | |
| :--- | :--- |
| **Actor principal** | Personal administrativo |
| **Módulo · responsables · iteración** | `modulo-citas-agendas` · `@pedrodlafuente`, `@PabloSanchezOr` · It. 7 |
| **Reglas** | RN-01 (`URGENTE` > `PREFERENTE` > `ORDINARIO`, y por fecha de prescripción), D-017–D-021 |
| **Relaciones** | Incluido por CU-13; propone candidatos para los huecos de CU-14 |

**Precondiciones.** La solicitud está prescrita (CU-06/CU-07) y en estado `PENDIENTE_CITACION`.

**Flujo principal** (inscribir una solicitud)
1. El administrativo inscribe la solicitud en la lista de espera.
2. El sistema valida el identificador, el paciente, el tipo de prueba, la prioridad, la fecha de prescripción y el estado.
3. El sistema comprueba que la solicitud no está ya inscrita.
4. El sistema guarda la entrada en estado `EN_ESPERA`.
5. El administrativo consulta la posición de la solicitud.
6. El sistema ordena las entradas de ese tipo de prueba por prioridad y fecha (RN-01) y devuelve la posición.

**Flujos alternativos**
- **A1 (paso 2):** la solicitud no está pendiente de citación, o falta algún dato → `IllegalArgumentException`.
- **A2 (paso 3):** ya está inscrita → `IllegalArgumentException`.
- **A3 (cambiar prioridad):** con la nueva prioridad y el motivo obligatorios, y solo si la entrada está `EN_ESPERA`; el motivo queda guardado para la trazabilidad.
- **A4 (retirar):** la entrada sale de la lista con un motivo.
- **A5 (proponer candidatos):** para un turno libre, el sistema devuelve las entradas compatibles en orden RN-01; si el turno no está libre → `IllegalStateException`.

**Postcondiciones.** La lista queda ordenada según RN-01 y los cambios de prioridad quedan registrados con su motivo.

**Trazabilidad.** `ListaEsperaServiceImpl` (`inscribir`, `consultarPosicion`, `cambiarPrioridad`, `retirar`, `proponerCandidatos`) · `ListaEsperaController` · `ListaEsperaFlujoTest`, `OrdenListaEsperaTest`, `ListaEsperaControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-citas-agendas/cu15-secuencia-inscribir-lista-espera.png)

---

## CU-16 · Generar informes operativos de ocupación y demoras

| | |
| :--- | :--- |
| **Actor principal** | Personal administrativo |
| **Módulo · responsables · iteración** | `modulo-analitica-estadisticas` · `@javiglr` · It. 23 |
| **Reglas** | RNF-01 |
| **Relaciones** | Usa las agendas, citas y solicitudes; sus informes los consolida CU-21 |

**Precondiciones.** El personal administrativo está autenticado y elige un periodo.

**Flujo principal**
1. El administrativo indica la fecha de inicio y la de fin.
2. El sistema valida el intervalo.
3. El sistema recupera las citas, agendas y solicitudes del periodo.
4. El sistema calcula la capacidad: cuántos turnos caben en las agendas.
5. El sistema cuenta las citas programadas, realizadas, canceladas y las que ocupan hueco.
6. El sistema calcula la demora media entre la solicitud y la cita.
7. El sistema crea el `EstadisticaOperativaDTO` con el porcentaje de ocupación, el de cancelaciones, la demora media y las solicitudes pendientes, y lo guarda.
8. El sistema devuelve el informe.

**Flujos alternativos**
- **A1 (paso 2):** alguna fecha es nula → `NullPointerException`; la de inicio es posterior a la de fin → `IllegalArgumentException`.
- **A2 (paso 4):** una agenda tiene un intervalo menor o igual que cero → `IllegalArgumentException`.
- **A3 (paso 6):** una cita es anterior a su solicitud → `IllegalStateException`.

**Postcondiciones.** El informe operativo queda generado y guardado para el cuadro de mando de CU-21.

**Trazabilidad.** `AnaliticaEstadisticasServiceImpl.generarInformeOperativoAgendas` · `AnaliticaEstadisticasController` · `AnaliticaEstadisticasServiceImplTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-analitica-estadisticas/cu16-secuencia-informe-operativo.png)

---

## CU-17 · Configurar catálogo de pruebas y parámetros del sistema

| | |
| :--- | :--- |
| **Actor principal** | Administrador del sistema |
| **Módulo · responsables · iteración** | `modulo-catalogo-configuracion` · `@pedrodlafuente`, `@PabloSanchezOr` · It. 1 |
| **Reglas** | RN-04 (las pruebas de RM o con contraste exigen consentimiento), RNF-09, D-047–D-050 |
| **Relaciones** | Su catálogo lo usan CU-06, CU-11, CU-14 y CU-22 |

**Precondiciones.** El administrador está autenticado.

**Flujo principal** (guardar un tipo de prueba)
1. El administrador introduce el tipo de prueba: código, nombre, modalidad (RX, US, MAMOGRAFIA, TAC o RM), duración, preparación y si lleva contraste.
2. El sistema valida los datos obligatorios, que la duración esté entre 1 y 480 minutos y que una RM o una prueba con contraste pida consentimiento (RN-04).
3. El sistema comprueba que ningún otro tipo de prueba usa ese código.
4. El sistema guarda el tipo de prueba y lo devuelve.

**Flujos alternativos**
- **A1 (paso 2):** datos no válidos → `IllegalArgumentException`.
- **A2 (paso 3):** el código ya lo usa otro tipo → `IllegalStateException`.
- **A3 (desactivar):** el administrador desactiva un tipo de prueba → deja de salir en el catálogo activo, pero no se borra.

**Postcondiciones.** El catálogo maestro queda actualizado para el resto de módulos.

**Trazabilidad.** `CatalogoConfiguracionServiceImpl` (`guardarTipoPrueba`, `desactivarTipoPrueba`, `listarCatalogoActivo`) · `CatalogoConfiguracionController` · `CatalogoConfiguracionServiceImplTest`, `CatalogoConfiguracionFlujoTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-catalogo-configuracion/cu17-secuencia-guardar-tipo-prueba.png)

---

## CU-18 · Gestionar roles y permisos de usuarios (RBAC)

| | |
| :--- | :--- |
| **Actor principal** | Administrador del sistema · **Secundario:** SSO corporativo (`ISsoClient`) |
| **Módulo · responsables · iteración** | `modulo-usuarios-seguridad` · `@carldm011` · It. 2 |
| **Reglas** | RN-05, RN-07, RNF-04 (SSO ≤ 300 ms), RNF-05 (matriz RBAC) |
| **Relaciones** | «include» CU-19; lo usan CU-03, CU-04, CU-05, CU-06, CU-07 y CU-21 para comprobar permisos |

**Precondiciones.** El administrador está autenticado.

**Flujo principal** (registrar un usuario y asignarle un rol)
1. El administrador introduce el usuario: nombre de usuario, nombre, apellidos y rol.
2. El sistema valida los datos.
3. El sistema comprueba que el nombre de usuario está libre.
4. El sistema guarda el usuario y audita `CREACION_USUARIO`.
5. El administrador cambia el rol de un usuario.
6. El sistema busca el usuario, cambia el rol, lo guarda y audita `CAMBIO_ROL_<rol>`.

**Flujos alternativos**
- **A1 (paso 2):** datos no válidos (nombre de usuario, nombre, apellidos o rol vacíos) → `UsuarioInvalidoException`.
- **A2 (paso 3):** el nombre de usuario ya existe → `UsuarioYaExisteException`.
- **A3 (paso 6):** identificador vacío → `IllegalArgumentException`.
- **A4 (verificar permiso):** cualquier módulo pregunta si un usuario puede hacer una acción → el sistema busca el usuario activo y aplica la matriz de su rol, en la que `MEDICO` hereda los permisos de `PACIENTE` (RN-05); audita `VERIFICACION_RBAC_OK` o `VERIFICACION_RBAC_DENIED` y devuelve `true` o `false`. Un usuario inexistente o inactivo no tiene permiso.
- **A5 (acceso por SSO):** el usuario entra con un token del SSO corporativo → el sistema lo valida con `ISsoClient`, guarda el usuario federado y audita `LOGIN_SSO_EXITOSO`.

**Postcondiciones.** El usuario o su rol quedan creados o modificados, la matriz RBAC queda aplicada y el cambio queda auditado.

**Trazabilidad.** `UsuariosSeguridadService` (`registrarUsuario`, `asignarRol`, `verificarPermiso`, `autenticarUsuario`) · `UsuariosSeguridadController` · `UsuariosSeguridadServiceTest`, `UsuariosSeguridadControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-usuarios-seguridad/cu18-secuencia.png)

---

## CU-19 · Auditar actividades y accesos a datos clínicos

| | |
| :--- | :--- |
| **Actor principal** | Administrador del sistema (consulta); los demás módulos registran |
| **Módulo · responsables · iteración** | `modulo-usuarios-seguridad` · `@carldm011` · It. 13 |
| **Reglas** | RN-07 (solo se añaden registros; prohibido modificar o borrar), RNF-06 (no repudio) |
| **Relaciones** | Incluido por CU-03, CU-09, CU-12 y CU-18; extiende CU-04 en incidencias clínicas |

**Precondiciones.** Se produce un acceso clínico en cualquier módulo, o el administrador consulta la auditoría.

**Flujo principal**
1. Un módulo registra un acceso clínico: usuario, paciente, acción, recurso e IP.
2. El sistema comprueba que vienen el usuario, la acción y el recurso.
3. El sistema obtiene el rol del usuario y genera el identificador `AUD-…` con la fecha y hora.
4. El sistema guarda una copia del registro que ya no se puede cambiar.
5. El administrador consulta la auditoría por fechas y paciente, y la exporta a CSV.
6. El sistema devuelve copias de los registros y genera el CSV con los campos saneados.

**Flujos alternativos**
- **A1 (paso 2):** falta el usuario, la acción o el recurso → `AuditoriaInvalidaException`.
- **A2 (modificar o borrar):** alguien intenta cambiar o borrar un registro → el repositorio lo rechaza y el sistema lanza `OperacionAuditoriaNoPermitidaException`; el registro no cambia (RN-07).

**Postcondiciones.** El acceso queda registrado con fecha, usuario, acción y módulo de origen, y no se puede alterar.

**Trazabilidad.** `AuditoriaService` (`registrarAccesoClinico`, `consultarAuditorias`, `exportarAuditoriasCsv`) · `AuditoriaController` · `AuditoriaServiceTest`, `AuditoriaRepositoryInMemoryTest`, `AuditoriaControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-usuarios-seguridad/cu19-secuencia.png)

---

## CU-20 · Gestionar integración con sistemas externos (SSO/HCE/PACS)

| | |
| :--- | :--- |
| **Actor principal** | Administrador del sistema · **Secundarios:** SSO corporativo, HCE, Sistema de admisión y RIS/PACS |
| **Módulo · responsables · iteración** | `modulo-usuarios-seguridad` · `@carldm011` · It. 21 |
| **Reglas** | RNF-03 (HL7 FHIR R4, DICOM 3.0), RNF-04, RNF-05, RNF-07 |
| **Relaciones** | Usa los puertos `ISsoClient`, `IHceClient`, `IPacsClient` e `ISisAdmisionClient`; audita con CU-19 |

**Precondiciones.** El usuario tiene el rol `ADMIN_SISTEMA`.

**Flujo principal** (configurar un sistema externo)
1. El administrador envía la configuración de un sistema: URL, tiempo máximo de espera y credencial.
2. El controlador comprueba que el usuario es `ADMIN_SISTEMA`.
3. El sistema comprueba el permiso `CONFIG_SISTEMA`, valida la URL y el tiempo de espera (en el SSO, como mucho 300 ms).
4. El sistema guarda la configuración y audita `CONFIGURACION_SISTEMA_EXTERNO`.
5. El sistema devuelve la configuración con la credencial oculta.

**Flujos alternativos**
- **A1 (pasos 2–3):** el usuario no es administrador o no tiene el permiso → acceso denegado (RNF-05).
- **A2 (paso 3):** URL vacía o mal formada, tiempo de espera menor o igual que cero o sistema no soportado → `IllegalArgumentException`.
- **A3 (comprobar estado):** el administrador pide el estado de todos los sistemas → para SSO, Admisión, PACS y HCE el sistema lanza una sonda, mide la latencia, guarda el estado y audita `HEALTH_CHECK_OK` o `HEALTH_CHECK_FALLO`.
- **A4 (sincronizar con Admisión):** el administrador pide traer un paciente por su CIP → el sistema lo pide al Sistema de admisión, lo guarda, marca la integración como `OPERATIVO` y audita `SINCRONIZACION_ADMISION_OK`.
- **A5:** el sistema externo no responde → `SistemaExternoNoDisponibleException`; tarda más de lo permitido → `TimeoutIntegracionException`; el token SSO no es válido → `AutenticacionException`.

**Postcondiciones.** Los conectores quedan configurados y comprobados, con su estado guardado y cada operación auditada.

**Trazabilidad.** `IntegracionSistemasService` · `IntegracionSistemasController` · `IntegracionSistemasServiceTest`, `IntegracionSistemasControllerTest`, `PersistenciaEIntegracionAdaptersTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-usuarios-seguridad/cu20-secuencia.png)

---

## CU-21 · Generar estadísticas globales y cuadros de mando

| | |
| :--- | :--- |
| **Actor principal** | Administrador del sistema |
| **Módulo · responsables · iteración** | `modulo-analitica-estadisticas` · `@javiglr` · It. 24 |
| **Reglas** | RNF-01, RNF-05 (permiso `EXPORTAR_ESTADISTICAS`, D-040) |
| **Relaciones** | Consolida los informes de CU-16; «include» CU-18 |

**Precondiciones.** El administrador está autenticado con el permiso `EXPORTAR_ESTADISTICAS`.

**Flujo principal**
1. El administrador pide el cuadro de mando global.
2. El sistema comprueba el permiso `EXPORTAR_ESTADISTICAS` (CU-18).
3. El sistema recupera todos los informes operativos (CU-16) y todas las solicitudes.
4. El sistema agrega los totales y calcula las medias ponderadas.
5. El sistema devuelve las métricas globales.

**Flujos alternativos**
- **A1 (paso 2):** sin permiso → `SecurityException` y acceso rechazado.

**Postcondiciones.** Se genera el cuadro de mando global del servicio de Radiodiagnóstico.

**Trazabilidad.** `AnaliticaEstadisticasServiceImpl.generarCuadroMandoGlobal` · `AnaliticaEstadisticasController` · `AnaliticaEstadisticasServiceImplTest`, `AnaliticaEstadisticasCalidadIso25010Test` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-analitica-estadisticas/cu21-secuencia-cuadro-mando-global.png)

---

## CU-22 · Firmar consentimiento informado y checklist de seguridad

| | |
| :--- | :--- |
| **Actor principal** | Paciente (o Médico, por RN-05) |
| **Módulo · responsables · iteración** | `modulo-realizacion-informes-dicom` · `@jorgeeprado` · It. 11 |
| **Reglas** | RN-04 (alergia al contraste yodado, marcapasos, filtrado glomerular), RN-07, D-008, D-038 |
| **Relaciones** | Incluido por CU-10 antes de una prueba con contraste o una RM |

**Precondiciones.** El paciente tiene pendiente una prueba con contraste o una RM.

**Flujo principal**
1. El paciente rellena el cuestionario de seguridad (alergia al contraste yodado, marcapasos y filtrado glomerular) y firma.
2. El sistema comprueba que el cuestionario está completo y que vienen el paciente y el tipo de prueba.
3. El sistema genera el identificador `CONS-*`, la fecha de firma y el hash SHA-256, y marca el consentimiento como firmado.
4. El sistema guarda el consentimiento y audita `FIRMA` (CU-19).
5. El sistema devuelve el consentimiento firmado.
6. Antes de la prueba, CU-10 pide validar el consentimiento de ese paciente y esa prueba.
7. El sistema comprueba que está firmado, con el cuestionario completo y el hash, sin alergia al yodo, sin marcapasos y con filtrado glomerular ≥ 30.
8. El sistema audita `VALIDACION_SEGURIDAD` como apto o bloqueado y devuelve el resultado.

**Flujos alternativos**
- **A1 (paso 2):** el cuestionario no está completo → `IllegalStateException`.
- **A2 (paso 2):** consentimiento nulo, o falta el paciente o el tipo de prueba → `IllegalArgumentException`.
- **A3 (paso 7):** no hay consentimiento o falla alguna condición → el resultado es «no apto» y CU-10 bloquea la prueba (RN-04).

**Postcondiciones.** El consentimiento queda firmado, guardado y auditado, y la validación deja constancia de si el paciente es apto.

**Trazabilidad.** `ConsentimientoService` (`firmarConsentimiento`, `validarConsentimientoPrevio`) · `ConsentimientoController` · `ConsentimientoServiceTest`, `ConsentimientoControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-realizacion-informes-dicom/cu22-secuencia-consentimiento.png)

---

## CU-23 · Reasignación inteligente de huecos liberados (< 48 h)

| | |
| :--- | :--- |
| **Actor principal** | Personal administrativo |
| **Módulo · responsables · iteración** | `modulo-citas-agendas` · `@PabloSanchezOr`, `@pedrodlafuente` · It. 17 |
| **Reglas** | RN-01, RN-02, D-031 |
| **Relaciones** | «extend» CU-13 tras una cancelación de última hora; la cita se asigna con CU-13 |

**Precondiciones.** Se ha cancelado una cita y su turno ha quedado libre.

**Flujo principal**
1. Tras la cancelación (CU-13), el administrativo pide reasignar el turno liberado.
2. El sistema obtiene el turno y comprueba que está `LIBRE`.
3. El sistema comprueba que el turno empieza dentro de las próximas 48 horas.
4. El sistema pide los candidatos del turno en el orden de RN-01 (CU-15).
5. El sistema elige el primer candidato que no sea la solicitud que se acaba de cancelar.
6. El sistema asigna la cita con CU-13 con el motivo «CU-23: reasignación urgente».
7. El sistema devuelve la cita reasignada.

**Flujos alternativos**
- **A1 (paso 2):** el turno no existe → `IllegalArgumentException`; no está libre → `IllegalStateException`.
- **A2 (paso 3):** el turno empieza dentro de más de 48 horas → no se reasigna y se devuelve vacío; el hueco sigue el circuito normal de CU-13.
- **A3 (paso 5):** no hay candidatos → se devuelve vacío.
- **A4 (pasos 4 y 6):** la lista de espera devuelve candidatos nulos o sin solicitud, o CU-13 no devuelve la cita → `IllegalStateException`.

**Postcondiciones.** El hueco se asigna al mejor candidato según RN-01, o queda libre si no hay candidato o no está dentro de las 48 horas.

**Trazabilidad.** `ReasignacionHuecosServiceImpl.reasignarHuecoLiberado` · `ReasignacionHuecosController` · `ReasignacionHuecosServiceImplTest`, `ReasignacionHuecosControllerTest` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-citas-agendas/cu23-secuencia-reasignar-hueco-liberado.png)

---

## CU-24 · Emitir alerta clínica por hallazgo radiológico crítico

| | |
| :--- | :--- |
| **Actor principal** | Médico radiólogo (desde CU-09) · **Destinatario:** médico prescriptor |
| **Módulo · responsables · iteración** | `modulo-notificaciones-calidad` · `@marcoss66` · It. 18 |
| **Reglas** | RN-06 (alerta inmediata al prescriptor), RNF-09, D-033 |
| **Relaciones** | «extend» desde CU-09 cuando el informe tiene un hallazgo crítico |

**Precondiciones.** Se firma un informe con hallazgo crítico (CU-09), o se llama directamente al servicio de alertas.

**Flujo principal**
1. CU-09 pide emitir la alerta con el médico prescriptor, el informe y el detalle del hallazgo.
2. El sistema comprueba que vienen los tres datos.
3. El sistema recorta el detalle a 2000 caracteres.
4. El sistema guarda la alerta en estado `PENDIENTE`.
5. El sistema la envía por todos los canales configurados.
6. El sistema la marca como `ENVIADA` y la devuelve.

**Flujos alternativos**
- **A1 (paso 2):** falta algún dato → `IllegalArgumentException`.
- **A2 (paso 4):** no hay canales configurados → `IllegalStateException`.
- **A3 (paso 5):** falla algún canal → la alerta queda como `PARCIAL` o `FALLIDA` y se lanza `NotificacionDispatchException`.

**Postcondiciones.** La alerta prioritaria queda emitida al médico prescriptor y guardada con su estado de envío.

**Trazabilidad.** `NotificacionesCalidadService.emitirAlertaHallazgoCritico` · `NotificacionesCalidadServiceTest`, `NotificacionesAlertasCalidadIso25010Test` · [secuencia](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/diagramas/modulo-notificaciones-calidad/cu24-secuencia-alerta-hallazgo-critico.png)
