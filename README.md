# Croner App System Design Diagrams

This directory contains Mermaid diagram files (`.mmd`) for the Croner App system architecture. Each diagram is in a separate file for easy viewing and editing.

## Diagrams

### 01. [High-Level System Architecture](01-high-level-architecture.mmd)
Complete system overview showing:
- External systems (Dynamics 365 CRM, Azure AD, Auth0, SendGrid, yfinance)
- Client layer (Admin & Client portals)
- API Gateway (NGINX)
- Application layer (Django microservices)
- Task queue (Celery + RabbitMQ)
- Data layer (PostgreSQL)
- Storage & services (Azure Blob, Key Vault, ClamAV, Power Automate)

### 02. [Database Entity Relationship Diagram](02-database-erd.mmd)
Complete database schema showing:
- Core entities (Users, Companies, Surveys, Documents)
- Junction tables (many-to-many relationships)
- Job data pipeline stages
- Analytical models (CompDataResults, BlackScholes)
- System models (Logs, Features, Variables)

### 03. [Survey Management Workflow](03-survey-workflow.mmd)
Sequence diagram showing complete survey lifecycle:
- Survey creation in CRM
- Document upload and association
- Assignment to companies/users
- Client participation
- Data processing pipeline
- Results viewing

### 04. [Job Data Pipeline Flow](04-job-data-pipeline.mmd)
Data processing pipeline with 5 stages:
- JobDataOriginal (raw CSV)
- JobDataCleaned (validated)
- JobDataPrepped (enriched with Black-Scholes, web scraping)
- JobDataFinal (aggregated & anonymized)
- JobDataResults (statistical analysis)

### 05. [Authentication & Authorization Flow](05-authentication-flow.mmd)
Two separate authentication flows:
- **Admin**: Azure AD B2B via MSAL → Bearer JWT
- **Client**: Auth0 OAuth/OIDC → Dual auth (JWT + Django session)

### 06. [Document Management Flow](06-document-management.mmd)
Complete document lifecycle:
- Upload with antivirus scanning
- Storage in Azure Blob
- Association with surveys/companies/users
- Permission-based distribution
- Download tracking

### 07. [Feature Flag System](07-feature-flags.mmd)
Runtime feature toggling:
- Service-level flags (admin/client/both)
- User-level exceptions
- Permission-based rendering

### 08. [Celery Async Task Processing](08-celery-tasks.mmd)
Background job processing:
- Task triggers (bulk uploads, calculations, scraping, emails)
- RabbitMQ broker
- Multiple Celery workers
- Result storage and tracking

### 09. [Multi-Tenant Data Isolation](09-multi-tenant.mmd)
Row-level security architecture:
- Tenant relationships (UserToCompany)
- Data access filtering by company
- Admin override capabilities

### 10. [Admin Portal Component Architecture](10-admin-portal-architecture.mmd)
React 18 + TypeScript architecture:
- React Router v6 routing
- React Query state management
- API service layer
- Shared components (DataTable, SurveyCreator, FileUploader)
- Azure MSAL authentication

### 11. [Client Portal Component Architecture](11-client-portal-architecture.mmd)
React 16 architecture:
- React Router v5 routing
- Redux + Thunk state management
- Multi-step participation wizard
- Auth0 authentication
- Bootstrap UI framework

### 12. [Complete User Journey](12-complete-user-journey.mmd)
End-to-end sequence diagram covering:
- Survey setup phase (admin)
- Participation phase (client)
- Data processing phase (Celery)
- Results phase (admin)

## How to View

### Option 1: Mermaid Live Editor
1. Copy the contents of any `.mmd` file
2. Paste into [Mermaid Live Editor](https://mermaid.live)

### Option 2: VS Code Extension
1. Install the "Markdown Preview Mermaid Support" extension
2. Open any `.mmd` file
3. Use Command Palette → "Markdown: Open Preview to the Side"

### Option 3: GitHub
Push these files to GitHub - Mermaid diagrams render natively in `.md` files and many viewers support `.mmd` files directly.

### Option 4: Command Line (mermaid-cli)
```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i 01-high-level-architecture.mmd -o 01-high-level-architecture.png
```

## Technology Stack Summary

### Frontend
| Technology | Admin Portal | Client Portal |
|------------|--------------|---------------|
| React | 18.1.0 | 16.13.1 |
| TypeScript | ✓ | ✗ |
| State | React Query | Redux + Thunk |
| Auth | Azure MSAL | Auth0 |
| Routing | React Router v6 | React Router v5 |
| UI | PrimeReact, MUI | Bootstrap, Reactstrap |

### Backend
- **Framework**: Django 4.0.1 + DRF 3.13.1
- **Database**: PostgreSQL 13
- **Task Queue**: Celery 5.2.7 + RabbitMQ
- **Auth**: JWT, Azure MSAL, Auth0
- **Cloud**: Azure (Blob, Key Vault, AD B2B)
- **Server**: Gunicorn

### Infrastructure
- **Container Orchestration**: Kubernetes
- **Ingress**: NGINX
- **Dev Tools**: DevSpace
- **CI/CD**: Azure DevOps Pipelines

## System Design Interview Context

These diagrams demonstrate:
- **Microservices Architecture**: Bounded contexts via Django apps
- **Multi-Tenant Design**: Row-level security with company isolation
- **Event-Driven Architecture**: Celery tasks, webhooks from CRM
- **CQRS Pattern**: Separate read/write models for job data pipeline
- **Feature Flag System**: Runtime toggling with user-level exceptions
- **Dual Authentication**: Azure AD for admin, Auth0 for clients
- **Cloud Integration**: Azure services for storage, secrets, identity
- **Data Pipeline**: 5-stage ETL process with JSONB flexibility
- **Async Processing**: Background jobs for long-running operations
- **Scalability**: Stateless API, horizontal scaling, caching strategy
