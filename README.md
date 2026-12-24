# Hey, I'm Emmanuel 👋🏾

I'm a **Cloud Platform / DevOps Engineer** with 3+ years of experience building and running production infrastructure across cloud, AI, blockchain, and data-heavy systems.

Since Dec 2026 I also work with **G2i** as a **Software Engineer (Contractor)** on AI projects for a leading Frontier Lab.

I lead cloud and platform infrastructure at **[RestoreAI](https://restoreai.ghostdog.io/)**, where I own deployments, reliability, observability, security, databases, and GPU-backed workloads. Before that, I was a **Founding DevOps & NodeOps Engineer at [GlueX Protocol](https://x.com/GluexProtocol)**, running production blockchain infrastructure and RPC across 15+ networks.

I like infrastructure work where the result is easy to measure: **lower cost, lower latency, fewer failures, and less time spent babysitting systems.** For small teams I usually recommend plain Docker, Docker Compose, Coolify, or Dokploy over Kubernetes, unless the workload actually needs Kubernetes.

## A few things I've worked on

- **~66% lower AWS spend** at GlueX, from roughly **$25k/month to $8.5k/month**.
- **~8× faster production latency**, cutting a critical RPC path from ~2s to **under 250ms**.
- Cut Ethereum `eth_call` latency on **Multicall batches of 20 from ~500ms to ~50ms** by routing to healthy nodes, pooling connections, and tuning the network path.
- Operated **full/archive nodes and high-availability RPC infrastructure across 15+ blockchain networks**.
- Cut dev/staging AWS spend at RestoreAI from roughly **$700/day to $200/day** through GPU right-sizing and cleaning up stale resources.
- Built **[KraiNode](https://krainode.krissemmy.com)**, a multi-chain RPC diagnostics tool used by **650+ users**.

## What I work on

- **Cloud & Platform:** AWS, Nebius, Hetzner, Terraform, Terragrunt, Docker, Docker Compose, Coolify, Dokploy, Kubernetes, GitHub Actions
- **Reliability & Observability:** Prometheus, Grafana, Loki, OpenTelemetry, SLOs, alerting, incident response, backups and recovery
- **Blockchain Infrastructure:** EVM JSON-RPC, full/archive nodes, RPC routing, failover, Multicall batching, snapshots, node performance tuning
- **AI Infrastructure:** GPU workloads, NVIDIA NIM/VSS, inference serving, workload sizing, deployment and cost optimization
- **Data & APIs:** PostgreSQL, pgvector, MySQL, MongoDB, DynamoDB, Python, FastAPI

## Selected projects

### [KraiNode](https://github.com/krissemmy/krainode-rpc-proxy)
A multi-chain JSON-RPC playground for testing endpoints, benchmarking latency, and finding degraded RPC providers.  
**Live:** [krainode.krissemmy.com](https://krainode.krissemmy.com)

### [EVM Node RPC Benchmark](https://github.com/krissemmy/evm-node-rpc-benchmark)
A FastAPI and aiohttp load tester that hits an EVM RPC endpoint at a fixed requests-per-second rate and reports latency, p90/p95/p99, and error rate from a small web UI.  
**Live:** [rpc.benchmark.krissemmy.com](https://rpc.benchmark.krissemmy.com/)

### [ShipCheck](https://github.com/krissemmy/shipcheck)
A deployment-readiness checker for live web apps. Paste a URL and it checks HTTPS, reachability, response time, health endpoints, security headers, and page metadata.  
**Live:** [shipcheck.krissemmy.com](https://shipcheck.krissemmy.com)

### [Evaboot API Reliability Probe](https://github.com/krissemmy/evaboot-api-reliability)
A Python CLI that checks OpenAPI contract drift, runs safe live API checks, validates async job and webhook payloads, and plugs reliability checks into CI.

### [Cloud Infrastructure Migration Case Study](https://www.krissemmy.com/projects/case-study-migrating-infrastructure-for-a-startup)
How I moved a live startup from managed hosting to Coolify on Hetzner, with backups, and left the team a setup they could run themselves.

## Consulting

I do infrastructure consulting for early-stage teams, mostly on **cloud migrations, deployment systems, reliability, cost reduction, databases, backups, and operational handover**. See what clients say on my **[consulting page](https://www.krissemmy.com/consulting)**.

Outside work, I like music, trying new recipes, and building small tools that solve annoyingly specific engineering problems.

## Let's connect

- **Portfolio:** [krissemmy.com](https://www.krissemmy.com)
- **LinkedIn:** [Emmanuel Christopher](https://www.linkedin.com/in/emmanuel-christopher/)
- **X:** [@chris__emma](https://x.com/chris__emma)
- **Email:** [krissemmy17@gmail.com](mailto:krissemmy17@gmail.com)

If you're building something where infrastructure is getting expensive, fragile, or distracting for the product team, that's usually where I'm useful.
