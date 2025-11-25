# 📘 Documentación del Sistema "Excusas S.A."

## 1. Justificación de Patrones de Diseño

Para resolver la problemática planteada, se han aplicado los siguientes patrones y principios:

### A. Chain of Responsibility (Cadena de Responsabilidad)
* **Dónde se usa:** En la evaluación de las excusas (`ExcusaService` -> `Encargado`).
* **Por qué:** El requerimiento principal es que una excusa pase por una jerarquía de encargados hasta que uno pueda atenderla. Además, se pide que esta cadena sea dinámica (agregar encargados desde la API).
* **Implementación:** Se recuperan los encargados de la base de datos ordenados por prioridad y se iteran en el servicio. Si un encargado tiene la competencia (`puedeManejar`), evalúa la excusa y corta la cadena.

### B. Strategy (Estrategia) - Variación
* **Dónde se usa:** En el comportamiento de los encargados (`ModoTrabajo`).
* **Por qué:** Un mismo encargado puede comportarse de manera diferente (Vago, Productivo, Normal) sin cambiar su identidad, solo cambiando su "estrategia" de evaluación.

### C. Repository Pattern (Repositorio)
* **Dónde se usa:** Capa de persistencia (`ExcusaRepository`, etc.).
* **Por qué:** Para desacoplar la lógica de negocio del acceso a datos (MySQL/H2), permitiendo cambiar la base de datos sin tocar el código Java.

### D. Principios SOLID & Tell Don't Ask
* **Tell Don't Ask:** En lugar de pedirle los datos al encargado para decidir afuera, le decimos `encargado.evaluar()`, delegando la responsabilidad a la entidad.
* **Single Responsibility:** Separación estricta entre Controllers (HTTP), Services (Negocio) y Repositories (Datos).

---

## 2. Diagrama de Clases (UML)

```mermaid
classDiagram
    class Empleado {
        -Long id
        -String legajo
        -String nombre
        -String email
    }
    class Excusa {
        -Long id
        -LocalDate fecha
        -String descripcion
        -TipoExcusa tipo
        -EstadoExcusa estado
        -String encargadoAprobador
    }
    class Encargado {
        -Long id
        -String nombreCargo
        -List~TipoExcusa~ tiposManejables
        -ModoTrabajo modo
        -Integer ordenPrioridad
        +puedeManejar(tipo)
        +evaluar()
    }
    class Prontuario {
        -Long id
        -LocalDateTime fecha
        -String motivo
    }

    Empleado "1" --> "*" Excusa : solicita
    Empleado "1" --> "*" Prontuario : tiene
    Excusa ..> Encargado : es evaluada por