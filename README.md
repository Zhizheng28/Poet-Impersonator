# Poet Impersonator

Poet Impersonator is a multi-stage system for poetic style conversion using large language models. The project explores whether an LLM can generate poems that resemble the styles of specific poets while preserving semantic meaning.

## Overview
The system combines:
- An **ensemble authorship classifier** (Random Forest + Logistic Regression) to model poetic style
- A **two-stage LoRA fine-tuned Mistral-7B** generator for poet-conditioned poem generation
- Automatic evaluation using **classifier attribution accuracy** and **embedding cosine similarity**

Generation behavior is controlled through poem length, prompt structure, and sampling temperature, revealing trade-offs between stylistic fidelity and semantic preservation.

## Key Techniques
- Parameter-efficient fine-tuning with **LoRA**
- Feature-based authorship classification
- Classifier-based evaluation of generated poetry
