# AgentAssist – Multi-Agent Insurance CSR Copilot

---

## Overview

AgentAssist is an AI-powered support copilot built for insurance customer service representatives (CSRs).  
The platform uses a multi-agent orchestration architecture where specialized agents handle different domains such as transactions, policy status, and insurance knowledge, enabling fast and context-aware assistance for customer interactions.

---

## Features

- Multi-agent orchestration for domain-specific query handling  
- Specialized agents for transactions, policy status, and policy knowledge  
- MCP-based tool execution layer for secure data retrieval and actions  
- Hybrid semantic + keyword search using OpenSearch (Vector + BM25)  
- Persistent conversational memory and checkpointing  
- Scalable cloud-native deployment with observability and CI/CD pipelines

---

## Tech Stack

- **Backend:** Python, FastAPI  
- **AI/LLM:** AWS AI Models, Titan Embeddings  
- **Search:** AWS OpenSearch (Hybrid BM25 + Vector Search)  
- **Memory & Storage:** DynamoDB, S3  
- **Agent Framework:** FastMCP  
- **Infrastructure:** Docker, Kubernetes (EKS), Terraform  
- **CI/CD:** Jenkins
- **Monitoring:** Azure Monitor
- **Integration & Auth:** OAuth 2.0  
- **Cloud:** AWS

---

## Architecture

- Orchestrator agent routes CSR queries to specialized sub-agents  
- Each sub-agent owns its own MCP tool layer and domain context  
- Knowledge retrieval combines vector search with keyword-based ranking  
- Context and session memory are persisted for continuity across interactions

This project was developed for enterprise insurance support workflows and demonstrates scalable multi-agent AI orchestration patterns for real-time customer assistance.
