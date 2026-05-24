# Personal Finance Assistant

A personal financial chatbot built with **LangChain**, **CrewAI**, and **Streamlit**, using the **free Groq API**.

## Features

- **Quick chat (LangChain)**: Fast answers via `ChatGroq`
- **Deep advice (CrewAI)**: Three agents — Advisor, Planner, and Coach — with LangChain finance tools
- **Finance tools**: Budget summary, savings projection, debt payoff estimate
- **Streamlit UI**: Chat interface with example prompts

## Setup

### 1. Get a free Groq API key

1. Sign up at [console.groq.com](https://console.groq.com)
2. Create an API key at [console.groq.com/keys](https://console.groq.com/keys)

### 2. Install dependencies

```bash
cd personal_finance_agent
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure API key

Copy `.env.example` to `.env` and add your key:

```bash
copy .env.example .env
```

Edit `.env`:

```
GROQ_API_KEY=your_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

You can also enter the key in the Streamlit sidebar (session only).

### 4. Run the app

```bash
streamlit run app.py
```

Open the URL shown in the terminal (usually `http://localhost:8501`).

## Project structure

```
personal_finance_agent/
├── app.py                 # Streamlit UI
├── agents/
│   └── finance_crew.py    # CrewAI multi-agent crew
├── chains/
│   └── chat_chain.py      # LangChain Groq chat
├── tools/
│   └── finance_tools.py   # LangChain @tool calculators
├── config/
│   └── settings.py        # API key and model settings
├── requirements.txt
├── .env.example
└── README.md
```

## Disclaimer

This app provides **educational information only**. It is not professional financial, tax, or legal advice.
