# Requisitos No Funcionales (RNF) — NexDispatch

Este documento define las métricas de calidad, restricciones técnicas y atributos de arquitectura verificables para **NexDispatch**.

| ID | Categoría | Requisito | Métrica / Criterio de Aceptación | Cómo se verifica |
| :--- | :--- | :--- | :--- | :--- |
| **RNF-01** | **Rendimiento** | Latencia de endpoints REST | El 95% de las consultas estándar (`GET`/`POST`) deben responder en **< 200 ms** bajo carga local normal. | Pruebas con `pytest` / cliente HTTP. |
| **RNF-02** | **Tiempo Real** | Latencia de telemetría WebSocket | Las actualizaciones GPS deben propagarse a los clientes suscritos en **< 500 ms**. | Script simulador de rutas en Python + consola del navegador. |
| **RNF-03** | **Seguridad** | Autenticación y contraseñas | Contraseñas cifradas con **bcrypt/Argon2**. Autenticación mediante JWT con expiración máxima de **30 min** (access token). | Revisión de código y pruebas de acceso en CI. |
| **RNF-04** | **Seguridad** | Validación y protección de secretos | Cero credenciales en el repositorio (uso estricto de `.env`). Validación de entrada con **Pydantic v2** en el 100% de los endpoints. | GitHub Secret Scanning + tests de validación. |
| **RNF-05** | **Integridad** | Consistencia de auditoría | Toda transición de estado de despacho debe ejecutarse dentro de una **transacción atómica** junto con su registro en `audit_logs`. | Pruebas de integración con rollback en `pytest`. |
| **RNF-06** | **Mantenibilidad** | Calidad y tipado de código | Tipado estricto en Frontend (**TypeScript**) y linting automático (**Ruff** en Python, **ESLint** en React) sin errores en `main`. | Workflow automatizado en **GitHub Actions** en cada PR. |
| **RNF-07** | **Portabilidad** | Despliegue reproducible | La base de datos (PostgreSQL 16 + PostGIS) debe levantarse con un solo comando (`docker compose up -d`). | Prueba limpia en entorno local. |
| **RNF-08** | **Usabilidad** | Interfaz responsiva y accesible | El dashboard operativo debe ser completamente funcional en pantallas de escritorio (`≥ 1280px`) y tablets (`≥ 768px`). | Inspección visual en navegador (DevTools). |