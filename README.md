# othman-s-Projact-
[README.md](https://github.com/user-attachments/files/35729297/README.md)
Darb — Fares & Refunds Assistant

Capstone project — Developing Generative AI Solutions (AE-203) · SDAIA Academy

Course materials: SDAIAAcademy/ae-203 · SDAIA

Overview

A bilingual (Arabic/English) customer-service assistant for Darb metro and bus. It answers questions about fares, concessions, delays and cancellations, checks refund eligibility, and prepares complaint tickets.

Key Features
RAG over active policies: semantic search over Darb's in-force policies (P01–P05, P12, P13) using Chroma and multilingual MiniLM embeddings. Every answer must cite its source section (e.g. [P05.1]), otherwise the assistant abstains.
Structured extraction: converts a rider's message into typed fields (category, route, date, whether the delay was announced, etc.) with Pydantic.
Function calling: get_trip_status and create_ticket tools connected to the official Darb services.
Refund eligibility computed in Python, never by the LLM: decisions follow policies P03 and P04. If information is missing, the result is None instead of a guess.
Safety: PII masking, prompt-injection filtering, and ticket creation only after explicit user confirmation.
Evaluation: 15 refund-rule test cases, a golden dataset scored with an LLM judge plus citation checks, and a comparison of retrieval depth k=2 vs k=4.
Chat interface: Gradio UI with a "Confirm complaint ticket" button.

⚠️ Educational demo using synthetic data. Do not enter personal information.

How to Use
Open Darb_Fares_Refunds_Capstone.ipynb in Google Colab.
Create an API key in the Groq Console and add it in Colab under Secrets (🔑) as GROQ_API_KEY, with notebook access enabled.
Run all cells in order (Runtime ▸ Run all). The notebook will:
install dependencies and clone SDAIAAcademy/ae-203, which provides the darb module and services;
connect to openai/gpt-oss-120b through Groq;
build the RAG index, tools, agent and evaluation;
launch the Gradio app.
Chat with the assistant, for example:
Do students get a discount?
Check M2 on 2026-11-01
Can I get a refund for a delay on M2 on 2026-11-01? It was not announced in advance.
To file a complaint, submit the full request (route + date + request to open a ticket), review the reply, then click Confirm complaint ticket.

[https://academy.sdaia.gov.sa/
sdaia.gov.sa](https://sdaia.gov.sa/ar/Sectors/BuildingCapacity/academy/Pages/default.aspx)
