# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/testing.svg" width="34" align="absmiddle" alt=""> Parte Testing — Entrega 2 (Teoría 2 y Prácticas)

> **Asignatura:** Ingeniería del Software II (curso 2026/27) — UCLM · **Grupo:** `3B2.02`
> **Fecha límite:** **martes 15 de diciembre de 2026** · **Estado a:** 05/12/2026 · **Seguimiento:** issues [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76), [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77), [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) y [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/equipo.svg" width="28" align="absmiddle" alt=""> 1. Equipos (Paso 0)

Con **7 integrantes** se forman **2 parejas y 1 grupo de 3**, como pide el Paso 0 del enunciado (acordado en el [Acta nº 7](Acta-nº7), 30/11/2026):

| Equipo | Integrantes | Issue |
| :--- | :--- | :---: |
| **Pareja 1** | <img src="https://github.com/jorgeeprado.png?size=60" width="22" align="absmiddle" alt=""> Jorge Prado Novillo · <img src="https://github.com/carldm011.png?size=60" width="22" align="absmiddle" alt=""> Carlos de la Dueña Marques | [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76) |
| **Pareja 2** | <img src="https://github.com/pedrodlafuente.png?size=60" width="22" align="absmiddle" alt=""> Pedro de la Fuente Pintado · <img src="https://github.com/PabloSanchezOr.png?size=60" width="22" align="absmiddle" alt=""> Pablo Sánchez Orozco | [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77) |
| **Equipo 3** | <img src="https://github.com/javiglr.png?size=60" width="22" align="absmiddle" alt=""> Javier Gómez-Lobo Ramírez · <img src="https://github.com/marcoss66.png?size=60" width="22" align="absmiddle" alt=""> Marcos Díaz-Pavón Romero · <img src="https://github.com/Neesii.png?size=60" width="22" align="absmiddle" alt=""> Inés Ballesteros Ontalba | [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) |

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/roadmap.svg" width="28" align="absmiddle" alt=""> 2. Reparto rotativo por problemas y pasos (Tabla 1)

Rotación de la **Tabla 1** del enunciado, para que nadie pruebe su propio código:

| Problema | Paso 1 · Implementación Maven (`develop`, SOLID) | Paso 2 · Diseño de casos de prueba (PDF, ET.02.01) | Paso 3 · JUnit + JaCoCo ≥ 80 % + Surefire (`hotfix` + wiki) |
| :--- | :--- | :--- | :--- |
| **Problema 1** | **Pareja 1** (Jorge y Carlos) | **Pareja 2** (Pedro y Pablo) | **Equipo 3** (Javier, Marcos e Inés) |
| **Problema 2** | **Pareja 2** (Pedro y Pablo) | **Equipo 3** (Javier, Marcos e Inés) | **Pareja 1** (Jorge y Carlos) |
| **Problema 3** | **Equipo 3** (Javier, Marcos e Inés) | **Pareja 1** (Jorge y Carlos) | **Pareja 2** (Pedro y Pablo) |

```mermaid
flowchart LR
    subgraph P1["Problema 1"]
      A1["Paso 1<br/>Pareja 1"] --> B1["Paso 2<br/>Pareja 2"] --> C1["Paso 3<br/>Equipo 3"]
    end
    subgraph P2["Problema 2"]
      A2["Paso 1<br/>Pareja 2"] --> B2["Paso 2<br/>Equipo 3"] --> C2["Paso 3<br/>Pareja 1"]
    end
    subgraph P3["Problema 3"]
      A3["Paso 1<br/>Equipo 3"] --> B3["Paso 2<br/>Pareja 1"] --> C3["Paso 3<br/>Pareja 2"]
    end
    C1 --> Z["ZIP con los 3 PDF<br/>Campus Virtual · 15/12"]
    C2 --> Z
    C3 --> Z
```

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 3. Repositorios, PDF y estado

Cada repositorio se comparte con los 7 integrantes y con la profesora de prácticas (`@CarmenOrmeno`).

| Problema | Repositorio (Maven, `develop` + `hotfix`) | Documento teórico (PDF) | Estado |
| :--- | :--- | :--- | :--- |
| **Problema 1** | `ISO2-2026-Grupo3B2.02-Testing-P1` *(lo crea la Pareja 1)* | `ISO2-2026-Grupo3B2.02-Testing-P1.pdf` | 🟡 Paso 1 en curso (Pareja 1) |
| **Problema 2** | `ISO2-2026-Grupo3B2.02-Testing-P2` *(lo crea la Pareja 2)* | `ISO2-2026-Grupo3B2.02-Testing-P2.pdf` | ⏳ Pendiente de crear el repositorio |
| **Problema 3** | `ISO2-2026-Grupo3B2.02-Testing-P3` *(lo crea el Equipo 3)* | `ISO2-2026-Grupo3B2.02-Testing-P3.pdf` | ⏳ Pendiente de crear el repositorio |

Cuando exista cada repositorio, su enlace sustituye al nombre de esta tabla. Los tres pasos de cada equipo vencen el **14/12** y el ZIP final el **15/12** ([#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79)).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="28" align="absmiddle" alt=""> 4. Requisitos obligatorios de la entrega

1. **Ramas:** el código de implementación va en `develop`; los tests JUnit (apartados 5–8 de ET.02.01), en la rama `hotfix`.
2. **Cobertura e informes:** plugins **Maven Surefire** y **JaCoCo** con cobertura **≥ 80 %**, incluidos los métodos críticos de lógica de negocio. Los resultados se publican en la **wiki de cada repositorio**.
3. **Campus Virtual:** los tres PDF (`ISO2-2026-Grupo3B2.02-Testing-P1.pdf`, `P2.pdf` y `P3.pdf`) en un **único ZIP**, subido una sola vez por el coordinador y enlazado desde la wiki de cada problema. Copia en [`docs/entregas/entrega-2/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas/entrega-2).
4. **Trazabilidad:** en cada paso y en cada wiki debe constar qué pareja o equipo lo ha hecho.
