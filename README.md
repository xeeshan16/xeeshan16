<div align="center">

# Hi, I'm Zeeshan Imdad 👋

### Lead Backend Engineer at ADCB · Payments, event streaming & agentic AI

<a href="https://xeeshan16.github.io"><img alt="Portfolio: xeeshan16.github.io" src="https://img.shields.io/badge/Portfolio-xeeshan16.github.io-111827?style=for-the-badge&logo=astro&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/zeeshan-imdad"><img alt="LinkedIn: zeeshan-imdad" src="https://img.shields.io/badge/LinkedIn-zeeshan--imdad-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDEgMSAwLTQuMTI1IDIuMDYyIDIuMDYyIDAgMCAxIDAgNC4xMjV6TTcuMTE5IDIwLjQ1MkgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D"/></a>
<a href="mailto:zeeshanimdad1614@gmail.com"><img alt="Email Zeeshan" src="https://img.shields.io/badge/Email-Get_in_touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://leetcode.com/u/zeeshan_16"><img alt="LeetCode: zeeshan_16" src="https://img.shields.io/badge/LeetCode-zeeshan__16-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/></a>

</div>

## 🧑‍💻 About me

I build backend systems for payments, event streaming and agentic AI, and lead a team of six engineers at **ADCB** in Abu Dhabi.

Right now I own card and wallet payment services and a multi-agent AI Operations Copilot that on-call engineers use during live incidents. Before ADCB I built observability services at SolarWinds, banking integrations at Publicis Sapient, and a telemetry ingestion pipeline at Wipro.

