```mermaid
graph TD
    Client[Cliente / Postman] -->|HTTP Request| Controller[Controller Layer]
    Controller -->|DTO| Service[Service Layer]
    Service -->|Entities| Repository[Repository Layer]
    Repository -->|SQL| Database[(MySQL / H2)]
    
    subgraph Lógica de Negocio
    Service --> Chain[Chain of Responsibility]
    Service --> Notify[Notification Service]
    end
```