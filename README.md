# 💵💱💶 Currency Agent (ADK + A2A + MCP)

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-ADK-4285F4.svg)](https://github.com/google/adk-python)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

## 🎯 Executive Summary
The **Currency Agent** is a sophisticated architectural blueprint demonstrating the seamless orchestration of three cutting-edge AI standards: **Agent Development Kit (ADK)**, **Agent2Agent (A2A) protocol**, and the **Model Context Protocol (MCP)**. 

This agent serves as a high-performance currency conversion utility that bridges modern LLM reasoning with real-time financial data sources through standardized, interoperable protocols. It is designed for developers and enterprises building interconnected agent ecosystems where multi-vendor agents must communicate and collaborate.

---

## 🏗️ Technical Architecture
The system is built on a modular, decoupled stack that ensures high interoperability and ease of integration:

- **Orchestration (ADK)**: Uses `google-adk` (v1.0.0+) to manage the core agent logic, user session state, and tool invocation.
- **Interoperability (A2A)**: Implements the **Agent2Agent** protocol, allowing this agent to advertise its capabilities and be called by other agents across different platforms as a first-class citizen.
- **Context Connectivity (MCP)**: Leverages the **Model Context Protocol** to connect the LLM to a dedicated currency exchange server. This standardizes how the model "plugs in" to external data tools.

<img src="images/architecture.png" alt="Currency Agent Architecture" width="800"/>

---

## 🔄 Workflow Logic
1.  **Discovery**: The A2A server advertises the `currency_agent`'s capabilities to the ecosystem.
2.  **Request Handling**: An A2A client (or another agent) sends a conversion request (e.g., "Convert 100 USD to EUR").
3.  **Tool Invocation**: The ADK agent identifies the need for real-time data and calls the **MCP Tool** (`get_exchange_rate`).
4.  **Real-time Data Retrieval**: The MCP server queries the **Frankfurter API** and returns the latest exchange rate.
5.  **Synthesis**: The agent processes the result and returns a human-readable (or machine-parsable) response back through the A2A channel.

---

## 🤝 Platform Integrations

### **Gemini Enterprise & A2A**
By utilizing the A2A protocol, this agent is uniquely positioned for **Gemini Enterprise** environments. It can act as a specialized "micro-agent" that other enterprise agents can delegate currency-specific tasks to, ensuring a modular and maintainable AI strategy.

### **Model Context Protocol (MCP)**
The integration with MCP allows this agent to use a "USB-C for AI" approach. You can swap the underlying data source (e.g., from Frankfurter to Bloomberg or XE) simply by updating the MCP server, without modifying the core agent logic.

---

## 🔌 API & Local Deployment
The project is split into three main components that can be run independently:

### **1. MCP Server** (Data Provider)
```bash
uv run mcp-server/server.py
```

### **2. A2A Server** (Agent Provider)
```bash
uv run uvicorn currency_agent.agent:a2a_app --host localhost --port 10000
```

### **3. A2A Client** (Consumer)
```bash
uv run currency_agent/test_client.py
```

---

## 🚀 Getting Started

### **1. Installation**
```bash
# Clone and enter directory
git clone https://github.com/bdelph79/Currency-Agent.git
cd Currency-Agent

# Install dependencies
uv sync
```

### **2. Configuration**
Create a `.env` file with your credentials:
```env
GOOGLE_CLOUD_PROJECT=gemini-enterprise-496008
GOOGLE_CLOUD_LOCATION=us-east1
GOOGLE_CLOUD_STORAGE_BUCKET=currency-agent-496008
```

---

## 📝 Prerequisites Checklist
- [ ] **Google Cloud Project**: With Vertex AI API enabled.
- [ ] **Python 3.10+**: Managed by `uv`.
- [ ] **Authentication**: `gcloud auth application-default login`.

---
## Disclaimer
This agent sample is provided for illustrative purposes only. Users are responsible for any further development, testing, security hardening, and deployment of agents based on this sample.

---

## Global Prerequisites for All Projects

To deploy and run these agents, ensure you have the following set up:

1.  **Google Cloud Project**: An active GCP project with billing enabled.
2.  **Authentication**: 
    - Install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install).
    - Run `gcloud auth application-default login` to authenticate locally.
3.  **APIs Enabled**:
    - Vertex AI API (`aiplatform.googleapis.com`)
    - Cloud Storage API (`storage.googleapis.com`)
4.  **Environment Variables**: Create a `.env` file in the root of each project with the following:
    ```env
    GOOGLE_CLOUD_PROJECT=your-project-id
    GOOGLE_CLOUD_LOCATION=us-central1
    GOOGLE_CLOUD_STORAGE_BUCKET=your-bucket-name
    ```
5.  **Python Environment**: Python 3.10+ and [uv](https://docs.astral.sh/uv/getting-started/installation/) installed for dependency management.
