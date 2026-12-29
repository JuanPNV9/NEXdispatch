# Casos de Uso — NexDispatch

Este documento resume la interacción entre los actores del sistema y las funcionalidades principales de **NexDispatch**. Cada caso de uso se vincula directamente con su Requisito Funcional en **GitHub Issues**.

```mermaid
flowchart LR
    classDef actor fill:#08427b,stroke:#052e56,color:#ffffff,rx:8,ry:8
    classDef uc fill:#438dd5,stroke:#2e6295,color:#ffffff,rx:20,ry:20

    %% Actores
    admin["<b>Administrador</b><br/>[Actor]"]:::actor
    op["<b>Operador Logístico</b><br/>[Actor]"]:::actor
    driver["<b>Conductor / Simulador IoT</b><br/>[Actor]"]:::actor

    %% Límite del sistema
    subgraph NexDispatch ["Sistema NexDispatch"]
        direction TB
        uc1(["UC-01: Autenticarse y gestionar sesión (RF-01)"]):::uc
        uc2(["UC-02: Crear y gestionar despacho (RF-02)"]):::uc
        uc3(["UC-03: Transmitir telemetría GPS (RF-03)"]):::uc
        uc4(["UC-04: Detectar geocercas y desvíos (RF-04)"]):::uc
        uc5(["UC-05: Auditar historial de eventos (RF-05)"]):::uc
        uc6(["UC-06: Monitorear mapa en vivo (RF-06)"]):::uc
        uc7(["UC-07: Exportar manifiesto CSV/PDF (RF-07)"]):::uc
        uc8(["UC-08: Consultar copiloto IA (RF-08)"]):::uc
    end

    %% Relaciones
    admin --> uc1
    admin --> uc5
    admin --> uc8

    op --> uc1
    op --> uc2
    op --> uc6
    op --> uc7
    op --> uc8

    driver --> uc1
    driver --> uc3

    uc3 -.->|include| uc4
    uc2 -.->|include| uc5
    uc4 -.->|extend| uc6

    style NexDispatch fill:none,stroke:#4b5563,stroke-dasharray: 5 5,color:#9ca3af