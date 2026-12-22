<!-- ============ Header banner (animated gradient wave) ============ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8E2DE2,100:4A00E0&height=220&section=header&text=Jason%20Te&fontSize=80&fontColor=ffffff&fontAlignY=36&desc=Software%20Engineer%20%C2%B7%20Distributed%20Systems%20%C2%B7%20AI%20Engineering&descSize=18&descAlignY=58&animation=fadeIn" width="100%"/>
</p>

<!-- ============ Typing animation subtitle ============ -->
<p align="center">
  <a href="https://github.com/jason-te-sde">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=8E2DE2&center=true&vCenter=true&width=640&lines=Distributed+systems+you+can+crash-test;AI+systems+measured%2C+not+demoed;M.S.+CS+%40+Northeastern%2C+May+2027" alt="Typing SVG"/>
  </a>
</p>

<!-- ============ Contact badges ============ -->
<p align="center">
  <a href="mailto:jason.te.sde@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/jason-te-sde"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/jason-te-sde"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <img src="https://komarev.com/ghpvc/?username=jason-te-sde&style=for-the-badge&color=8E2DE2" alt="profile views"/>
</p>

---

## 🧑‍💻 About Me

I build systems whose claims can be checked: every number below links to the test, benchmark or
committed run that produced it.

- 🎓 M.S. in Computer Science at Northeastern University (Seattle), graduating May 2027
- 🔭 Looking for new-grad roles in backend, distributed systems and AI engineering
- 📫 [jason.te.sde@gmail.com](mailto:jason.te.sde@gmail.com) · [portfolio](https://jason-te.vercel.app)

---

## 🧱 Distributed systems and storage

| Project | What it is | A number you can check |
| --- | --- | --- |
| [**till**](https://github.com/jason-te-sde/till) | Full-stack game store that cannot oversell | p99 [**134 ms**](https://github.com/jason-te-sde/till#performance) at 8,000 concurrent shoppers on AWS, down from 20.8 s |
| [**keel**](https://github.com/jason-te-sde/keel) | Raft key-value store in Java, built from scratch | [**740,893**](https://github.com/jason-te-sde/keel#performance) operations through crashes and partitions, all linearizable |
| [**shale**](https://github.com/jason-te-sde/shale) | Crash-safe LSM-tree storage engine in C++20 | Survives [**200**](https://github.com/jason-te-sde/shale/blob/main/docs/testing.md#the-real-crash-test) real `kill -9` crashes in every CI run |
| [**quarry**](https://github.com/jason-te-sde/quarry) | Vectorized SQL engine in C++20, tested against DuckDB | One join-estimate fix took Q5 from 4,730 to [**590.5 ms**](https://github.com/jason-te-sde/quarry#performance) |
| [**distributed-job-queue**](https://github.com/jason-te-sde/distributed-job-queue) | Job queue for Go services, backed by PostgreSQL | Drained [**1M jobs**](https://github.com/jason-te-sde/distributed-job-queue#performance) on Kubernetes with none lost |
| [**weir**](https://github.com/jason-te-sde/weir) | Real-time payment risk monitoring on Kafka and Flink | Output [**byte-identical**](https://github.com/jason-te-sde/weir/blob/main/docs/multihost-soak.md) to a reference across 30 TaskManager kills |
| [**CollabDocs**](https://github.com/jason-te-sde/collabdocs) | Real-time collaborative editor on Yjs and Next.js | [**6.2 ms**](https://github.com/jason-te-sde/collabdocs#performance) p95 sync latency with 50 editors on one document |

## 🤖 AI engineering

| Project | What it is | A number you can check |
| --- | --- | --- |
| [**arxiv-research-agent**](https://github.com/jason-te-sde/arxiv-research-agent) | Research agent for arXiv papers, with verified citations | Reranking lifts MRR@5 from 0.486 to [**0.650**](https://github.com/jason-te-sde/arxiv-research-agent#results) |
| [**sluice**](https://github.com/jason-te-sde/sluice) | Durable runtime for AI agents, with human approval | 83,000 worker kills, [**0 duplicate writes**](https://github.com/jason-te-sde/sluice#performance) |
| [**lockkeeper**](https://github.com/jason-te-sde/lockkeeper) | Jira agent that writes only after a person approves | [**0 unauthorized writes**](https://github.com/jason-te-sde/lockkeeper#results) in 25 attack cases |
| [**jd-resume-tailor**](https://github.com/jason-te-sde/jd-resume-tailor) | Resume tailoring that checks every claim against your facts | Unsupported claims fall from 36.7% to [**9.7%**](https://github.com/jason-te-sde/jd-resume-tailor#performance) of bullets (qwen3:8b) |
| [**kernelforge**](https://github.com/jason-te-sde/kernelforge) | Kernel autotuner for Apple M2 NEON, with LLM-agent search | GEMM at [**430 GFLOP/s**](https://github.com/jason-te-sde/kernelforge#results), 78% of measured peak |
| [**timeseriesguard**](https://github.com/jason-te-sde/timeseriesguard) | Anomaly detection on server metrics, with leakage guards | [**0.70**](https://github.com/jason-te-sde/timeseriesguard#results) event-level AUC-PR, vs. under 0.05 for random scores |
| [**nano-claude-code**](https://github.com/jason-te-sde/nano-claude-code) | Terminal coding agent for cloud and local models | [**4,956**](https://github.com/jason-te-sde/nano-claude-code/blob/main/docs/testing.md#numbers) tests at 99.9% coverage |
| [**cairn**](https://github.com/jason-te-sde/cairn) | Model registry in Java with exactly-once side effects | [**3.17M**](https://github.com/jason-te-sde/cairn#performance) invariant checks over 1,000 seeds, zero violations |

---

## 🛠️ Tech Stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C"/>
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
</p>

**Backend & API**
<p>
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/WebSocket-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="WebSocket"/>
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka"/>
  <img src="https://img.shields.io/badge/Apache%20Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white" alt="Apache Flink"/>
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"/>
  <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle"/>
</p>

**Frontend**
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
</p>

**AI / ML**
<p>
  <img src="https://img.shields.io/badge/Anthropic%20Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Anthropic Claude"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=for-the-badge&logo=databricks&logoColor=white" alt="ChromaDB"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

**Databases**
<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
</p>

**Cloud & DevOps**
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm"/>
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
</p>

**Observability**
<p>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/Grafana%20Loki-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Loki"/>
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"/>
</p>

---

## 📈 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=jason-te-sde&theme=gruvbox_light&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub Streak"/>
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=jason-te-sde&theme=zenburn" alt="GitHub Profile Summary Card" />
</p>

## 🐍 Contribution Snake

<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/jason-te-sde/jason-te-sde/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jason-te-sde/jason-te-sde/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/jason-te-sde/jason-te-sde/output/github-snake.svg" />
</picture>

<!-- ============ Footer wave ============ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4A00E0,100:8E2DE2&height=100&section=footer" width="100%"/>
</p>
