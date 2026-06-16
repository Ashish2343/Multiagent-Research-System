
# Multi-Agent Research System
 
A multi-agent research pipeline that searches the web, scrapes sources, writes a structured report, and critiques it — fully automated.
 
---
 
## How It Works
 
Four agents run in sequence, each handing off to the next:
 
```
Search Agent → Reader Agent → Writer Chain → Critic Chain
```
 
| Step | Agent | What it does |
|------|-------|-------------|
| 1 | **Search Agent** | Queries the web via Tavily and returns titles, URLs, and snippets |
| 2 | **Reader Agent** | Scrapes the top URL for deeper content |
| 3 | **Writer Chain** | Drafts a structured report (intro, findings, conclusion, sources) |
| 4 | **Critic Chain** | Reviews the report and gives a score, strengths, and improvements |
 
---
 
## Tech Stack
 
- **LangGraph** — agent orchestration via `create_react_agent`
- **LangChain** — LCEL chains for writer and critic
- **Groq** — LLM inference (`llama-3.3-70b-versatile`)
- **Tavily** — web search API
- **BeautifulSoup** — URL scraping
- **uv** — dependency management
---
 
## Project Structure
 
```
Multi-Agent-System/
├── AI-Research-Agent/
│   ├── agents.py       # Agent & chain definitions
│   ├── pipeline.py     # Pipeline logic (terminal)
│   ├── tools.py        # web_search & scrape_url tools
├── main.py
├── pyproject.toml
└── requirements.txt
```
 
---
 
## Setup
 
**1. Clone and install dependencies**
```bash
git clone https://github.com/Ashish2343/Multiagent-Research-System
cd Multi-Agent-System
uv pip install -r requirements.txt
```
 
**2. Set environment variables**
 
Create a `.env` file in the project root:
```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```
 
**3. Run**
 
Terminal mode:
```bash
python main.py
```
 
---
 
## Get API Keys
 
- **Groq** — [console.groq.com](https://console.groq.com) (free)
- **Tavily** — [app.tavily.com](https://app.tavily.com) (free tier available)