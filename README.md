# Databricks AI/BI — Learning Guide & Hands-On Demos

Curated resources and hands-on code for mastering **Databricks AI/BI** — **AI/BI Genie**, **AI/BI Dashboards**, **External Dashboard Embedding**, **Unity Catalog Metric Views**, and **Databricks One**.

---

## Hands-On Demos

| Demo | Path | What it shows |
|---|---|---|
| **External Dashboard Embedding (SSO + OAuth)** | [`youssefmrini/databricks-assets/embed-dashboard-aibi`](https://github.com/youssefmrini/databricks-assets/tree/main/embed-dashboard-aibi) | Full Flask + `@databricks/aibi-client` reference app minting user-scoped tokens via Service Principal OAuth with `__aibi_external_value` row-level filtering, plus a sample data generator notebook (`Generate Data.ipynb`). |

---

## Learning Resources

### 1. Featured Community Authors

- **[Andrea Pica](https://medium.com/@andrea0pica)** — Genie Space optimization, Knowledge Layer curation, instructions, example SQL, and trusted assets.
- **[Christophe Chieu](https://medium.com/@christophechieu)** — Metric standardization, AI/BI Dashboarding, and reusable Unity Catalog Metric Views.
- **[Youssef Mrini](https://medium.com/@youssefmrini)** — Databricks AI/BI, Genie, and lakehouse architecture articles.

### 2. YouTube Channels

- **[Databricks Official](https://www.youtube.com/@Databricks)** — Keynotes, product launches, and "What's New" updates across AI/BI and Genie.
- **[NextGenLakehouse](https://www.youtube.com/@nextgenlakehouse)** — Hands-on Databricks walkthroughs, demos, and monthly platform updates.

### 3. Official Blogs & Documentation

- **[The Databricks Blog: AI/BI](https://www.databricks.com/blog/category/aibi)** — Announcements and deep dives on Genie, AI/BI Dashboards, and the Genie API.
- **[Official Genie Documentation](https://docs.databricks.com/en/genie/index.html)** — Reference docs for Knowledge Stores, benchmarks, and Trusted Assets.
- **[Embed Dashboards for External Users](https://docs.databricks.com/aws/en/dashboards/embedding/external-embed)** — Official architecture and API reference for external embedding.

### 4. Core Learning Curriculum

- **[Top 10 Best Practices for AI/BI Performance](https://www.databricks.com/blog/top-10-best-practices-aibi-dashboards-performance-optimization-part-1)** — Optimizing First Paint and deterministic caching.
- **[Building Production-Ready Genie Spaces](https://www.databricks.com/blog/how-build-production-ready-genie-spaces-and-build-trust-along-way)** — Using benchmark suites to measure and improve Genie accuracy.
- **[5 Lessons from Implementing AI/BI Genie](https://www.databricks.com/blog/5-key-lessons-implementing-aibi-genie-self-service-marketing-insights)** — Practical advice on scoping tables (5–10 to start) and iterating with users.
- **[The Metric View Revolution](https://www.databricks.com/blog/introducing-databricks-metric-views)** — Defining business metrics once in Unity Catalog for both Dashboards and Genie.

---

*See also: [`youssefmrini/databricks-learning`](https://github.com/youssefmrini/databricks-learning) for the complete Databricks learning roadmap, and [`youssefmrini/databricks-assets`](https://github.com/youssefmrini/databricks-assets) for importable AI/BI dashboards and notebooks.*

## Repository details

- **GitHub:** `youssefmrini/aibi-learning`
- **Visibility:** Public
- **Status:** Active learning guide. The embedding demo lives in `databricks-assets`.
- **Related:**
  - Embedding demo: https://github.com/youssefmrini/databricks-assets/tree/main/embed-dashboard-aibi
  - Roadmap: https://github.com/youssefmrini/databricks-learning
