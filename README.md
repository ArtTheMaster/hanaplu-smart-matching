# HanapLU: Campus Lost and Found Web Portal with Smart Matching

**Course:** CS 3217 – Software Engineering 2 (AY 2026–2027, 2nd Semester)

**Program:** BS Computer Science – Specialization in Data Science, Laguna University

**Group:** Group 08

- **Veridiano, Art Lorence H.** (241-0243) – Software Engineering Lead
- **Matias, Qfir Adam** (241-0656) – Data Science Lead

## Overview

**HanapLU** is a web-based, mobile-responsive campus lost-and-found portal powered by a hybrid semantic retrieval and spatiotemporal ranking engine. Students log Lost or Found reports, the system ranks likely counterpart reports with an explainable score breakdown, and every ownership claim is verified by a human moderator before an item is released.

## Core Computational Approach

- **Baseline:** Classical lexical retrieval using TF-IDF / BM25 cosine similarity (also the deterministic production fallback when the embedding model is unavailable).
- **Enhanced Model:** Hybrid Multi-Signal Ranker combining local CPU-friendly dense semantic embeddings (`all-MiniLM-L6-v2`), category matching, campus zone proximity, and temporal decay via a trained Logistic Regression / LightGBM reranker.
- **Evaluation Metrics:** Recall@K (K = 1, 5, 10), Precision@K, MRR, NDCG@5, F1-score, and per-query latency benchmarks.

## Datasets (Two-Tier Protocol)

1. **Tier 1 (Primary ML Benchmark):** Abt-Buy Entity Matching Dataset (University of Leipzig / DeepMatcher) – real, inconsistently phrased product descriptions with ground-truth match labels.
2. **Tier 2 (Domain Validation):** Controlled, privacy-free synthetic Campus Spatiotemporal Validation Suite (120 records) for campus-zone and time-decay behavior.

> Both tiers contain **zero PII**. Raw Abt-Buy CSVs stay local under `data/raw/abt_buy/`; the committed 10-row evidence sample lives in `data/sample/`.

## Repository Structure

```text
hanaplu-smart-matching/
├── data/
│   ├── raw/abt_buy/      # Local raw Abt-Buy CSVs (retrieved via DeepMatcher; not committed)
│   └── sample/           # Permitted 10-row sample CSV
├── docs/                 # Data dictionary, risk register, architecture & SRS
├── notebooks/            # Week 2 EDA & experiment plots
├── src/
│   ├── pipeline/         # Text cleaning, validation, data loading
│   ├── ml/               # TF-IDF/BM25 baseline, embeddings, spatiotemporal ranker
│   ├── api/              # FastAPI service, Pydantic schemas, SQLite layer
│   └── frontend/         # Mobile-responsive HTML/CSS/JS web client
├── tests/                # pytest unit, API, integration, and latency tests
├── requirements.txt      # Pinned Python dependencies
└── README.md
```

## Setup (Local Environment)

```bash
python -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Weekly Milestones

- **`v0.1-week1`** – Project conceptualization, dataset feasibility, reuse assessment, and repository controls (proposal W1-A to W1-E, repository scaffold, dataset sample, issue backlog).
