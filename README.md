# Smart-Academy-AI-Assistant
# 🎓 Smart Academy AI Assistant (RAG-Lite & Cost-Optimized)

An intelligent, domain-restricted customer support assistant built with **Python**, **Google Gemini API**, and **Gradio**. Designed to answer student and parent inquiries accurately based *only* on official academy data while minimizing API costs through response caching.

## 🚀 Key Engineering Features
- **Zero-Hallucination Guardrails:** Strict prompt engineering ensures the model relies exclusively on the provided knowledge base and escalates unknown queries to human support.
- **Cost & Latency Optimization (Caching):** Implements an in-memory caching mechanism that serves repeated inquiries instantaneously with zero API token consumption.
- **Interactive Web UI:** Built with `Gradio` for seamless user interaction and secure API key handling.
- • Defensive Input Validation & Privacy: Automatically detects scanned/image-only PDFs to prevent hallucinations and enforces strict data minimization without storing user API keys.


## 🛠️ Tech Stack
- **Language:** Python 3
- **LLM SDK:** `google-genai` (`gemini-2.5-flash`)
- **Frontend UI:** `Gradio`

## ⚙️ How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Install dependencies:
   ```bash
   pip install -q -U gradio google-genai
   ```
3. Run the application:
   ```bash
   python app.py
   ```
