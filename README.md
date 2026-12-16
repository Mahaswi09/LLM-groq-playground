# LLM Playground & Prompt Analysis Workbench

An interactive, zero-backend browser workbench built with vanilla HTML, CSS, and JavaScript for running live streaming inference via the Groq API, inspecting prompting patterns in real time, and monitoring token and latency telemetry.

**Live Demo:** [mahaswi09.github.io/LLM-groq-playground](https://mahaswi09.github.io/LLM-groq-playground/)

---

## Key Features

* **Live Multi-Model Streaming:** Connects directly to `api.groq.com` using Server-Sent Events (SSE) with `AbortController` cancellation, live Markdown and code-block rendering, and automatic fallback model loading (`llama-3.1-8b-instant`, `llama-3.3-70b-versatile`, `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b`, and more).
* **Real-Time Prompt Analysis Engine:** Debounced heuristic parser that classifies prompts as `ZERO-SHOT`, `ONE-SHOT`, or `FEW-SHOT` across six structural rules (`Input/Output pairs`, `Q/A pairs`, `Repeated labels`, `Arrow pairs`, `Quoted pairs`, and `Divider blocks`) alongside technique badges (`Chain-of-Thought`, `Role prompting`, `Negative constraint`, and `Format constraint`).
* **Model-Aware Capabilities & Code Export:** Dynamically toggles **Web search** (`browser_search` tool) and **Reasoning** (`include_reasoning` / `reasoning_effort`) based on selected model capabilities, and generates ready-to-run `curl` and Python `OpenAI` client snippets via the **View code** modal.
* **Telemetry & Rate-Limit Tracking:** Monitors **Time to First Token (TTFT)**, total generation time, throughput (`tokens/sec`), input/reasoning/output token breakdowns, and remaining per-minute rate-limit tokens (`x-ratelimit-remaining-tokens`).
* **Client-Side Security:** Runs 100% in the browser using your own Groq API key (`gsk_...`) with optional tab-scoped `sessionStorage` persistence—zero backend servers or exposed credentials.

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `index.html` | Self-contained single-page application (UI layout, styling, Groq SSE streaming client, prompt analyzer, and telemetry engine) |
| `.gitignore` | Excludes macOS system metadata (`.DS_Store`) |

---

## How to Run

### Option 1: Use the Live Deployment
Open **[https://mahaswi09.github.io/LLM-groq-playground/](https://mahaswi09.github.io/LLM-groq-playground/)** in any browser, paste your Groq API key (`gsk_...`), pick a model, and press `Cmd + Enter` (or `Ctrl + Enter`) to run.

### Option 2: Run Locally
```bash
git clone [https://github.com/Mahaswi09/LLM-groq-playground.git](https://github.com/Mahaswi09/LLM-groq-playground.git)
cd LLM-groq-playground
open index.html
```