Most of my production work is proprietary. Case studies with architecture diagrams are on my **[portfolio](https://xeeshan16.github.io)**.

- 🤖 **AI Operations Copilot**: LangGraph multi-agent assistant with a validation gate and human sign-off on every action. ~60% lower MTTR across 10 banking services.
- 💳 **Payment orchestration**: Kafka- and SQS-driven architecture with idempotent consumers, back-pressure and circuit breakers for 100K+ card and payment transactions.
- 📈 **Observability platform**: Go stream processors and Java ETL workers feeding ClickHouse with sub-second p99 queries, plus streaming anomaly detection alerting on a 1-second cadence.
- 🛰️ **Telemetry ingestion**: Java and Go pipeline with Kafka and Redis on Kubernetes that absorbed 4x traffic growth at 99.95% availability.

## 📂 Projects on GitHub

| Project | What it is |
| --- | --- |
| 💸 **[payment-simulator](https://github.com/xeeshan16/payment-simulator)** | Synthetic payment service in Go: idempotent transfers, double-entry ledger, transactional outbox to Kafka and an idempotent consumer with a dead-letter topic. Integration-tested against real Postgres. |
| 🧰 **[devtools-hub](https://github.com/xeeshan16/devtools-hub)** | Privacy-first developer utilities (JSON, JWT, regex, cron, diff, token counter and more), all client-side. Next.js and TypeScript. [Live site](https://devtools-hub-sigma.vercel.app) |
| 🔁 **[agent-replay](https://github.com/xeeshan16/agent-replay)** | Record, replay and regression-gate AI agent runs in Python: OpenTelemetry GenAI ingest into PostgreSQL, deterministic tool replay behind a side-effect sandbox, first-divergence diffs, layered scoring and a CI gate with confidence intervals. |
| 🛡️ **[mcp-warden](https://github.com/xeeshan16/mcp-warden)** | Self-hosted policy, budget and audit gateway for AI agent tool calls over MCP, in Python/FastAPI: per-agent API keys, deny-overrides policy-as-code, rate limits and budgets on PostgreSQL, human approval for risky calls, metadata-only audit log, Prometheus and OpenTelemetry. |
| 📨 **[kafka-llm-enricher](https://github.com/xeeshan16/kafka-llm-enricher)** | Exactly-once, budgeted LLM enrichment for Kafka streams on Spring Boot: a PostgreSQL result ledger so retries and replays never pay twice, schema-validated output, per-key ordering, rate limits, per-tenant cost caps, PII masking and dead-letter topics, with Micrometer and OpenTelemetry. |
| 🎯 **[decision-gate](https://github.com/xeeshan16/decision-gate)** | Calibrated thresholds and human-in-the-loop routing for AI decision models, in Python/FastAPI: logs decisions and outcomes in PostgreSQL, fits calibrators, selects thresholds that meet an error budget with statistical bounds, routes to auto, verify or a review queue, tightens automatically on drift, and compares candidate models in shadow. |
| 🔐 **[script-sentinel](https://github.com/xeeshan16/script-sentinel)** | Self-hosted integrity monitoring for the third-party scripts your pages load, in Python/FastAPI: inventories and hashes every script, PCI DSS 6.4.3 approvals with a hash-chained audit trail, change findings with a JS-aware diff and skimmer heuristics, a scheduled worker with signed webhooks from a transactional outbox, CSP report ingest at volume (buffered or Kafka) and a CSP builder, verifiable 6.4.3/11.6.1 evidence exports, API keys, Prometheus and OpenTelemetry. |
| 📍 **[ci-pinpoint](https://github.com/xeeshan16/ci-pinpoint)** | Finds the exact log lines that broke a CI build and explains why, with every cited line verified against the log, in Python: a CLI, an MCP server for coding agents and a GitHub Action, working with local models via Ollama. Secrets are redacted and log text is treated as untrusted input. On 584 held-out labelled CI logs it shows the failure in 91.6% of logs vs 69.7% for `tail` at the same token budget. |
| 🔼 **[upgrade-impact](https://github.com/xeeshan16/upgrade-impact)** | Tells whether a Dependabot or Renovate bump touches your code, in Python: breaking changes extracted from the release notes as cited claims, matched to your usages (Python and JS/TS) and reviewed by a model, with every claim cited to a release-note line and a code line, both verified. A CLI, a GitHub Action and an MCP server, working with local models via Ollama. Measured on held-out real bump PRs against grep and naive-prompt baselines. |
| 🗂️ **[Portfolio](https://github.com/xeeshan16/xeeshan16.github.io)** | Astro site with case studies and architecture diagrams, deployed to GitHub Pages. |

## 🛠️ Tech stack

<p align="center">
  <img alt="Java, Go, Python, Kotlin, TypeScript, Spring, FastAPI, Django, Kafka, RabbitMQ, PostgreSQL, Redis, MongoDB, DynamoDB, Kubernetes, Docker, Terraform, GitHub Actions, AWS, GCP, Azure, Prometheus, Linux" src="https://skillicons.dev/icons?i=java,go,python,kotlin,ts,spring,fastapi,django,kafka,rabbitmq,postgres,redis,mongodb,dynamodb,kubernetes,docker,terraform,githubactions,aws,gcp,azure,prometheus,linux&perline=12" />
</p>

<p align="center">
  <img alt="Oracle" src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white"/>
  <img alt="ClickHouse" src="https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black"/>
  <img alt="Apache Spark" src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=grpc&logoColor=white"/>
  <img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/>
  <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white"/>
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white"/>
  <img alt="Azure OpenAI" src="https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=openai&logoColor=white"/>
  <img alt="RAG with Pinecone" src="https://img.shields.io/badge/RAG-Pinecone-000000?style=flat-square"/>
</p>

## 📊 GitHub stats

<p align="center">
  <img height="165" alt="Zeeshan's GitHub stats" src="./profile/stats.svg" />
  <img height="165" alt="Zeeshan's most used languages" src="./profile/top-langs.svg" />
</p>

## 🏆 Certifications and recognition

- 🎓 **Oracle**: Certified Professional Java · OCI Multicloud Architect Professional · OCI Generative AI Professional · OCI Developer Professional · AI Vector Search Professional
- 📨 **Confluent**: Apache Kafka Fundamentals
- 🌐 **Distributed Systems & Cloud Computing** Specialization
- 🧠 **Competitive programming**: 1000+ problems solved on LeetCode and GeeksforGeeks · 2nd place regionally, ICPAC · 3rd place, HOWATHON 2022
