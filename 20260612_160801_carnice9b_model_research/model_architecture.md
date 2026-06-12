# Model Architecture: Carnice-9b

This document describes the architectural specifications of the **Carnice-9b** model.

---

## 1. Architecture Diagram

Below is the layout of the model's transformer layers and the inference-time rendering and parsing blocks:

![Model Architecture Diagram](../diagrams/model_architecture.png)

---

## 2. Technical Specifications

*   **Model Type**: Decoder-only dense Transformer.
*   **Parameters**: ~9.0 Billion.
*   **Attention System**: **Grouped-Query Attention (GQA)** with 8 Key-Value heads and 32 Query heads. This reduces KV cache size and memory footprint during long-context execution.
*   **Activation Function**: **SwiGLU** (Swish Gated Linear Unit) in the feed-forward network.
*   **Position Embeddings**: **RoPE** (Rotary Position Embedding) supporting native context scaling up to **262,144** tokens.
*   **Vocabulary Size**: 151,643 tokens (standard Qwen vocabulary).
*   **Inference Setup**:
    *   **Renderer**: `qwen3.5` formatting (applies ChatML wrappers natively).
    *   **Parser**: `qwen3.5` separating the `<thought>` (reasoning blocks) from final tool call content.
