# Requisitos Funcionales — NexDispatch

Este documento es un índice ligero de los módulos funcionales del sistema. El detalle completo, los criterios de aceptación (Gherkin) y el estado de implementación residen en **GitHub Issues** como única fuente de verdad.

| ID | Módulo | Requisito Funcional | Prioridad | Issue |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Auth & RBAC | Autenticación JWT y control de acceso por roles | Alta | `#1` |
| **RF-02** | Despachos | Gestión CRUD de órdenes de despacho y paradas | Alta | `#2` |
| **RF-03** | Telemetría | Recepción y retransmisión de ubicación en tiempo real (WebSockets) | Alta | `#3` |
| **RF-04** | Geoespacial | Detección automática de geocercas y desvíos con PostGIS | Alta | `#4` |
| **RF-05** | Auditoría | Registro inmutable de eventos y trazabilidad de estados | Media | `#5` |
| **RF-06** | Dashboard | Mapa operativo en vivo y panel de alertas (React + Leaflet) | Alta | `#6` |
| **RF-07** | Reportes | Exportación de manifiestos de despacho en CSV/PDF | Baja | `#7` |
| **RF-08** | Copiloto IA | Consulta operativa en lenguaje natural (solo lectura) | Media | `#8` |