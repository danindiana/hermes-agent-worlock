# Model Loading & Inference Optimization

This document investigates techniques for model loading and inference optimization, covering quantization, pruning, and batching.

---

## 1. Optimization Taxonomy Diagram

Below is the structured overview of inference optimization strategies:

![Inference Optimization Diagram](../diagrams/inference_optimization.png)

---

## 2. Core Optimization Techniques

### A. Quantization (Reduce Weight Precision)
Quantization maps high-precision floating-point weights (FP32/FP16) to lower-bit representations (INT8, INT4, FP8). This decreases memory footprint, improves VRAM bandwidth utilization, and speeds up computation.

1.  **GGUF (llama.cpp)**: Uses block-wise quantization (k-quants like `Q4_K_M`, `Q8_0`). Excellent for hybrid CPU/GPU offloading and consumer hardware setups (like Ollama).
2.  **AWQ (Activation-aware Weight Quantization)**: Protects the most salient weights (typically 1%) by keeping them in higher precision while quantizing the rest. Reduces perplexity degradation compared to uniform quantization.
3.  **GPTQ (Generalized Post-Training Quantization)**: Uses second-order calibration information to perform high-quality static quantization.
4.  **FP8 Precision**: Exploits hardware native support in modern GPUs (e.g., NVIDIA H100) for fast training and inference using FP8 formats (E4M3 and E5M2).

### B. Pruning (Remove Redundancy)
Pruning eliminates weights or nodes that contribute minimally to the model's output quality.

1.  **Unstructured Pruning**: Sets individual weights to zero based on magnitude. Requires specialized sparse tensor kernels/hardware to actually achieve execution speedups.
2.  **Structured Pruning**: Removes entire structural components (e.g., attention heads, projection layers, channels). Reduces model size and speeds up execution on standard hardware without needing specialized kernels.
3.  **SparseGPT**: A highly efficient one-shot pruning algorithm that can prune up to 50% of model weights without significant retraining overhead.

### C. Batching & Serving (Throughput Maximization)
Batching groups multiple concurrent requests to saturate GPU compute capacity.

1.  **Static Batching**: Requests are held in a queue until a buffer size or time limit is reached, then executed. Introduces latency spikes.
2.  **Continuous Batching**: Operates at the token iteration level instead of the request level. New requests are dynamically scheduled into the current execution batch at each step, significantly improving throughput and reducing latency.
3.  **PagedAttention (vLLM)**: Solves memory fragmentation in the Key-Value (KV) Cache by allocating cache memory in non-contiguous virtual pages (similar to operating system paging). This allows the serving engine to reclaim up to 96% of wasted KV cache memory, enabling massive batch sizes.
