# 📝 Blog Generation Crew

An AI-powered multi-agent blog generation system built with [CrewAI](https://www.crewai.com/). This project uses a hierarchical team of AI agents — a **researcher**, a **writer**, and a **reviewer** — orchestrated by a **team leader**, to automatically produce well-researched, fun, and engaging blog posts on any given topic.

---

## ✨ Features

- 🔍 **Automated Research** — A dedicated research agent scours the web for facts, trends, and statistics on the given topic.
- ✍️ **Blog Writing** — A writing agent crafts an engaging, emoji-rich blog with real-life analogies aimed at a younger audience.
- 📋 **Blog Review** — A review agent evaluates the blog for quality, tone, and readability, providing constructive feedback.
- 🧑‍💼 **Hierarchical Management** — A team leader agent delegates tasks and coordinates the entire workflow.
- 📄 **Markdown Output** — The final blog is saved as a clean Markdown file (`blog.md`).

---

## 📁 Project Structure

```
Blog-Generation-Crew/
├── .env.example                          # Environment variable template
├── .gitignore
├── pyproject.toml                        # Project metadata and dependencies
├── uv.lock                              # Dependency lock file
├── blog.md                              # Generated blog output
├── knowledge/
│   └── user_preference.txt              # User preferences for personalization
└── src/
    └── blog_generation_crew/
        ├── __init__.py
        ├── main.py                      # Entry point — kicks off the crew
        ��── crew.py                      # Crew, agent, and task definitions
        ├── config/
        │   ├── agents.yaml              # Agent roles, goals, and backstories
        │   └── tasks.yaml               # Task descriptions and expected outputs
        └── tools/
            ├── __init__.py
            └── custom_tool.py           # Custom tool template
```

---

## 🤖 Agents

| Agent | Role | Description |
|---|---|---|
| **Team Leader** | Manager | Oversees the entire workflow, delegates tasks to the research, writing, and review agents. |
| **Research Agent** | Researcher | Searches the web using the Serper API and compiles key facts into a structured research report. |
| **Blog Writing Agent** | Writer | Writes an engaging, emoji-filled blog post with real-life analogies based on the research. |
| **Blog Review Agent** | Reviewer | Reviews the blog for simplicity, fun tone, and quality; provides actionable feedback. |

---

## 🛠️ Prerequisites

- **Python** 3.10 – 3.13
- **[uv](https://docs.astral.sh/uv/)** (recommended) or **pip** for package management
- **API Keys:**
  - [OpenAI API Key](https://platform.openai.com/api-keys) — for the LLM powering the agents
  - [Serper API Key](https://serper.dev/) — for web search capabilities

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/imdwnyn/Blog-Generation-Crew.git
cd Blog-Generation-Crew
```

### 2. Set Up Environment Variables

Copy the example env file and fill in your API keys:

```bash
cp .env.example .env
```

Edit `.env` with your keys:

```dotenv
MODEL=gpt-4o-mini
OPENAI_API_KEY=your_openai_api_key_here
SERPER_API_KEY=your_serper_api_key_here
```

### 3. Install Dependencies

Using **uv** (recommended):

```bash
uv sync
```

Or using **pip**:

```bash
pip install -e .
```

### 4. Run the Crew

```bash
crewai run
```

The generated blog will be saved to `blog.md` in the project root.

---

## ⚙️ Configuration

### Changing the Topic

Edit the `topic` input in `src/blog_generation_crew/main.py`:

```python
inputs = {
    'topic': 'Your desired topic here',
}
```

### Customizing Agents

Modify agent roles, goals, and backstories in `src/blog_generation_crew/config/agents.yaml`.

### Customizing Tasks

Modify task descriptions and expected outputs in `src/blog_generation_crew/config/tasks.yaml`.

### User Preferences

Update `knowledge/user_preference.txt` to personalize the crew's behavior with user-specific context.

---

## 📖 Example Output

Running the crew with the topic *"Need for experimentation in Data Science"* produces a Markdown blog (`blog.md`) that includes:

- 🧪 Fun facts about experimentation in data science
- 🍪 Real-life analogies (e.g., baking cookies, mixing paint)
- 🎮 Relatable references for a younger audience
- 📊 Data-driven insights and statistics

---

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| [CrewAI](https://www.crewai.com/) | Multi-agent orchestration framework |
| [CrewAI Tools](https://github.com/crewAIInc/crewAI-tools) | Tool integrations (Serper web search) |
| [OpenAI GPT-4o-mini](https://platform.openai.com/) | LLM powering the agents |
| [Serper API](https://serper.dev/) | Google Search API for web research |
| [Hatchling](https://hatch.pypa.io/) | Python build backend |

---

## 🐛 Troubleshooting

| Issue | Solution |
|---|---|
| `403 Forbidden` from Serper API | Verify your `SERPER_API_KEY` is valid and has remaining credits at [serper.dev/dashboard](https://serper.dev/dashboard). |
| `OPENAI_API_KEY` errors | Ensure the key is set correctly in your `.env` file with no extra quotes or spaces. |
| Module not found errors | Run `uv sync` or `pip install -e .` to install dependencies. |
| Python version errors | This project requires Python ≥ 3.10 and < 3.14. |

---

## 📜 License

This project does not currently specify a license. Please contact the repository owner for usage terms.

---

## 🙌 Acknowledgments

- [CrewAI](https://www.crewai.com/) — for the multi-agent AI framework
- [Serper](https://serper.dev/) — for the web search API
- [OpenAI](https://openai.com/) — for the language model