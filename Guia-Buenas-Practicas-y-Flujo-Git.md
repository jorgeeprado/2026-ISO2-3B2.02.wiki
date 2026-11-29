# 📘 Guía de Buenas Prácticas de Ingeniería y Flujo Git (SDD)

Directrices prácticas consensuadas por el equipo **3B2.02** para mantener la calidad arquitectónica, la trazabilidad en GitHub y el ritmo de trabajo hacia la entrega final del **15 de diciembre de 2026**.

---

## 1. Persistencia Desacoplada (Repositorios en Memoria y Adaptadores JPA)
- La capa de persistencia sigue el patrón DAO/Repositorio mediante interfaces internas (`I...Repository`) y adaptadores en memoria (`ConcurrentHashMap` / `HashMap`) que permiten compilar en segundos y ejecutar pruebas unitarias deterministas y aisladas sin dependencias de infraestructura externa.
- En los módulos que exponen persistencia JPA (como `modulo-notificaciones-calidad`, Decisión `D-010`), se mantiene el contrato abstracto `INotificacionRepository` y H2 en ámbito de test, preservando el desacoplamiento del dominio.

---

## 2. Trazabilidad Estricta en GitHub (Git Flow + Peer Review)
- Toda funcionalidad nace de un **Issue** asignado, etiquetado (módulo, prioridad, tipo y fase PUD) y vinculado a su **Milestone SemVer**.
- El flujo obligatorio es:
  1. Partir siempre de `develop` actualizada (`git pull origin develop`).
  2. Crear rama `feature/CUXX-descripcion-corta`.
  3. Referenciar el Issue en los mensajes de commit (`#ID`).
  4. Abrir **Pull Request hacia `develop`** verificando `mvn test` en verde.
  5. Solicitar **Code Review** de un compañero distinto al autor antes del merge.

---

## 3. Regla de Oro Arquitectónica: `modulo-common-interfaces` (`RNF-09`)
- Ningún módulo de negocio dentro de `backend/` ni la capa `frontend` pueden importar clases concretas de otro módulo de negocio.
- Toda comunicación intermodular se realiza exclusivamente a través de interfaces, DTOs, Enums y Puertos definidos en `modulo-common-interfaces`.
- Esto permite desarrollar en paralelo y validar cada módulo de forma aislada con **Mockito** (`RNF-10`).

---

## 4. Modelado en Visual Paradigm 18.0
- Para evitar conflictos binarios en el archivo `.vpp`, se centraliza la integración del modelo maestro en coordinación con el responsable SCMP (`#70`).
- Cada integrante debe mantener actualizados los diagramas de casos de uso, secuencia y clases de su módulo, cumplimentando obligatoriamente los campos de la pestaña **Project Management** (Fase, Iteración, Autor, Disciplina RADIT) y exportando los diagramas para documentarlos en la Wiki.

---

## 5. Control de Calidad y Entregables Finales (15/12/2026)
- **Cobertura mínima (RNF-10):** Todos los submódulos de negocio deben superar el **80% de cobertura** verificado con `jacoco-maven-plugin` (`0.8.12`).
- **Compilación oficial (D-003):** Java **17 LTS** y Apache Maven **3.8+**.
- **Cierre en `main`:** La entrega final requiere integrar `develop` mediante rama `release/v1.0.0` y Pull Request aprobada hacia `main`, dejando actualizados el Manual de Usuario, la imputación de horas reales y la autoevaluación individual de los 7 miembros.

---

[⬅️ Volver al Índice Principal (Home)](Home)
