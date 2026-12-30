# 🤖 Agentic AI Chatbot

An end-to-end agentic AI application built with **LangGraph**, **LangChain**, **Groq** and **Streamlit**. Pick a model and a use case in the sidebar, and the app builds and runs the matching LangGraph workflow.

## Features

| Use case | What it does | API keys needed |
| --- | --- | --- |
| **Basic Chatbot** | Answers a message directly with the selected Groq-hosted model | Groq |
| **Chatbot with Web** | Lets the model call Tavily web search when it needs current information | Groq, Tavily |
| **AI News** | Fetches daily, weekly or monthly AI news, summarizes it and saves it as Markdown | Groq, Tavily |

## How It Works

Each use case is a separate LangGraph graph, defined in `graph_builder.py`.

**Basic Chatbot**

```mermaid
graph LR
    S([START]) --> C[chatbot] --> E([END])
```

**Chatbot with Web**

```mermaid
graph LR
    S([START]) --> C[chatbot]
    C -->|tool call| T[tools]
    T --> C
    C -->|final answer| E([END])
```

**AI News**

```mermaid
graph LR
    S([START]) --> F[fetch_news] --> M[summarize_news] --> R[save_result] --> E([END])
```

## Tech Stack

- **Python** (developed with 3.12)
- **LangGraph**: graph-based workflow orchestration
- **LangChain**: prompts, messages and tool integration
- **Groq**: LLM inference
- **Tavily**: web and news search
- **Streamlit**: user interface

## Getting Started

### Prerequisites

- Python 3.12
- A [Groq API key](https://console.groq.com/keys)
- A [Tavily API key](https://app.tavily.com/home), for the web search and AI news use cases

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/SamarPSingh/Agentic-Chatbot.git
   cd Agentic-Chatbot
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv

   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1

   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Run the App

Run this from the project root, because the app uses relative file paths:

```bash
streamlit run app.py
```

Streamlit serves the app at `http://localhost:8501` by default.

## Usage

1. Select a model and enter your Groq API key in the sidebar.
2. Select a use case. Enter your Tavily API key if prompted.
3. For the chatbots, type a message in the chat box. For **AI News**, choose a time frame and click **Fetch Latest AI News**.

News summaries are saved to `src/AINews/<timeframe>_summary.md`. Fetching the same time frame again overwrites the previous file.

## Project Structure

```text
Agentic-Chatbot/
├── app.py                        # Entry point
├── requirements.txt
└── src/
    ├── AINews/                   # Generated news summaries
    └── langgraphagenticai/
        ├── main.py               # Connects the UI, model and graph
        ├── LLMS/
        │   └── groqllm.py        # Groq model setup
        ├── graph/
        │   └── graph_builder.py  # Graph for each use case
        ├── nodes/
        │   ├── basic_chatbot_node.py
        │   ├── chatbot_with_Tool_node.py
        │   └── ai_news_node.py
        ├── state/
        │   └── state.py          # Shared graph state
        ├── tools/
        │   └── search_tool.py    # Tavily search tool
        └── ui/
            ├── uiconfigfile.py   # Configuration reader
            └── streamlitui/
                ├── loadui.py         # Sidebar and inputs
                ├── display_result.py # Result rendering
                └── uiconfigfile.ini  # Title, models and use cases
```

## Configuration

The page title, model list and use case list live in `src/langgraphagenticai/ui/streamlitui/uiconfigfile.ini`. To offer another Groq chat model, add its ID to `GROQ_MODEL_OPTIONS`, separated by a comma and a space.

A new use case also needs a graph in `graph_builder.py` and display handling in `display_result.py`.

## Current Limitations

- Each message is handled independently; conversation history is not kept between messages.
- `whisper-large-v3` appears in the model list but is a speech-to-text model, so it does not work for chat. Choose one of the other models.

## Author

**Samar** ([@SamarPSingh](https://github.com/SamarPSingh))
