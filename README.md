# FlyRank internship — nine Node.js backend services

I built these services during my FlyRank internship from July to October 2026. Each includes its own tests and setup instructions. Start with the background worker to see how I handle retries and duplicate requests, then explore the Express APIs, SQLite and PostgreSQL projects.

![BE-06 queues text analysis, returns HTTP 202 and exposes job status and alerts for failed work.](docs/job-flow.svg)

## Start here

- **[BE-06: Background job](weeks/week-06/backend/BE-06-background-job)**. The API answers `202` straight away and a worker does the slow part. Failed jobs are retried up to three times and then raise an alert. A repeated idempotency key never does the work twice, and jobs left open by a restart run again.
- **[BE-09: Decision Flow Studio](weeks/week-09/backend/BE-09-decision-flow)**. A React Flow editor for YES/NO decision paths. A language model answers each node, the server accepts only `YES` or `NO`, and loops are stopped before they can run forever. Runs without an API key in mock mode.

```bash
cd weeks/week-06/backend/BE-06-background-job
npm install
npm test
```

## Backend services

| Week | Service | What it shows |
| --- | --- | --- |
| 01 | [BE-01: CRUD API](weeks/week-01/backend/BE-01-crud-api) | Routes and input checks, data in memory |
| 02 | [BE-02: SQLite API](weeks/week-02/backend/BE-02-sqlite-api) | The same API with a database |
| 03 | [BE-03: Auth API](weeks/week-03/backend/BE-03-auth-api) | Supabase login and protected routes |
| 04 | [BE-04: Containerized API](weeks/week-04/backend/BE-04-containerized-api) | PostgreSQL and the app in Docker Compose |
| 05 | [BE-05: Polite scraper](weeks/week-05/backend/BE-05-polite-scraper) | Scraping without overloading the site |
| 06 | [BE-06: Background job](weeks/week-06/backend/BE-06-background-job) | Worker, retries, idempotency keys |
| 07 | [BE-07: AI quiz API](weeks/week-07/backend/BE-07-ai-api) | Checking model output before using it |
| 08 | [BE-08: PDF reports](weeks/week-08/backend/BE-08-pdf-reports) | Report jobs with a download link |
| 09 | [BE-09: Decision Flow Studio](weeks/week-09/backend/BE-09-decision-flow) | React Flow editor and Inngest workflow |

Dependencies and environment variables are separate for each service. Use the `.env.example` where there is one. BE-04 needs its Docker Compose stack running before `npm test`.

<details>
<summary><b>AI fluency track: written assignments</b></summary>

- [FL-01: Workflow audit](weeks/week-01/ai-fluency/FL-01-workflow-audit)
- [FL-02: Portfolio sitemap](weeks/week-02/ai-fluency/FL-02-portfolio-sitemap)
- [FL-02: Prompting fundamentals](weeks/week-02/ai-fluency/FL-02-prompting-fundamentals)
- [FL-03: Proof statement](weeks/week-03/ai-fluency/FL-03-proof-statement)
- [FL-04: Cases](weeks/week-04/ai-fluency/FL-04-cases)
- [FL-05: Prompt ladder](weeks/week-05/ai-fluency/FL-05-prompt-ladder)
- [FL-06: Week 3 foundations](weeks/week-03/ai-fluency/FL-06-week3-foundations)
- [FL-07: Portfolio page](weeks/week-07/ai-fluency/FL-07-blank-live)

</details>

---

[Aayush Motwani](https://github.com/aayushmotwani-dev) · [Engineering portfolio](https://aayushmotwani.vercel.app/)
