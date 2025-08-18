# 🤖 AI Agent with FastAPI & Streamlit

This is a **beginner-friendly guide to building an AI Agent** using **FastAPI** for the backend and **Streamlit** for the frontend.  
The goal is to keep things simple while showing how to create, deploy, and interact with an AI-powered agent.

## ✨ Features  
- Backend powered by **FastAPI**  
- Interactive UI built with **Streamlit**  
- Environment variables handled via `.env`  
- Lightweight, easy-to-extend structure  

## 📂 Project Structure 
```
ai_agent_fastapi/
├── ai_agent.py      # Core AI agent logic
├── backend.py       # FastAPI server setup
├── frontend.py      # Streamlit UI
├── .env            # Store API keys here
└── Pipfile         # Dependency management
```

## ⚙️ Installation & Setup  

### 1. Clone the repo
```bash
git clone https://github.com/Yeiad-Explore/ai_agent_fastapi.git
cd ai_agent_fastapi
```

### 2. Install dependencies (using Pipenv)
```bash
pip install pipenv
pipenv install
```

### 3. Set up environment variables
Create a `.env` file and add your keys:
```env
OPENAI_API_KEY=your_api_key_here
GROQ_API_KEY=your_api_key_here
```

### 4. Run the backend
```bash
python backend.py
```

### 5. Run the frontend
```bash
streamlit run frontend.py
```

## 🎯 Usage

- Open the Streamlit UI in your browser
- Interact with the AI agent (ask questions, test workflows, etc.)
- Extend with your own tools, APIs, or workflows

## 🚀 Perfect for:
- Learning AI agent development
- Prototyping AI applications
- Understanding FastAPI + Streamlit integration
- Building your first AI-powered tool

---

⭐ **Star the repo** if you find it helpful for your AI journey!