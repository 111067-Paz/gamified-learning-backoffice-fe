# 🖥️ Gamified Learning Platform — Backoffice Frontend Module (Angular 22)

> **Portfolio Edition (Sanitized Module Extraction from a 12-Team Monorepo)**  
> **Role:** Full-Stack Developer & Technical Lead (de facto) — **Luciano Paz**  
> **Companion Backend Repository:** 👉 **[`gamified-learning-backoffice`](https://github.com/111067-Paz/gamified-learning-backoffice)** *(Java 21 · Spring Boot 4 · PostgreSQL RLS · Apache Kafka)*  
> **Stack:** `Angular 22` · `Standalone Components` · `Signals` · `NgRx Signals` · `TypeScript` · `RxJS` · `ECharts` · `Transloco (i18n)` · `Vitest` · `Playwright` · `Tailwind CSS` · `WCAG AA`  
> **Release:** `v1.0.0` (Septiembre – Noviembre 2026)

> [!NOTE]
> ### 🔒 Nota de Privacidad, Alcance y Transparencia del Historial
> Este repositorio es una **extracción sanitizada para portafolio** del módulo **Backoffice (`src/app/features/admin/`)** y sus módulos transversales compartidos (`core/format`, `core/pagination`, `core/layout/navigation`, widgets/servicios de dashboards, mock servers de IA/CSAT y pruebas E2E) provenientes de un **monorepo Angular compartido por 12 equipos de microservicios (132 contribuidores)**.
> - Se extrajeron **únicamente los archivos del dominio Backoffice y sus piezas transversales** para no exponer el código ni el historial de los otros 11 equipos.
> - Se preserva el **historial real de commits y el tag `v1.0.0`** sobre estos módulos, manteniendo mi autoría bajo `Luciano Paz` y anonimizando a los demás integrantes como `Team Member 01..N` y `Platform Contributor 01..N`.
> - **Nota técnica de compilación:** El monorepo original consume una librería interna de componentes UI (`@platform/ui-kit`, alojada en un registro privado de paquetes de la organización). Por ese motivo, este repositorio está orientado a la **inspección directa de arquitectura, código productivo, tests unitarios/E2E e historial real de desarrollo** (no es ejecutable standalone con `npm install`).
> - **Para ver el detalle completo y verificable de mi labor (Frontend + Backend):** 👉 [**`MY_CONTRIBUTIONS.md`**](./MY_CONTRIBUTIONS.md)

### Inspeccionar mis commits directamente en Git

```bash
# Resumen de commits no-merge por autor en main
git shortlog -sn --no-merges main

# Listar todos mis commits propios (sin merges)
git log --author="Luciano Paz" --no-merges --oneline
```

---

## 1. Arquitectura del Módulo Backoffice (Vertical Slices)

El frontend del Backoffice está organizado por **Vertical Slices** independientes bajo `src/app/features/admin/slices/`, utilizando **Angular 22 Standalone Components**, **Signals** para estado reactivo, control flow nativo (`@if`/`@for`/`@switch`), **i18n** (`Transloco`) y estándares de accesibilidad **WCAG AA**.

```mermaid
flowchart TD
    SHELL["07-admin-dashboard-shell<br/>Shell, navegación por capacidades y overview"] --> PARAMS["Parámetros Dinámicos<br/>01-catalog · 02-mutation · 04-history · 18-course-parameters"]
    SHELL --> AUDIT["11-admin-audit<br/>Auditoría Unificada (Fases 1–3, diff, export)"]
    SHELL --> TEACHER["16-teacher-panel<br/>Panel Docente con semáforo de riesgo"]
    SHELL --> KPI["Analítica & Reportes<br/>15-report-builder · 15-kpi-dashboard · 15-admin-dashboards · 22-academic-summary"]
    SHELL --> AI["Gobernanza & Consumo IA<br/>09-providers · 10-models · 12/13-golden-set · 17-ai-consumption"]
    SHELL --> OPS["Operación & Settings<br/>06-ingestion-monitor · 14-alerts · 18-system-settings"]

    CORE["Piezas Transversales<br/>08-resilience-error-api · core/format · core/pagination · dashboard-accessible-chart"] -.-> SHELL
    SHELL <-->|"HTTP REST (snake_case) via API Gateway"| BE["Backoffice Microservice<br/>gamified-learning-backoffice"]
```

---

## 2. Mapa de Carpetas Extraídas

| Ruta | Responsabilidad |
| :--- | :--- |
| [`src/app/features/admin/slices/`](./src/app/features/admin/slices/) | **25 Vertical Slices** del Backoffice: catálogo y creación dinámica de parámetros, editor visual/JSON embebible para Cursos, auditoría unificada, panel docente, builder de reportes, dashboard KPI (CSAT/NPS), consumo IA, alertas, monitor de ingesta, settings multi-tenant y resumen académico. |
| [`src/app/features/admin/admin.routes.ts`](./src/app/features/admin/admin.routes.ts) | Enrutamiento lazy-loaded con guards por permisos granulares (`backoffice.*`). |
| [`src/app/core/format/`](./src/app/core/format/) | Servicios y pipes globales de formato regional de fechas, horas y números según `SYS-*`. |
| [`src/app/core/pagination/`](./src/app/core/pagination/) | Preferencia global de límite de paginado adoptada transversalmente. |
| [`src/app/core/layout/navigation/`](./src/app/core/layout/navigation/) | Catálogo de navegación del Backoffice filtrado por capacidades de sesión. |
| [`src/app/features/dashboard/`](./src/app/features/dashboard/) | Capa de datos compartida (progreso, balance IA) y componente de gráficos accesibles (`dashboard-accessible-chart`). |
| [`mock-server/`](./mock-server/) | Servidores mock locales y specs Node para desarrollo desacoplado de Consumo IA y CSAT/KPI. |
| [`e2e/parameter-creation.spec.ts`](./e2e/parameter-creation.spec.ts) | Prueba end-to-end Playwright para el flujo de creación dinámica de parámetros. |

---

## 3. Ecosistema Full-Stack del Proyecto

- **Backend (Spring Boot 4 / Java 21 / PostgreSQL RLS / Kafka Outbox):** 👉 **[`111067-Paz/gamified-learning-backoffice`](https://github.com/111067-Paz/gamified-learning-backoffice)**
- **Frontend (Angular 22 / Standalone / Signals / Vertical Slices):** 👉 Este repositorio (`gamified-learning-backoffice-fe`)
- **Informe detallado de mis contribuciones:** 👉 [`MY_CONTRIBUTIONS.md`](./MY_CONTRIBUTIONS.md)
