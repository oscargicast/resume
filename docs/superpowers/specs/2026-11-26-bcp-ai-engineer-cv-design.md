# CV retarget: AI Engineer for BCP (design)

**Date:** 2026-11-26 (evidence pass 2026-11-27)
**Posting:** [`cover-letters/bcp-ai-engineer/job-posting.md`](../../../cover-letters/bcp-ai-engineer/job-posting.md)
**LinkedIn source:** `~/Downloads/Profile.pdf` (LinkedIn export, 4 pages, read 2026-11-26)
**Recruiter call:** Granola note `0801e17b-f2c3-4e5f-92ad-a76c793a4a51` (2026-11-26, KSR-Global screening for BCP)
**Code evidence:** `/Users/oscar/Projects/turbo` (mano, auto-issue-imp) and `/Users/oscar/Projects/cometa` (api-cometa, cometa-frontend, cometa-auth, cometa, mcp_cometa), commits by `oscar.gi.cast@gmail.com` / `oscar@getcometa.com`

## Decisions (from the owner)

| Topic | Decision |
|---|---|
| Language | English. One source (`resume.tex`), no Spanish variant. |
| Scope | Edit the master resume in place; the full-stack version stays in git history. |
| Length | 2 pages preferred, 3 pages max (owner, 2026-11-28). Font stays 11pt; no content cut to fit. Approved cuts: Cometag NFC project, "Embedded & IoT" skills row, YouTube in header, Fabrimetal compacted to one bullet. |
| Palo Alto bullets | Rewritten from code evidence (below), not from checkbox answers. |
| Pana metrics | Publish "2,000+ users, 30%+ weekly growth" (owner's figures from the recruiter call; not in code). |
| Incus VM fleet | Still a POC: write "load-tested", never "migrated" or "cut cost". |
| LangGraph | Used in the personal project Chapatuplaza: goes in that project's stack line and Skills, not in Palo Alto bullets. |
| AWS Bedrock | Used in Gio (Palo Alto): named as Gio's model host in the Gio bullet and in Skills. The Bedrock integration code was written by teammates. |
| Cometa: Argus, Go payments, Stripe | Owner confirms all three are his work, though the local clones do not show them (repos not cloned, or other identities). Keep. |
| Years of experience | 13+ (owner told the recruiter "in production since 2013"). |

## Evidence: Palo Alto Collaboration Company (Jul 2026 - present)

Products: **Pana** (repo `TurboMvp/mano`): a consumer personal AI agent; each user gets a sandboxed Linux VM running Claude Code or the `pi` agent, plus memory, plugins ("tricks"), connectors and routines; Django/Celery control plane; PWA plus Capacitor iOS/Android apps; releases up to v0.17.4. **Gio** (repo `TurboMvp/auto-issue-imp`): Slack-triggered multi-agent coding platform for client teams (planning, implementation, QA agents) running in Docker sandboxes against Linear issues.

| Oscar's work | Evidence | In prod |
|---|---|---|
| LLM guardrail reviewing user-published plugins: regex rules, 500 KiB chunks, Claude review, merged clean/ask/block verdict, retry classification, refusal fallback, publish rate limit | `mano/backend/api/tricks/review.py`, `review_rules.py`, `gateways/anthropic_review.py`; 8d0ae47b2, 34c452abb, e9e0fff23 | Yes (#923) |
| Multi-provider agents: ChatGPT via pi, OpenRouter, model catalog, one backend resolver (29 of ~46 PAN-787 commits) | `system/agent_backend/resolve.py`, `pi_catalog.py`, `system/auth_providers/openrouter.py` | Yes (#486) |
| Agent-loop control: subagent handoff for timed-out routines (max 2 attempts), kill on dead credential, terminal guard, path guard | 2b40f85fd, 936c62446, 77964efeb, be5da22b4 | Yes (#920, #1055) |
| OpenTelemetry GenAI spans for Gio (`invoke_agent`, `execute_tool`), PII scrubbing, traceparent into sandboxes (34 of 49 commits) | `auto-issue-imp/backend/api/observability/`; d0226091, f9ec7b8e | Yes |
| Agent latency benchmarks (Claude Code, Codex CLI, pi); one-tool-call prompt rule: compound reply 8.3 s to 5.7 s | `docs/pi-latency-benchmark.md`, `docs/pi-vs-codex-benchmark.md` (branches); 577f6bed2 | Rule yes |
| Incus VM fleet POC on Hetzner: ~65 agents/host, 0 of 208 turns failed, ~$5.65 per agent-month; per-instance TLS via AWS ACM, Terraform, Ansible | `docs/poc-ax102-results.md`; d93aaac2f | TLS yes; fleet no (`VM_FIRST_ENABLED` off) |

Not his (do not claim): Gio's multi-agent design, the Bedrock integration code, token-cost tracking, the LLM-judge disclosure eval, the Granola MCP connector.

## Evidence: Cometa (Oct 2024 - Jul 2026)

| Oscar's work | Evidence |
|---|---|
| SSO service `cometa-auth`: created repo, 159 of ~175 commits, sole CODEOWNER; FastAPI, Keycloak, Postgres, OpenTelemetry; strangler migration of legacy users; Pulumi to AWS ECS; GitHub Actions deploy to prod stacks | `cometa-auth` d084748 (2024-12-11) onward |
| Inventory (16 of 17 commits) and cart (5 of 5) modules: FastAPI, async SQLAlchemy, Celery, Redis; cart and reservation lifecycles; row-locked batch reservation; outbox events; partial unique index | `cometa` dd6d110..acec699 (2026-02/03) |
| MCP server: 3 read-only tools (delinquent students, user schools, school by id), stdio/TCP, retries, 38 tests | `mcp_cometa` f6364ab (2025-06-02) |
| Weekly CI job using the Anthropic API to keep `CLAUDE.md` current | `cometa` 07c5692 (2026-02-23) |
| Payment-blocking periods (sole author, OpenTelemetry spans/metrics, notification campaigns), payins, invoicing, scholarship recalculation, read-replica reports, DLQ reprocessing tool | `api-cometa` payment_block.py; c50840dd5; `cometa-scripts` 364e05e |
| Argus (Rust/Redshift), Go payments features, Stripe checkout | Owner-confirmed; not in local clones |

## Harvard + ATS audit of the resume at commit `cf5389e`

Baseline: **3 pages**, 0 overfull boxes. ATS mechanics are sound (single column, `glyphtounicode`, no ligatures, standard headings, no photo or tables, contact in body).

1. **Positions do not match LinkedIn.** Missing "AI Engineer, Palo Alto Collaboration Company, Jul 2026 - Present"; Cometa shows `Present` but ended Jul 2026 (`sections/experience.tex:3`); earlier roles say `2011` but LinkedIn starts 2012 (`sections/experience.tex:52`).
2. **Header title** "Senior Full-Stack Engineer" (`resume.tex:103`) vs "AI Engineer"; "(remote)" while the posting is hybrid in Lima.
3. **Icons extract as stray glyphs** (`+ Lima`, `ï linkedin`, `§ github`). Remove `fontawesome5` (`resume.tex:47,104-110`).
4. **Length 3 pages**; Harvard caps experienced hires at 2.
5. **Bullets without an action verb:** `sections/experience.tex:5`, `sections/projects.tex:5,12,17,22`.
6. **Internal jargon:** "Gandalf", "Guardian", `lambda_http`, "a11y" (`experience.tex:6-8`); "DRF" (`projects.tex:20`).
7. **Inconsistent emphasis and tense:** inline bold (`experience.tex:5,6,9,23`); Cometa mixes "Own" and "Built".
8. **"+" as "and"** in bullets (`experience.tex:7,10,30,43`).
9. **Duplicate content:** "MCP Servers for Cometa" project repeats the Cometa bullet.
10. **AI specialization buried** in Certifications; belongs in Education.
11. **Languages** is its own section; Harvard puts it under Skills.
12. **Claims the code contradicts:** billing/inventory is FastAPI, not Django; the state machines are cart/reservation lifecycles, not "payment lifecycle"; the MCP server has school and delinquency tools, not payments/admissions/communications, and nothing shows it is open source.

Kept on purpose: title-first `\cvEntry` layout.

## Keyword coverage vs the posting and the recruiter call

| Asked for | Resume after this change |
|---|---|
| Agents in production (recruiter: the hiring leader probes this first) | Pana bullet: production, 2,000+ users, 30%+ weekly growth |
| 3+ years LLM, RAG, agents | Summary; Artificio 2023, Cometa MCP 2025, Pana 2026 |
| Cloud GenAI service | AWS Bedrock (Gio bullet, Skills) |
| Orchestration: routing, subagents, handoffs | Multi-provider backend resolver, subagent handoffs, Gio multi-agent platform |
| Loop control: stop criteria, iteration limits | Handoffs capped at 2 attempts, dead-credential stop criteria |
| RAG: chunking, embeddings, vector indexing, re-ranking, grounding | Skills; Chapatuplaza (LangGraph, Qdrant); Artificio |
| Guardrails, evaluations | Plugin guardrail; latency benchmarks and fleet load test |
| Tool-use, MCP | Cometa MCP bullet, Skills |
| Context engineering (recruiter call) | Skills |
| Observability with OpenTelemetry | Gio GenAI spans; cometa-auth; payment-blocking metrics |
| Python, FastAPI, Git, containers | Skills, Summary, Cometa |
| Vector stores | Qdrant, Pinecone, PostgreSQL |
| Claude Code, spec-driven development | Skills, Summary |
| Fintech / regulated | Cometa finance team, Argus credit scoring |
| Mentoring (recruiter: role mentors AI Middle Engineers) | Cometa mentoring bullet |
| LangGraph | Chapatuplaza, Skills |
| AI specialization | Education |

**Gaps (never claim):** Azure OpenAI, Azure AI Foundry, Azure AI Search, Cosmos DB (recruiter: Azure is BCP's primary cloud), Vertex AI, circuit breakers, prompt versioning, agent memory as a built feature, Microsoft Agent Framework, CrewAI, AutoGen, Hugging Face, fine-tuning, LoRA, quantization, vLLM, TGI, GPUs, A2A, Azure AI Engineer cert, Java, .NET, Cursor, GitHub Copilot.

## Interview risk (for the owner, not the resume)

1. On the call the owner said Cometa had "hundreds of agents" and MCPs with hundreds of tools. The owner's commits show one MCP server with 3 tools plus a CI job using the Anthropic API. Prepare concrete examples or reframe.
2. Argus, the Go payments work and Stripe checkout are not in the local clones; be ready to describe the design in depth.
3. LangGraph appears only in a personal project; Bedrock in Gio was integrated by teammates.
4. The $20 to ~$5 per-user figure is a POC result, not production.

## LinkedIn fixes for the owner (outside this repo)

1. Headline still reads "Python Developer | Backend & Data engineer | AWS | Design Sprint | Scrum".
2. About says "more than 8 years"; the resume says 13+.
3. Palo Alto, Cometa, Foris and Artificio have no descriptions.
4. AWS Certified Cloud Practitioner is missing; "Go" and "Academic Award" are listed as certifications.
5. Top skills (Go, Machine Learning Algorithms, Pandas) do not signal LLM agents or RAG.
