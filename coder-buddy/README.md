# 🛠️ CodBud

CodBud is an AI-powered coding assistant built with [LangGraph](https://github.com/langchain-ai/langgraph). It takes a natural-language project request, plans the work, and generates project files one at a time.

## Architecture

- **Planner** turns the request into an engineering plan.
- **Architect** breaks the plan into tasks and identifies the files each task needs.
- **Coder** implements the tasks and writes files to `generated_project/`.

![CodBud planner, architect, and coder workflow](resources/coder_buddy_diagram.png)

## Run locally

You’ll need Python 3.11 or later, [uv](https://docs.astral.sh/uv/getting-started/installation/), and a [Groq API key](https://console.groq.com/keys). From the repository root, run these commands.

```bash
cd coder-buddy
cp .sample_env .env
```

Set `GROQ_API_KEY` in `.env`, then run the CLI from this directory.

```bash
uv run main.py
```

Enter a project prompt when asked. The generated files go into [`generated_project/`](generated_project/). This directory contains sample output and may be overwritten by a new run.

## Example prompts

- Create a to-do list application with HTML, CSS, and JavaScript.
- Create a simple calculator web application.
- Create a simple blog API in FastAPI with a SQLite database.

## Example screenshot

![Running to-do list from the checked-in CodBud example](../docs/screenshots/codbud-todo.jpg)

This is the browser output of the checked-in to-do example.
