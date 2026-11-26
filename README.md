# Embedding-level Guardrails

Training compact encoders to separate safe and harmful requests in embedding space.

## Overview

This research project investigates whether an encoder can learn an embedding space in which examples with similar safety properties are close together,
while safe and harmful requests are separated. The goal is to improve the representations themselves alongside evaluating conventional classification heads.

A safety-aware encoder could serve as a fast layer in a guardrail pipeline: retrieving similar unsafe examples,
pre-filtering requests, routing uncertain cases to a more expensive judge, mining hard negatives, and monitoring drift in safety data.

## Research Questions

1. **RQ1 — Baseline separability:** How well do pretrained encoders separate safe and harmful requests without fine-tuning?
2. **RQ2 — Training pairs:** Which pairs are most useful for training: safe/harm contrasts, paraphrases, jailbreak variants,
benign twins, or safe/harm code examples?
3. **RQ3 — Training objective:** Does a contrastive objective improve guardrail false positive and false negative rates
compared with a conventional classification head?
4. **RQ4 — Semantic preservation:** Does stronger safety separation preserve the general semantic structure of the embeddings?
5. **RQ5 — Confidence estimation:** Can distance to unsafe clusters provide a useful confidence score for a production guardrail?

## Repository Structure

Each research direction has its own top-level directory and a README describing its scope and status.

| Directory | Research focus | Contents |
|---|---|---|
| [`rq1_geometry`](rq1_geometry) | RQ1 | Frozen-encoder geometry: cosine similarity, logistic probes, UMAP/t-SNE, and clustering. |
| [`rq3_training`](rq3_training) | RQ3 | Contrastive encoder fine-tuning and training experiments. |
| [`training_pairs`](training_pairs) | Data preparation for RQ3; relevant to RQ2 | Training pairs from AEGIS and HarmBench, including safe/harm contrasts, paraphrases, and jailbreak variants. |
| [`common`](common) | Shared utilities | Reusable code for multiple research directions. |

Use the same research-direction naming scheme for branches and pull requests, for example `rq1/...` and `rq3/...`.
