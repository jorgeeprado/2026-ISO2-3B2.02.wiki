# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/portal.svg" width="34" align="absmiddle" alt=""> Demo Web Cliente-Servidor y guía de ejecución

> **Estado a 12/12/2026** (`develop` en `861a092` + PR #128, 647 tests en verde):
> - **Release [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (en `main`):** Cierre estable de la **Oleada 3 / Módulo 3** (`CU-22`, `CU-10`, `CU-19`, `CU-02`, `CU-09`, `CU-03`, `97ea2ca`). *(Las versiones `v0.1.0–v0.3.0` no llegaron a publicarse como tags y quedan registradas como desviación en [Decisiones](Decisiones) `D-045`).*
> - **Integración E2E y Portal Web ([PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84) fusionada en `develop` el 04/12 · Issue [#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68), cerrada el 05/12; llega a `main` con la release `v1.0.0` del 13/12, [#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)):** Ensambla el frontend completo con los 7 módulos reales del backend y levanta una aplicación web interactiva en `http://127.0.0.1:8080`.
> - **Manual de usuario por perfil**, con capturas reales: [`docs/manual/manual-usuario-sescam.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/manual/manual-usuario-sescam.md) (integrado con la [PR #105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105)).

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/arquitectura.svg" width="28" align="absmiddle" alt=""> 1. Arquitectura de la Demostración (`RNF-09` + `RNF-11`)

La demostración materializa la arquitectura **Cliente-Servidor con acceso Web** exigida en el enunciado del proyecto SESCAM sin acoplar ningún módulo de negocio entre sí:

```mermaid
flowchart LR
    NAV["Navegador Web<br/>http://127.0.0.1:8080"] <-->|"HTML5 + JSON /api/*"| WEB["SescamWebPortalServer<br/>(frontend / JDK HttpServer)"]
    WEB <--> GW["SescamBackendGateway<br/>(100% contratos comunes)"]
    GW <--> BOOT["integracion-e2e<br/>SescamApplicationBootstrap"]
    BOOT --> M1["Módulo 1<br/>Citas y Agendas"]
    BOOT --> M2["Módulo 2<br/>Prescripción"]
    BOOT --> M3["Módulo 3<br/>DICOM / Informes"]
    BOOT --> M4["Módulo 4<br/>Notificaciones"]
    BOOT --> M5["Módulo 5<br/>Usuarios / Auditoría"]
    BOOT --> M6["Módulo 6<br/>Catálogo (CU-17)"]
    BOOT --> M7["Módulo 7<br/>Analítica"]
```

- **Regla de aislamiento (`RNF-09`):** `frontend/` sigue dependiendo exclusivamente de `modulo-common-interfaces`, y los 7 módulos de `backend/` siguen con 0 dependencias cruzadas. Todo el cableado reside en el módulo hermano [`integracion-e2e/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/integracion-e2e).
- **Módulos reales y sistemas externos simulados:** los 7 módulos se ensamblan con sus implementaciones reales, incluidos el catálogo de `CU-17` (`CatalogoConfiguracionServiceImpl`, `D-047`) y las incidencias de `CU-04`, ya sin adaptadores puente (`D-051`). Solo los sistemas externos (`ISsoClient`, `ISisAdmisionClient`, `IPacsClient`, `IHceClient`) y el canal de notificaciones son simulaciones en memoria.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/codigo.svg" width="28" align="absmiddle" alt=""> 2. Cómo Arrancar la Página Web (Para Todo el Equipo)

> **Prerrequisito:** Estar en `develop` (incluye la PR #84) y tener **JDK 17+** y **Maven 3.8+**.

### Opción A — Desde tu IDE (Eclipse / VS Code / IntelliJ IDEA — 1 clic)
1. Asegúrate de haber actualizado Maven (`mvn compile`).
2. Abre la clase:
   `integracion-e2e/src/main/java/es/uclm/esi/iso2/sescam/integracion/SescamDemoApplication.java`
3. Pulsa **Run / Ejecutar** sobre su método `main`.
4. Verás en consola:
   ```text
   SESCAM Portal Web activo en: http://127.0.0.1:8080 (Ctrl+C para detener)
   ```
5. Abre **`http://127.0.0.1:8080`** en tu navegador web.

### Opción B — Desde Terminal (PowerShell en Windows)
```powershell
mvn clean compile
$cp = "integracion-e2e\target\classes;frontend\target\classes;modulo-common-interfaces\target\classes;backend\modulo-citas-agendas\target\classes;backend\modulo-prescripcion-seguimiento\target\classes;backend\modulo-realizacion-informes-dicom\target\classes;backend\modulo-notificaciones-calidad\target\classes;backend\modulo-usuarios-seguridad\target\classes;backend\modulo-catalogo-configuracion\target\classes;backend\modulo-analitica-estadisticas\target\classes"
java -cp $cp es.uclm.esi.iso2.sescam.integracion.SescamDemoApplication --port=8080
```
*(En **Linux / macOS**, sustituye los `;` de `$cp` por `:` y usa `CP=...`).*

### Opción C — Verificación Rápida (`--smoke`) y Tests Automáticos
- **Arranque humo sin bloquear puerto:** añade `--smoke` al final de la ejecución (`java -cp ... SescamDemoApplication --smoke`); arrancará, imprimirá el puerto asignado y cerrará limpiamente.
- **Suite E2E y todo el repositorio:**
  ```bash
  # Solo pruebas End-to-End (flujo 7 módulos sin mocks + HTTP real + --smoke)
  mvn -pl integracion-e2e -am test -Dtest=SescamEndToEndIntegrationTest -Dsurefire.failIfNoSpecifiedTests=false

  # Verificación oficial completa (compilación + todos los tests + umbrales JaCoCo)
  mvn -B verify
  ```

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/backlog.svg" width="28" align="absmiddle" alt=""> 3. Datos Precargados y Recorrido Guiado en la Web

Al iniciar `SescamDemoApplication`, `SescamApplicationBootstrap.seedDemoData()` precarga:
- **Usuarios (RBAC):** `PAC-1` (`paciente1`), `PAC-2` (`paciente2`), `MED-1` (`dr.garcia`), `RAD-1` (`dr.rad`), `ADM-1` (`admision1`), `ADMIN-1` (`admin.sescam`).
- **Catálogo activo:** `TAC-CRANEO` (`TAC-01`, 30 min, con contraste y consentimiento) y `RX-TORAX` (`RX-01`, 15 min).
- **Agenda programada:** Franja `AG-TAC-MANANA` en `SALA-TAC-1` para el día siguiente de `09:00` a `11:00` (turnos cada 30 min).
- **Datos iniciales de analítica:** Solicitud y cita realizada de ejemplo para poblar el cuadro de mando (`CU-21`).

### Qué probar delante del profesor o equipo en `http://127.0.0.1:8080`
1. **Menú dinámico por rol (`CU-18` / `RN-05`) y Catálogo (`CU-17`):**
   - Cambia el selector superior **Perfil** entre `PACIENTE`, `MEDICO`, `ADMINISTRATIVO_ADMISION` y `ADMIN_SISTEMA` y pulsa **Ver Catálogo de Pruebas** (`GET /api/catalogo`).
2. **Prescribir y enviar a Lista de Espera (`CU-06` + `CU-15` `RN-01`):**
   - Introduce `PAC-1`, selecciona prioridad `URGENTE` y pulsa **Prescribir TAC Cráneo** (`POST /api/prescripciones`), luego **Ver Lista Espera** (`GET /api/lista-espera?tipoPruebaId=TAC-CRANEO`).
3. **Consultar turnos y firmar Informe Crítico (`CU-14` + `CU-09` + `CU-24` + `CU-03`):**
   - Pulsa **Turnos SALA-TAC-1** (`GET /api/agendas`).
   - Pulsa **Firmar Informe Crítico (CU-09 + CU-24)** (`POST /api/informes/firmar`): valida en PACS, firma digitalmente en Módulo 3, publica en HCE y dispara síncronamente la alerta clínica al prescriptor `MED-1` en Módulo 4 (`RN-06`).
   - Pulsa **Historial PAC-1 (CU-03)** (`GET /api/historial?pacienteId=PAC-1`): muestra los informes validados ordenados descendentemente (`RN-05` + `RN-07`).
4. **Auditoría Inmutable y Cuadro de Mando (`CU-19` + `CU-21`):**
   - Pulsa **Alertas MED-1** (`GET /api/notificaciones?usuarioId=MED-1`) para comprobar la alerta crítica generada.
   - Pulsa **Log Auditoría (RN-07)** (`GET /api/auditoria`) para ver las trazas reales de `CREACION`, `FIRMA` y `LECTURA`.
   - Pulsa **Cuadro de Mando (CU-21)** (`GET /api/cuadro-mando`).

---

<a id="capturas-del-portal"></a>

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/evidencias.svg" width="28" align="absmiddle" alt=""> 4. Capturas del portal

Tomadas el 04/12/2026 sobre `develop` con el portal real (`SescamDemoApplication`, Chrome sin interfaz). Pulsa una captura para verla a tamaño completo.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-01-inicio-paciente.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-01-inicio-paciente.png" width="420" alt="Pantalla inicial con el perfil PACIENTE: cabecera y los cuatro paneles"></a><br><sub>Pantalla inicial con el perfil PACIENTE: cabecera y los cuatro paneles</sub></td>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-02-medico-prescripcion.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-02-medico-prescripcion.png" width="420" alt="Perfil MEDICO: menú, catálogo y prescripción URGENTE"></a><br><sub>Perfil MEDICO: menú, catálogo y prescripción URGENTE</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-03-lista-espera.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-03-lista-espera.png" width="420" alt="Lista de espera ordenada por RN-01 tras la prescripción"></a><br><sub>Lista de espera ordenada por RN-01 tras la prescripción</sub></td>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-04-informe-critico-alerta.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-04-informe-critico-alerta.png" width="420" alt="Informe crítico firmado y alerta CU-24 recibida por MED-1"></a><br><sub>Informe crítico firmado y alerta CU-24 recibida por MED-1</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-05-admin-cuadro-mando.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-05-admin-cuadro-mando.png" width="420" alt="Perfil ADMIN_SISTEMA: catálogo, historial y cuadro de mando"></a><br><sub>Perfil ADMIN_SISTEMA: catálogo, historial y cuadro de mando</sub></td>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-06-administrativo-agenda.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-06-administrativo-agenda.png" width="420" alt="Perfil ADMINISTRATIVO_ADMISION: turnos de SALA-TAC-1"></a><br><sub>Perfil ADMINISTRATIVO_ADMISION: turnos de SALA-TAC-1</sub></td>
</tr>
</table>

### Limitaciones conocidas de esta versión

1. **Sin inicio de sesión:** el selector **Perfil** solo cambia el menú; los botones actúan con identidades fijas (`MED-1`, `RAD-1`, `ADMIN-1`). El RBAC sí se aplica en el backend: el cuadro de mando rechaza con 403 a quien no tiene `EXPORTAR_ESTADISTICAS`.
2. **Opciones del menú sin pantalla:** consentimiento, seguimiento periódico, reprogramación y cancelación de citas, reasignación de huecos, altas de pacientes, gestión de usuarios y conectores están implementados y probados en el backend, pero el portal aún no los expone.
3. **Datos en memoria:** se pierden al detener el portal; la agenda precargada solo existe para el día siguiente al arranque.
4. **Cuadro de mando sobre datos de ejemplo:** las prescripciones y citas hechas en el portal no lo actualizan.
5. **Acceso local:** el portal solo escucha en `127.0.0.1`.
6. **Sin recordatorio de cita:** al asignar una cita no se envía el recordatorio de `CU-02` (`D-057`); en el buzón del paciente solo aparecen los avisos de informe disponible.

> Resueltas el 05/12: un estudio DICOM no válido devuelve 400 en lugar de 500 ([PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107)), y la consulta de citas del paciente (`CU-01`). El Módulo 1 recorre las solicitudes del paciente ([PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108)) y el portal llama directamente a `listarCitasPorPaciente`.

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 5. Endpoints JSON Disponibles en el Portal

| Método y Ruta | Caso(s) de Uso | Descripción |
| :--- | :---: | :--- |
| `GET /` | UI Web | Página HTML5 interactiva del Portal SESCAM |
| `GET /api/health` | Infraestructura | Estado del servicio (`{"status":"UP"}`) |
| `GET /api/menu?rol=...` | `CU-18` / `RN-05` | Opciones de menú permitidas por `SescamClientView` |
| `GET /api/catalogo` | `CU-17` | Pruebas activas del catálogo |
| `GET/POST /api/prescripciones` | `CU-06` / `CU-15` | Listar o prescribir prueba + inscribir en lista de espera |
| `GET /api/agendas` | `CU-14` / `CU-08` | Consultar turnos por tipo de recurso, ID y fecha |
| `GET /api/lista-espera` | `CU-15` | Lista de espera ordenada por prioridad clínica y FIFO (`RN-01`) |
| `GET /api/citas` & `POST /api/citas/asignar` | `CU-01` / `CU-13` | Consultar citas por solicitud/paciente y asignar turno administrativo |
| `POST /api/informes/firmar` | `CU-09` / `CU-24` | Crear borrador, validar DICOM y firmar digitalmente |
| `GET /api/historial` | `CU-03` | Historial longitudinal de informes validados |
| `GET /api/notificaciones` | `CU-02` / `CU-24` | Notificaciones y alertas críticas recibidas por usuario |
| `GET /api/auditoria` | `CU-19` / `RN-07` | Trazas inmutables de accesos clínicos |
| `GET /api/cuadro-mando` | `CU-21` | Indicadores globales de analítica operativa |

