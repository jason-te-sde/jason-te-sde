# Jason Te

Software engineer working on distributed systems, storage and AI engineering. M.S. in Computer Science at Northeastern University (Seattle), graduating May 2027. Looking for new-grad roles in backend, infrastructure and AI engineering.

[Email](mailto:jason.te.sde@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jason-te-sde) · [Portfolio](https://jason-te.vercel.app)

## Distributed systems and storage

- [keel](https://github.com/jason-te-sde/keel): distributed key-value store in Java on Raft written from scratch, with linearizable reads and writes. Asynchronous Raft sends raised leader reads from 3,962/s to 6,598/s on the same three machines.
- [distributed-job-queue](https://github.com/jason-te-sde/distributed-job-queue): job queue for Go services on PostgreSQL, with fencing tokens, fair scheduling between tenants and KEDA autoscaling. It drained a 1,000,000-job backlog on Kubernetes at 1,648 to 1,664 jobs/s with no job lost.
- [shale](https://github.com/jason-te-sde/shale): embedded LSM-tree key-value store in C++20, tested by a deterministic crash simulator.
- [quarry](https://github.com/jason-te-sde/quarry): vectorized SQL query engine in C++20 over Apache Arrow and Parquet, with every test result checked against DuckDB. A join-estimate fix took Q5 from 4,730 ms to 590.5 ms.
- [weir](https://github.com/jason-te-sde/weir): real-time risk features and reconciliation for payment events with Kafka and PyFlink, exactly-once and byte for byte equal to a pure-Python reference.
- [cairn](https://github.com/jason-te-sde/cairn): model registry for Java with immutable versions, content-addressed artifacts and exactly-once side effects.

## Full-stack

- [till](https://github.com/jason-te-sde/till): game store on an inventory ledger that cannot oversell, built with React, Spring Boot, Kafka and PostgreSQL. Load-tested on AWS at 8,000 concurrent shoppers with a p99 of 134 ms.
- [collabdocs](https://github.com/jason-te-sde/collabdocs): real-time collaborative editor using Yjs over Socket.IO, with live cursors, presence, offline editing and a role check on every route and socket event.

## AI engineering

- [sluice](https://github.com/jason-te-sde/sluice): durable runtime for AI agents. Writes run only after a person approves the exact plan, and at most once across worker crashes. A 72-hour soak with 83,000 worker kills produced 0 duplicate commits.
- [lockkeeper](https://github.com/jason-te-sde/lockkeeper): Jira agent whose writes run only after a person approves the exact diff.
- [arxiv-research-agent](https://github.com/jason-te-sde/arxiv-research-agent): research agent that answers questions about arXiv papers with cited answers, using two-stage retrieval and a ReAct loop.
- [nano-claude-code](https://github.com/jason-te-sde/nano-claude-code): terminal coding agent for Anthropic, OpenAI-compatible and local models, with a model per role.
- [jd-resume-tailor](https://github.com/jason-te-sde/jd-resume-tailor): builds a one-page resume for a job description from a bank of facts, and checks every rewritten bullet against the facts it cites.
- [kernelforge](https://github.com/jason-te-sde/kernelforge): generates and autotunes C++20 NEON kernels for GEMM, attention and MoE on the Apple M2 CPU, with random, cost-model and LLM-agent search.
- [timeseriesguard](https://github.com/jason-te-sde/timeseriesguard): four anomaly detectors compared on the Server Machine Dataset under an event-level protocol, with leakage guards the code enforces. Headline event-level AUC-PR is 0.70.

## Tools

Java, Go, C++, Python, TypeScript · Spring Boot, FastAPI, React, Next.js · PostgreSQL, Redis, Kafka, Flink · AWS, Kubernetes, Helm, Terraform, Docker · Prometheus, Grafana, OpenTelemetry
