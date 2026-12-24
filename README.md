# AI Projects

A collection of AI applications and machine-learning notebooks. Each project has its own README with an overview and setup instructions.

| Project | What it does | Main tools |
| --- | --- | --- |
| [CodBud](coder-buddy/README.md) | Turns a project prompt into a plan and writes the resulting files. | Python, LangGraph, Groq |
| [Deep Research Multi-Agent](Deep_Research_multi_agent/README.md) | Breaks a research question into subtasks and synthesizes the results into a cited report. | Python, smolagents, Firecrawl |
| [CustomerInsight.AI](CustomerInsight.AI/README.md) | Answers questions about pharmaceutical companies using their SEC 10-K filings. | Python, Streamlit, ChromaDB |
| [Autism Prediction Notebook](autism-prediction/README.md) | Compares tree-based classifiers on a tabular screening dataset. | Jupyter, scikit-learn, XGBoost |
| [Sonar Classification Notebook](sonar-classification/README.md) | Trains a logistic regression model on a labeled sonar benchmark. | Jupyter, pandas, scikit-learn |

## Choose a starting point

For an agent workflow, start with CodBud and inspect a checked-in example before running the planner. For a notebook you can step through cell by cell, start with Sonar Classification. Each folder documents its own dependencies and data inputs.

## Screenshots

| CodBud example | Sonar classification notebook |
| --- | --- |
| ![Running to-do list from the checked-in CodBud example](docs/screenshots/codbud-todo.jpg) | ![Executed notebook showing logistic regression evaluation cells](docs/screenshots/sonar-notebook.jpg) |

The CodBud image shows a checked-in generated example running in the browser. The sonar image shows the training and evaluation cells after executing the notebook locally.
