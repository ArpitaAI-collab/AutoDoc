# 📦 AutoDoc
### AI Accelerator for Intelligent Contract Extraction & Retrieval

> Purpose-built for large-scale transportation and shipping enterprises — transforms billions of complex shipping contracts into structured, searchable, analytics-ready intelligence.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![LLM](https://img.shields.io/badge/LLM-Multilingual%20Fine--tuned-teal?style=flat-square)
![Scale](https://img.shields.io/badge/Scale-Billions%20of%20Contracts-orange?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-On--Premise%20%7C%20CPU-green?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Transportation%20%26%20Shipping-navy?style=flat-square)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen?style=flat-square)

> 🔒 **This is a private repository.** Source code and data are not publicly accessible. This README documents the system architecture, capabilities, and business impact.

---

## 📌 Overview

Shipping and logistics contracts contain complex commercial terms — freight rates, SLAs, liability caps, insurance clauses, port obligations, demurrage terms, governing law, and renewal conditions. Across billions of multilingual, multi-format contracts, manual review and retrieval is operationally impossible at scale.

AutoDoc is an **AI-powered contract intelligence accelerator** built specifically for a large transportation enterprise managing billions of shipping contracts globally. It extracts key clauses, generates structured SQL databases and Excel reports, and enables natural language search across both structured contract data and original source documents — all running securely on CPU infrastructure.

---

## 💼 Business Challenge

| Challenge | Impact |
|---|---|
| Billions of historical and active shipping contracts | Manual review completely unsustainable |
| Multi-country, multilingual agreements | Inconsistent extraction and interpretation |
| Complex rate cards and liability clauses | High risk of missed obligations |
| Difficulty tracking renewals, penalties, SLA compliance | Operational and legal exposure |
| Time-consuming retrieval from large contract archives | Hours per document search |
| Manual processes at enterprise scale | Significant cost and compliance risk |

---

## ✅ What AutoDoc Does

- **Extracts** key shipping contract clauses automatically across all formats and languages
- **Generates** structured SQL databases from unstructured contract repositories
- **Produces** Excel-ready reports for operations, finance, and legal teams
- **Enables** natural language queries across structured contract intelligence
- **Retrieves** original source contracts instantly using semantic search

**Example Queries:**
> *"List all active contracts with demurrage charges above $5,000 per day."*

> *"Find the original contract signed in 2022 with arbitration in Singapore and liability cap above $10M."*

AutoDoc returns structured results alongside direct access to the original source document.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[📄 Contract Repository\nPDF · DOCX · Scanned · Legacy] --> B[Massive-Scale\nDocument Ingestion]

    B --> B1[Multi-Format Parser\nPDF · DOCX · Scanned]
    B --> B2[OCR Engine\nLegacy Contracts]
    B --> B3[Metadata Tagger\nRoute · Region · Carrier · Date · Type]

    B1 & B2 & B3 --> C[🤖 AI Extraction Engine]

    C --> C1[Multilingual Domain\nFine-Tuned LLM]
    C1 --> C2[Clause Segmentation\nFreight · SLA · Demurrage · Liability · Arbitration]
    C2 --> C3[Contextual Rate &\nSLA Interpretation]
    C3 --> C4[Structured Schema\nMapping]

    C4 --> D[Data Structuring\n& Storage Layer]

    D --> D1[Automated SQL\nDatabase Generation]
    D --> D2[Excel Reporting\nModule]
    D --> D3[Version Control\n& Audit Logs]

    D1 & D2 --> E[🔍 Search & Retrieval Layer]

    E --> E1[NL to SQL\nStructured Queries]
    E --> E2[Vector Semantic Search\nOriginal Document Retrieval]
    E --> E3[Cross-Contract\nIntelligence Search]

    E1 & E2 & E3 --> F[📊 Output]
    F --> F1[Structured Query Results]
    F --> F2[Original Contract\nDirect Access]
    F --> F3[Risk & SLA\nDashboards]

    style A fill:#1e2230,stroke:#f5c542,color:#e2e8f0
    style C fill:#1e2230,stroke:#2dd4bf,color:#e2e8f0
    style D fill:#1e2230,stroke:#60a5fa,color:#e2e8f0
    style E fill:#1e2230,stroke:#a78bfa,color:#e2e8f0
    style F fill:#1e2230,stroke:#fb7185,color:#e2e8f0
```

---

## 🧱 Technical Stack

| Layer | Technology |
|---|---|
| **Document Parsing** | PyMuPDF, pdfplumber, python-docx |
| **OCR** | Tesseract, EasyOCR (multilingual) |
| **LLM** | Quantized multilingual fine-tuned LLM (CPU) |
| **Embeddings** | Sentence-Transformers (multilingual) |
| **Vector Store** | FAISS / ChromaDB |
| **Structured Storage** | SQLite / PostgreSQL |
| **NL to SQL** | LangChain SQL Agent |
| **Semantic Search** | Dense vector retrieval |
| **Reporting** | Pandas, openpyxl (Excel) |
| **API Layer** | FastAPI |
| **Deployment** | On-premise / Private Cloud (CPU-optimized) |

---

## 🎯 Core Capabilities

### 1️⃣ Intelligent Contract Extraction (Shipping Domain)
- Extracts freight rates, SLAs, penalties, demurrage, detention, and insurance terms
- Identifies liability caps, indemnity clauses, and governing law
- Detects arbitration jurisdiction and renewal conditions
- Multilingual LLM handles global shipping contracts across languages
- Context-aware clause interpretation beyond keyword matching

**Structured Outputs:**
- Automated SQL database with normalized shipping contract schema
- Excel exports for finance, operations, and legal reporting
- Audit-ready version-controlled records

### 2️⃣ Natural Language Search — Structured Data Layer
Teams across operations, legal, and finance can query contract intelligence directly:
- *"Which contracts have SLA violations in Q3 2023?"*
- *"Show all contracts with demurrage above $3,000 per day expiring this year."*
- *"Compare liability caps across our top 10 carriers on Asia-Europe routes."*

The system automatically translates natural language into structured database queries.

### 3️⃣ Natural Language Retrieval — Original Contracts
Semantic search across billions of contracts to surface the exact source document:
- *"Retrieve the contract with Carrier X covering Europe-Asia route signed before 2021 with fuel surcharge clause."*

Contract retrieval reduced from **hours to seconds**.

---

## 📊 Business Impact

| KPI | Result |
|---|---|
| Manual Contract Review Time | **↓ 80%+** |
| Contract Retrieval Time | **Hours → Seconds** |
| Risk Visibility | **Real-time exposure tracking** |
| SLA Monitoring | **Fully automated intelligence** |
| Operational Efficiency | **Significantly accelerated** |
| Compliance Exposure | **Reduced** |

---

## 🔑 Key Differentiators

- **Extreme-scale architecture** — designed from the ground up for billions of contracts
- **Shipping domain specialization** — clause extraction tuned for freight, demurrage, SLA, port, and maritime terms
- **Multilingual** — handles global contracts across languages natively
- **Dual intelligence layer** — structured SQL analytics + original document semantic retrieval
- **CPU-efficient** — no GPU dependency, cost-effective enterprise deployment
- **Enterprise security** — on-premise, private cloud, air-gapped deployment options

---

## 🚀 Deployment Model

```
┌──────────────────────────────────────────────────┐
│           AutoDoc Enterprise Deployment          │
│                                                  │
│  ✅ On-Premise Server                            │
│  ✅ Private Cloud (AWS / Azure / GCP)            │
│  ✅ Air-gapped / Secure environments             │
│                                                  │
│  Integrations:                                   │
│  → Contract Management Systems (DMS)             │
│  → ERP / SAP                                     │
│  → SharePoint                                    │
│  → Finance & Legal Reporting Tools               │
│                                                  │
│  Security:                                       │
│  → Role-Based Access Control (RBAC)              │
│  → Full Audit Logging                            │
│  → No external data exposure                     │
│  → Enterprise-grade governance                   │
└──────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```
AutoDoc-Private/
├── app.py                        # Main application entry point
├── conftest.py                   # Test configuration
├── test_app.py                   # Test suite
├── requirements.txt              # Dependencies
├── sonar-project.properties      # Code quality config
├── coverage.xml                  # Test coverage report
├── autodoc.png                   # Application logo
└── README.md                     # This file
```

---

## 🔒 Privacy & IP Notice

This repository contains proprietary source code and enterprise contract intelligence pipelines developed for a large-scale transportation client. The code, extraction models, schema design, and retrieval architecture are **not publicly accessible**.

If you are a recruiter, collaborator, or evaluator and would like a walkthrough or demo, please reach out:

📧 [paularpitaseis@gmail.com](mailto:paularpitaseis@gmail.com)
🔗 [LinkedIn — Arpita Paul](https://www.linkedin.com/in/dr-arpita-paul-575708135/)

---

## 👩‍💻 Author

**Arpita Paul** · Senior Data Scientist · GenAI & LLM Specialist
*From Seismology to GenAI 🚀 | NuSummit | Mumbai*

[![GitHub](https://img.shields.io/badge/GitHub-ArpitaAI--collab-black?style=flat-square&logo=github)](https://github.com/ArpitaAI-collab)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arpita%20Paul-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/yourprofile)
