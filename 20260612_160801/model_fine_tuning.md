# Model Fine-Tuning & Quantization Workflow

This document outlines the fine-tuning methods and formatting stages required to deploy Carnice-9b locally on Ollama.

---

## 1. Fine-Tuning Workflow Diagram

![Model Fine-Tuning Diagram](../diagrams/model_fine_tuning.png)

---

## 2. Tuning Methodology

1.  **Initial Weights**: Initialize with `Qwen3.5-9B-Instruct` FP16.
2.  **Dataset Curation**: Format agent interaction logs and schema definitions into standard ChatML sequences.
3.  **Training Loop**: Run multi-GPU fine-tuning using Axolotl or LLaMA-Factory with DeepSpeed Zero-3 optimization.
4.  **Evaluation**: Run verification scripts testing tool-use accuracy (ensuring no malformed JSON syntax is output).
5.  **Quantization**: Use `llama.cpp` to quantize the model to `Q8_0` GGUF.
6.  **Ollama Configuration**: Write a custom Modelfile to set context length to 131,072 and bind native RENDERER and PARSER configurations.
