# Flujograma - Proceso de Servicio al Cliente
## Calaveritas de Chocolate - Día de Muertos
```mermaid
flowchart TD
    Start([🎯 INICIO:<br/>Cliente contacta<br/>servicio al cliente])
    
    Input1[📥 ENTRADA:<br/>Solicitud/Consulta/Queja<br/>del Cliente]
    
    Resp1[👤 RESPONSABLE:<br/>Agente Call Center]
    
    A1[Recibir y registrar<br/>solicitud del cliente<br/>en sistema]
    
    A2{¿Tipo de<br/>solicitud?}
    
    B1[Consulta de<br/>producto]
    B2[Pedido de<br/>calaveritas]
    B3[Queja o<br/>reclamo]
    B4[Seguimiento<br/>de pedido]
    
    C1[Proporcionar información:<br/>- Ingredientes<br/>- Precios<br/>- Presentaciones<br/>- Disponibilidad]
    
    C2[Registrar pedido:<br/>- Cantidad<br/>- Diseño de calaveritas<br/>- Dirección entrega<br/>- Forma de pago]
    
    Resp2[👤 RESPONSABLE:<br/>Supervisor de Servicio]
    
    C3[Evaluar queja:<br/>- Escuchar al cliente<br/>- Identificar problema<br/>- Documentar caso]
    
    C4[Consultar sistema:<br/>- Número de pedido<br/>- Estado actual<br/>- Fecha estimada entrega]
    
    D1{¿Cliente<br/>satisfecho con<br/>información?}
    
    D2[Enviar pedido a:<br/>- Producción<br/>- Almacén<br/>Generar ticket]
    
    D3{¿Queja<br/>procede?}
    
    D4[Informar estado<br/>y tiempo de entrega<br/>al cliente]
    
    E1[Agradecer y<br/>despedir al cliente]
    
    E2[Coordinar con:<br/>- Producción<br/>- Logística<br/>para resolver]
    
    E3[Ofrecer:<br/>- Reembolso<br/>- Descuento<br/>- Producto nuevo]
    
    E4[Rechazar queja<br/>con explicación<br/>detallada]
    
    F1[Confirmar pedido<br/>por email/WhatsApp]
    
    F2[Realizar seguimiento<br/>post-resolución]
    
    G1[Registrar interacción<br/>en base de datos]
    
    Output1[📤 SALIDA:<br/>- Pedido registrado<br/>- Queja resuelta<br/>- Cliente informado]
    
    H1[Generar reporte<br/>de atención]
    
    End([🏁 FIN:<br/>Proceso completado])
    
    Start --> Input1
    Input1 --> Resp1
    Resp1 --> A1
    A1 --> A2
    
    A2 -->|Consulta| B1
    A2 -->|Pedido| B2
    A2 -->|Queja| B3
    A2 -->|Seguimiento| B4
    
    B1 --> C1
    C1 --> D1
    D1 -->|Sí| E1
    D1 -->|No| A1
    
    B2 --> C2
    C2 --> D2
    D2 --> F1
    F1 --> G1
    
    B3 --> Resp2
    Resp2 --> C3
    C3 --> D3
    D3 -->|Sí| E3
    D3 -->|No| E4
    E3 --> E2
    E4 --> F2
    E2 --> F2
    F2 --> G1
    
    B4 --> C4
    C4 --> D4
    D4 --> E1
    
    E1 --> G1
    G1 --> Output1
    Output1 --> H1
    H1 --> End
    
    classDef inicio fill:#10b981,stroke:#059669,stroke-width:3px,color:#fff
    classDef proceso fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff
    classDef decision fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#000
    classDef responsable fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    classDef entrada fill:#ec4899,stroke:#db2777,stroke-width:2px,color:#fff
    classDef salida fill:#14b8a6,stroke:#0d9488,stroke-width:2px,color:#fff
    
    class Start,End inicio
    class A1,B1,B2,B3,B4,C1,C2,C3,C4,D2,D4,E1,E2,E3,E4,F1,F2,G1,H1 proceso
    class A2,D1,D3 decision
    class Resp1,Resp2 responsable
    class Input1 entrada
    class Output1 salida
