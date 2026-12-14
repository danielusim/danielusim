# Hi there, I'm Daniel Usim 👋

Software Engineer building high-availability distributed infrastructure, developer tooling, and AI-powered operational workflows, currently supporting a distributed metadata platform at Amazon. I care deeply about simple, durable systems that hold up under real-world traffic, fast developer feedback loops, and using AI reflexively to eliminate operational toil.

## What I Build & Ship 🚀

High-Scale Distributed Storage & Routing: Architected dynamic multi-region write routing and caller-region-aware endpoint resolution for a multi-tenant metadata platform (99.999% availability), enabling zero-downtime region migrations via a single config flip without write freezes.

Systems Performance & Recovery: Engineered snapshot-based index recovery in Java and C++ (resolving out-of-memory crashes and latent corruption) to cut cold-host startup times from >7 hours down to 23 minutes (~18x faster) during high-volume retail traffic.

AI-Powered Developer & Ops Tooling: Built an agentic diagnostics assistant on Amazon Bedrock (Python & React) over vector-indexed wikis, runbooks, and live ticket search with source citations—eliminating 55–60 monthly support interruptions.

Automated Change Safety & Blast-Radius Analysis: Integrated pre-execution blast-radius risk verdicts and auditable safety checks into an operator CLI, scaling from a 60-label pilot to ~460,000 production records with fail-open reliability.

Graph-Based Dependency Intelligence: Built an hourly six-region access-log pipeline into Amazon Neptune with automated violation detectors that drove 236 service migrations and powered automated cell-based migration sequencing.

Real-Time Incident Detection & Observability: Developed a near-real-time cascading-failure detection engine (AWS Lambda & Kinesis) across 500+ Tier-1 services, and led cross-org migration of ~20,000 monitors across 2,600+ teams, cutting time-to-detect from 10–15 minutes to 1–2 minutes.

## Tech Stack & Tooling 🛠️

Languages: Java, TypeScript, Python, C++, SQL (PostgreSQL, MySQL), Ruby on Rails (familiar)

Frontend & APIs: React, REST APIs, Developer CLIs, OAuth2

Cloud & Data: AWS (Lambda, Kinesis, S3, DynamoDB, ElastiCache, CloudWatch, CDK, Neptune, Bedrock)

Workflow & Craft: Docker, Automated Testing, On-Call Performance Engineering, AI-Native Development (Cursor, Claude Code)

## Education 🎓

M.S. in Information Studies — Trine University

B.S. in Computer Science (Honors Carolina) — University of North Carolina at Chapel Hill (UNC)

## Featured Repositories 📂

Most of my production systems work lives in private Amazon repositories, but happy to discuss general approaches to niche problems surrounding distributed systems!
