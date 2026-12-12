# Ahmad Dzulfikar (Ijul)

I evaluate AI models and build the tooling to do it. I have 17 months of contract evaluation work on multimodal and language models, in English and Bahasa Indonesia, and I build data pipelines (AWS Certified Data Engineer – Associate).

I'm based in Yogyakarta, Indonesia (UTC+7), in the final year of an Information Systems degree at Telkom University (graduating 2027), and open to remote contract work in LLM evaluation and data engineering.

## Projects

| Project | What it does | One measured result | Demo |
| --- | --- | --- | --- |
| [llm-evalkit](https://github.com/Julminus/llm-evalkit) | Bilingual (English and Indonesian) LLM evaluation harness: deterministic checks, an LLM judge that tags failure modes, and tools that measure how reliable that judge is. | On the 13 benchmark tasks with a reasoning score (each in both languages), one local model's judged reasoning quality fell from 4.00 in English to 3.23 in Indonesian. | [julminus.dev/llm-evalkit](https://julminus.dev/llm-evalkit/) |
| [quake-lake](https://github.com/Julminus/quake-lake) | Data lake for Indonesian earthquakes from USGS and BMKG feeds: Airflow, dbt and DuckDB, Parquet on S3/MinIO. | A daily Airflow run over the whole history (26,798 earthquakes in gold) takes 11.9 s, and the gold tables it builds match a local rebuild row for row. | [julminus.dev/quake-lake](https://julminus.dev/quake-lake/) |
| [pdp-rag-eval](https://github.com/Julminus/pdp-rag-eval) | Bilingual question answering over Indonesia's Personal Data Protection Law (UU PDP): pgvector retrieval, answers whose citations are checked in code, an 18-setup experiment matrix and an evaluation gate in CI. | The default setup answers 44 of 60 golden questions with citations that all exist in the law and include an expected (gold) article, and refuses all 10 off-topic questions. | [julminus.dev/pdp-rag-eval](https://julminus.dev/pdp-rag-eval/) |
| [rift-analytics](https://github.com/Julminus/rift-analytics) | League of Legends pro-match analytics on the 2026 season (Oracle's Elixir, 9,966 games): a Postgres star schema, an idempotent loader, a 15-minute win-probability model tracked in MLflow, a GraphQL API and an analyst's write-up. | On 2,312 games from patches it never saw, the model scores ROC AUC 0.830 and log loss 0.503 (always guessing the base rate: 0.690). Under 100 Locust users the API served 95.8 requests a second, p95 140 ms, 0 failures. | [julminus.dev/rift-analytics](https://julminus.dev/rift-analytics/) |
| [Capstone-Ophiucus](https://github.com/Julminus/Capstone-Ophiucus) | Team capstone for a coffee business: a React catalogue that hands orders to a WhatsApp bot and logs them in Google Sheets with a sales dashboard. | | |

## Experience

| Role | Where | When |
| --- | --- | --- |
| AI Evaluation Specialist (Human Intent & Capability Analysis) | Abaka AI (contract, remote) | Nov 2025 to Oct 2026 |
| Advanced AI Data & Language Modeler | Invisible Technologies (contract, remote) | Jun 2025 to Oct 2026 |
| Esports Caster & Analyst | Dunia Games, Diffarenz | Jan 2024 to Nov 2024 |

In both evaluation roles I judged model outputs for instruction-following, reasoning quality and failure modes, tested edge cases and ambiguous prompts, and wrote up where the models failed.

## Outside of code

I've cast League of Legends and Teamfight Tactics tournaments, including a national LoL tournament. Explaining a draft pick to a live audience turned out to be good practice for explaining a model failure.

## Contact

- Site: [julminus.dev](https://julminus.dev)
- LinkedIn: [linkedin.com/in/ahmad-dzulfikar-24b4b2225](https://www.linkedin.com/in/ahmad-dzulfikar-24b4b2225)
- Email: [dzulfikar0083@gmail.com](mailto:dzulfikar0083@gmail.com)
