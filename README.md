# 🏡 NestGPT Backend — Property & AI Microservices

This repository contains the **backend microservices** powering NestGPT — an AI-driven real estate analysis platform.  
It includes:

- **Java 17 + Spring Boot Property Service**
- **Python FastAPI Chat Service** (Groq LLM integrated)
- **Oauth2 based Authentication mechanism**

Together they provide:
- Property data APIs
- AI-based property insights
- Auth0-secured endpoints (production mode)
- Microservice communication (Python → Java)
---

# 🚀 Microservices Overview

## **1️⃣ Property Service (Java / Spring Boot)**
Provides REST APIs for property listings and details.

**Key features**
- Java 17 + Spring Boot 3.x
- REST endpoints under `/v1/properties`
- OAuth2 Resource Server (Auth0)
- MapStruct DTO mapping
- Easy to extend (add filters, search, sorts)

---

## **2️⃣ Chat Service (Python / FastAPI)**
Provides AI responses using Groq’s LLMs.

**Key features**
- Python 3.x
- FastAPI + Uvicorn
- Calls property-service to enrich prompts
- Integrates with Groq’s LLM (e.g., `llama-3.1-70b-versatile`)

---

# ⚙️ Tech Stack

### **Property Service**
- Java 17
- Spring Boot
- Spring Security (OAuth2)
- Maven
- MapStruct
- Auth0 JWT validation

### **Chat Service**
- Python 3.11+
- FastAPI
- Uvicorn
- httpx
- Groq LLM API

---

# ▶️ Running the Backend Locally

## ** Start Property Service**

```bash
cd property-service
mvn spring-boot:run

Starts at:

http://localhost:8081
```

## **Start Chat Service**

Create & activate virtual environment
```bash
cd chat-service
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set Groq API Key in file chat-service/.env:
```bash
export GROQ_API_KEY="your_api_key"
```

Run service:
```bash
uvicorn app.main:app --reload --port 8000
```

Access:
```bash
http://localhost:8000/docs
```

Architecture

```mermaid
flowchart LR
    User[User] --> UI[NestGPT UI]
    subgraph AuthFlow[ ]
        OKTA[Login using OAuth2]
        UI[NestGPT UI]
    end
    
    UI -->|Search by ZIP| PS[Property Service\n Spring Boot]
    PS --> DATA[(Property Data Source)]
    DATA --> PS
    PS --> UI
    UI -->|Select Property| PS
    PS -->|Property Details| UI



