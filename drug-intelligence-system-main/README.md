# Drug Intelligence System

> **Credit:** the code in this repository comes from [vineela-creates/drug-intelligence-system](https://github.com/vineela-creates/drug-intelligence-system).

An AI-powered **Spring Boot microservice** that provides intelligent drug information using **Retrieval-Augmented Generation (RAG)**, semantic vector search, fuzzy matching, and multi-layer caching.

The system combines structured drug data with vector-based retrieval and an LLM to generate contextual drug information while providing source references and confidence scores.

---

## Overview

Traditional drug search systems generally rely on exact keyword matching. This project improves the search experience by combining:

* Semantic vector search
* Retrieval-Augmented Generation
* Fuzzy drug-name matching
* AI-generated explanations
* Redis caching
* MongoDB persistence
* Source attribution

The result is a backend service capable of handling queries such as:

```text
What is aspirin used for?
```

and returning structured information about the drug along with relevant sources.

---

## Key Features

### AI-Powered Drug Information

Uses OpenAI GPT models to generate easy-to-understand explanations based on retrieved drug information.

### Retrieval-Augmented Generation

Relevant information is retrieved from the vector database before being passed to the language model, helping ground generated responses in available data.

### Semantic Search

ChromaDB is used to store embeddings and retrieve information based on semantic similarity rather than exact keyword matches.

### Fuzzy Search

Drug names are matched using **Levenshtein distance**, allowing the system to handle typing mistakes.

Example:

```text
User: aspirn

System: aspirin
```

### Multi-Level Caching

Redis and Spring Cache are used to reduce repeated database and AI requests.

### Cache Warming

Frequently accessed drug information can be loaded into the cache when the application starts.

### Source Attribution

Responses include references to the information used to generate the answer.

### Confidence Scoring

The API provides a confidence score associated with the retrieved information.

---

## Architecture

```text
                    ┌──────────────────────┐
                    │   Client Application  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ REST API Controller   │
                    │ DrugIntelligence      │
                    │ Controller            │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ DrugProcessingService │
                    │  Business Logic       │
                    └──────────┬───────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
    ┌───────────┐       ┌───────────┐       ┌───────────┐
    │ RAG       │       │ Redis     │       │ Fuzzy     │
    │ Service   │       │ Cache     │       │ Search    │
    └─────┬─────┘       └───────────┘       └───────────┘
          │
          ▼
    ┌───────────┐       ┌───────────┐
    │ ChromaDB  │       │ OpenAI    │
    │ Vector DB │       │ API       │
    └───────────┘       └───────────┘
          │
          ▼
    ┌───────────────────────┐
    │       MongoDB         │
    │ Drug Information      │
    └───────────────────────┘
```

---

## Component Structure

### Controller Layer

```text
DrugIntelligenceController
```

Exposes REST endpoints for drug-related queries.

### Service Layer

```text
DrugProcessingService
RAGService
VectorStoreService
FuzzySearchService
RedisCacheService
PromptService
PreWarmingService
```

These services handle business logic, retrieval, vector search, fuzzy matching, caching, prompt generation, and cache initialization.

### Data Layer

| Component | Responsibility                        |
| --------- | ------------------------------------- |
| MongoDB   | Primary drug information storage      |
| ChromaDB  | Vector embeddings and semantic search |
| Redis     | High-speed caching                    |

---

## Tech Stack

### Backend

* Java 17+
* Spring Boot 3.x
* Spring Web
* Spring Data MongoDB
* Spring Cache
* Spring AI

### AI & Retrieval

* OpenAI GPT
* ChromaDB
* Vector embeddings
* Retrieval-Augmented Generation

### Caching

* Redis
* Spring Cache
* Cache pre-warming

### Search

* Levenshtein Distance
* Semantic similarity search

### Utilities

* Lombok
* SLF4J
* Logback

---

## Prerequisites

Make sure the following are installed:

```text
Java 17+
Maven 3.6+
MongoDB 4.4+
Redis 6.0+
ChromaDB
OpenAI API Key
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd drug-intelligence-system
```

### 2. Configure Environment Variables

Set your OpenAI API key and service configuration.

```bash
export OPENAI_API_KEY="your-api-key"
export MONGODB_URI="mongodb://localhost:27017/drug_intelligence"
export REDIS_HOST="localhost"
export CHROMA_HOST="localhost"
```

Do not commit API keys or other secrets to GitHub.

---

## Application Configuration

Example configuration:

```yaml
spring:
  application:
    name: drug-intelligence-system

  data:
    mongodb:
      uri: mongodb://localhost:27017/drug_intelligence
      database: drug_intelligence

    redis:
      host: localhost
      port: 6379
      timeout: 60000

  cache:
    type: redis

  ai:
    openai:
      api-key: ${OPENAI_API_KEY}

chroma:
  host: localhost
  port: 8000
  collection:
    name: drug_info
```

---

## Start Required Services

### MongoDB

```bash
mongod --dbpath /path/to/data/db
```

### Redis

```bash
redis-server
```

### ChromaDB

Using Docker:

```bash
docker run -p 8000:8000 chromadb/chroma
```

Or run through the Chroma CLI:

```bash
pip install chromadb
chroma run --path /db_path
```

---

## Build and Run

Build the project:

```bash
mvn clean install
```

Run the Spring Boot application:

```bash
mvn spring-boot:run
```

Or run the generated JAR:

```bash
java -jar target/drug-intelligence-system-0.0.1-SNAPSHOT.jar
```

The API runs on:

```text
http://localhost:8080
```

---

# API

Base URL:

```text
http://localhost:8080/api/drugs
```

## Get Drug Information

Retrieves drug information using the RAG pipeline.

```http
GET /api/drugs/explainDrug?drugName=aspirin
```

### Example Response

```json
{
  "drugName": "Aspirin",
  "genericName": "Acetylsalicylic Acid",
  "brandNames": [
    "Bayer",
    "Ecotrin",
    "Bufferin"
  ],
  "description": "...",
  "uses": "...",
  "sideEffects": "...",
  "indications": "...",
  "sources": [
    {
      "drugName": "Aspirin",
      "source": "Kaggle Dataset",
      "chunkType": "GENERAL_INFO",
      "relevanceScore": 0.85
    }
  ],
  "confidenceScore": 0.85
}
```

### Status Codes

```text
200 OK
404 NOT FOUND
500 INTERNAL SERVER ERROR
```

---

## Clear Drug Cache

Removes cached drug information.

```http
DELETE /api/drugs/redis/evict/allDrugs
```

Response:

```text
Deleted cache
```

---

## Clear Query Cache

Removes cached search queries.

```http
DELETE /api/drugs/redis/evict/drug_query
```

Response:

```text
Deleted query cache
```

> Cache-management endpoints should be protected with authentication before production deployment.

---

# How the RAG Pipeline Works

The system follows a multi-stage retrieval and generation process:

```text
User Query
    │
    ▼
Fuzzy Drug Name Matching
    │
    ▼
Redis Cache Check
    │
    ├── Cache Hit ───────► Return Cached Result
    │
    ▼
Vector Search
    │
    ▼
Retrieve Relevant Context
    │
    ▼
Build Prompt
    │
    ▼
OpenAI GPT
    │
    ▼
Parse Response
    │
    ▼
Add Sources + Confidence
    │
    ▼
Store Result in Cache
    │
    ▼
Return Response
```

---

## Fuzzy Search

The system uses **Levenshtein distance** to handle approximate drug names.

For example:

```text
Input:
aspirn

        ↓

Compare with drug names

        ↓

aspirin

        ↓

Similarity calculation

        ↓

Similarity > threshold

        ↓

Match found
```

The similarity is calculated using:

```text
similarity = 1 - (distance / max_length)
```

The configured similarity threshold is approximately **70%**.

---

# Caching Strategy

The application uses multiple caching mechanisms.

### L1 — Spring Cache

Method-level caching using Spring's caching abstraction.

### L2 — Redis

Stores drug information and query results in a high-speed in-memory data store.

### L3 — Cache Pre-Warming

Frequently used data is loaded when the application starts.

### Example Cache Keys

```text
drug_info:{drugName}
drug_query:{query}
drug:name:{drugName}
drug:all
```

Default cache lifetime:

```text
24 hours
```

---

# Performance Optimizations

### Cache Pre-Warming

Drug information can be loaded into Redis during application startup.

### Asynchronous Processing

Cache operations can be performed asynchronously using:

```java
CompletableFuture.runAsync(...)
```

### Vector Search Optimization

The vector search pipeline uses:

* Semantic chunking
* Similarity thresholds
* Top-K retrieval

The default configuration retrieves the **5 most relevant results**.

### Database Indexing

Recommended MongoDB indexes include:

```javascript
db.drugInfo.createIndex({ "drugName": 1 })

db.drugInfo.createIndex({ "genericName": 1 })

db.drugInfo.createIndex({ "medicalCondition": 1 })
```

---

# Use Cases

The system can be used as a backend foundation for:

* Drug information applications
* Medical education tools
* Pharmacy search systems
* Healthcare chatbots
* Semantic drug databases

These use cases require appropriate validation and domain-specific safeguards before real-world deployment.

---

# Troubleshooting

## ChromaDB Connection Error

```text
Failed to connect to ChromaDB at localhost:8000
```

Make sure ChromaDB is running on port `8000`.

---

## Redis Connection Error

Check whether Redis is running:

```bash
redis-cli ping
```

Expected response:

```text
PONG
```

---

## MongoDB Connection Error

Verify MongoDB is running and check the connection URI in `application.yml`.

---

## OpenAI Rate Limit

If requests exceed the configured API limits:

* Check OpenAI usage limits
* Reduce unnecessary API requests
* Make better use of Redis caching
* Consider request throttling

---

# Future Improvements

Potential extensions include:

* [ ] Drug interaction detection
* [ ] Multi-language support
* [ ] Prescription OCR
* [ ] GraphQL API
* [ ] Improved response evaluation
* [ ] Authentication and authorization
* [ ] Dockerized deployment
* [ ] Monitoring and observability
* [ ] Automated testing
* [ ] Frontend client

---

# Project Structure

A possible project structure:

```text
drug-intelligence-system/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── ...
│   │   │
│   │   └── resources/
│   │       └── application.yml
│   │
│   └── test/
│
├── pom.xml
├── README.md
└── LICENSE
```

Adjust this structure according to the actual repository.

---

# Learning Outcomes

This project demonstrates practical implementation of:

* Spring Boot REST APIs
* Spring Data MongoDB
* Spring AI
* Retrieval-Augmented Generation
* Vector databases
* Embeddings
* Semantic search
* Fuzzy string matching
* Redis caching
* Cache pre-warming
* AI prompt engineering
* API integration
* Microservice architecture

---

# Disclaimer

This project is intended for **educational and research purposes**.

The information generated by the system should not be treated as medical advice, diagnosis, or a substitute for consultation with a qualified healthcare professional.

Before using a system like this in a real healthcare environment, it would require appropriate medical validation, security controls, testing, regulatory review, and professional oversight.

---

# Contributing

Contributions are welcome.

```bash
git checkout -b feature/new-feature

git add .

git commit -m "Add new feature"

git push origin feature/new-feature
```

Then open a Pull Request.

When contributing:

* Follow Java naming conventions
* Write meaningful commit messages
* Add tests for new functionality
* Document API changes
* Keep secrets out of source control

---

## Acknowledgements

* Spring AI
* Spring Boot
* OpenAI
* ChromaDB
* MongoDB
* Redis
* Kaggle

---

**Built with Java, Spring Boot, RAG, Vector Search, and AI.**
