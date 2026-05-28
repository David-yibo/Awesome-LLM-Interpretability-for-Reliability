# Awesome LLM Interpretability for Reliability
A curated list of papers, tools, and resources exploring how interpretability enhances the trustworthiness, robustness, and safety of Large Language Models.

## 📑 Table of Contents
- [1. Mechanistic Interpretability (机制可解释性)](#1-mechanistic-interpretability)
- [2. Uncertainty & Hallucination (不确定性与幻觉)](#2-epistemic-uncertainty--probing)
- [3. Knowledge Activation & Reasoning (知识激活与推理)](#3-knowledge-activation--reasoning)
- [4. Robustness & Embedding Models (鲁棒性与表征)](#4-robustness--embedding-models)
- [5. Cognitive heuristic(认知启发)](#1-mechanistic-interpretability)
- [6. Tools & Codebases (开源工具)](#5-tools--codebases)

### 1. Mechanistic Interpretability 
*Focuses on reverse-engineering models to guarantee safe and expected behaviors.*
* **Surveys & Overviews**:
* Explainability for Large Language Models: A Survey https://arxiv.org/abs/2309.01029
* **Circuit Analysis**: Understanding specific sub-networks.
* **Feature Extraction**: Identifying human-interpretable features.

### 2. Epistemic Uncertainty & Probing
*Focuses on measuring what the model actually knows versus what it guesses.*
* **Epistemic Uncertainty Estimation**: Methods to quantify uncertainty.
* **Probe Modeling**: Using linear/non-linear probes for interpretability.
* **Confidence Calibration**: Aligning model confidence with actual accuracy.

### 3. Knowledge Activation & Reasoning
*Focuses on how internal knowledge is retrieved and why reasoning sometimes fails.*
* **Knowledge Activation Failures**: Diagnosing why LLMs fail at implicit premises.
* **Commonsense Reasoning**: Interpretability in everyday logic tasks.
* **Knowledge Tracing & Editing**: Locating and modifying facts safely.

### 4. Robustness & Embedding Models
*Focuses on the stability of representations against perturbations.*
* **Embedding Robustness**: Evaluating the effectiveness of LLM embedding models.
* **Adversarial Defenses**: Using interpretability to block jailbreaks.
* **Safety Alignment**: Interpreting RLHF and safety guardrails.

### 5. Tools & Codebases
* **TransformerLens**: For mechanistic interpretability.
* **Captum**: Model interpretability and understanding for PyTorch.
