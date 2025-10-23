# Hands-on LLM with OpenRouter

A small, Colab-ready repository that demonstrates how to interact with OpenRouter-compatible language models using an OpenAI-compatible Python client. The main artifact is a Jupyter/Colab notebook with short, focused examples showing basic completions, a simple classifier, and a structured "function calling" style interaction (JSON output + local execution).

Notebook
- hands_on_llms.ipynb — Colab-ready notebook with runnable examples:
  - Basic Call: minimal chat/completion request to an OpenRouter-hosted model.
  - Classifier: a simple sentiment classifier example that calls a model for labels and computes accuracy on a tiny sample dataset.
  - Function Calling: a structured-output example where the model returns JSON indicating whether to summarize text or extract names; the notebook safely parses and executes the chosen action locally.

Open the notebook in Google Colab:
- https://github.com/Ephygtz/hands-on-llm-with-openrouter/blob/main/hands_on_llms.ipynb

Quick overview
- Purpose: Provide hands-on, runnable examples to learn how to call OpenRouter-hosted models (via an OpenAI-compatible client), handle structured responses, and experiment with simple tasks.
- Audience: Developers and learners exploring LLM capabilities in Colab or similar environments.

Prerequisites
- Google Colab (recommended for an easy setup) or Python 3.8+ locally.
- An OpenRouter API key. In the notebook examples the key is read from Colab secrets as OPENROUTER_API_KEY. Do not commit secrets to source control.

How to use (Colab)
1. Open the notebook using the Colab badge/link at the top of the notebook.
2. Add your OPENROUTER_API_KEY to Colab’s secrets or set the key in your environment securely.
3. Run the cells in order. The examples include guidance on low-temperature settings and parsing logic to produce consistent, structured responses.

Example snippet (illustrative)
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="YOUR_OPENROUTER_API_KEY",  # set securely in Colab secrets or environment
)

response = client.chat.completions.create(
    model="qwen/qwen3-30b-a3b:free",
    messages=[{"role": "user", "content": "Tell me about LLMs in only 3 lines."}],
)

print(response.choices[0].message.content)
```

Models
- The notebook uses qwen/qwen3-30b-a3b:free as an example model. Replace with any OpenRouter-hosted model you have access to.

Notes & safety
- Examples are educational and minimal. For production usage add:
  - Robust error handling and retry logic
  - Rate-limit handling
  - Proper input validation and sanitization
  - Secrets management (never store long-lived API keys in the repo)
- Models can hallucinate or produce unexpected outputs; validate important outputs before using them programmatically.

Extending this repo
- Add more notebook examples (prompt engineering, few-shot tasks, retrieval-augmented generation).
- Add unit tests or small demo scripts that run locally (with API key provided via environment variables).
- Add examples showing streaming outputs or multi-turn conversation state handling.

Contributing
- Contributions and suggestions are welcome. Please open an issue or submit a PR with improvements or new examples.

License
- Provided as-is for learning and experimentation. See LICENSE (if present) for details.

Contact
- Repo owner: Ephygtz