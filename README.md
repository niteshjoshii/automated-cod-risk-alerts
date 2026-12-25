# COD & NDR AI Automation Agent (n8n + Gemini)

An event-driven, closed-loop automation pipeline built with **n8n**, **Google Gemini**, **Qdrant Vector Store**, **Telegram Bot API**, and **Google Sheets** to reduce Cash-on-Delivery (COD) Return-to-Origin (RTO) risk and recover Non-Delivery Report (NDR) failures automatically.

## Architecture
- Full architecture diagram: [`agent_architecture.pdf`](cod-ndr-agent/agent_architecture.pdf)

## Repository Structure
```text
cod-ndr-agent/
├── Project_Demo/
│   ├── 01.png
│   ├── 02.png
│   ├── 03.png
│   ├── 04.png
│   └── 05.png
├── workflows/
│   └── (*.json workflow exports)
├── agent_architecture.pdf
└── README.md
```

## Workflows & Previews

### 1. RAG Ingestion
Ingests policy and context data into the Qdrant Vector Store.
![01 RAG Ingestion](cod-ndr-agent/Project_Demo/01.png)

### 2. COD Shield Orchestrator
Receives incoming order and NDR events via Webhook/Form and routes them based on `event_type` (`NEW_ORDER` vs `NDR_FAILED`).
![02 COD Shield Orchestrator](cod-ndr-agent/Project_Demo/02.png)

### 3. Risk Scoring Agent
Uses Gemini + Structured Output Parser to score COD order risk (`LOW`, `MEDIUM`, `HIGH`), logs orders to Google Sheets, and triggers Telegram confirmation alerts for Medium/High risk orders.
![03 Risk Scoring Agent](cod-ndr-agent/Project_Demo/03.png)

### 4. NDR Recovery
Handles failed delivery (`NDR_FAILED`) events, logs `NDR_RECEIVED` status to Google Sheets, and sends automated recovery messages via Telegram.
![04 NDR Recovery](cod-ndr-agent/Project_Demo/04.png)

### 5. Telegram Reply Updater
Central closed-loop reply handler. Uses `Telegram Trigger` + regex to extract `order_id` from replies, fetches current order context from Google Sheets, analyzes customer intent (including Hinglish replies) with Gemini, and updates Google Sheets in-place (`READY_TO_SHIP` / `DELIVERY_RETRY` / `CANCEL_OR_MANUAL_REVIEW` / `RTO_INITIATED`).
![05 Telegram Reply Updater](cod-ndr-agent/Project_Demo/05.png)

## Tech Stack
- **Orchestration:** n8n (Event-driven webhooks & sub-workflows)
- **AI / LLM:** Google Gemini (`Basic LLM Chain` & `Structured Output Parser`)
- **Vector DB:** Qdrant (RAG ingestion)
- **Database / Tracking:** Google Sheets
- **Messaging:** Telegram Bot API

## How to Import & Run
1. Import all `.json` workflow files from `workflows/` into your n8n instance.
2. Connect your own credentials for **Google Gemini**, **Google Sheets**, **Telegram Bot**, and **Qdrant**.
3. Update the Google Sheet document ID and sheet name in all Google Sheets nodes.
4. Activate workflows `02` through `05`.
5. Send a test `NEW_ORDER` or `NDR_FAILED` payload to your production webhook URL.

## Author
**Nitesh Joshi** — [GitHub](https://github.com/niteshjoshii)
