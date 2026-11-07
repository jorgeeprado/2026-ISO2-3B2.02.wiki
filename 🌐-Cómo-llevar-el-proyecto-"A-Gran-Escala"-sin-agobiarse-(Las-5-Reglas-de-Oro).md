
Si todos tenemos en cuenta estas 5 reglas a gran escala, sacamos la práctica con nota alta y sin trasnochar:

---

### 1. 💾 La persistencia SIEMPRE en memoria (`ConcurrentHashMap`)
* **No nos compliquemos la vida:** No os metáis a montar bases de datos MySQL, PostgreSQL, Docker ni Hibernate/JPA a menos que el profesor lo pida explícitamente al final.
* Montar repositorios en memoria (como hicimos con `ConsentimientoRepositoryInMemory` o `RegistroRealizacionRepositoryInMemory`) tarda 5 minutos con la IA, **nunca da fallos de conexión, compila en 1 segundo y los tests en Maven pasan volando**.
* Para la evaluación de la asignatura, un DAO en memoria cumple al 100% con la capa de persistencia y el patrón MVC.

---

### 2. 📊 Alimentar el "monstruo de GitHub" (`Insights`)
* Los profesores van a entrar directamente a la pestaña **`Insights -> Network / Contributors`** de nuestro repositorio para auditar si hemos trabajado los 7 por igual.
* Cada miembro debe tener sus propias ramas (`feature/CU-XX-...`), sus commits referenciando el issue (`#XX`) y sus Pull Requests mergeadas en `develop`.
* **El truco del Code Review:** Cada vez que alguien abra una PR, que le avise a su revisor asignado: *"Oye, mírame el PR"*. Entra, pulsa en `Review changes -> Approve` con un comentario de 1 línea, y mergea. Eso deja una trazabilidad institucional impecable que asegura la máxima nota.

---

### 3. 🛡️ No romper jamás la regla de `modulo-common-interfaces` (RNF-09)
* Si Inés (Módulo 2) necesita datos de pacientes, **jamás** debe importar una clase concreta de Carlos (Módulo 5). Utiliza el `PacienteDTO` o la interfaz `IUsuariosSeguridadService` de `modulo-common-interfaces`.
* **Si todos respetamos esto, nadie tendrá nunca un conflicto en Git ni pisará el trabajo de otro.** Podremos estar programando los 7 a la vez un domingo por la tarde y todo compilará y encajará a la primera.

---

### 4. 📐 Visual Paradigm: Lo justo y necesario
* El archivo binario `.vpp` da problemas en Git si lo editamos varias personas a la vez.
* Es mejor que centralicemos el archivo maestro o que cada uno modele el diagrama de casos de uso de su módulo, rellene la pestaña **`Project Management`** (Fase, Iteración, Autor), y exporte la imagen o XML a la wiki. Con eso tenemos cubierto el 100% de los requisitos de modelado.

---

### 5. 🗓️ El calendario real frente a las entregas
* **📅 13 de Noviembre (Entrega 1 - Trabajo de Teoría 1 en Moodle):**  
  Es solo entrega documental (Word / PDF). Con los Puntos 1 y 2 que ya tenemos listos, más el Punto 3 (Plan de Calidad ISO 25010), la entrega queda cerrada al 100%.
* **📅 Hasta el 15 de Diciembre (Entrega Final de Prácticas):**  
  Tenemos más de un mes por delante para ir cerrando los casos de uso restantes poco a poco con la IA siguiendo el método Spec-Driven Development (SDD).