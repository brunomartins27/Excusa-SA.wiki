```mermaid
erDiagram
    EMPLEADO ||--o{ EXCUSA : registra
    EMPLEADO ||--o{ PRONTUARIO : recibe
    EXCUSA {
        bigint id PK
        varchar descripcion
        varchar estado
        date fecha_registro
        varchar tipo
        varchar encargado_aprobador
        bigint empleado_id FK
    }
    EMPLEADO {
        bigint id PK
        varchar email
        varchar legajo
        varchar nombre
    }
    ENCARGADO {
        bigint id PK
        varchar modo
        varchar nombre_cargo
        int orden_prioridad
    }
    PRONTUARIO {
        bigint id PK
        datetime fecha_creacion
        varchar motivo
        bigint empleado_id FK
    }
```