# My First AI Agent

A personal AI Agent project built with [Hugging Face smolagents](https://github.com/huggingface/smolagents), powered by a locally hosted **Qwen2:7B** model through [Ollama](https://ollama.com/).

This project is based on **Unit 1 of the Hugging Face Agents Course**. It explores how to build an AI agent that can reason, execute Python code, and use custom tools through a Gradio web interface.

## Features

- **Local LLM:** Run Qwen2:7B locally using Ollama.
- **AI Agent:** Built with Hugging Face `CodeAgent`.
- **Model Integration:** Connect to Ollama through `LiteLLMModel`.
- **Custom Tool:** Includes a time zone tool that retrieves the current local time in a specified time zone.
- **Web Interface:** Interact with the agent through a Gradio interface.
- **Custom Prompts:** Supports customized agent prompt templates.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Programming language |
| smolagents | AI agent framework |
| Ollama | Local LLM runtime |
| Qwen2:7B | Language model |
| LiteLLM | Model integration |
| Gradio | Web interface |
| PyYAML | YAML configuration |
| pytz | Time zone handling |

## Project Structure

```text
my-first-ai-agent/
│
├── app.py              # Main application and agent setup
├── Gradio_UI.py        # Gradio user interface
├── prompts.yaml        # Agent prompt configuration
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
├── .gitignore          # Files excluded from Git
│
└── tools/              # Additional project tools
```

## Requirements

Before running this project, make sure you have:

- Python 3.12
- Git
- Ollama
- Qwen2:7B model


## Model Configuration

The agent uses `LiteLLMModel` to connect to the local Ollama server.

Example configuration:

```python
from smolagents import LiteLLMModel

model = LiteLLMModel(
    model_id="ollama_chat/qwen2:7b",
    api_base="http://localhost:11434",
    num_ctx=8192,
    temperature=0.5,
    max_tokens=2096,
)
```

The model runs locally, so no Hugging Face Inference API token is required for this configuration.

## Important Notes

- This project currently uses a local Ollama instance.
- The Ollama server must be running before starting the application.
- The Qwen2:7B model must be downloaded separately.
- `localhost:11434` refers to the local machine running the application.
- This project is not directly deployable to a cloud hosting platform without configuring a remotely accessible model endpoint or another inference solution.
- Do not upload API keys, access tokens, credentials, or private configuration files to this public repository.

## Learning Objectives

This project is part of my journey in learning AI agent development.

Through this project, I explored:

- Building agents with `smolagents`.
- Connecting local language models with Ollama.
- Using `LiteLLMModel` for model integration.
- Creating custom Python tools.
- Configuring agent prompts.
- Building interactive applications with Gradio.
- Debugging Python package and framework compatibility issues.

## Acknowledgements

- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)
- [smolagents](https://github.com/huggingface/smolagents)
- [Ollama](https://ollama.com/)
- [Gradio](https://www.gradio.app/)

---

**Status:** Learning project — actively exploring and improving AI agent development.