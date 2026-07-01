# 🏥 Healthcare Claim Platform
### Enterprise Agentic AI Platform for Intelligent Healthcare Claim Adjudication

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-red)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic%20AI-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM-purple)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)

---

# 📖 Overview

Healthcare Claim Platform is an **enterprise-grade Agentic AI application** designed to automate healthcare insurance claim adjudication using **Multi-Agent AI**, **Agentic RAG**, **Human-in-the-Loop (HITL)**, and **Large Language Models (LLMs)**.

The platform orchestrates specialized AI agents using **LangGraph** to validate healthcare claims, retrieve insurance policy clauses, generate explainable recommendations, and support human reviewers in making final claim decisions.

Unlike traditional chatbot-style AI applications, this platform demonstrates a production-inspired architecture where multiple autonomous AI agents collaborate to solve a business workflow.

---

# 🎯 Business Problem

Healthcare claim processing is traditionally:

- Manual
- Time-consuming
- Expensive
- Error-prone
- Difficult to audit

Claim reviewers must:

- Read claim documents
- Validate mandatory information
- Interpret insurance policies
- Determine policy coverage
- Identify exclusions
- Approve or reject claims
- Maintain regulatory audit trails

This platform demonstrates how **Agentic AI** can significantly improve claim processing efficiency while preserving human governance.

---

# 🚀 Key Features

- Multi-Agent AI Workflow
- Agentic RAG
- LangGraph Orchestration
- Human-in-the-Loop (HITL)
- Explainable AI
- Confidence Scoring
- AWS Textract OCR
- PostgreSQL Persistence
- Audit Trail
- Dockerized Services
- Microservice Architecture
- Cloud Ready Deployment

---

# 🏗 Solution Architecture

```
                    Claim PDF

                        │

                        ▼

                AWS Textract OCR

                        │

                        ▼

               Validation Agent

         Missing Fields? ──────► Reject

                        │

                        ▼

              Policy Agent (RAG)

                        │

                        ▼

               Decision Agent

                        │

                        ▼

          Human-in-the-Loop Review

                        │

                        ▼

             Final Claim Decision

                        │

                        ▼

      PostgreSQL + Complete Audit Trail
```

---

# 🤖 AI Workflow

## Validation Agent

Responsibilities

- OCR validation
- Mandatory field validation
- Data completeness verification
- Business rule validation

Stops workflow immediately if mandatory information is missing.

---

## Policy Agent (Agentic RAG)

Responsibilities

- Retrieve policy clauses
- Analyze insurance coverage
- Identify exclusions
- Determine medical necessity
- Generate reasoning
- Calculate confidence score

---

## Decision Agent

Responsibilities

- Analyze Validation Agent output
- Analyze Policy Agent recommendation
- Generate final AI recommendation

Possible outputs

- APPROVE
- REJECT
- REQUEST_INFO

---

## Human-in-the-Loop

Human reviewers can

- Review AI recommendation
- Accept AI recommendation
- Override AI decision
- Add reviewer comments
- Maintain complete audit history

---

# 🧠 Why Agentic AI?

This project is **not a chatbot** and **not a traditional RAG application**.

It is an **Agentic AI Platform** where specialized AI agents collaborate to solve a complete business workflow.

The architecture combines:

- Multi-Agent Systems
- Agentic RAG
- LangGraph
- Human-in-the-Loop
- Explainable AI

---

# 🛠 Technology Stack

## Backend

- Python 3.11
- FastAPI
- SQLAlchemy
- PostgreSQL

## Frontend

- Streamlit

## AI

- LangGraph
- LangChain
- OpenAI GPT
- ChromaDB
- Agentic RAG

## Cloud

- AWS Textract
- AWS S3
- Amazon EC2

## DevOps

- Docker
- Docker Compose
- GitHub

---

# 📂 Project Structure

```
healthcare-claim-platform/

├── app/
├── authservice/
├── frontend/
├── deployment/
├── scripts/
├── tests/
├── requirements.txt
└── README.md
```

---

# 🔄 Workflow

1. Upload Claim Document
2. Extract Text using AWS Textract
3. Validate Mandatory Fields
4. Retrieve Insurance Policy
5. AI Policy Analysis
6. AI Recommendation
7. Human Review
8. Final Decision
9. Audit Logging

---

# 📊 Explainable AI

Every recommendation includes:

- Recommendation
- Confidence Score
- Reasoning
- Retrieved Policy Clause
- Matching Section
- Medical Necessity
- Policy Exclusions

---

# 🔍 Human-in-the-Loop

Claims requiring manual intervention are routed to human reviewers.

The reviewer can:

- Approve
- Reject
- Override AI recommendation
- Provide review comments

All reviewer activities are recorded in the audit trail.

---

# 📈 AI Evaluation

The platform includes an evaluation framework for measuring AI quality.

Current

- RAG Evaluation

Planned

- Validation Agent Evaluation
- Decision Agent Evaluation
- Workflow Evaluation
- Human Review Evaluation
- Business KPI Dashboard
- LangSmith Integration
- AI Observability

---

# ☁ Deployment

Current Deployment

- Amazon EC2
- Docker
- Docker Compose
- PostgreSQL
- RAG Microservice
- FastAPI
- Streamlit

---

# 🔐 Enterprise Features

- Agentic AI
- Multi-Agent Workflow
- Human-in-the-Loop
- Explainable AI
- Audit Trail
- Cloud Integration
- Dockerized Services
- Configuration Management
- Modular Architecture

---

# 🗺 Roadmap

### Phase 1 ✅

- Validation Agent
- Policy Agent
- Decision Agent
- Human Review
- RAG
- Docker Deployment

### Phase 2 🚧

- LangSmith Integration
- AI Evaluation Framework
- AI Observability
- Prompt Management

### Phase 3

- Fraud Detection Agent
- Medical Necessity Agent
- Risk Scoring Agent
- Notification Service

### Phase 4

- Kubernetes Deployment
- CI/CD Pipeline
- OpenTelemetry
- Prometheus
- Grafana
- Bedrock Support

---

# 👨‍💻 Author

**Kartikey Srivastava**

Senior Java Architect | AI Engineer | Solution Architect

Specializing in

- Enterprise Architecture
- Agentic AI
- LangGraph
- RAG
- FastAPI
- AWS
- Cloud Native Solutions

LinkedIn: *(Add Profile)*

GitHub: *(Add Profile)*

---

# ⭐ Future Vision

This project is evolving from an academic capstone into an **enterprise-grade AI platform** showcasing modern AI engineering practices, including Agentic AI, Multi-Agent Systems, AI Evaluation, Observability, Cloud Deployment, and Production Architecture.

The long-term objective is to build a portfolio-quality solution demonstrating how Generative AI can be applied to real-world enterprise workflows while maintaining transparency, explainability, and human governance.
