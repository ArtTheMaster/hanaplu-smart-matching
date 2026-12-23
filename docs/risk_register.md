# HanapLU – Initial Risk Register (Week 01)

| Risk ID | Category | Risk Description | Probability | Impact | Mitigation / Contingency Plan | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R-01 | Data | Domain shift between Abt-Buy retail electronics and generic campus items | Medium | Medium | Pair Abt-Buy text benchmarks with the 120-record Campus Spatiotemporal Validation Suite and report limitations transparently | Matias |
| R-02 | Technical | Local embedding model (`all-MiniLM-L6-v2`) slow on CPU or fails to load | Low | High | Pre-compute and cache item embeddings in SQLite; implement automatic deterministic fallback to TF-IDF/BM25 | Veridiano |
| R-03 | Scope | Feature creep from adding vision tagging or complex admin CRUD | Medium | High | Strictly enforce text + spatiotemporal scope; keep moderation UI minimal and human-led | Both |
| R-04 | Schedule | Uneven weekly progress or missed submission deadlines | Low | High | Weekly GitHub issue tracking, mid-week PR cross-reviews, and strict Monday/Tuesday freeze before submission | Both |
| R-05 | Privacy | Accidental inclusion of real student PII in test fixtures or logs | Low | High | Enforce synthetic-only campus test data and `.gitignore` rules for local secrets/environment files | Veridiano |
