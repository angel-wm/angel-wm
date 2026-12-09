# Angel W. Miller

**Ingeniería de Datos · Analytics Engineering · Business Intelligence**  
Ciudad de Panamá, Panamá · [Read in English](README.md)

[![Proyectos del portafolio](https://img.shields.io/badge/Portafolio-Proyectos-0366D6?logo=github)](#ingeniería-de-datos-y-analytics-engineering)

Cuento con formación en Ingeniería en Sistemas y Computación y me enfoco en desarrollar soluciones de datos confiables, desde la adquisición e ingesta de fuentes hasta la validación, el modelado en almacenes de datos, la automatización y los reportes analíticos.

Mi portafolio combina pipelines de datos de extremo a extremo, analítica en la nube, business intelligence y herramientas de ingeniería reutilizables. Priorizo la reproducibilidad, las reglas explícitas de calidad de datos, las decisiones documentadas y la evidencia de implementación.

## Ingeniería de Datos y Analytics Engineering

### [EnterpriseFlow — Integración ERP y plataforma de datos empresariales](https://github.com/angel-wm/EnterpriseFlow-ERP-Integration-Business-Data-Platform)

Plataforma de datos que conecta las operaciones de una distribuidora ficticia en Odoo con un almacén en PostgreSQL, modelos de dbt y Power BI.

- Concilié **24 meses de datos sintéticos** con 2.700 pedidos de compra y 2.361 pedidos de venta en seis almacenes.
- Entregué un informe de cinco páginas en Power BI y documenté la reproducción desde un clon limpio y las pruebas de recuperación de la extracción.

**Tecnologías:** Odoo · Python · PostgreSQL · dbt Core · Docker · Power BI

### [Urban Mobility Analytics Pipeline](https://github.com/angel-wm/urban-mobility-analytics)

Pipeline integral de datos de taxis de Nueva York, desde la ingesta de archivos Parquet hasta el modelado en PostgreSQL y los reportes en Power BI.

- Procesé **3.475.226 registros de origen de enero de 2025** mediante ingesta reproducible e idempotente y reglas explícitas de calidad.
- Construí capas SQL de staging, marts analíticos, un esquema estrella a nivel de viaje y optimizaciones de consultas medidas.
- Incorporé 33 pruebas unitarias, 9 pruebas de integración con PostgreSQL, CI con GitHub Actions y un reporte de tres páginas en Power BI.

**Tecnologías:** Python · PostgreSQL · SQL · Docker · pytest · GitHub Actions · Power BI

### [GridPulse — Demanda Eléctrica y Precisión de Pronósticos](https://github.com/angel-wm/gridpulse-energy-analytics)

Proyecto de analytics engineering en la nube con datos eléctricos EIA-930 de la autoridad de balance ERCO en Texas (2023–2025).

- Preparé y validé **26.304 registros horarios** para BigQuery Sandbox, con staging, modelos de hechos horarios y pruebas de calidad en dbt.
- Documenté una carga histórica reproducible, mediciones de rendimiento de consultas y procedimientos de recuperación.
- Entregué dos diseños en Power BI para analizar la demanda y la precisión de los pronósticos del día siguiente, además de un **informe de tres páginas en Looker Studio** con la misma exportación verificada. GitHub Actions ejecuta comprobaciones sin conexión a la nube.

**Tecnologías:** Python · SQL · Google BigQuery · dbt Core · GitHub Actions · Power BI · Looker Studio

### [Security Log Lake & Traffic Insights on AWS](https://github.com/angel-wm/security-log-lake-aws)

Pipeline serverless colaborativo desarrollado entre dos ingenieros para procesar **450.000 eventos sintéticos de firewall, VPN y VPC Flow**.

- Implementamos normalización con Lambda activada desde S3, validación de esquemas por fuente y enriquecimiento de metadatos.
- Utilizamos Athena para nueve consultas de analítica de seguridad y Power BI para tres páginas de reportes.

**Tecnologías:** Python · AWS S3 · Lambda · Athena · IAM · CloudWatch · SQL · Power BI

### [PricePulse — Inteligencia de Precios Minoristas](https://github.com/angel-wm/pricepulse-retail-intelligence)

Pipeline de adquisición y análisis histórico de precios a partir de archivos oficiales de supermercados croatas.

- Implementé adquisición acotada con Scrapy, procesamiento específico por fuente, ingesta histórica en PostgreSQL y controles de calidad y recuperación.
- Publiqué un portafolio en Tableau con **165.322 precios listados** de tres tiendas en dos fechas y 13.700 códigos de barras compartidos consultables en la fecha más reciente.
- Cerré la fase de fiabilidad tras confirmar que la tarea de Windows se ejecutó automáticamente al encender el equipo después de la hora prevista. [Registro de validación](https://github.com/angel-wm/pricepulse-retail-intelligence/blob/main/docs/es/VALIDATION.md#cierre-de-la-fase-3)

**Tecnologías:** Python · Scrapy · PostgreSQL · SQL · GitHub Actions · Tableau

## Business Intelligence y Automatización

### [ProcureFlow — Gestión de Compras e Inventario](https://github.com/angel-wm/ProcureFlow)

Sistema en Excel 365 para inventario, reabastecimiento, desempeño de proveedores, control de calidad y reportes gerenciales.

- Construí ingesta con Power Query, reglas de negocio auditables, un **modelo de reabastecimiento de 1.800 filas Producto × Sitio** y actualización orquestada con VBA.
- Documenté la aceptación de 32/32 criterios y 35 controles de calidad aprobados.

**Tecnologías:** Excel · Power Query · VBA · Fórmulas avanzadas · Tablas dinámicas

### [AdventureWorks — Excel Business Intelligence](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence)

Portafolio interactivo en Excel basado en datos OLTP de Microsoft AdventureWorks, con análisis de ventas, RFM descriptivo de clientes y escenarios de precios a volumen fijo. Incluye definiciones de KPI, modelado dimensional y validación reproducible. El libro fue aceptado y publicado. [Entrega del libro](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence/blob/main/docs/es/HANDOFF.md)

**Tecnologías:** Excel · Power Query · Power Pivot / Modelo de datos · DAX · Python

### [UK Online Retail Sales Analysis](https://github.com/angel-wm/online-retail-sales-analysis)

Reporte de dos páginas en Power BI y modelo semántico para ventas, desempeño de productos, cobertura de clientes y reversiones registradas de transacciones. Incluye medidas DAX documentadas, un PBIP editable, un PBIX descargable y verificaciones financieras reproducibles. [Aceptación en Power BI Desktop](https://github.com/angel-wm/online-retail-sales-analysis/blob/main/docs/VALIDATION.es.md#aceptación-en-power-bi-desktop)

**Tecnologías:** Power BI · Power Query · DAX · Modelado de datos

## Herramientas de Desarrollo y Prácticas de Ingeniería

- [**Codex Harness**](https://github.com/angel-wm/codex-harness) — Flujo reutilizable de desarrollo guiado por especificaciones con Python y Git, aprobaciones humanas, estado persistente, verificación y revisión independiente.
- [**AI Repository Context**](https://github.com/angel-wm/ai-repository-context) — Convención abierta de Markdown y plantilla para mapear las fuentes documentales autorizadas de un repositorio y guiar la carga progresiva de contexto.
- [**Repository Documentation Readability**](https://github.com/angel-wm/repository-documentation-readability) — Guía práctica y skill reutilizable para documentación técnica clara, navegable y adaptada a dispositivos móviles.

## Herramientas y competencias técnicas

- **Ingeniería de datos:** Python, SQL, pandas, Scrapy, ETL/ELT, Parquet, CSV, controles de calidad, ingesta idempotente.
- **Almacenes y modelado:** PostgreSQL, BigQuery, dbt Core, modelado dimensional, staging, marts analíticos.
- **Cloud:** AWS S3, Lambda, Athena, IAM, CloudWatch; Google Cloud BigQuery Sandbox.
- **Ingeniería y validación:** Git, GitHub Actions, Docker, pytest, Ruff, flujos reproducibles.
- **Analítica y BI:** Power BI, Tableau, Excel, DAX, Power Query, VBA, dashboards, KPI.

## Educación y formación seleccionada

**Ingeniería en Sistemas y Computación** — Universidad Tecnológica de Panamá  
Materias completadas · **Graduación prevista: 2027**

- AWS Academy — Data Engineering, Cloud Architecting y Cloud Foundations.
- Stanford University — Code in Place 2026.
- Cisco Networking Academy / OpenEDG — Python Programming Essentials (PCAP).
- Formación adicional en Power BI, DAX, SQL, Python para Ciencia de Datos y Power Platform.

## Idiomas y contacto

**Español:** Nativo · **Inglés:** C2 Proficient

[LinkedIn](https://www.linkedin.com/in/angel-w-miller) · [GitHub](https://github.com/angel-wm) · [Correo electrónico](mailto:awmiller.mazzitelli@outlook.com)
