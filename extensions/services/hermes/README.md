# ODS Hermes - DC AIOps Service

Autonomous AI Agent service for **Data Center CBN BRIN Cibinong** operations, powered by ODS and Chelon Engine.

## 🤖 Overview

Hermes acts as the "brain" for Data Center operators. It integrates real-time telemetry from Chelon Engine and operational knowledge from a Vector Database (Qdrant) to provide diagnostic insights, SOP recommendations, and automated reporting.

## 🔌 Integration Architecture

### 1. MCP 2.0 (Model Context Protocol)
Hermes utilizes a dedicated MCP server (`mcp_chelon_server.py`) to bridge the gap between Large Language Models and DC infrastructure.
- **Real-time Data:** Fetches live predictions and host details from Chelon Engine.
- **Zabbix History:** Directly queries Zabbix API for deep historical correlation.
- **Knowledge Retrieval:** Queries Qdrant for ASHRAE standards and internal SOPs.

### 2. Available Tools
- `get_all_predictions`: Summary of all 64 DC devices.
- `get_host_detail`: Deep dive into a specific host (anomalies, sensors, root cause).
- `get_thermal_correlation`: Numerical analysis of heat vs. load.
- `search_aiops_knowledge`: RAG-based technical reference search.

## 📚 Knowledge Base (RAG)
- **Model:** BAAI/bge-base-en-v1.5 embeddings.
- **Database:** Qdrant.
- **Content:** ASHRAE thermal guidelines, UPS battery maintenance SOPs, Mikrotik/Cisco manual references, and DC topology maps.

## 🚀 Usage & Implementation

### Deployment within ODS
This service is designed to run as an extension within the ODS (Open Data Stack) platform.
1. Ensure Chelon Engine is accessible at `CHELON_API_URL`.
2. Configure `manifest.yaml` for service discovery.
3. Start via ODS Compose:
   ```bash
   ./ods-cli start hermes
   ```

### Interaction
Operators can interact with Hermes via:
- **ODS Dashboard:** Chat interface with visual cards for DC status.
- **Hermes CLI:** Direct command-line diagnostic queries.
- **Telegram:** Integrated alerting and query interface.

---
© 2026 ddt-mmt | Data Center CBN BRIN Cibinong
