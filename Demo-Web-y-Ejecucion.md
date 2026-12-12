# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/portal.svg" width="34" align="absmiddle" alt=""> Demo Web Cliente-Servidor y guía de ejecución

> **Estado a 12/12/2026** (`develop` en `df5d98c` tras fusionar [PR #128](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/128), [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129) `D-059`, [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130) `D-060` y [PR #131](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/131) → **650 tests** en verde):
> - **Release [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (en `main`):** Cierre estable de la **Oleada 3 / Módulo 3** (`CU-22`, `CU-10`, `CU-19`, `CU-02`, `CU-09`, `CU-03`, `97ea2ca`). *(Las versiones `v0.1.0–v0.3.0` no llegaron a publicarse como tags y quedan registradas como desviación en [Decisiones](Decisiones) `D-045`).*
> - **Integración E2E y Portal Web HIS/RIS ([PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84) fusionada en `develop` el 04/12 · Issue [#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68), cerrada el 05/12; evolución clínica en [PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130) `D-060` y corrección M3 en [PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129) `D-059`):** Ensambla el frontend completo con los 7 módulos reales del backend y levanta una estación clínica web en `http://127.0.0.1:8080`.
> - **Manual de usuario por perfil**, revisado al `12/12/2026`: [`docs/manual/manual-usuario-sescam.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/manual/manual-usuario-sescam.md) (integrado en `develop` con la [PR #105](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/105) y actualizado con la estación HIS/RIS).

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
1. **Cabecera clínica, banda fija de paciente y perfil (`CU-18` / `RN-05` / `D-060`):**
   - Cambia el selector superior **Perfil** entre `MEDICO`, `PACIENTE`, `ADMINISTRATIVO_ADMISION` y `ADMIN_SISTEMA`: las pestañas laterales, botones y respuestas se repintan al instante y se envía `X-Portal-Rol` en las peticiones REST (`403` si se solicita un recurso ajeno al rol).
   - En `PACIENTE`, el selector de paciente queda bloqueado en `PAC-1`; al seleccionar `CIP-CENSO-7788` (censo externo) como profesional, los formularios y el visor local quedan deshabilitados en modo solo consulta.
2. **Catálogo y Consentimientos `RN-04` (`CU-17` / `CU-22` / `D-059`):**
   - Abre **Catálogo y Consentimientos**, firma para `PAC-2` (`TAC-CRANEO`) primero con `eGFR = 88,5` (`APTO y firmado`) y después con `eGFR = 20` o alergia al yodo: el orden cronológico en M3 (`D-059`) hace prevalecer siempre la última firma y muestra **BLOQUEADO**.
3. **Prescripción obligatoria, Lista de Espera y Citación (`CU-06` + `CU-15` + `CU-13` + `CU-01`):**
   - En **Prescripción, Espera y Citas** (`MEDICO`), introduce una indicación clínica obligatoria y prescribe (`POST /api/prescripciones`, `URGENTE` por delante según `RN-01`).
   - Cambia a `ADMINISTRATIVO_ADMISION`, selecciona la solicitud y pulsa **Asignar** en `SALA-TAC-1`: si el paciente no tiene consentimiento válido, aparece el modal clínico de advertencia `RN-04`; en `PACIENTE`, permite confirmar asistencia en sesión (`CU-01`) o valorar citas propias (`CU-04`).
4. **Visor DICOM PACS, Informe Crítico y Bloqueo `RN-04` (`CU-09` + `CU-24` + `CU-03`):**
   - En **Visor PACS e Informes** alterna entre `TAC Craneal Axial` y `RX Tórax PA`, ajusta brillo/contraste/zoom (`2,4x`), negativo y rejilla. Si el paciente no tiene estudios previos, el visor muestra explícitamente **`SERIE DE EJEMPLO (DEMO)`**.
   - Al firmar un informe `TAC-CRANEO` con consentimiento contraindicado, el portal lo bloquea; si está pendiente, exige confirmación modal explícita. Marcar hallazgo crítico abre el modal de confirmación y dispara la alerta `CU-24` hacia `MED-1`.
5. **Auditoría Inmutable y Cuadro de Mando (`CU-19` + `CU-21`):**
   - Consulta **Notificaciones y Auditoría** (con `MEDICO` o `ADMIN_SISTEMA`; `PACIENTE` recibe `403` en `/api/auditoria`) y el **Cuadro Clínico** con KPIs de la sesión en curso coherentes en limpio (`0`) y distribución por modalidad.

---

<a id="capturas-del-portal"></a>

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/evidencias.svg" width="28" align="absmiddle" alt=""> 4. Capturas del portal

Tomadas el **12/12/2026** sobre `develop` con la estación clínica HIS/RIS actual del portal (`SescamDemoApplication` en `http://127.0.0.1:8080`, `D-060`, navegador Chrome sin interfaz). Pulsa una captura para verla a tamaño completo.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-01-inicio-paciente.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-01-inicio-paciente.png" width="420" alt="Perfil PACIENTE: banda fija bloqueada en PAC-1, citas programadas y encuesta de satisfacción"></a><br><sub>Perfil <code>PACIENTE</code>: banda fija en <code>PAC-1</code>, botón <i>Confirmar</i> y encuesta</sub></td>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-02-medico-prescripcion.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-02-medico-prescripcion.png" width="420" alt="Perfil MEDICO: prescripción con indicación obligatoria y lista de espera RN-01"></a><br><sub>Perfil <code>MEDICO</code>: prescripción clínica obligatoria y cola ordenada por <code>RN-01</code></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-03-lista-espera.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-03-lista-espera.png" width="420" alt="Administrativo Admisión: lista de espera priorizada URGENTE > PREFERENTE > ORDINARIO lista para asignar"></a><br><sub>Admisión: lista de espera <code>RN-01</code> (<code>URGENTE</code> seleccionada) y turnos libres</sub></td>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-04-informe-critico-alerta.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-04-informe-critico-alerta.png" width="420" alt="Estación DICOM PACS, informe crítico firmado SHA-256 y banner de alerta CU-24"></a><br><sub>Visor PACS, informe crítico firmado y aviso urgente <code>CU-24</code> a <code>MED-1</code></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-05-admin-cuadro-mando.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-05-admin-cuadro-mando.png" width="420" alt="Perfil ADMIN_SISTEMA: cuadro clínico con KPIs de sesión, gráfico por modalidad y SALA-TAC-1"></a><br><sub>Perfil <code>ADMIN_SISTEMA</code>: KPIs en sesión, gráfico de modalidades y ficha de sala</sub></td>
<td align="center" valign="top" width="50%"><a href="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-06-administrativo-agenda.png"><img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/portal/manual-06-administrativo-agenda.png" width="420" alt="Perfil ADMINISTRATIVO_ADMISION: agenda SALA-TAC-1 tras asignar CITA-000001 en 09:00"></a><br><sub>Perfil <code>ADMINISTRATIVO_ADMISION</code>: turno <code>09:00</code> ocupado con <code>CITA-000001</code></sub></td>
</tr>
</table>

### Limitaciones conocidas de esta versión

1. **Control de perfil en la interfaz web (`X-Portal-Rol`, `D-060`):** el selector **Perfil** envía la cabecera `X-Portal-Rol` como **restricción de perfil simulado en interfaz web**, no autenticación SSO completa con tokens; las peticiones sin cabecera mantienen compatibilidad con herramientas CLI y la suite E2E.
2. **Confirmación de cita en sesión (`CU-01` / `RN-02`):** `POST /api/citas/confirmar` valida la titularidad en Módulo 1 sin persistir el cambio de estado de la cita en repositorio; la interfaz muestra `Confirmación registrada` en la sesión activa y vuelve a `PROGRAMADA` al recargar.
3. **Operaciones secundarias solo en backend:** el seguimiento periódico (`CU-07`), reprogramación/cancelación, reasignación automática `<48h` (`CU-23`), altas de pacientes (`CU-12`), demoras (`CU-16`) y conectores (`CU-20`) residen en el backend y su suite E2E.
4. **Datos en memoria y acceso local:** se pierden al detener el portal (`SALA-TAC-1` solo tiene turnos precargados para mañana) y el servidor escucha únicamente en `127.0.0.1`.
5. **Sin recordatorio de cita:** al asignar una cita no se envía el recordatorio de `CU-02` (`D-057`); en el buzón del paciente solo aparecen los avisos de informe disponible.

> Resueltas: estudio DICOM inválido devuelve `400` ([PR #107](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/107)), `CU-01` (`listarCitasPorPaciente`, [PR #108](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/108)), orden cronológico de firmas de consentimiento en M3 ([PR #129](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/129), `D-059`) y estación clínica HIS/RIS ([PR #130](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/130), `D-060`).

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 5. Endpoints JSON Disponibles en el Portal

| Método y Ruta | Caso(s) de Uso | Descripción |
| :--- | :---: | :--- |
| `GET /` y `GET /assets/*` | UI Web | Estación clínica HTML5 y activos en lista blanca (`ASSETS_PERMITIDOS`) |
| `GET /api/health` | Infraestructura | Estado del servicio (`{"status":"UP"}`) |
| `GET /api/menu?rol=...` | `CU-18` / `RN-05` | Capacidades de menú permitidas por `SescamClientView` |
| `GET /api/pacientes?id=...` | `CU-12` / `CU-20` | Ficha local (`PAC-1`, `PAC-2`) o consulta de censo (`CIP-CENSO-7788`) |
| `GET/POST /api/consentimientos` | `CU-22` / `RN-04` | Consulta `valido` o firma consentimiento devolviendo estado evaluado |
| `GET /api/catalogo` | `CU-17` | Pruebas activas del catálogo |
| `GET/POST /api/prescripciones` | `CU-06` / `CU-15` | Listar o prescribir (indicación clínica obligatoria, `403` si rol ajeno) |
| `GET /api/agendas` | `CU-14` / `CU-08` | Consultar turnos por tipo de recurso, ID y fecha |
| `GET /api/lista-espera` | `CU-15` | Lista de espera ordenada por prioridad clínica y FIFO (`RN-01`) |
| `GET /api/citas`, `/asignar` y `/confirmar` | `CU-01` / `CU-13` | Consultar citas, asignar turno (`403` si rol ajeno) o confirmar titularidad en sesión |
| `POST /api/informes/firmar` | `CU-09` / `CU-24` | Crear borrador, validar DICOM y firmar digitalmente (`403` si rol ajeno) |
| `GET /api/historial` | `CU-03` | Historial longitudinal de informes validados |
| `GET /api/notificaciones` | `CU-02` / `CU-24` | Notificaciones y alertas críticas recibidas por usuario |
| `POST /api/incidencias` | `CU-04` | Encuesta de satisfacción o incidencia ligada a una cita |
| `GET /api/auditoria` | `CU-19` / `RN-07` | Trazas inmutables de accesos clínicos (`403` con `X-Portal-Rol: PACIENTE`) |
| `GET /api/cuadro-mando` | `CU-21` | Indicadores globales de analítica operativa (`403` con `X-Portal-Rol: PACIENTE`) |

