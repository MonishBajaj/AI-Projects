# Deep Research Multi-Agent

A command-line research assistant that turns a question into a Markdown report with sources. It uses smolagents to coordinate research and Firecrawl MCP to retrieve web content.

1. The [planner](planner.py) drafts a research plan.
2. The [task splitter](task_splitter.py) breaks the plan into independent questions.
3. The [coordinator](coordinator.py) delegates the questions to research agents and synthesizes their findings.

See [Agent capabilities](AGENT_CAPABILITIES.md) for the full workflow and report format.

## Run locally

You’ll need Python 3.11 or later, [uv](https://docs.astral.sh/uv/getting-started/installation/), a Firecrawl API key, and a Hugging Face token with inference access.

From the repository root, enter the project directory and create a `.env` file there.

```bash
cd Deep_Research_multi_agent
```

```dotenv
FIRECRAWL_API_KEY=your_firecrawl_key
HF_TOKEN=your_hugging_face_token
```

Load the environment before launching the CLI.

```bash
uv run --env-file .env main.py
```

Enter a research query when prompted. The report is written to `research_result.md` in the project directory.
