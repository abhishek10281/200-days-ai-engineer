# 200 Days to Full Stack AI Engineer

My 200-day journey from senior frontend engineer to full-stack AI engineer: backend, agentic AI, system design, DevOps, cyber security and DSA, with a progress tracker app deployed on Vercel.

- **Start:** 8 December 2026
- **Finish:** 25 June 2027
- **Pace:** about one concept per study day, with DSA practice alongside
- **Live tracker:** _coming soon_

---

## Why

I've spent 8+ years building frontends with React, Next.js, TypeScript and Angular. This repo is my public log of becoming an engineer who can design, build, ship and secure AI products end to end. I learn by building, so every phase ends with a project.

## The plan

| Phase | Days | Focus |
|---|---|---|
| Backend | 1–40 | APIs, auth, databases, caching, queues, testing |
| AI Agentic | 41–100 | LLMs, RAG, tool calling, MCP, agents, evals |
| System Design (HLD) | 101–140 | Scale, distributed data, event-driven architecture |
| DevOps | 141–175 | Docker, Kubernetes, CI/CD, cloud, observability |
| Cyber Security | 176–200 | OWASP, web and API security, prompt injection |
| DSA | 1–200 | 3–4 problems a week, all the way through |

AI Agentic gets the most time on purpose. It's the part employers will check by asking what you've built.

---

## Concepts (120)

Legend: ⬜ not started · 🟨 in progress · ✅ done

### 1. Backend (Days 1–40)

- [ ] REST APIs
- [ ] HTTP and status codes
- [ ] Authentication with JWT
- [ ] OAuth 2.0
- [ ] Sessions and cookies
- [ ] SQL vs NoSQL
- [ ] Database indexing
- [ ] Transactions and ACID
- [ ] ORM and migrations
- [ ] Caching with Redis
- [ ] Message queues
- [ ] Rate limiting
- [ ] WebSockets
- [ ] Background jobs
- [ ] File uploads to S3
- [ ] Pagination
- [ ] API versioning
- [ ] Input validation
- [ ] Logging and monitoring
- [ ] Unit and integration tests

**Project:** a production-style REST API with auth, Postgres, Redis caching, a job queue and tests.

### 2. AI Agentic (Days 41–100)

- [ ] LLM fundamentals
- [ ] Tokens and context window
- [ ] Prompt engineering
- [ ] Structured outputs
- [ ] Embeddings
- [ ] Vector databases
- [ ] RAG pipelines
- [ ] Chunking strategies
- [ ] Reranking
- [ ] Tool calling
- [ ] MCP protocol
- [ ] ReAct agent loop
- [ ] Planning and reflection
- [ ] Agent memory
- [ ] Multi-agent systems
- [ ] Agent orchestration
- [ ] Guardrails
- [ ] Evals
- [ ] Observability and tracing
- [ ] Fine-tuning with LoRA

**Project:** a RAG and tool-calling agent with evals, tracing and a real UI.

### 3. System Design / HLD (Days 101–140)

- [ ] Scalability
- [ ] Load balancing
- [ ] Caching
- [ ] CDN
- [ ] Database sharding
- [ ] Replication
- [ ] Consistent hashing
- [ ] CAP theorem
- [ ] PACELC
- [ ] Consistency models
- [ ] Kafka and pub/sub
- [ ] Event-driven architecture
- [ ] Microservices
- [ ] API gateway
- [ ] Rate limiter design
- [ ] Bloom filter
- [ ] Circuit breaker
- [ ] Saga pattern
- [ ] Blob storage
- [ ] Back-of-envelope estimation

**Project:** written design docs for 5 classic systems, such as a URL shortener, a chat app, a news feed, a rate limiter and an LLM gateway.

### 4. DevOps (Days 141–175)

- [ ] Linux and Bash
- [ ] Networking basics
- [ ] Git and GitHub
- [ ] Docker
- [ ] Docker Compose
- [ ] Kubernetes
- [ ] Helm
- [ ] CI/CD pipelines
- [ ] GitHub Actions
- [ ] AWS cloud
- [ ] Terraform
- [ ] Ansible
- [ ] Nginx reverse proxy
- [ ] Load balancers
- [ ] Prometheus
- [ ] Grafana
- [ ] ELK logging
- [ ] Blue-green deploys
- [ ] Auto scaling
- [ ] Secrets management

**Project:** containerize the agent app, deploy it to the cloud with Terraform and GitHub Actions, and add dashboards.

### 5. Cyber Security (Days 176–200)

- [ ] OWASP Top 10
- [ ] SQL injection
- [ ] XSS
- [ ] CSRF
- [ ] CORS
- [ ] SSRF
- [ ] HTTPS and TLS
- [ ] Hashing and encryption
- [ ] Password hashing
- [ ] Secure sessions
- [ ] JWT security
- [ ] OAuth security
- [ ] Secrets management
- [ ] IAM and least privilege
- [ ] Security headers and CSP
- [ ] Rate limiting and DDoS
- [ ] Input validation
- [ ] Dependency scanning
- [ ] Penetration testing
- [ ] Prompt injection

**Project:** a security audit of my own apps, including prompt-injection tests on the agent.

### 6. DSA (Days 1–200, alongside)

- [ ] Arrays and strings
- [ ] Hashing
- [ ] Two pointers
- [ ] Sliding window
- [ ] Prefix sum
- [ ] Binary search
- [ ] Stack and queue
- [ ] Monotonic stack
- [ ] Linked list
- [ ] Recursion
- [ ] Backtracking
- [ ] Trees and BST
- [ ] Heap / priority queue
- [ ] Tries
- [ ] Graphs BFS/DFS
- [ ] Topological sort
- [ ] Dijkstra
- [ ] Union find
- [ ] Greedy
- [ ] Dynamic programming

**Target:** 3–4 problems a week, roughly 100+ by Day 200.

---

## The tracker app

A small web app to keep me honest. It's deployed on Vercel.

- **Today:** a daily minutes goal, streak, days studied this week, "Day X of 200", and a grid with one square for every day of the plan
- **On track or behind:** target dates for each phase, and how many concepts I'm behind
- **Roadmap:** each concept has a status, a 1–5 confidence score, notes, saved links and logged time
- **Study log:** every session with minutes, focus, notes and concepts covered, exportable as a spreadsheet file
- **Weekly review:** wins and blockers, with a one-tap report to send to an accountability partner
- **Material:** starter resources for each phase (official docs, roadmap.sh, OWASP, NeetCode) and a project idea
- **Settings:** adjust phase lengths in 5-day steps, plus backup and restore

Progress is stored in the browser. Use **Settings → Backup** to move it between devices.

### Run locally

```bash
npm install
npm run dev
```

### Deploy

Import this repo on [vercel.com](https://vercel.com) and click **Deploy**. No settings needed.

---

## Weekly log

| Week | Dates | Concepts done | DSA problems | Highlight |
|---|---|---|---|---|
| 1 | 8–14 Dec 2026 | | | |

---

## Resources

- [roadmap.sh](https://roadmap.sh): Backend, AI Engineer, DevOps, System Design and Cyber Security roadmaps
- [NeetCode](https://neetcode.io): DSA patterns and problem lists
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Model Context Protocol](https://modelcontextprotocol.io)
- Official docs for each tool as I go

## Connect

Following along? I post progress updates on LinkedIn. Feedback and resource suggestions are welcome in Issues.

## License

MIT
