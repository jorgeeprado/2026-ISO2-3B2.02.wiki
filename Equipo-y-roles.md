# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="34" align="absmiddle" alt=""> Equipo de trabajo, roles y matriz de revisión

> **Grupo de Prácticas:** `3B2.02` — Ingeniería del Software II (Curso 2026/27, ESI Ciudad Real - UCLM)  
> **Profesora de Prácticas (Colaboradora en GitHub):** <img src="https://github.com/CarmenOrmeno.png?size=60" width="22" align="absmiddle" alt=""> Carmen Ormeño ([`@CarmenOrmeno`](https://github.com/CarmenOrmeno))

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="28" align="absmiddle" alt=""> 1. Integrantes y asignación modular

| Integrante | Usuario GitHub | Rol en Equipo / SCMP | Módulo(s) Maven Asignado(s) | Casos de Uso |
| :--- | :--- | :--- | :--- | :--- |
| <img src="https://github.com/jorgeeprado.png?size=80" width="32" align="absmiddle" alt=""> **Jorge Prado Novillo** | [`@jorgeeprado`](https://github.com/jorgeeprado) | **Coordinador General y Autoridad SCMP** · Analista/Desarrollador | `modulo-realizacion-informes-dicom` (Módulo 3), `modulo-common-interfaces`, `frontend` | CU-03, CU-09, CU-10, CU-22 + It. 0 / It. N |
| <img src="https://github.com/pedrodlafuente.png?size=80" width="32" align="absmiddle" alt=""> **Pedro de la Fuente Pintado** | [`@pedrodlafuente`](https://github.com/pedrodlafuente) | Especialista Requisitos/Diseño y Desarrollador | `modulo-citas-agendas` (Módulo 1) y `modulo-catalogo-configuracion` (Módulo 6) | CU-01 (cerrado el 05/12, PR #108), CU-08, CU-13, CU-14, CU-15, CU-23, CU-17 |
| <img src="https://github.com/PabloSanchezOr.png?size=80" width="32" align="absmiddle" alt=""> **Pablo Sánchez Orozco** | [`@PabloSanchezOr`](https://github.com/PabloSanchezOr) | Especialista Requisitos/Diseño y Desarrollador | `modulo-citas-agendas` (Módulo 1) y `modulo-catalogo-configuracion` (Módulo 6) | CU-01 (cerrado el 05/12, PR #108), CU-08, CU-13, CU-14, CU-15, CU-23, CU-17 |
| <img src="https://github.com/Neesii.png?size=80" width="32" align="absmiddle" alt=""> **Inés Ballesteros Ontalba** | [`@Neesii`](https://github.com/Neesii) | Analista, Desarrolladora y Secretaria de Actas iniciales | `modulo-prescripcion-seguimiento` (Módulo 2) | CU-05, CU-06, CU-07 |
| <img src="https://github.com/marcoss66.png?size=80" width="32" align="absmiddle" alt=""> **Marcos Díaz-Pavón Romero** | [`@marcoss66`](https://github.com/marcoss66) | Desarrollador Backend/REST y Especialista Calidad | `modulo-notificaciones-calidad` (Módulo 4) | CU-02 (`02.1`/`02.2`), CU-04, CU-24 |
| <img src="https://github.com/carldm011.png?size=80" width="32" align="absmiddle" alt=""> **Carlos de la Dueña Marques** | [`@carldm011`](https://github.com/carldm011) | Especialista Seguridad/Auditoría y Desarrollador | `modulo-usuarios-seguridad` (Módulo 5) | CU-12, CU-18, CU-19, CU-20 |
| <img src="https://github.com/javiglr.png?size=80" width="32" align="absmiddle" alt=""> **Javier Gómez-Lobo Ramírez** | [`@javiglr`](https://github.com/javiglr) | Analista de Métricas y Desarrollador | `modulo-analitica-estadisticas` (Módulo 7) | CU-11, CU-16, CU-21 |

---

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/git.svg" width="28" align="absmiddle" alt=""> 2. Organización por Disciplinas RADIT y Política de Revisión (Code Review)

Todos los miembros participan de manera transversal en las 5 disciplinas del Proceso Unificado (**R**equisitos, **A**nálisis, **D**iseño, **I**mplementación y **T**esting) sobre sus casos de uso asignados, actuando bajo el principio **man-in-the-loop** frente a los agentes de IA:

- **Diseño e Interfaces:** Ningún caso de uso se implementa sin fijar previamente sus contratos en `modulo-common-interfaces`.
- **Revisión por Pares (Peer Review):** Toda Pull Request hacia `develop` y `main` debe superar el check CI `build` y contar con la **aprobación (`Review > Approve`) de al menos un miembro distinto del autor**, incluidas las PRs del propio Coordinador (`D-046`, Ruleset `Proteger main y develop`):
  - **Módulo 1 y Módulo 6 (Pedro ↔ Pablo):** Revisión cruzada interna y validación de contratos comunes por Jorge.
  - **Módulo 2 (Inés):** Revisión por Carlos / Jorge.
  - **Módulo 3 (Jorge):** Revisión por Marcos / Carlos / Pedro.
  - **Módulo 4 (Marcos):** Revisión por Jorge / Javier.
  - **Módulo 5 (Carlos):** Revisión por Jorge / Inés.
  - **Módulo 7 (Javier):** Revisión por Pablo / Marcos.

