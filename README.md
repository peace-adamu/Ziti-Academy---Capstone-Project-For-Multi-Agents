# AI-Powered Milling Machine Fault Diagnosis System

<img width="1536" height="1024" alt="ziti logo" src="https://github.com/user-attachments/assets/a6bcb82a-5773-4d52-9280-0e2ab123d119" />


## Capstone Project – Azure AI Foundry Program

### Author: Peace Adamu
### Model Deployment: GPT-4o
### Duration: October 2025

##  Project Overview

This project demonstrates how Azure AI Foundry can be used to build a multi-agent AI system for diagnosing machine faults from real-time sensor data.
The system integrates:

-  Multi-agent orchestration (Fault → Retriever → Fix → Report)

-  Retrieval-Augmented Generation (RAG) for case-based reasoning

-  Low-code tools via Azure AI Foundry Studio

- Monitoring and evaluation using Azure Application Insights

-  Problem Statement

Manual diagnosis of milling machine failures often leads to delays, inconsistent results, and increased downtime.
This project automates fault detection and maintenance recommendation using Azure AI Agents.

##  Dataset

Source: Kaggle – Milling Machine Condition Monitoring Dataset

##### Feature	Description
- Air Temperature (°C)	Ambient environment temperature
- Process Temperature (°C)	Temperature during cutting process
- Rotational Speed (RPM)	Spindle rotation speed
- Torque (Nm)	Load on cutting tool
- Tool Wear (seconds)	Time since last tool change
- Failure Type	No Failure, Power, Tool Wear, Overheating, Mechanical, Random
- Example Sensor Input
  - Air Temp 
  - Process Temp 
- Rotational Speed
- Torque
- Tool Wear

## Multi-Agent Design

The solution uses five coordinated agents, each responsible for a specific stage of the diagnosis process.

#### Agent	Description
## 🧠 Multi-Agent System Overview

| Agent | Description |
|:------|:-------------|
| 🟢 **Fault Classification Agent** | Identifies the type of fault from sensor readings. |
| 🔵 **Case Retriever Agent** | Uses RAG to find top 3 similar past cases from the vector index. |
| 🟠 **Fix Advisor Agent** | Suggests possible fixes ranked by effectiveness. |
| 🟣 **Reporting Agent** | Summarizes diagnosis into a structured report. |
| ⚙️ **Coordinator Agent** | Orchestrates the workflow (Fault → Retriever → Fix → Report). |




<img width="1600" height="828" alt="ziti1" src="https://github.com/user-attachments/assets/ebc1f1d8-b113-48a7-93a0-b303cf67fc23" />

<img width="1588" height="774" alt="ziti2" src="https://github.com/user-attachments/assets/07f7c1a8-cdae-43e5-8cd0-024edf6d76f7" />

<img width="1590" height="533" alt="Agents" src="https://github.com/user-attachments/assets/fc098b90-993a-4fe9-bfe1-7b7015666366" />



Each agent is created, configured, and connected through the Foundry visual interface.


## Retrieval-Augmented Generation (RAG)

The Case Retriever Agent connects to a vector index (milling_cases_index) created from historical fault cases.
This allows the system to ground recommendations in real-world examples.



The knowledge base used for fault retrieval in Azure AI Foundry.

#### Example Output
Technician Fault Report
- 1️ Fault Classification: Tool Wear Failure
- 2️⃣ Similar Past Cases:
   - Case 1: Tool wear with torque 33 Nm, wear time 2173 s
   - Case 2: Tool wear with process temp 72°C
- 3️⃣ Recommended Fixes:
   - Replace tool immediately
   - Recalibrate spindle torque sensor
- 4️⃣ Summary & Next Steps:
   - Perform maintenance within 24 hours

<img width="1593" height="602" alt="with" src="https://github.com/user-attachments/assets/8e9197ad-a2a1-40da-b0d4-4a6c867abfbb" />

<img width="1586" height="604" alt="with2" src="https://github.com/user-attachments/assets/e06d6ec0-2a2f-45c1-943c-4470bedacfb8" />


## Implementation
- Tools & Frameworks

- Azure AI Foundry Studio – Agent creation and orchestration

- Model(GPT-4o) – Core reasoning engine

- Azure AI Vector Index – Knowledge base for RAG

- Python SDK – Workflow automation

- Azure Monitor / Application Insights – Monitoring and evaluation

## Environment Setup
```
  - git clone https://github.com/yourusername/milling-fault-diagnosis.git
  - cd milling-fault-diagnosis
  - pip install -r requirements.txt


.env File:

PROJECT_ENDPOINT=https://padamu-6806-resource.services.ai.azure.com/api/projects/padamu-6806
MODEL_DEPLOYMENT_NAME=gpt-4o
APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=db21d449-eead-41e9-932f-bb2e10bd4b60;IngestionEndpoint=https://westeurope-0.in.applicationinsights.azure.com/


Run:

python agents.py

```

##  Monitoring & Evaluation

Monitoring is enabled via Azure Application Insights, connected using the Instrumentation Key.
It tracks latency, agent execution time, and performance metrics.

<img width="1596" height="716" alt="metric" src="https://github.com/user-attachments/assets/03851f78-dadb-4432-b3d2-81ab472c8b88" />

<img width="1590" height="777" alt="latency" src="https://github.com/user-attachments/assets/c416a67d-4345-44ee-889e-7d5dce36bd38" />

Shows live metrics, latency, and traces for multi-agent runs.

<img width="1591" height="782" alt="kno" src="https://github.com/user-attachments/assets/95000f0a-8a82-4ebf-88af-7b8987f8c39c" />

<img width="1577" height="781" alt="eval" src="https://github.com/user-attachments/assets/43c89ec7-4b80-4797-a373-8044ada1f429" />


##  Results

✅ Multi-agent system performs complete fault diagnosis pipeline
✅ Reports generated automatically and saved locally
✅ RAG improves context-aware fault recommendations
✅ Monitoring tracks each pipeline execution end-to-end

## Future Enhancements

- Real-time IoT integration via Azure IoT Hub

- Chat interface using Power Virtual Agents

- Automated maintenance scheduling through Power Automate


 ## Project Demonstration

🎥 Demo Video (7–10 minutes) covers:

- Problem description and dataset

- Agent creation and connections

- Live workflow demo

- Monitoring and evaluation insights



## 🎬 Demo & Walkthrough

Watch the walkthrough of the **Milling Machine Multi-Agent Fault Diagnosis System** below 👇  

[![Watch Demo Video](https://img.shields.io/badge/▶️%20Watch%20Demo%20Video-blue?style=for-the-badge)](https://drive.google.com/file/d/1EL_rhuinGmu30MD3d7BTMK4j5DsFwH9N/view?usp=sharing)




## Key Learnings

- Building multi-agent workflows with Azure AI Foundry

- Applying Retrieval-Augmented Generation (RAG)

- Integrating monitoring and evaluation using Application Insights

- Deploying AI solutions in low-code environments
