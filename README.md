# Hola, soy Gustavo Fernández 👋
 
**Senior .NET Engineer · Backend y Arquitectura** · Perú (100% remoto)
 
Ingeniero de software con más de 8 años construyendo backend en **.NET** para banca, logística y telecomunicaciones. Trabajo con **Clean Architecture, DDD, CQRS y microservicios**, y cuido la calidad con tests de integración, tests de arquitectura, análisis estático y seguridad (OWASP). Uso la IA en mi flujo de desarrollo, con reglas de repositorio y tests como límites.
 
> **In English:** Senior .NET backend engineer (8+ years) focused on Clean Architecture, CQRS and secure, well-tested APIs. Creator of SOFIA, an AI-powered pharmacy platform. Open to remote opportunities.
 
---
 
## 🌟 Proyecto destacado: SOFIA
 
Plataforma multi-tenant para cadenas de farmacias, con **lectura de recetas manuscritas por IA**. Validé su MVP en mi tesis y el sistema completo (compras, ventas, inventario, recetas) está en pruebas con usuarios.
 
- **Backend** ([sofia-apis](https://github.com/SoyGustavoFernandez/sofia-apis)): .NET 10, Clean Architecture + DDD, CQRS con MediatR y FluentValidation, outbox transaccional, concurrencia optimista y aislamiento por tenant con EF Core.
- **Frontend** ([sofia-web-spa](https://github.com/SoyGustavoFernandez/sofia-web-spa)): Angular 20 con componentes standalone, Signals, TypeScript estricto e i18n es/en.
- **Calidad**: tests unitarios, tests de integración con Testcontainers, tests de arquitectura con NetArchTest y CI en GitHub Actions.
- **Seguridad**: JWT con refresh tokens, autorización por permisos, rate limiting, escaneo de secretos y OWASP Dependency-Check.
- **IA**: LLM multimodal para leer recetas y un microservicio Python (FastAPI + Presidio) para anonimizar datos personales.
- **Resultados del MVP** (200 recetas, 3 sedes): tiempo por receta de 130 s a 29 s (**−77%**) y error clínico de 26% a **1,5%**.
 
📄 Documentación: [sofia-docs](https://github.com/SoyGustavoFernandez/sofia-docs)
 
## 🧾 Facturación electrónica SUNAT
 
API REST multi-tenant de facturación electrónica (SEE del Contribuyente) con portal de administración, funcionando en el ambiente **Beta** de SUNAT.
 
- **Emisión de punta a punta** ([sunat-billing-api](https://github.com/SoyGustavoFernandez/sunat-billing-api)): facturas, boletas y notas de crédito. Genera el XML UBL 2.1, lo firma, lo envía a SUNAT por SOAP, guarda el CDR y genera el PDF con QR (A4 y ticket térmico). Incluye comunicaciones de baja (RA) y resúmenes diarios (RC).
- **Fiabilidad**: idempotencia por `externalId`, máquina de estados, worker de reintentos que reenvía los mismos bytes firmados y webhooks firmados con HMAC.
- **Seguridad**: certificado y clave SOL cifrados con AES-256-GCM, API keys guardadas solo como hash, autenticación por API key o JWT y rate limiting.
- **Arquitectura y calidad**: Clean Architecture con MediatR, EF Core para escritura y Dapper para lectura, migraciones con DbUp, ~290 tests (unitarios, de integración con Testcontainers y de arquitectura), CI con GitHub Actions y despliegue UAT en Azure Container Apps.
- **Portal** ([sunat-billing-web](https://github.com/SoyGustavoFernandez/sunat-billing-web)): Angular 22 con dashboard, empresas, comprobantes con visor PDF, bajas y webhooks. Tests con Vitest y E2E con Playwright.
 
### Otros proyectos
- [API Financiero](https://github.com/SoyGustavoFernandez/ApiFinanciero): clientes, cuentas, movimientos y transferencias interbancarias en C# y SQL.
- [Sistema de Cementerio](https://github.com/SoyGustavoFernandez/Cementerio): búsqueda y gestión de nichos del Cementerio San Miguel Arcángel de Piura.
- [Agente Viajero](https://github.com/SoyGustavoFernandez/AgenteViajero): solución al problema del agente viajero (ruta más corta).
 
---
 
## 🛠️ Stack principal
- **Backend**: C#, .NET 10 / .NET Core, ASP.NET Core Web API, Entity Framework Core, MediatR, FluentValidation
- **Arquitectura**: Clean Architecture, DDD, CQRS, microservicios, SOLID, patrón Outbox, multi-tenant
- **Frontend**: Angular 20, TypeScript, RxJS
- **Datos**: SQL Server, Oracle (PL/SQL), PostgreSQL, MySQL
- **Testing y calidad**: xUnit, Moq, Testcontainers, NetArchTest, SonarQube, OWASP ZAP
- **Cloud y DevOps**: Docker, GitHub Actions, GitLab CI, Azure
- **IA**: LLM multimodales (Azure OpenAI, Gemini), Python
 
<sub>También he trabajado con AWS, GCP, Jenkins, Firebase, Locust, New Relic y Kibana.</sub>
 
---
 
## 🚀 Experiencia
**Senior Backend Developer · Referente Técnico** — Baufest · jul 2025 – actualidad
Plataformas para servicios aeroportuarios (integración con Aduanas Chile para AWB y MFTO) y logística marítima (BL, avisos de llegada, sobreestadía y sincronización de facturas con SAP y SUNAT). Lineamientos de seguridad basados en OWASP.
 
**Líder Técnico BackEnd / Senior BackEnd Developer** — Sol Technologies · may 2023 – may 2026
Core Bank de Caja Rural Los Andes: pagos con fecha valor en la cobranza de créditos y seguros opcionales en la venta de créditos. Módulos con CQRS y microservicios. *(Desde jul 2025, en paralelo con Baufest.)*
 
**Tech Lead** — Tismart · nov 2022 – abr 2023
Proyectos para Somos Belcorp: mejora, despliegue e integración continua. Reconocido como Capitán y Líder.
 
**Solutions Analyst (Líder Técnico)** — NTT Data · dic 2021 – nov 2022
Proyectos críticos para América Móvil; dirigí un equipo de 15 personas e implementé OWASP ZAP.
 
**Software Developer** — Ultra Motos · may 2021 – dic 2021
Sistema de compras, ventas e inventario con tienda virtual sincronizada: **+120% en ventas en línea**.
 
<sub>Antes (2018 – 2021): Sol Technologies (Repsol), Sencico, Instituto Metropolitano Protransporte y MTC.</sub>
 
---
 
## 📚 Formación
- **Ingeniero de Sistemas e Informática** — Universidad Tecnológica del Perú · Tercio Superior
- **Desarrollador de Sistemas de Información** — IDAT
- **Analista de Sistemas** — ETSUNP
 
## 📫 Contacto
[LinkedIn](https://www.linkedin.com/in/soygustavofernandez/) · soygustavofernandez@gmail.com
 
