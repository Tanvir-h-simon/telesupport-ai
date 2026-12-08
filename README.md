# TeleSupport AI: LLM Structured Extraction & Tool-Calling Assistant

A telecom support prototype with two parts:

1. **Structured extraction:** converts customer messages into a validated Pydantic schema using a cloud model (Gemini) and a local model (Gemma 4 via Ollama).
2. **Tool-calling assistant:** a LangChain agent that decides when to call backend tools and when to answer directly.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1IqRRAPdXrvgnlDtMX-x7njeoU_ry2V-Z)

## Results

### Cloud vs local extraction

| Model | Valid schema | Correct names | Avg latency |
|---|---|---|---|
| gemini-3.6-flash | 5/5 | 5/5 | 34.4 s |
| gemma4:e4b (Ollama) | 5/5 | 5/5 | 220.9 s |

### Agent test suite

| Prompt | Tools called | Pass |
|---|---|---|
| "Hey, how are you?" | none | ✅ |
| "What's the balance for 01712345678?" | get_balance | ✅ |
| "Show me 30-day packages, and my internet has been down for 2 days..." | get_data_packages, create_support_ticket | ✅ |
| "Is there any network problem in Uttara?" | check_network_status | ✅ |

## Project structure

```
telesupport-ai/
├── notebooks/
│   └── telesupport_ai.ipynb
├── requirements.txt
└── README.md
```

## How to run

1. Open the notebook in Google Colab.
2. Add your Gemini API key in Colab Secrets as `GEMINI_API_KEY`.
3. Use a T4 GPU runtime and run all cells.

## Tech stack

Python, Pydantic, OpenAI SDK, Gemini, Ollama, LangChain, pandas, Google Colab
