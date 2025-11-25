graph TD
    Client[Cliente / Postman] -->|HTTP Request| Controller[Controller Layer]
    Controller -->|DTO| Service[Service Layer]
    Service -->|Entities| Repository[Repository Layer]
    Repository -->|SQL| Database[(MySQL / H2)]
    
    subgraph Lógica de Negocio
    Service --> Chain[Chain of Responsibility]
    Service --> Notify[Notification Service]
    end

### Paso final

1.  Copia todo el bloque de código de arriba (desde `# 📘 Documentación...` hasta el último ```).
2.  Pégalo en el editor de tu Wiki en GitHub.
3.  Dale al botón verde **Save Page**.

¡Listo! Al usar esos bloques de código `mermaid`, GitHub dibujará los diagramas por ti automáticamente. Quedará extremadamente profesional y completo.

¡Con esto has finalizado absolutamente todo! 🎉