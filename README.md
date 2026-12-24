# 🎓 Smart Academy AI Assistant (Cost-Optimized RAG)

A domain-restricted support assistant built with **Python**, **Google Gemini**, and **Gradio** . It resolves student and parent questions using official academy records while cutting token expenses via local caching .

## 🚀 Core Capabilities

- **Strict Grounding:** Prompt boundaries force responses to rely solely on verified documents, forwarding unknown topics to human staff .
- **Response Caching:** Stores frequent answers in memory to eliminate redundant API calls and speed up replies .
- **Gradio Interface:** Provides a clean web portal for chatting and safely entering API credentials 
- **Privacy & Input Checks:** Flags image-only PDFs to avoid fabricated answers and never saves user keys 

## 🛠 Tech Stack

- **Language:** Python 3
- **AI Model:** Gemini 2.5 Flash (`google-genai`) 
- **UI Framework:** Gradio 

## ⚙ Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Smart-Academy-AI-Assistant

2. Install required packages:bash
pip install -r requirements.txt

3. Launch the notebook:
Open Smart_Academy_AI_Assistant.ipynb in Jupyter Notebook or Google Colab and run all cells sequentially.


