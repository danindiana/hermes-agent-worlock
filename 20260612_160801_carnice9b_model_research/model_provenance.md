# Model Provenance & Lineage: Carnice-9b

This document details the lineage and origin (provenance) of the **Carnice-9b** model, which is the current active model loaded on the `worlock` host.

---

## 1. Lineage Diagram

Below is the conceptual flow from base pre-trained weights to active deployment in the Hermes Agent CLI:

![Model Provenance Diagram](../diagrams/model_provenance.png)

---

## 2. Provenance Details

*   **Pre-trained Base Model**: Developed by Alibaba Group as part of the **Qwen3.5** series, specifically **Qwen3.5-9B**.
*   **Instruction Alignment**: The model was instruction fine-tuned to produce **Qwen3.5-9B-Instruct**.
*   **Agentic Fine-Tuning**: Tuned under the `kai-os` namespace on Hugging Face (known as **Carnice-9b**), optimizing it for agentic behaviors, strict format adherence (ChatML), and multi-step tool-use trajectories.
*   **Quantization**: Quantized to `Q8_0` (8-bit symmetric quantization) using `llama.cpp` to optimize performance and reduce memory usage on consumer GPUs.
*   **Active Deployment**: Configured in Ollama as `carnice-9b:latest` running on `worlock` host with custom environment variables and a 131,072 token context window.
