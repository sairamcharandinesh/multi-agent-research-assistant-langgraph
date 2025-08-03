# Multi-Agent Research Assistant

A collaborative **agent-to-agent (A2A)** system built with **LangChain** and **LangGraph** that produces structured research reports through coordinated agents.

![LangGraph architecture](assets/research_graph.png)

## Project structure

```
multi_agent_researcher/
├── assets/           # Graph visualizations
├── .env
├── requirements.txt
├── prompts.py
├── agents.py
├── graph.py
├── visualize_graph.py
├── app.py
└── README.md
```

## Installation

### Prerequisites

- Python 3.9+
- pip
- (Optional) Graphviz for workflow visualization

### 1. Project directory

```bash
mkdir multi_agent_researcher
cd multi_agent_researcher
```

### 2. Dependencies

```bash
pip install -r requirements.txt
```

### 3. Environment variables

Create a `.env` in the project root:

```bash
# Together AI: https://www.together.ai/
TOGETHER_API_KEY=your_together_api_key_here

# Tavily: https://tavily.com/
TAVILY_API_KEY=your_tavily_api_key_here
```

### 4. Graphviz (optional)

- **Ubuntu/Debian:** `sudo apt-get install graphviz graphviz-dev`
- **macOS:** `brew install graphviz`
- **Windows:** `choco install graphviz`

## Usage

### Visualize the workflow (optional)

```bash
python visualize_graph.py
```

This writes the agent graph to `assets/research_graph.png`.

### Run the Streamlit app

```bash
streamlit run app.py
```

Open **http://localhost:8501** in your browser.

## How it works

Four agents cooperate in a LangGraph workflow:

1. **Supervisor** — Coordinates the workflow and delegates tasks.
2. **Researcher** — Uses the Tavily API to search the web and collect information.
3. **Writer** — Drafts and revises the research report from the findings.
4. **Critiquer** — Reviews drafts and approves or requests changes.

### Workflow

```
Start → Supervisor → Researcher → Supervisor → Writer → Critiquer → Supervisor
                ↑                                                        ↓
                └────────────────── (loop until approved) ──────────────┘
```

## Troubleshooting

**Import errors:** Reinstall with `pip install -r requirements.txt --upgrade`.

**API keys:** Ensure `.env` is in the project root, keys are valid, and there are no extra spaces.

**Together AI:** The app uses Together’s OpenAI-compatible endpoint; check credits and network access.

**Graphviz:** Optional; the app runs without it. Install only if you need `visualize_graph.py`.
