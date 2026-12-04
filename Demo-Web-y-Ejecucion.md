# 🌐 Demo Web Cliente-Servidor y Guía de Ejecución

> **Estado de entregas (04/12/2026):**
> - **Release [`v0.4.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v0.4.0) (en `main`):** Cierre estable de la **Oleada 3 / Módulo 3** (`CU-22`, `CU-10`, `CU-19`, `CU-02`, `CU-09`, `CU-03`, `97ea2ca`). *(Las versiones `v0.1.0–v0.3.0` no llegaron a publicarse como tags y quedan registradas como desviación en [Decisiones](Decisiones) `D-045`).*
> - **Integración E2E y Portal Web ([PR #84](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/84) abierta · Issue [#68](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/68)):** Ensambla el frontend completo con los 7 módulos reales del backend y levanta una aplicación web interactiva en `http://127.0.0.1:8080` *(pendiente de resolver conflictos, pasar el check `build` del CI y recibir aprobación de un compañero antes de fusionarse a `develop`, D-044/D-046)*.

---

## 1. Arquitectura de la Demostración (`RNF-09` + `RNF-11`)

La demostración materializa la arquitectura **Cliente-Servidor con acceso Web** exigida en el enunciado del proyecto SESCAM sin acoplar ningún módulo de negocio entre sí:

```mermaid
flowchart LR
    NAV["Navegador Web\nhttp://127.0.0.1:8080"] <-->|"HTML5 + JSON /api/*"| WEB["SescamWebPortalServer\n(frontend / JDK HttpServer)"]
    WEB <--> GW["SescamBackendGateway\n(100% contratos comunes)"]
    GW <--> BOOT["integracion-e2e\nSescamApplicationBootstrap"]
    BOOT --> M1["Módulo 1\nCitas y Agendas"]
    BOOT --> M2["Módulo 2\nPrescripción"]
    BOOT --> M3["Módulo 3\nDICOM / Informes"]
    BOOT --> M4["Módulo 4\nNotificaciones"]
    BOOT --> M5["Módulo 5\nUsuarios / Auditoría"]
    BOOT --> M6["Módulo 6\nCatálogo (Bridge #6)"]
    BOOT --> M7["Módulo 7\nAnalítica"]
```

- **Regla de aislamiento (`RNF-09`):** `frontend/` sigue dependiendo exclusivamente de `modulo-common-interfaces`, y los 7 módulos de `backend/` siguen con 0 dependencias cruzadas. Todo el cableado reside en el módulo hermano [`integracion-e2e/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/feature/ItN1-integracion-e2e-gateway/integracion-e2e).
- **Adaptadores integrados:** Incluye implementaciones en memoria operativas para la demo de los puertos externos (`ISsoClient`, `ISisAdmisionClient`, `IPacsClient`, `IHceClient`), canal de notificaciones y `CatalogoConfiguracionBridgeAdapter` temporal hasta que cierre la alineación de `#6` (`CU-17`).

---

## 2. Cómo Arrancar la Página Web (Para Todo el Equipo)

> **Prerrequisito:** Estar en la rama con la PR #84 (`feature/ItN1-integracion-e2e-gateway`, o `develop` una vez mergeada) y tener **JDK 17+** y **Maven 3.8+**.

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
  mvn -pl integracion-e2e test -Dtest=SescamEndToEndIntegrationTest

  # Verificación oficial completa (compilación + 560 tests + umbrales JaCoCo)
  mvn -B verify
  ```

---

## 3. Datos Precargados y Recorrido Guiado en la Web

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

## 4. Endpoints JSON Disponibles en el Portal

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

---

[⬅️ Volver al Índice Principal (Home)](Home) · [📊 Ver Tablero Kanban y Roadmap](Tablero-Kanban-y-Roadmap)
