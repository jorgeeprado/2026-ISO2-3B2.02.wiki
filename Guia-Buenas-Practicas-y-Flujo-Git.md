# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="34" align="absmiddle" alt=""> Guía de buenas prácticas y flujo Git (SDD)

Directrices del equipo **3B2.02** para mantener la arquitectura, la trazabilidad en GitHub y el ritmo hasta la entrega del **15 de diciembre de 2026**. Actualizada el **12/12/2026** con [`AGENTS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/AGENTS.md), el CI, el Ruleset, la plantilla de PR y `D-058` (`develop` por defecto y ramas conservadas).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/arquitectura.svg" width="28" align="absmiddle" alt=""> 1. Regla de oro: `modulo-common-interfaces` (`RNF-09`)

- Ningún módulo de `backend/` ni el `frontend` importa clases concretas de otro módulo de negocio.
- Toda comunicación entre módulos pasa por interfaces, DTO, enumerados y puertos de `modulo-common-interfaces`.
- Así cada módulo se desarrolla en paralelo y se prueba aislado con **Mockito** (`RNF-10`). Solo `integracion-e2e/` conoce todas las implementaciones, porque es la raíz de composición (`D-051`).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/git.svg" width="28" align="absmiddle" alt=""> 2. Flujo de una Pull Request, paso a paso

```mermaid
flowchart LR
    A["Issue con etiquetas,<br/>hito, prioridad y fechas"] --> B["Rama desde develop<br/>feature/ · fix/ · docs/"]
    B --> C["Commits con #N"]
    C --> D["mvn -B verify<br/>en local"]
    D --> E["PR a develop<br/>con la plantilla"]
    E --> F["CI build en verde"]
    F --> G["Approve de otra persona"]
    G --> H["Merge y tarjeta en Done"]
```

1. Consulta primero [`AGENTS.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/AGENTS.md) y parte de `develop` actualizada (`git pull origin develop`), **la rama de integración**. Desde `v1.0.0` la rama por defecto es `main` (`D-062`): al abrir la PR, elige `develop` como base.
2. Crea la rama con el prefijo que toque y un nombre corto (para evitar `MAX_PATH` en Windows): `feature/CUXX-descripcion`, `fix/…`, `docs/…` o `chore/…`.
3. Referencia la issue en cada commit (`#N`) sin firmas automáticas de IA en el mensaje de commit.
4. Antes de subir, ejecuta **`mvn -B clean verify`** en local: deben pasar todos los tests (**`650` en verde**, `0` fallos) y los umbrales de JaCoCo (≥ 80 %).
5. Abre la **PR hacia `develop`** rellenando [`.github/pull_request_template.md`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/.github/pull_request_template.md): resumen, `Closes #N` o `Ref #N`, **qué hizo la IA** y **qué revisaron los humanos**.
6. Espera al check **`build`** (GitHub Actions) en verde.
7. Pide la revisión a un compañero según la [matriz de revisión](Equipo-y-roles). Sin **1 aprobación de otra persona** la PR no se puede fusionar, tampoco las del coordinador. Un *push* nuevo anula las aprobaciones anteriores.
8. Al fusionar, **no borres la rama (`D-058`)** y comprueba que la tarjeta del [tablero](Tablero-Kanban-y-Roadmap) queda en *Done* (con `Ref #N`, muévela a mano cuando acabe el trabajo).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/codigo.svg" width="28" align="absmiddle" alt=""> 3. Persistencia desacoplada

- La persistencia sigue el patrón repositorio: interfaces internas (`I…Repository`) y adaptadores en memoria (`ConcurrentHashMap`) para compilar en segundos y tener pruebas deterministas sin infraestructura.
- Donde hay JPA (Módulo 4, `D-010`) se mantiene el contrato abstracto e H2 solo en test.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/uml.svg" width="28" align="absmiddle" alt=""> 4. Modelado en Visual Paradigm 18.1

- El modelo maestro es `SESCAM.vpp`, compartido por Teamwork. Para evitar conflictos en el binario: `Team > Update` antes de empezar y `Team > Commit` al terminar cada bloque de trabajo.
- Cada integrante modela sus casos de uso: diagrama de casos de uso, clases de análisis (BCE), clases de diseño (MVC) y secuencia. Rellena la pestaña **Project Management** (fase, iteración, autor y disciplina RADIT).
- Exporta cada diagrama en `.puml` y `.png` a `docs/diagramas/<módulo>/` y súbelo con una PR. Plazo de los diagramas por módulo: **09/12** ([#98](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/98)–[#103](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/103)).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/release.svg" width="28" align="absmiddle" alt=""> 5. Calidad y entregables finales

El plan completo de calidad (ISO/IEC 25010, revisión por pares, CI y métricas) está en **[Gestión de calidad](Gestión-de-Calidad)**.

- **Cobertura mínima (`RNF-10`):** ≥ 80 % de instrucciones con `jacoco-maven-plugin` 0.8.12 en los 8 módulos con lógica (hoy todos lo cumplen, véase [Informes de pruebas](Informes-de-pruebas)).
- **Compilación oficial (`D-003`):** Java **17 LTS** y Maven **3.8+**.
- ✅ **Cierre en `main` (hecho el 12/12):** rama `release/v1.0.0`, versiones Maven a `1.0.0`, PR aprobada hacia `main` ([PR #133](https://github.com/jorgeeprado/2026-ISO2-3B2.02/pull/133)), tag y [GitHub Release `v1.0.0`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/releases/tag/v1.0.0) ([#72](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/72)). Antes deben estar el manual de usuario, la imputación de horas reales y la autoevaluación de los 7 integrantes ([#71](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/71)).
