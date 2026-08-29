# 🤖 RAG Email Customer Support Agent

An event-driven automated email support agent powered by **n8n**, **Google Gemini**, **Supabase (pgvector)**, and **OpenAI Embeddings**. 

This workflow automatically fetches new customer emails, queries a company knowledge base using Retrieval-Augmented Generation (RAG), drafts an accurate response, and pauses for human approval before sending.

---

## 🌟 Key Features

* **Automated Ingestion:** Checks Gmail every minute for unread customer support emails.
* **Clean Data Extraction:** Strips out email headers, signatures, and old thread histories to focus strictly on the new message.
* **RAG-Powered Retrieval:** Queries a vector database built on top of company documents (`WANDERLUST TRAVEL.pdf`) to give grounded, accurate answers.
* **Zero-Hallucination Prompting:** Instructed to escalate to a human specialist if the knowledge base does not contain enough information.
* **Human-in-the-Loop (HITL) Gate:** Saves the response as a Gmail draft and emails an internal team member with interactive webhook links to **Approve & Send** or **Reject**.
* **Graceful Fallbacks:** If rejected, it immediately alerts the support team to step in and handle the draft manually.

---

## 🛠️ Tech Stack & Integrations

* **Orchestration:** [n8n](https://n8n.io/)
* **LLM Engine:** Google Gemini (`gemini-3.1-flash-lite-preview`)
* **Embeddings:** OpenAI Embeddings (`text-embedding-3-small` / standard model)
* **Vector Database:** Supabase (`pgvector`)
* **Document Source:** Google Drive (PDF loader)
* **Email & Communication:** Gmail API

---

## 🚀 How It Works

### 1. Knowledge Ingestion Pipeline
1. Run manually via **When clicking Execute workflow**.
2. Downloads the reference document (e.g., `WANDERLUST TRAVEL.pdf`) from **Google Drive**.
3. Loads and chunks the document using **Default Data Loader** (PDF loader mode).
4. Generates vector representations using **OpenAI Embeddings** and stores them in the `documents` table in **Supabase**.

### 2. Support Request Processing & RAG Loop
1. **Gmail Trigger** polls every minute for unread emails in the `INBOX`.
2. **Extract & Clean Email** sanitizes the payload, extracting customer details, email body, thread ID, and message ID.
3. **AI Support Agent** receives the query and uses **Supabase Vector Store1** (`retrieve-as-tool`) to search relevant policy snippets.
4. **Format Draft Reply** formats the newly generated message above the customer's original text.

### 3. Human Approval Gate
1. **Gmail: Save Draft** creates an active thread draft inside Gmail.
2. **Gmail: Send Approval Request** sends an HTML email to an internal reviewer with two links: `Approve & Send` and `Reject`.
3. **Wait for Human Approval** pauses the workflow execution via webhooks.
4. **Approved? (IF Node)**:
   * **If Approved (`true`):** Sends the draft directly to the customer via **Gmail: Send Reply to Customer**.
   * **If Rejected (`false`):** Sends an alert to the team via **Gmail: Notify Team of Rejection** so a human agent can edit the draft manually.
5. **Log Outcome** logs the final execution status (`sent` or `rejected`) along with a timestamp.

---

## 📋 System Setup & Prerequisites

Before importing this n8n workflow, make sure you have configured:

1. **n8n Instance:** Running locally or hosted.
2. **Gmail API Credentials:** Configured with read, draft, and send permissions.
3. **Google Gemini API Key:** Connected inside n8n.
4. **OpenAI API Key:** Configured for embedding generation.
5. **Supabase Database:** Created with the `pgvector` extension and a target table named `documents`.
6. **Google Drive Credentials:** With access to your source PDF documents.

---

## ⚙️ How to Deploy

1. Clone this repository.
2. Open your n8n canvas and import `workflow.json`.
3. Update environment variables and credentials for:
   * Gmail OAuth2
   * Google Gemini / PaLM API
   * OpenAI API
   * Supabase API
   * Google Drive OAuth2
4. Replace placeholder values in nodes:
   * Set `REVIEWER_EMAIL@company.com` in **Gmail: Send Approval Request**.
   * Set `SUPPORT_TEAM@company.com` in **Gmail: Notify Team of Rejection**.
   * Update `YOUR_N8N_HOST` with your n8n webhook URL.
5. Run the Knowledge Ingestion sub-workflow once to populate your Supabase vector store.
6. Activate the workflow! 🎉

---

## 📌 Edge Cases & Limitations

* **Semantics & Hallucinations:** While strict safety prompts are applied, LLMs may still misinterpret edge cases. The Human-in-the-Loop step ensures non-factual drafts are caught before sending.
* **Knowledge Recency:** Up-to-date answers require periodically re-ingesting modified documents into Supabase.
* **Complex Multi-Part Queries:** Highly complex emails containing multiple unrelated inquiries may require manual human escalation.
