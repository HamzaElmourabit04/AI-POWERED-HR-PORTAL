# AI-Powered HR Portal
### Integrating Artificial Intelligence into Human Resources Management

An HR management portal developed to bring AI capabilities into everyday HR workflows. The project combines a web application for HR operations with AI-powered services that support recruitment, candidate analysis, conversational assistance, analytics, and document processing.

The main objective is to **integrate artificial intelligence into an HR portal**, not to build a standalone document-extraction pipeline. The document-processing notebook is one component of this broader project.

## Project Overview

The platform is organized around three complementary areas:

- **HR management:** employee information and HR-related operations.
- **Recruitment:** candidate and job-offer workflows, including AI-assisted CV analysis and candidate-job matching.
- **AI and analytics:** AI services integrated into the application, a conversational HR assistant, and data-oriented insights.

A separate notebook demonstrates an intelligent document-processing workflow for HR documents such as CVs, diplomas, and identity cards.

## Main Capabilities

### HR portal
- Dashboard and HR indicators.
- Employee management interface.
- Recruitment interface for candidates, applications, and job offers.
- Analytics interface.
- Chatbot interface for HR assistance.

### AI integration
- AI-assisted CV analysis and information extraction.
- Candidate-to-job matching support.
- Conversational HR assistance through a chatbot.
- AI-backed services connected to the Flask backend.

### HR document processing notebook
The notebook `ETL_Data_Extraction_Interface.ipynb` explores an automated document-ingestion workflow:

1. Upload HR documents (CVs, diplomas, and identity cards).
2. Identify the document category using filename hints and an OCR-based fallback.
3. Send the document to Tensorlake Document AI for parsing and structured extraction.
4. Validate the extracted fields against Pydantic schemas.
5. Export the structured results to JSON.
6. Continue with a data-transformation and SQLite persistence step.

The extraction schemas cover information such as names, contact details, education, skills, diploma details, and identity-document fields. Extraction quality depends on document readability, language, layout, and the upstream document-processing service.

## Architecture

### Application architecture

```mermaid
flowchart TD
    U[HR users] --> FE[React frontend]
    FE --> API[Flask REST API]
    API --> HR[HR management]
    API --> REC[Recruitment]
    API --> ANA[Analytics]
    API --> AI[AI services]
    AI --> LLM[OpenAI API]
    AI --> DOC[Document processing module]
    DOC --> OCR[Tesseract OCR]
    DOC --> TLAKE[Tensorlake Document AI]
    API --> DB[(Database)]
```

### Document-processing workflow

```mermaid
flowchart TD
    A[CV / Diploma / Identity Card] --> B[Document type detection]
    B --> C{Document type identified?}
    C -->|Filename or metadata| D[Select extraction schema]
    C -->|Fallback| E[OCR with Tesseract]
    E --> D
    D --> F[Tensorlake Document AI]
    F --> G[Structured extraction]
    G --> H[Pydantic validation]
    H --> I[JSON output]
    I --> J[ETL transformation]
    J --> K[SQLite]
```

The notebook illustrates this document-processing workflow. It should be understood as a supporting AI/data component of the HR portal, rather than as the entire application.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Python, Flask, SQLAlchemy |
| Frontend | React 18, Vite, Tailwind CSS |
| UI and visualization | shadcn/ui, Recharts |
| AI integration | OpenAI API |
| Document AI | Tensorlake Document AI |
| OCR | Tesseract, pytesseract, pdf2image |
| Data validation | Pydantic |
| Data processing | Pandas, NumPy |
| Persistence | PostgreSQL / SQLite in the document-processing workflow |
| Supporting services | Redis, Nginx |
| Containerization | Docker, Docker Compose |

## Repository Contents

The repository contains the HR portal application, its container configuration, and the document-processing notebook.

- `portail-rh-backend/` — Flask backend, API routes, data models, and service layer.
- `portail-rh-frontend/` — React frontend and user interfaces.
- `ETL_Data_Extraction_Interface.ipynb` — notebook for HR document extraction and structured data processing.
- `docker-compose.yml` — multi-service container configuration.

The exact directory and file names in the repository take precedence over this high-level overview.

## Running the Application

### Prerequisites
- Git
- Docker Desktop with Docker Compose
- API credentials required by the AI services

### Start with Docker Compose

```bash
git clone https://github.com/HamzaElmourabit/AI-POWERED-HR-PORTAL.git
cd AI-POWERED-HR-PORTAL
```

Configure the environment variables expected by the Compose configuration. At minimum, provide valid credentials for any enabled external AI service. Do not commit API keys or passwords to the repository.

Then build and start the services:

```bash
docker compose up --build
```

Check the service ports and configuration in `docker-compose.yml` before accessing the application. The current Compose setup defines the frontend, backend, PostgreSQL, Redis, and Nginx services.

To stop the services:

```bash
docker compose down
```

To stop the services and remove the Compose-managed volumes (this also deletes persisted local database/cache data):

```bash
docker compose down -v
```

## Running the Document-Processing Notebook

The notebook was designed for a Google Colab workflow and uses Colab's file-upload interface.

1. Open `ETL_Data_Extraction_Interface.ipynb` in Google Colab.
2. Configure the Tensorlake API credential securely using Colab Secrets or an environment variable.
3. Run the dependency-installation and import cells.
4. Upload sample CV, diploma, or identity-document files.
5. Run the extraction and ETL cells.
6. Inspect the generated structured JSON and SQLite output.

Do not place API credentials directly in notebook cells. If a credential has ever been committed to a public repository, revoke or rotate it and remove it from the repository history where appropriate.

## Important Notes

- AI-generated candidate assessments are decision-support outputs and should be reviewed by an authorized HR professional. They should not be used as the sole basis for hiring decisions.
- Personal documents such as CVs and identity cards contain sensitive information. Use test or anonymized documents for demonstrations, restrict access, and define appropriate retention and deletion procedures.
- The notebook's extraction workflow and the portal's backend are related project components, but they are not necessarily connected as one fully automated production pipeline.
- This repository documents a project implementation. Deployment, security hardening, evaluation metrics, and production readiness should be assessed separately; no unverified performance or business-impact figures are claimed here.

## Project Objective

The project explores how AI can be integrated into an HR management application to assist HR teams with recruitment-related tasks, employee information workflows, conversational support, analytics, and the processing of unstructured HR documents.

**Focus areas:** AI integration · HR technology · Intelligent recruitment · Document AI · OCR · Data extraction · Web application development

---

Developed by [Hamza Elmourabit](https://github.com/HamzaElmourabit)
