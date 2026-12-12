# <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/testing.svg" width="34" align="absmiddle" alt=""> Parte Testing — Entrega 2 (Teoría 2 y Prácticas)

> **Asignatura:** Ingeniería del Software II (curso 2026/27) — UCLM · **Grupo:** `3B2.02`
> **Fecha límite:** **martes 15 de diciembre de 2026** · **Estado a:** 12/12/2026 · **Seguimiento:** issues [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76), [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77), [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) y [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79), **todas cerradas el 12/12** (solo queda subir el PDF a Moodle) · **Ver también:** [Entregables clave: Excel, VPP y PDFs](Entregables-Clave-Excel-VPP-PDFs)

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
    C1 --> Z["Memoria única PDF<br/>Moodle · 15/12"]
    C2 --> Z
    C3 --> Z
```

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/enlace.svg" width="28" align="absmiddle" alt=""> 3. Repositorios, PDF y estado

Cada repositorio es **público**, porque con cuenta gratuita la wiki [solo existe en repositorios públicos](https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis). Se comparte con los 7 integrantes y con la profesora de prácticas (`@CarmenOrmeno`); en el P2 su propietario Pablo ya ha enviado la invitación (pendiente de que la acepte en GitHub, [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77)). Cada fila enlaza el repositorio y su wiki, que es donde va el informe de pruebas del Paso 3. Los tres PDF ya están en `docs/` de la rama `main` y de `develop` de su repositorio.

**Enunciado:** como pide la norma 3, cada repositorio lo tiene en `docs/enunciado/`: [P1](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/develop/docs/enunciado/T2_ESP_2026-27v1.1.pdf), [P2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/develop/docs/enunciado/T2_ESP_2026-27v1.1.pdf) y [P3](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/develop/docs/enunciado/T2_ESP_2026-27v1.1.pdf).

| **Problema** | **Repositorio (Maven, `develop` + `hotfix` + `main`)** | **Wiki** | **Documento teórico (PDF)** | **Estado a 12/12** |
| :--- | :--- | :--- | :--- | :--- |
| **Problema 1** · Coste de un aparcamiento | [`ISO2-2026-Grupo3B2.02-Testing-P1`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1) *(Pareja 1)* | [Wiki del P1](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/wiki) | [`ISO2-2026-Grupo3B2.02-Testing-P1.pdf`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P1.pdf) *(Pareja 2)* | ✅ Paso 1 terminado (05/12, entregado el 06/12, [Acta nº 9](Acta-nº9)) · ✅ Paso 2 terminado (10/12, [Acta nº 15](Acta-nº15)) · ✅ Paso 3 terminado (11/12, [Acta nº 16](Acta-nº16)): [Informe de pruebas](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/wiki/Informe-de-pruebas), 538 tests, 100 % de instrucciones y de ramas |
| **Problema 2** · Tipología de beca | [`ISO2-2026-Grupo3B2.02-Testing-P2`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2) *(Pareja 2)* | [Wiki del P2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/wiki) | [`ISO2-2026-Grupo3B2.02-Testing-P2.pdf`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P2.pdf) *(Equipo 3)* | ✅ Paso 1 terminado (07/12, [Acta nº 10](Acta-nº10)) · ✅ Paso 2 terminado (08/12, [Acta nº 13](Acta-nº13)) · ✅ Paso 3 terminado (08/12, [Acta nº 14](Acta-nº14)): [Informe de pruebas](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/wiki/Informe-de-pruebas), 490 tests, 97,9 % de instrucciones y 100 % de ramas |
| **Problema 3** · Riego de invernaderos | [`ISO2-2026-Grupo3B2.02-Testing-P3`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3) *(Equipo 3)* | [Wiki del P3](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/wiki) | [`ISO2-2026-Grupo3B2.02-Testing-P3.pdf`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P3.pdf) *(Pareja 1)* | ✅ Paso 1 terminado (06/12, [Acta nº 11](Acta-nº11)) · ✅ Paso 2 terminado (07/12, [Acta nº 12](Acta-nº12)) · ✅ Paso 3 terminado (11/12, [Acta nº 17](Acta-nº17)): [Informe de pruebas](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/wiki/Informe-de-pruebas), 403 tests, 100 % de instrucciones y de ramas |

Los tres pasos están terminados y los tests ya están en `develop` de los tres repositorios ([PR #3 del P1](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/pull/3), [PR #5 del P2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/5) y [PR #5 del P3](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/pull/5), 11/12). El P1 ya está en `main` ([PR #4](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/pull/4)) y su [issue #2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) está cerrada.

El 11/12 se completaron los PDF del P2 y del P3 (portada con usuarios de GitHub y uso de IA en detalle) y se añadió el enunciado al P2; además, en [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78) el Equipo 3 confirmó que empleó `Claude (modelos Opus y Sonnet según la tarea)` en los tres pasos y en [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77) Pablo aclaró que utilizó `Claude` en P2/P1 y revisó los CSV y 352 casos del P3 mientras Pedro ejecutó los 403 tests Maven:

- **P2:** [PR #7](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/7), que incluye la [#6](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/6) con el uso de IA en el README.
- **P3:** [PR #7](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/pull/7).

Ese mismo día se llevaron a `main` el P2 ([PR #8](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/8)) y el P3 ([PR #6](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/pull/6)). Así, los tres repositorios tienen en `main` el código, los tests, el enunciado y el PDF, sin `target/`.

Cada paso tiene su acta, con las fechas de trabajo y de entrega sacadas de los commits, las PR y las issues: [Actas nº 9 a nº 17](Actas-de-reuniones).

**Memoria única y ZIP.** La profesora pidió el 08/12 un único documento con los tres problemas, el reparto con los usuarios de GitHub y el uso de IA explicado en detalle. Es [`ISO2-2026-Grupo3B2.02-Testing.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.pdf), de 52 páginas, y tiene:

- portada con los 7 componentes y su usuario de GitHub;
- reparto y reuniones;
- repositorios y enunciado;
- resumen de los casos;
- resultados del Paso 3 y fallos encontrados;
- uso de la IA de los nueve pasos;
- las tres resoluciones como anexos.

Es [`ISO2-2026-Grupo3B2.02-Testing.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.pdf), de 52 páginas, y por indicación docente del 11/12 se sube este **único fichero PDF** en Moodle (*Subir Trabajo Teoría 2*) el 15/12. En la misma carpeta [`docs/entregas/entrega-2/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas/entrega-2) quedan referenciados todos los archivos de la Entrega 2 (también resumidos en [Entregables clave](Entregables-Clave-Excel-VPP-PDFs)):

- [`ISO2-2026-Grupo3B2.02-Testing.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.pdf) — **Memoria única PDF (`52` págs.)**, subida oficial a Moodle.
- [`ISO2-2026-Grupo3B2.02-Testing.zip`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.zip) — Paquete ZIP completo de respaldo (memoria, los 3 PDF individuales, CSV/PICT/scripts y `LEEME.txt`).
- [`ISO2-2026-Grupo3B2.02-Testing-P1.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing-P1.pdf) — Copia del PDF del Problema 1 (Aparcamiento, Pareja 2).
- [`ISO2-2026-Grupo3B2.02-Testing-P2.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing-P2.pdf) — Copia actualizada del PDF del Problema 2 (Tipología de beca, Equipo 3, actualizado el 11/12 tras `#77` y `#78`).
- [`ISO2-2026-Grupo3B2.02-Testing-P3.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing-P3.pdf) — Copia del PDF del Problema 3 (Riego de invernaderos, Pareja 1, actualizado el 11/12).

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/calendario.svg" width="28" align="absmiddle" alt=""> 4. Calendario e instrucciones por equipo

Las instrucciones completas de cada equipo están en su issue: Pareja 1 en [#76](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/76), Pareja 2 en [#77](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/77) y Equipo 3 en [#78](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/78); la entrega del coordinador, en [#79](https://github.com/jorgeeprado/2026-ISO2-3B2.02/issues/79). Cada una incluye la checklist de los tres pasos, las decisiones que hay que documentar en cada problema y la plantilla del `pom.xml`.

| Fecha | Paso | Qué tiene que estar hecho |
| :---: | :--- | :--- |
| **Lun 07/12** | Paso 1 | Los 3 repositorios creados, públicos y compartidos, con el programa en `develop`, un README con las decisiones y la wiki creada |
| **Jue 10/12** | Paso 2 | Los 3 PDF con los 10 apartados de ET.02.01, en `docs/` de cada repositorio y enlazados en su wiki |
| **Lun 14/12** | Paso 3 | Tests de los apartados 5 a 8 en la rama `hotfix`, `mvn clean verify site` en verde con JaCoCo ≥ 80 % y la página «Informe de pruebas» en cada wiki |
| **Mar 15/12** | Entrega | El coordinador sube una sola vez a Moodle el **PDF de la memoria única** (*Subir Trabajo Teoría 2*, 52 págs.) y envía el correo final a prácticas |

Las fechas intermedias son del grupo, no del enunciado. El Paso 1 se movió del 05/12 al 07/12 porque el 05/12 aún no había ningún repositorio creado.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/requisitos.svg" width="28" align="absmiddle" alt=""> 5. Requisitos obligatorios del enunciado

1. **Nombres:** proyecto Maven y repositorio `ISO2-2026-Grupo3B2.02-Testing-PM`, y PDF `ISO2-2026-Grupo3B2.02-Testing-PM.pdf`, con M = 1, 2 o 3 (acordado en el [Acta nº 7](Acta-nº7)).
2. **Ramas:** el código va en `develop`. Los tests JUnit de los apartados 5 a 8 de ET.02.01 van en la rama **`hotfix`**, que es obligatoria. Ahí se versiona también `target/` con los informes, como en el [repositorio de ejemplo](https://github.com/jaredgs93/maven-testing-demo) del enunciado.
3. **Diseño de casos (Paso 2):** los 10 apartados de ET.02.01, del pseudocódigo a MC/DC, indicando para cada valor de prueba la técnica usada: clases de equivalencia, valores límite o conjetura de errores.
4. **Cobertura e informes (Paso 3):** plugins **Maven Surefire** y **JaCoCo** con cobertura **≥ 80 %**, incluidos los métodos críticos de la lógica de negocio. Los resultados se publican en la **wiki de cada repositorio**.
5. **Campus Virtual (Moodle):** por indicación docente del 11/12 para *Subir Trabajo Teoría 2*, el coordinador sube una sola vez el **único PDF de la memoria unificada** ([`ISO2-2026-Grupo3B2.02-Testing.pdf`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/blob/develop/docs/entregas/entrega-2/ISO2-2026-Grupo3B2.02-Testing.pdf), 52 págs., que integra descripción en texto de código/decisiones/casos + anexos P1/P2/P3). Cada PDF individual se enlaza desde la wiki de su repositorio y la copia completa en ZIP permanece archivada en [`docs/entregas/entrega-2/`](https://github.com/jorgeeprado/2026-ISO2-3B2.02/tree/develop/docs/entregas/entrega-2).
6. **Trazabilidad:** en cada paso y en cada wiki consta qué pareja o equipo lo ha hecho.

> [!CAUTION]
> Si no se sube el PDF al Campus Virtual, el ejercicio cuenta como «no presentado» para todo el grupo. Si no se crean las wikis o no se enlazan desde el repositorio principal, la nota de esta parte de la práctica es un 0.

## <img src="https://raw.githubusercontent.com/wiki/jorgeeprado/2026-ISO2-3B2.02/images/iconos/guia.svg" width="28" align="absmiddle" alt=""> 6. Plantilla del `pom.xml` para el Paso 3

Probada el 05/12/2026 con `mvn clean verify site` en un proyecto de ejemplo. Con todos los casos, los tests pasan y se generan los informes de Surefire y JaCoCo. Si la cobertura baja del 80 %, el build falla con *Coverage checks have not been met*.

<details>
<summary><b>Plantilla del <code>pom.xml</code> para el Paso 3</b>. Probada con <code>mvn clean verify site</code> en Java 17 a 25: el build falla si la cobertura baja del 80 %.</summary>

```xml
<!-- En <dependencies> (ya debería estar desde el Paso 1) -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>

<!-- En <build><plugins> -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
</plugin>
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.16</version>
    <executions>
        <execution>
            <id>preparar-agente</id>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
            <id>informe</id>
            <phase>verify</phase>
            <goals><goal>report</goal></goals>
        </execution>
        <execution>
            <id>comprobar-80</id>
            <goals><goal>check</goal></goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>INSTRUCTION</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                            <limit>
                                <counter>BRANCH</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-site-plugin</artifactId>
    <version>3.12.1</version>
</plugin>

<!-- Después de </build> -->
<reporting>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-project-info-reports-plugin</artifactId>
            <version>3.5.0</version>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-report-plugin</artifactId>
            <version>3.2.5</version>
        </plugin>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.16</version>
            <reportSets>
                <reportSet>
                    <reports><report>report</report></reports>
                </reportSet>
            </reportSets>
        </plugin>
    </plugins>
</reporting>
```

Informes que se generan: `target/site/surefire-report.html` (Surefire) y `target/site/jacoco/index.html` (JaCoCo).
</details>
