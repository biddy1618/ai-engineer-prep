# Context: ML Foundations for AI Engineers

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This topic covers understanding of ML processes, model tuning, evaluation, and MLOps — not deep research-level ML, but the practical knowledge expected of an engineer building and deploying ML-powered systems.

## What You Need to Know

### ML Lifecycle
- Data collection → preprocessing → feature engineering → model selection → training → evaluation → deployment → monitoring → retraining
- Data quality: handling missing values, outliers, imbalanced datasets
- Train/validation/test splits, cross-validation, data leakage

### Model Tuning
- Hyperparameter optimization: grid search, random search, Bayesian optimization
- Fine-tuning LLMs: full fine-tuning vs parameter-efficient (LoRA, QLoRA, adapters)
- Transfer learning concepts
- When to fine-tune vs when to use prompting

### Evaluation Metrics
- Classification: accuracy, precision, recall, F1, AUC-ROC, confusion matrix
- Regression: MSE, RMSE, MAE, R²
- NLP/LLM: perplexity, BLEU, ROUGE, BERTScore
- LLM-as-judge evaluation

### MLOps
- Experiment tracking (MLflow, W&B)
- Model registry, versioning
- CI/CD for ML pipelines
- Model monitoring: drift detection, performance degradation

## How to Use This File

Ask Claude to quiz you on ML concepts, walk through evaluation scenarios, explain fine-tuning decisions, or discuss MLOps best practices.
