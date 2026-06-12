# Model Investigation & Session Record
**Timestamp:** 2026-06-12 16:08:01  
**Session Folder:** `20260612_160801_carnice9b_model_research`

---

## 1. Local Model & System Status

### Active Ollama Model
Running `ollama ps` shows that the active model in memory is:
* **Model Name:** `carnice-9b:latest`
* **Size:** 15 GB
* **Processor:** 100% GPU
* **Context Length:** 131,072 tokens

### Available Local Models
Running `ollama list` shows the available local models, with `carnice-9b:latest` (9.5 GB file size, Q8_0 quantization) modified recently.

### Hermes Configuration
The config file at `~/.hermes/config.yaml` is set up to use this model:
* **Default Model:** `carnice-9b:latest`
* **Base URL:** `http://localhost:11434/v1`
* **Provider:** `custom`
* **API Key:** `ollama`

---

## 2. Model Context & Technical Setup

From `howto_carnice9b_model.md`:
* **Source:** Hugging Face repository `kai-os/Carnice-9b-GGUF` -> `Carnice-9b-Q8_0.gguf`
* **Architecture:** Qwen3.5 (9.0B parameters)
* **Native Context Length:** 262,144 (256k)
* **Configured Context Window (`num_ctx`):** 131,072 (chosen to exceed Hermes's 64k floor and fit comfortably in VRAM)
* **Ollama Renderer & Parser:** Built-in `qwen3.5` renderer and parser are used in the Modelfile to support the Qwen3.5 thinking mode, separating reasoning versus content and properly handling stop tokens (`<|im_start|>` / `<|endoftext|>`).

---

## 3. Web Search Summary: What is Carnice-9b?

According to web search results:
* **Base Architecture:** Carnice-9b is an open-source model built on top of **Qwen/Qwen3.5-9B**.
* **Target Workflows:** It is fine-tuned specifically for the **Hermes Agent harness** and autonomous, multi-step agentic workflows/tool use rather than general-purpose chat or standard LLM benchmarks.
* **Key Features:** It is a **reasoning model** that outputs chain-of-thought tokens natively. It has been noted by the community as a highly responsive and capable "small" model for tool-use tasks on consumer hardware.
* **Publishing:** Maintained under the `kai-os` namespace on Hugging Face.
