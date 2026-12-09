# My First AI Agent

A personal AI Agent project built with [Hugging Face smolagents](https://github.com/huggingface/smolagents), powered by a locally hosted **Qwen2:7B** model through [Ollama](https://ollama.com/).

This project is based on **Unit 1 of the Hugging Face Agents Course**. I modified the original course example to explore how an AI Agent can run locally using a locally hosted language model.

The project demonstrates how an AI Agent can reason, execute Python code, and use custom tools through a Gradio web interface.

## Project Background & Learning Objectives

This project is based on the official [Hugging Face Agents Course – Unit 1: Let's Create Our First Agent Using smolagents](https://huggingface.co/learn/agents-course/unit1/tutorial).

Rather than building an AI Agent framework from scratch, I modified the original course example to explore local AI Agent deployment and model integration.

The main modification was replacing the original cloud-based model inference approach with **Ollama**, using **Qwen2:7B** as the local language model. I also integrated **LiteLLM** with **smolagents** to enable the Agent to interact with the local model.

Through this project, I aimed to:

- Understand the basic architecture and workflow of AI Agents using `smolagents`.
- Learn how to deploy and run a Large Language Model (LLM) locally with Ollama.
- Modify the model integration to connect `smolagents` with a locally hosted model through LiteLLM.
- Understand how AI Agents use tools to extend their capabilities.
- Gain practical experience in integrating different AI frameworks and development tools.

## Features

- **Local LLM:** Run Qwen2:7B locally using Ollama.
- **AI Agent:** Built with Hugging Face `CodeAgent`.
- **Model Integration:** Connect to Ollama through `LiteLLMModel`.
- **Custom Tool:** Includes a time zone tool that retrieves the current local time in a specified time zone.
- **Web Interface:** Interact with the agent through a Gradio interface.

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

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/TimKuo0927/First_HugingFace_Course_AiAgent.git
cd First_HugingFace_Course_AiAgent
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Install and Run Ollama

Download Ollama from its [official website](https://ollama.com/).

Pull the Qwen2:7B model:

```bash
ollama pull qwen2:7b
```

Make sure the Ollama server is running before starting the application.

### 4. Run the Application

```bash
python app.py
```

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

## Learning Outcomes

Through this implementation, I gained a better understanding of how AI Agents interact with language models and external tools.

I also learned that running an AI Agent locally requires additional configuration and integration between the model, framework, and development environment.

In particular, this project helped me explore:

- The relationship between AI Agents and Large Language Models.
- How local LLM deployment works with Ollama.
- How `LiteLLMModel` connects a model to the `smolagents` framework.
- How custom Python tools extend an Agent's capabilities.
- How to integrate different frameworks into a working application.
- How to identify and troubleshoot Python package and framework compatibility issues.

This project focuses on **learning through modification, local model deployment, and framework integration**, rather than developing an entirely new AI Agent system from scratch.

## References

- [Hugging Face Agents Course – Unit 1: Let's Create Our First Agent Using smolagents](https://huggingface.co/learn/agents-course/unit1/tutorial)
- [Hugging Face smolagents Documentation](https://huggingface.co/docs/smolagents/index)
- [Ollama Official Website](https://ollama.com/)
- [Gradio Official Website](https://www.gradio.app/)

## Acknowledgements

Special thanks to Hugging Face for providing the Agents Course and the open-source `smolagents` framework, which served as the foundation for this learning project.

---

**Status:** Learning project — actively exploring and improving AI agent development.
