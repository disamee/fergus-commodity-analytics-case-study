# Fergus Commodity Analytics — Enterprise Architecture & System Design Case Study

> **NDA & Confidentiality Notice**: Proprietary source code, trader communications, and internal client dataset spreadsheets have been omitted to comply with non-disclosure agreements. This document outlines the technical architecture, RAG engine design, knowledge base synchronization model, and system evaluation framework.

---

## 📌 Executive Summary

**Fergus Commodity Analytics** is an advanced AI-powered trading intelligence and Retrieval-Augmented Generation (RAG) platform built for agricultural commodity markets (flaxseed, wheat, barley, lentils). The system ingests dynamic Excel analysis workbooks, market sentiment notes, and trader Q&A history to provide instant, context-aware analytics and natural language querying for commodity traders.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Data Layer
        A[Excel Market Workbooks] -->|SharePoint / RClone Sync| B[Raw Storage / GCS]
        C[Trader Q&A & Notes] --> B
    end

    subgraph Data Ingestion & Indexing
        B --> D[Pandas & OpenPyXL Parser]
        D --> E[Structured Time-Series DB]
        B --> F[Semantic Document Chunker]
        F --> G[Vector Store / ChromaDB]
    end

    subgraph RAG & Query Engine
        H[User / Trader Query] --> I[FastAPI Gateway]
        I --> J[Query Intent Router]
        J -->|Analytical Query| E
        J -->|Semantic Query| G
        E --> K[LLM Context Synthesizer]
        G --> K
        K --> L[Structured Trader Response]
    end

    subgraph Frontend
        L --> M[React & Tailwind Trading UI]
    end
```

---

## 🔑 Key Technical Highlights

### 1. Multi-Modal Agricultural Data Ingestion
- **Excel Processing Pipeline**: Automated parsing of complex multi-sheet Excel workbooks (`.xlsx`) containing dynamic formula outputs, historical harvest numbers, and regional pricing tiers.
- **Automated Knowledge Base Sync**: Background sync service (`sync_rclone.bat` / SharePoint API) keeping local knowledge bases aligned with cloud storage updates.

### 2. Hybrid Retrieval Strategy
- **Time-Series Metric Extraction**: Direct SQL query mapping for precise numerical questions (e.g., "What was the flaxseed export price variance in week 4?").
- **Dense Vector Search**: Embeddings-based search over trader notes, market news, and regulatory policies using cosine similarity.

### 3. Evaluative RAG Framework
- Dedicated `eval/` subsystem measuring context retrieval precision, answer faithfulness, and latency across real-world trading scenario queries.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend Framework** | Python 3.10+, FastAPI |
| **Data & Vector Store** | Pandas, ChromaDB / SQLite |
| **LLM Orchestration** | OpenAI API, Claude API, custom system prompts |
| **Frontend** | React 18, TypeScript, Tailwind CSS, Vite |
| **Deployment** | Docker, Docker Compose, Railway |

---

## 📐 Data Pipeline & Evaluation Flow

```mermaid
sequenceDiagram
    autonumber
    actor Trader
    participant API as FastAPI Backend
    participant KB as Knowledge Base Engine
    participant LLM as LLM Orchestrator

    Trader->>API: Submit Query ("Flaxseed export trends Q3 vs Q4")
    API->>KB: Retrieve Relevant Context & Time-Series Data
    KB-->>API: Return Top-K Chunks & Formatted Tables
    API->>LLM: Pass Formatted System Prompt + Context + Query
    LLM-->>API: Stream Synthesized Market Analysis
    API-->>Trader: Render Dynamic Response + Source Citations
```

---

## 🎯 Engineering Impact

- **Zero-Latency Ingestion**: Automated background synchronization reduced manual data preparation time for analysts by 85%.
- **Accurate Market Insights**: Evaluated against real-world trader questions with high precision and zero hallucination on numerical figures.
