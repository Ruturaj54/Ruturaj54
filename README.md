# Ruturaj Dharne

**AI & backend engineer** · SDE-2 at Parallel Wireless (4G/5G Open RAN) · Pune, India

I ship LLM systems into messy production: flaky telecom CI, noisy logs, edge devices. RAG, agents and MCP on Python backends, React on top, Docker and Kubernetes underneath, and enough C to debug the stack below.

[LinkedIn](https://www.linkedin.com/in/ruturaj-dharne) · [Email](mailto:ruturajdharne9@gmail.com) · [LeetCode](https://leetcode.com/ruturaj_ramchandra_dharne/)

---

### Shipped in production at Parallel Wireless

<sub>Company code is private. Happy to walk through the designs.</sub>

- **AI failure-triage service:** a RAG + LLM service that reads CI logs and decides *infra issue or real bug*. Replaced manual first-pass triage, moved bug closure to same-day and improved debuggability by over 20% company-wide.
- **TC Executor:** a Flask/REST platform that schedules and tracks test suites across CI, and generates Pytest code from internal docs with RAG. Used by the QA and stack teams.
- **Agentic code generation in CI:** a custom Claude skill turns a one-file data-model edit into every dependent artifact, and CI publishes the result over REST. Now the company-wide workflow.
- **CRV dashboard:** Django REST + React, Dockerized, behind SSO/OAuth2. Per-commit stack health and coverage, reviewed daily.
- **Core-Stacks CI:** the Jenkins/Groovy pipeline I designed as an intern and own today. Took it from unstable to a very low failure rate (Star Award).
- **EventLogging (C):** fixed a producer–consumer race that silently dropped log records under load, using a bounded ring buffer with backpressure.

### Public work

| Repo | What it is |
|---|---|
| [Customized-Virtual-File-System](https://github.com/Ruturaj54/Customized-Virtual-File-System) | Linux-style virtual file system in C: inodes, file table, per-process FD table, syscalls, interactive shell |
| [Generic-Data-Structure-Programming](https://github.com/Ruturaj54/Generic-Data-Structure-Programming) | Template-based C++ library of linked lists, stacks and queues |
| [Linux-System-Programming](https://github.com/Ruturaj54/Linux-System-Programming) | POSIX system-call exercises in C |
| [ruturaj-blueprint](https://github.com/Ruturaj54/ruturaj-blueprint) | Planning PWA: React 18 + TypeScript, Netlify Functions for scheduled email digests and web push |

### Stack

**AI:** RAG · LangGraph · LangChain · MCP · embeddings and vector search · Claude, OpenAI, Gemini · YOLOv8 · OpenCV  
**Backend:** Python · FastAPI · Django/DRF · Flask · PostgreSQL · Redis · Celery · Elasticsearch  
**Frontend:** React · TypeScript  
**Infra:** Docker · Kubernetes · Helm · Jenkins · GitHub Actions · OpenStack · Linux  
**Systems:** C · C++ · POSIX threads · TCP/IP · 4G/5G RAN

<sub>B.Tech in AI & Data Science (9.21 CGPA) · Star Award, Parallel Wireless</sub>
