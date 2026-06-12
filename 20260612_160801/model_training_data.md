# Model Training Data Pipeline: Carnice-9b

This document highlights the training dataset composition and pipelines that produce the base and fine-tuned agentic models.

---

## 1. Training Pipeline Diagram

![Model Training Data Diagram](../diagrams/model_training_data.png)

---

## 2. Dataset Segments

### 1. Base Pre-training Data
*   **Web Texts**: Multi-billion token multilingual web corpora covering varied domains.
*   **Code Repositories**: Publicly licensed codebases (GitHub, Gitlab) to teach syntax, debugging, and logic.
*   **Scientific and Math Papers**: Highly structured text, mathematical proofs, and reasoning resources.

### 2. Supervised Fine-Tuning (SFT) Data
*   **Agent Trajectories**: Hundreds of thousands of multi-turn agent dialogues involving tool search, file manipulation, and code sandbox execution.
*   **JSON & Function Schema Data**: Explicit examples matching parameters against schemas to ensure precise tool calling.

### 3. Reasoning & Reinforcement Learning (RL) Data
*   **Chain-of-Thought (CoT)**: Step-by-step thinking paths (`<thought>...</thought>`) to solve logic, math, and code problems before outputting actions.
*   **Verifier Rewards**: Alignment using reinforcement learning (e.g., GRPO) to incentivize correct tool invocation formats.
