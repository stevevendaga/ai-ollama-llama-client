# Local AI inference with Llama and Python

A short notebook checks the Ollama service and sends a chat request through the OpenAI Python client.

[Read the notebook](main.ipynb)

## Try it

Change the user message and inspect the first completion. Check the response against a known fact.

## Setup

Start Ollama and run `ollama pull llama3.2`. The client expects port 11434.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```
