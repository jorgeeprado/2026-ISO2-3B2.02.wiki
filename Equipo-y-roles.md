# 👥 Equipo de Trabajo, Roles y Matriz de Revisión

> **Grupo de Prácticas:** `3B2.02` — Ingeniería del Software II (Curso 2026/27, ESI Ciudad Real - UCLM)  
> **Profesora de Prácticas (Colaboradora en GitHub):** Carmen Ormeño (`@CarmenOrmeno`)

---

## 1. Integrantes y Asignación Modular

| Integrante | Usuario GitHub | Rol en Equipo / SCMP | Módulo(s) Maven Asignado(s) | Casos de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Jorge Prado Novillo** | `@jorgeeprado` | **Coordinador General y Autoridad SCMP** · Analista/Desarrollador | `modulo-realizacion-informes-dicom` (Módulo 3), `modulo-common-interfaces`, `frontend` | CU-03, CU-09, CU-10, CU-22 + It. 0 / It. N |
| **Pedro de la Fuente Pintado** | `@pedrodlafuente` | Especialista Requisitos/Diseño y Desarrollador | `modulo-citas-agendas` (Módulo 1) y `modulo-catalogo-configuracion` (Módulo 6) | CU-01, CU-08, CU-13, CU-14, CU-15, CU-23, CU-17 |
| **Pablo Sánchez Orozco** | `@PabloSanchezOr` | Especialista Requisitos/Diseño y Desarrollador | `modulo-citas-agendas` (Módulo 1) y `modulo-catalogo-configuracion` (Módulo 6) | CU-01, CU-08, CU-13, CU-14, CU-15, CU-23, CU-17 |
| **Inés Ballesteros Ontalba** | `@Neesii` | Analista, Desarrolladora y Secretaria de Actas iniciales | `modulo-prescripcion-seguimiento` (Módulo 2) | CU-05, CU-06, CU-07 |
| **Marcos Díaz-Pavón Romero** | `@marcoss66` | Desarrollador Backend/REST y Especialista Calidad | `modulo-notificaciones-calidad` (Módulo 4) | CU-02 (`02.1`/`02.2`), CU-04, CU-24 |
| **Carlos de la Dueña Marques** | `@carldm011` | Especialista Seguridad/Auditoría y Desarrollador | `modulo-usuarios-seguridad` (Módulo 5) | CU-12, CU-18, CU-19, CU-20 |
| **Javier Gómez-Lobo Ramírez** | `@javiglr` | Analista de Métricas y Desarrollador | `modulo-analitica-estadisticas` (Módulo 7) | CU-11, CU-16, CU-21 |

---

## 2. Organización por Disciplinas RADIT y Política de Revisión (Code Review)

Todos los miembros participan de manera transversal en las 5 disciplinas del Proceso Unificado (**R**equisitos, **A**nálisis, **D**iseño, **I**mplementación y **T**esting) sobre sus casos de uso asignados, actuando bajo el principio **man-in-the-loop** frente a los agentes de IA:

- **Diseño e Interfaces:** Ningún caso de uso se implementa sin fijar previamente sus contratos en `modulo-common-interfaces`.
- **Revisión por Pares (Peer Review):** Toda Pull Request hacia `develop` y `main` debe superar el check CI `build` y contar con la **aprobación (`Review > Approve`) de al menos un miembro distinto del autor**, incluidas las PRs del propio Coordinador (`D-046`, Ruleset `Proteger main y develop`):
  - **Módulo 1 y Módulo 6 (Pedro ↔ Pablo):** Revisión cruzada interna y validación de contratos comunes por Jorge.
  - **Módulo 2 (Inés):** Revisión por Carlos / Jorge.
  - **Módulo 3 (Jorge):** Revisión por Marcos / Carlos / Pedro.
  - **Módulo 4 (Marcos):** Revisión por Jorge / Javier.
  - **Módulo 5 (Carlos):** Revisión por Jorge / Inés.
  - **Módulo 7 (Javier):** Revisión por Pablo / Marcos.

---

[⬅️ Volver al Índice Principal (Home)](Home)
