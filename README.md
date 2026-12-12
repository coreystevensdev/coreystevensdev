# Corey Stevens

Software engineering graduate (B.S. Computer Science, 2025) building full-stack applications, backend APIs and evaluated AI systems in Python, TypeScript, Java, C# and Go.

Based in Philadelphia. Open to software engineering and AI application engineering roles, remote or around PA, DE, NJ, NY and DC area.

[Portfolio](https://coreystevens.dev/) · [Resume (PDF)](https://raw.githubusercontent.com/coreystevensdev/portfolio/main/public/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/coreystevensdev/) · [Contact](#contact)

## Featured projects

| Project | Engineering highlights | Demo |
| --- | --- | --- |
| [Tellsight](https://github.com/coreystevensdev/tellsight) | Multi-tenant analytics, PostgreSQL RLS, background jobs, AI evaluation and CI security checks | [Demo](https://tellsight.coreystevens.dev/) |
| [TaxCite](https://github.com/coreystevensdev/taxcite) | RAG over 14 IRS publications, human approval, 50-question evaluation with 0.959 faithfulness | [Demo](https://taxcite.coreystevens.dev/) |
| [TitleRate](https://github.com/coreystevensdev/titlerate-java) | Java/Spring Boot, tiered financial calculations, Flyway and Testcontainers | [Demo](https://titlerate.coreystevens.dev/) |
| [Portfolio Rebalancer](https://github.com/coreystevensdev/portfolio-rebalancer) | ASP.NET Core, MediatR CQRS, user isolation and tolerance-based order planning | [Demo](https://rebalancer.coreystevens.dev/) |
| [InvoiceFlow](https://github.com/coreystevensdev/invoiceflow) | Schema-validated invoice extraction, source evidence and evaluation on 150 invoices | [Demo](https://invoiceflow-cs.vercel.app/) |
| [rolling-cost-cap](https://github.com/coreystevensdev/rolling-cost-cap) | Thread-safe, dependency-free Python cost circuit breaker; reported 100% branch coverage | [PyPI](https://pypi.org/project/rolling-cost-cap/) |

## Additional projects

- **[bondcalc](https://github.com/coreystevensdev/bondcalc)** — Go API for bond yield and duration using numerical methods. [Demo](https://bondcalc.coreystevens.dev/)
- **[TitleTrace](https://github.com/coreystevensdev/titletrace)** — LangGraph agent with concurrent public-record lookups and conditional follow-up. [Demo](https://titletrace.coreystevens.dev/)
- **[Fairline](https://github.com/coreystevensdev/fairline)** — Human approval and deterministic validation of agent outputs; public demo uses labeled sample data and does not execute wagers. [Demo](https://fairline.coreystevens.dev/)

Project READMEs contain architecture, setup, test methodology, evaluation trade-offs and known limitations. Metrics are repository-reported and demo links are provided for exploration.

## How I work with AI assistants

These are built with AI assistance, which is worth saying plainly because the interesting work is what has to exist around a model to make its output safe to ship. Tellsight, TaxCite and InvoiceFlow each carry a "How this was built" section naming what the model got wrong and what caught it. The short version: AI output is validated against a known-good set before it is stored, prompts are graded by a judge model that is deliberately not the model being graded, and published numbers get revised in public when a larger sample disagrees with them.

## Open source

Two pull requests open against projects I do not own. Neither is merged.

**[langchain4j #5708](https://github.com/langchain4j/langchain4j/pull/5708)**: RAG chunking overlaps on purpose, so adjacent retrieved segments repeat text and the model pays for that twice. `OverlapRemovingContentAggregator` trims the duplicated span where two adjacent segments of the same document meet, reading the splitter's own index metadata rather than guessing from content. A decorator over any `ContentAggregator`, so the stock retriever is untouched. 15 tests, 8/8 checks green. A maintainer called it the cleanest of four competing PRs for the issue and asked for the logic to move; reworked in two days. Silent since September.

**[ragas #3147](https://github.com/vibrantlabsai/ragas/pull/3147)**: `is_finished()` returned False for every Anthropic completion, so an evaluation run counted finished responses as truncated. langchain-anthropic reports the stop reason under both `finish_reason` and `stop_reason`, and Ragas read one of them. Filed [#3146](https://github.com/vibrantlabsai/ragas/issues/3146) with a reproduction first, then the fix. +131/-9. A reviewer outside the project exported the branch, ran the unit suite (978 passed) and approved it. That reviewer also found four regressions my first version introduced, which the eleven tests I had added could not see, and the second commit fixes them.

## Stack

- **AI:** LangGraph, LangSmith, Anthropic SDK, pgvector, Voyage AI, Ragas, RAG, SSE streaming, eval harnesses
- **Languages:** Python, TypeScript, Go, Java, C#
- **Backend:** FastAPI, Express 5, Spring Boot 4, ASP.NET Core, Node.js
- **Data:** PostgreSQL, Redis, BullMQ, SQLAlchemy, EF Core, Drizzle ORM
- **Infra:** AWS EC2, RDS, ECR, Terraform, Docker, Helm, GitHub Actions OIDC, CloudWatch
- **Testing:** pytest + respx, Vitest + Playwright, Testcontainers, xUnit, Ragas

## Contact

[LinkedIn](https://www.linkedin.com/in/coreystevensdev/) · cstevens3446@gmail.com
