<h1 align="center">Karl David</h1>

<p align="center">
  <strong>Data engineering for real-world operations</strong><br>
  Rochester, NY · Cornell BS · USC Master of Professional Writing
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/karldavid-data/">LinkedIn</a> •
  <a href="https://github.com/KARLalpha4768/mindex-data-challenge">Data challenge</a> •
  <a href="mailto:alpha4768@gmail.com">alpha4768@gmail.com</a>
</p>

---

I build data tools for the operations side of a business, and I make sure the numbers can be traced and trusted.

Since 2017 I've been Business and HR Manager at Kham Enterprises, a snow-and-ice contractor serving New York State agencies and commercial sites. I run contracts, billing and compliance there, including certified payroll for prevailing-wage work, and I build the data tools behind that work. Before that I held communications and marketing roles at Xerox, JPMorgan Chase and Unisys.

### Projects

**[Mindex data challenge](https://github.com/KARLalpha4768/mindex-data-challenge)** · Python, pandas, SQLite · [dashboard](https://mindex-data-challenge.vercel.app/)
- Cleans three messy CSV files into a star schema: one fact table, four dimensions.
- Finds all 17 seeded defect classes; every source row has a recorded outcome.
- Reconciles net revenue to the source to the cent ($158,044.29), with each judgment call documented.

**Storm and fleet analytics prototype** · Kham Enterprises (private repo, walkthrough on request) · Python, PySpark, SQL, AWS, Terraform, CloudFormation
- Terraform for S3, Lambda and IAM with encryption, versioning and lifecycle rules.
- Pulls live National Weather Service observations for Rochester and matches them to service events.
- A PySpark job and a Databricks notebook build crew and site metrics, with pytest tests in CI.
- An operational (OLTP) database feeds an AWS Glue job that writes partitioned Parquet; Snowflake SQL (COPY, Snowpipe, MERGE, a dynamic table) and a QuickSight dataset report on it, and a DynamoDB table holds live check-ins.
- CloudFormation and CodePipeline define the stack alongside the Terraform. An end-to-end test checks that billing reconciles to the cent.
- All of it runs on synthetic data and is tested locally (PySpark, moto, DuckDB, cfn-lint). The AWS side is deployed to my own account: the first Glue run reconciled to the source to the cent, and a CodePipeline tests and redeploys on every merge. The Snowflake model ran on a trial account and reconciled to the same totals.

**Newark campus operations model** · Kham Enterprises (private repo) · JavaScript
- A planning model for a state campus snow contract: crew and fleet scenarios, salt mass balance, season costs, and checks against the bid's rules.
- Every number is traced to a source document or labeled as an assumption.

**[SentinelForge](https://github.com/KARLalpha4768/SentinelForge)** · Python, JavaScript · [demo](https://sentinelforge.vercel.app/sentinel_ops.html)
- A personal prototype for space-domain awareness, built by directing AI coding agents. It loads public satellite data; the sensor network is simulated.
- Its README spells out what's real, what's simulated and what's reference-only.

### How I work

- **Data first.** I profile the source before I model it, and I write down every decision a reviewer might question.
- **Prove the numbers.** Reconciliations, row accounting and tests, so a figure on a dashboard traces back to the records behind it.
- **AI-assisted, human-verified.** I build with AI coding tools and check their output with tests and code review before I trust it.

### Tools

| Area | Tools |
|---|---|
| Strongest | Python, SQL, pandas, data modeling, data-quality checks |
| Working knowledge | AWS (S3, Lambda, IAM), Terraform, PySpark, GitHub Actions, Next.js and TypeScript |
| Deployed on my own AWS account | AWS Glue, Athena, DynamoDB, CloudFormation, CodePipeline, CodeBuild |
| Ran on a Snowflake trial account | Snowflake: MERGE, dynamic table, reconciliation to the cent |
| Built and tested locally | QuickSight |
| Learning now | Power BI |
