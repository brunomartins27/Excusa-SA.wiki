El patron de Github está asi: # 🏗️ Justificación de Patrones de Diseño

En el desarrollo del sistema "Excusas S.A." se han aplicado diversos patrones de diseño y principios de ingeniería de software para garantizar un código limpio, escalable y testeable.

## 1. Chain of Responsibility (Cadena de Responsabilidad)
* **Dónde se aplica:** En la clase `ExcusaService` al procesar la lista de `Encargados`.
* **Justificación:** La consigna requieria que una excusa fuera evaluada por una jerarquía dinámica de encargados.
* **Implementación:** En lugar de encadenar objetos manualmente (`nextHandler`), utilizamos una lista ordenada por prioridad (`ordenPrioridad`) recuperada de la base de datos. El servicio recorre esta lista hasta encontrar un encargado que pueda manejar el motivo (`puedeManejar()`), delegando la responsabilidad de aprobación y deteniendo el flujo.

## 2. Repository Pattern (Patrón Repositorio)
* **Dónde se aplica:** Interfaces en el paquete `repository` (`ExcusaRepository`, `EmpleadoRepository`, etc.).
* **Justificación:** Necesitamos desacoplar la lógica de negocio del acceso a datos.
* **Implementación:** Mediante **Spring Data JPA**, definimos interfaces que abstraen las consultas SQL (H2/MySQL), permitiendo realizar operaciones CRUD y consultas complejas sin ensuciar el servicio con código SQL.

## 3. Data Transfer Object (DTO)
* **Dónde se aplica:** Paquete `dto` (`ExcusaRequestDTO`, `EmpleadoDTO`).
* **Justificación:** Para no exponer las Entidades del modelo de dominio directamente a la API (Cliente).
* **Implementación:** Se utilizan objetos planos (POJOs) para recibir los datos del JSON, validarlos con anotaciones como `@NotNull`, y luego transferir esa información a las entidades reales dentro del sistema. Esto protege la estructura interna de la base de datos.

## 4. Strategy (Estrategia) - Simplificado
* **Dónde se aplica:** En la lógica de evaluación de los Encargados (`ModoTrabajo`).
* **Justificación:** El comportamiento de aprobación cambia según el "modo" del encargado (VAGO, PRODUCTIVO, NORMAL).
* **Implementación:** Aunque no se usaron clases separadas por simplicidad, el uso de Enums con lógica encapsulada en la entidad `Encargado` permite cambiar la estrategia de evaluación en tiempo de ejecución sin modificar el código cliente.

## 5. Dependency Injection (Inyección de Dependencias)
* **Dónde se aplica:** En todo el sistema (`@Autowired`).
* **Justificación:** Fundamental para el **TDD**.
* **Implementación:** `ExcusaController` no instancia `ExcusaService`, sino que lo recibe. Esto nos permitió, en los tests, inyectar "Mocks" (simulaciones) de los repositorios y servicios para probar componentes de forma aislada.

## 6. Principios SOLID Aplicados
* **S (Single Responsibility):** Cada clase tiene una única responsabilidad (Controller solo recibe HTTP, Service solo lógica, Repository solo datos).
* **O (Open/Closed):** El sistema permite agregar nuevos tipos de encargados o motivos (Enums/Base de Datos) sin reescribir la lógica del motor de procesamiento.
* **I (Interface Segregation):** Uso de interfaces pequeñas y específicas (como `NotificationService`).
* **D (Dependency Inversion):** El servicio depende de la abstracción `NotificationService`, no de una implementación concreta de envío de emails.

Puede completar para seguir el mismo patrón y poner los nuevos?