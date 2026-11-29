# BCP AI Engineer CV Retarget Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Retarget the master resume to "AI Engineer" for BCP's AI Engineer - Expert posting: match LinkedIn positions, describe the Palo Alto and Cometa roles from code evidence, pass Harvard style rules and ATS extraction, fit 2 pages.

**Architecture:** Content-only edits to `resume.tex` and `sections/*.tex` using the existing macros (`\cvEntry`, `\cvProject`, `\cvSkill`, `\cvNote`, `\cvHonor`). "Tests" are text-extraction checks on the built PDF (`pdftotext`, `pdffonts`, `pdfinfo`): each task first runs its keyword check against the current PDF (fails), edits, rebuilds, and re-runs it (passes). Docs that encode the old rules (`.claude/skills/ats-resume/SKILL.md`, `CLAUDE.md`) change in the same task as the rule.

**Tech Stack:** pdfLaTeX + latexmk (`/Library/TeX/texbin`), GNU Make, poppler (`pdftotext`, `pdffonts`, `pdfinfo` via Homebrew).

**Spec:** [`docs/superpowers/specs/2026-11-26-bcp-ai-engineer-cv-design.md`](../specs/2026-11-26-bcp-ai-engineer-cv-design.md) (decisions, code evidence with commit hashes, Harvard audit, keyword matrix, interview risks). Posting: [`cover-letters/bcp-ai-engineer/job-posting.md`](../../../cover-letters/bcp-ai-engineer/job-posting.md).

## Global Constraints

- Language: English. One source: `resume.tex` + `sections/*.tex`. No Spanish variant, no per-company resume copy.
- Header title exactly `AI Engineer`. Location exactly `Lima, Perú`. Experience claim exactly `13+ years`.
- Final PDF: exactly 2 pages, 0 `Overfull` lines in `build/resume.log`, every `pdffonts` row `emb yes` and `uni yes`.
- Positions, companies and dates must match LinkedIn: `AI Engineer | Palo Alto Collaboration Company | Jul 2026 - Present`, `Cometa | Oct 2024 - Jul 2026`, earlier roles `2012 - 2015`. The word `Present` appears exactly once.
- Every Experience and Projects bullet starts with an action verb. Present tense for the Palo Alto role only; past tense everywhere else.
- No `\textbf` inside bullets. No ` + ` meaning "and" inside bullets. No `--` separators. Escape `%` and `$` in LaTeX (`\%`, `\$`); never use `~` as "about".
- Never claim: Azure, Vertex AI, Cosmos DB, circuit breakers, planner/executor, CrewAI, AutoGen, Microsoft Agent Framework, Hugging Face, fine-tuning, LoRA, quantization, vLLM, TGI, GPU, A2A, Cursor, Copilot, Java, .NET, prompt versioning, "hundreds of agents", that the Incus VM fleet is in production, or that Oscar wrote Gio's Bedrock integration.
- Font stays `11pt` and margins `0.45in` unless Task 5 Step 3 runs.
- Use `make -B`, not `make`: `make` prints "Nothing to be done" when `resume.pdf` is newer than the sources.

**Build+extract** (every verification step starts with this, in the same shell invocation):

```sh
cd /Users/oscar/Projects/resume
export PATH=/Library/TeX/texbin:/opt/homebrew/bin:$PATH
make -B >/dev/null 2>&1 && echo BUILD_OK
pdftotext resume.pdf build/resume.txt
tr '\n' ' ' < build/resume.txt | tr -s ' ' > build/resume.flat.txt
pdfinfo resume.pdf | grep Pages
need()   { for k in "$@"; do grep -qiF -- "$k" build/resume.flat.txt || echo "MISSING: $k"; done; }
forbid() { for k in "$@"; do grep -qiF -- "$k" build/resume.flat.txt && echo "FORBIDDEN: $k"; done; true; }
```

Pass = `BUILD_OK` printed and no `MISSING:` / `FORBIDDEN:` lines. Joining lines with spaces means a keyword hyphenated across a line break (`embed- dings`) fails `need`; fix it by rewording, not by adding `\hyphenation`.

## Review Focus

1. **Claims without code evidence.** Owner-confirmed but absent from local clones: Argus, Go payments features, Stripe checkout, Pana user metrics, the mentoring bullet, the `Remote` location. A technical interviewer will probe each. Pinned by Task 5 Step 6 (owner approves every Experience bullet before the final commit).
2. **Bold title colliding with its right-aligned date.** Long `\cvEntry` titles (Education diploma, "Earlier roles") can wrap or overlap. `Overfull` = 0 catches overlap only. Pinned by Task 5 Step 5 visual check.
3. **Orphaned section heading.** A heading alone at the bottom of page 1. Pinned by Task 5 Step 5 visual check.
4. **Links lost with the icons.** Removing `fontawesome5` must keep all 4 header `\href`s clickable. Pinned by Task 1 Step 6.
5. **Hook churn on spacing.** Hooks may revert `\titlespacing` toward `{10pt}{5pt}`. Pinned by Task 5 Step 2 (re-read `resume.tex:39` before measuring).

---

### Task 1: Branch, tooling, header and metadata

**Files:**
- Modify: `resume.tex:44-60` (remove icon package, new PDF metadata), `resume.tex:100-111` (header)
- Modify: `.claude/skills/ats-resume/SKILL.md:75-82, 204-211, 271-284, 472-475`
- Modify: `CLAUDE.md:86`
- Add (already written during planning): `docs/superpowers/specs/2026-11-26-bcp-ai-engineer-cv-design.md`, `docs/superpowers/plans/2026-11-26-bcp-ai-engineer-cv.md`, `cover-letters/bcp-ai-engineer/job-posting.md`

**Interfaces:**
- Consumes: nothing.
- Produces: branch `feat/bcp-ai-engineer-cv`; poppler on PATH; header contract used by Task 5: first 4 non-empty lines of `build/resume.txt`.

- [ ] **Step 1: Create the branch and install poppler**

```sh
cd /Users/oscar/Projects/resume
git switch -c feat/bcp-ai-engineer-cv
brew install poppler
/opt/homebrew/bin/pdftotext -v
```
Expected: `Switched to a new branch`, then a `pdftotext version` line.

- [ ] **Step 2: Run the header check to see it fail**

Run Build+extract, then:
```sh
grep -v '^$' build/resume.txt | head -4
pdfinfo resume.pdf | grep -E '^(Title|Subject):'
```
Expected (FAIL): line 2 is `Senior Full-Stack Engineer`; `youtube.com/@devosqui` is present; contact lines may carry stray icon characters before each field.

- [ ] **Step 3: Replace the header block in `resume.tex:100-111`**

Exact replacement for the `\begin{center}...\end{center}` block:
```latex
\begin{center}
  {\Huge\bfseries\color{titleStrong} Oscar Giraldo Castillo}\\[2pt]
  {\large AI Engineer}\\[4pt]
  Lima, Perú \textbar\
  \href{mailto:oscar.gi.cast@gmail.com}{oscar.gi.cast@gmail.com} \textbar\
  +51 907 898 162 \\
  \href{https://linkedin.com/in/oscargicast}{linkedin.com/in/oscargicast} \textbar\
  \href{https://github.com/oscargicast}{github.com/oscargicast} \textbar\
  \href{https://oscargicast.com}{oscargicast.com}
\end{center}
```

- [ ] **Step 4: Remove the icon package and update metadata in `resume.tex:44-60`**

Delete the 4-line `%% Decorative-only icons...` comment and `\usepackage{fontawesome5}`. In `\hypersetup{}` set:
```latex
  pdftitle={Oscar Giraldo Castillo - AI Engineer Resume},
  pdfsubject={AI Engineer},
  pdfkeywords={AI Engineer, LLM agents, AI agents in production, RAG,
               multi-agent, guardrails, context engineering, MCP,
               Model Context Protocol, OpenTelemetry, AWS Bedrock,
               LangGraph, Claude Code, Python, FastAPI, Django, Qdrant,
               PostgreSQL, Docker, AWS, fintech},
```

- [ ] **Step 5: Run the header check to see it pass**

Run Build+extract, then the Step 2 commands. Expected:
```
Oscar Giraldo Castillo
AI Engineer
Lima, Perú | oscar.gi.cast@gmail.com | +51 907 898 162
linkedin.com/in/oscargicast | github.com/oscargicast | oscargicast.com
Title:           Oscar Giraldo Castillo - AI Engineer Resume
Subject:         AI Engineer
```
Also: `forbid "youtube.com" "Senior Full-Stack Engineer"` prints nothing.

- [ ] **Step 6: Check fonts and links**

```sh
pdffonts resume.pdf | grep -ci awesome                      # expect 0
pdffonts resume.pdf | awk 'NR>2 && ($(NF-4)!="yes" || $(NF-2)!="yes")'   # expect no output
sed -n '/begin{center}/,/end{center}/p' resume.tex | grep -o '\\href' | wc -l   # expect 4
```

- [ ] **Step 7: Sync the docs that encode the icon rule and canonical contact data**

In `.claude/skills/ats-resume/SKILL.md`:
- Canonical preamble block (lines 75-78): delete the icon comment and `\usepackage{fontawesome5}`; set `pdftitle`, `pdfsubject`, `pdfkeywords` to the Step 4 values (line 82 onward).
- Hard rules, `\href` bullet (lines 204-211): delete the FontAwesome ✅ example and add a new bullet: `**No icon fonts.** FontAwesome glyphs sit in the Unicode Private Use Area and pdftotext extracts them as stray characters (verified 2026-11-26: "ï linkedin...", "§ github..."). The header is plain text separated by \textbar.`
- Canonical contact table (lines 271-278): Title `AI Engineer`; Location `Lima, Perú`; delete the YouTube row.
- Paragraph at lines 280-284: replace with `The header is plain text: location, email, phone on line 1; LinkedIn, GitHub, blog on line 2; fields separated by \textbar. Each URL is visible text inside \href.`
- Rejection list (lines 472-475): replace the FontAwesome bullet with `FontAwesome or any other icon font (see *No icon fonts*).`

In `CLAUDE.md:86`: change `or FontAwesome icons without visible text` to `or FontAwesome / icon fonts`.

Verify: `grep -n -i 'fontawesome\|youtube\|Senior Full-Stack' resume.tex CLAUDE.md .claude/skills/ats-resume/SKILL.md` prints exactly three lines: the new *No icon fonts* bullet and the rejection-list bullet in SKILL.md, and `CLAUDE.md:86`. Nothing from `resume.tex`.

- [ ] **Step 8: Commit**

```sh
git add resume.tex resume.pdf CLAUDE.md .claude/skills/ats-resume/SKILL.md docs/ cover-letters/bcp-ai-engineer/job-posting.md
git commit -m "feat(resume): retarget header to AI Engineer, drop icon fonts"
```

---

### Task 2: Experience from code evidence, aligned to LinkedIn

**Files:**
- Modify: `sections/experience.tex` (full replacement)

**Interfaces:**
- Consumes: Build+extract helpers.
- Produces: the Experience bullets Task 5 Step 6 shows to the owner.

- [ ] **Step 1: Run the experience check to see it fail**

Run Build+extract, then:
```sh
need "Palo Alto Collaboration Company" "Jul 2026 - Present" "Oct 2024 - Jul 2026" "2012 - 2015" \
     "2,000+ users" "30%+ weekly growth" "LLM guardrail" "OpenRouter" "subagent handoffs" \
     "stop criteria" "OpenTelemetry GenAI spans" "Claude on AWS Bedrock" "8.3 s to 5.7 s" \
     "single sign-on" "Keycloak" "Mentored a data engineer"
forbid "Oct 2024 - Present" "2011 - 2015" "Gandalf" "Guardian" "lambda_http" "a11y" "Member of" \
       "WeatherLink"
```
Expected (FAIL): `MISSING:` for every `need` term; `FORBIDDEN:` for every `forbid` term.

- [ ] **Step 2: Replace `sections/experience.tex` with this exact content**

```latex
\section{Experience}

\cvEntry{AI Engineer}{Jul 2026 - Present}{Palo Alto Collaboration Company}{Remote}
\begin{itemize}
  \item Build Pana, a personal AI agent platform in production with 2,000+ users and 30\%+ weekly growth: sandboxed per-user VMs running Claude Code or pi agents, a Django/Celery control plane, and iOS, Android, and web clients.
  \item Build an LLM guardrail for user-published agent plugins: static rules plus chunked Claude review merged into clean/ask/block verdicts, with retry classification, refusal fallback, and publish rate limits.
  \item Extend agents from Claude to ChatGPT and OpenRouter through one backend resolver and per-provider model catalogs; harden the agent loop with subagent handoffs capped at 2 attempts, dead-credential stop criteria, and terminal and path guards.
  \item Instrument Gio, a Slack-driven multi-agent coding platform (planning, implementation, and QA agents in Docker sandboxes, Claude on AWS Bedrock), with OpenTelemetry GenAI spans, PII scrubbing, and trace propagation into sandboxes.
  \item Benchmark agent latency across Claude Code, Codex CLI, and pi, shipping a prompt rule that cut compound replies from 8.3 s to 5.7 s; load-test an Incus VM fleet on Hetzner at about 65 agents per host and \$5.65 per agent-month.
\end{itemize}

\cvEntry{Senior Fullstack Developer}{Oct 2024 - Jul 2026}{Cometa}{Remote (Ciudad de México, México)}
\begin{itemize}
  \item Built the single sign-on service from scratch as sole code owner (FastAPI, Keycloak, Postgres, OpenTelemetry), migrating legacy users on first login with a strangler pattern; deployed to AWS ECS with Pulumi and GitHub Actions.
  \item Built Argus, a read-only Rust proxy to AWS Redshift (Axum on AWS Lambda and API Gateway) for the credit-scoring flow, with table whitelisting, identity-based row filtering, and thread-safe credential refresh.
  \item Built an MCP server exposing school and delinquency APIs as LLM-callable tools, and a CI job that keeps CLAUDE.md current through the Anthropic API.
  \item Designed the inventory and cart modules in FastAPI (async SQLAlchemy, Celery, Redis): lifecycle state machines, row-locked batch stock reservation, outbox events, and Postgres partial unique indexes.
  \item Shipped finance features across Django, Next.js, and a Go payments microservice: payins, Stripe checkout, payment-blocking periods with OpenTelemetry metrics, and SQS event schemas.
  \item Mentored a data engineer who grew into a software engineer and later a team lead.
\end{itemize}

\cvEntry{Senior Software Engineer}{Sep 2023 - Oct 2024}{Foris}{Remote}
\begin{itemize}
  \item Built Airflow DAGs and an in-house DSL for data pipelines on AWS Glue, S3, and Athena.
  \item Shipped Python services for academic planning and course scheduling; led design reviews and mentored mid-level engineers.
\end{itemize}

\cvEntry{Director of Software Engineering}{Jan 2023 - Sep 2023}{Artificio}{Remote}
\begin{itemize}
  \item Shipped an image-search service for Seezlo (artwork discovery): vision models on AWS SageMaker and image-embedding RAG retrieval, exposed via FastAPI.
  \item Led the engineering function: hiring, roadmap, and architecture for Python services on AWS.
\end{itemize}

\cvEntry{Python Backend Engineer}{Oct 2021 - Jan 2023}{SpaceAG Global}{Lima, Perú}
\begin{itemize}
  \item Implemented a multi-tenant reporting module syncing AWS RDS with AWS Athena via EventBridge, Celery, and Pandas, producing Parquet files on S3.
  \item Scaled Postgres on Aurora Serverless v2 with read replicas and shipped Django and Flask APIs on AWS Lambda (Serverless, Zappa) with health checks wired into Slack and Sentry.
\end{itemize}

\cvEntry{Backend Developer \& DevOps}{Jan 2020 - Dec 2021}{Alfi}{Remote}
\begin{itemize}
  \item Rebuilt the core application in Django and modeled all REST APIs on AWS ECS/Fargate, RDS, ElastiCache (Redis), and RabbitMQ; led the backend team through story points, code reviews, and PRs.
\end{itemize}

\cvEntry{Co-founder \& Backend Engineer}{Jan 2017 - Jan 2020}{Chaty}{Lima, Perú}
\begin{itemize}
  \item Co-founded a multi-tenant SaaS for restaurant-chain ordering through Facebook Messenger, WhatsApp, and Telegram chatbots, with multiple payment gateways and PostGIS order routing.
\end{itemize}

\cvEntry{Software Architect}{Oct 2014 - Jan 2017}{Ventorystack}{Remote}
\begin{itemize}
  \item Designed and implemented a real-time inventory system on Tornado, MongoDB, AWS Lambda, and AWS SQS.
\end{itemize}

\cvEntry{Earlier roles: Django edtech, embedded systems, ML research}{2012 - 2015}{Crehana (CTO), DGNEST (Founder), Engitronic, CTIC-UNI}{Lima, Perú}
```

- [ ] **Step 3: Run the experience check to see it pass**

Run Build+extract and the Step 1 `need` / `forbid` lines. Expected: no output. Then:
```sh
grep -c 'textbf' sections/experience.tex                        # expect 0
grep -n ' + ' sections/experience.tex                            # expect no output
grep -oE '\\item [A-Za-z-]+' sections/experience.tex | sort -u   # expect only verbs
```
Expected first words: `Benchmark`, `Build`, `Built`, `Co-founded`, `Designed`, `Extend`, `Implemented`, `Instrument`, `Led`, `Mentored`, `Rebuilt`, `Scaled`, `Shipped`.

- [ ] **Step 4: Commit**

```sh
git add sections/experience.tex resume.pdf
git commit -m "feat(resume): describe Palo Alto and Cometa roles from code evidence"
```

---

### Task 3: Summary and Projects

**Files:**
- Modify: `sections/summary.tex` (full replacement)
- Modify: `sections/projects.tex` (full replacement)

**Interfaces:**
- Consumes: Build+extract helpers.
- Produces: nothing later tasks reference.

- [ ] **Step 1: Run the check to see it fail**

Run Build+extract, then:
```sh
need "AI Engineer with 13+ years" "3+ years building LLM, RAG, and agent systems" "spec-driven development" \
     "Fintech background" "Built an event-driven RAG" "Python, LangGraph, LangChain" "Django REST Framework"
forbid "Cometag" "MCP Servers for Cometa" "DRF" "Senior full-stack engineer" "14+ years"
```
Expected (FAIL): every `need` term `MISSING`; every `forbid` term `FORBIDDEN`.

- [ ] **Step 2: Replace `sections/summary.tex` with this exact content**

```latex
\section{Summary}

AI Engineer with 13+ years of production software engineering and 3+ years
building LLM, RAG, and agent systems. Builds Pana, a production
personal-agent platform with 2,000+ users: sandboxed per-user agents on
Claude Code, ChatGPT, and OpenRouter, LLM guardrails, agent-loop control,
and OpenTelemetry tracing. Built RAG pipelines with LangGraph, Qdrant, and
image embeddings. Ships Python, Django, and FastAPI services on AWS and
Hetzner with Docker, Terraform, and CI/CD. Fintech background in school
payments at Cometa; works daily with Claude Code and spec-driven
development.
```

- [ ] **Step 3: Replace `sections/projects.tex` with this exact content**

```latex
\section{Projects}

\cvProject{Chapatuplaza MCQ generator}{Python, LangGraph, LangChain, Gemini 2.5, Claude, Qdrant, AWS Lambda, SQS}{}
\begin{itemize}
  \item Built an event-driven RAG for Peruvian medical-exam prep (SERUMS/MINSA): vision-based PDF OCR and image-embedding retrieval on Qdrant; multi-provider LLM generation (Gemini with Claude fallback) on AWS Lambda with DLQ-backed SQS callbacks and Langfuse tracing.
\end{itemize}

\cvProject{Fabrimetal}{Next.js, Django REST Framework, PostgreSQL, Docker, AWS}{}
\begin{itemize}
  \item Built a full-stack e-commerce for laser cutting and metal bending: clean-architecture backend, explicit order state machine, S3 storage, and Telegram-bot notifications.
\end{itemize}
```

- [ ] **Step 4: Run the check to see it pass**

Run Build+extract and the Step 1 lines. Expected: no output. Then `grep -oE '\\item [A-Za-z-]+' sections/projects.tex | sort -u` prints only `\item Built`.

- [ ] **Step 5: Commit**

```sh
git add sections/summary.tex sections/projects.tex resume.pdf
git commit -m "feat(resume): AI-first summary, LangGraph on Chapatuplaza, drop embedded project"
```

---

### Task 4: Skills (with spoken languages), Education, Certifications

**Files:**
- Modify: `sections/skills.tex` (full replacement)
- Modify: `sections/education.tex` (full replacement)
- Modify: `sections/certifications.tex:5` (delete the UNI diploma line)
- Delete: `sections/languages.tex`
- Modify: `resume.tex` (remove the line `\input{./sections/languages.tex}`; Task 1 shifted line numbers)
- Modify: `CLAUDE.md:75` and the *Section order in this repo* list in `.claude/skills/ats-resume/SKILL.md` (remove item `8. sections/languages.tex`)

**Interfaces:**
- Consumes: Build+extract helpers.
- Produces: final section order (7 sections) that Task 5 measures.

- [ ] **Step 1: Run the check to see it fail**

Run Build+extract, then:
```sh
need "AI engineering:" "re-ranking" "grounding" "chunking" "vector indexing" "context engineering" \
     "Spoken languages:" "Especialización en Inteligencia Artificial" "Claude Code (custom skills" \
     "Identity & security:"
forbid "Embedded & IoT" "ESP32" "ESP-IDF" "Seeed" "PN532" "Diploma de Especialización en IA, ML"
grep -cx 'Languages' build/resume.txt     # expect 1 now (standalone section heading)
```
Expected (FAIL): every `need` term `MISSING`; every `forbid` term `FORBIDDEN`; heading count `1`.

- [ ] **Step 2: Replace `sections/skills.tex` with this exact content**

```latex
\section{Skills}

\cvSkill{AI engineering}{Agent harnesses (Claude Code, Codex CLI, pi), multi-agent orchestration (subagents, handoffs, loop control), RAG (chunking, embeddings, vector indexing, re-ranking, grounding), tool-use, Model Context Protocol (MCP), context engineering, LLM guardrails, evaluations and benchmarks}
\cvSkill{GenAI frameworks \& platforms}{LangGraph, LangChain, AWS Bedrock, Anthropic API, OpenAI, OpenRouter, Gemini, AWS SageMaker, TensorFlow, Pandas}
\cvSkill{Programming languages}{Python, Go, Rust, JavaScript/TypeScript, SQL, C/C++}
\cvSkill{Frameworks}{FastAPI, Django, Django REST Framework, Flask, Tornado, Axum (Rust), Next.js, React, tRPC, Tailwind CSS}
\cvSkill{Databases \& vector stores}{PostgreSQL, Qdrant, Pinecone, DynamoDB, MongoDB, AWS Athena, AWS Redshift}
\cvSkill{Messaging \& async}{Redis, RabbitMQ, AWS SQS, Celery, EventBridge, outbox pattern}
\cvSkill{Cloud \& DevOps}{AWS (Bedrock, Lambda, ECS, Fargate, S3, API Gateway, RDS, ACM), Hetzner, Incus, Git, Docker, Kubernetes, Terraform, Ansible, Pulumi, GitHub Actions, Nginx}
\cvSkill{Identity \& security}{Keycloak (OIDC SSO), WireGuard, secret brokering, PII scrubbing}
\cvSkill{Observability}{OpenTelemetry (GenAI spans), Langfuse, PostHog, Grafana, Loki, Tempo, Prometheus, Sentry}
\cvSkill{AI-assisted development}{Claude Code (custom skills, subagents, MCP), spec-driven development}
\cvSkill{Architecture \& practices}{Microservices, modular monolith, event-driven architecture, REST, GraphQL, Clean Architecture, DDD, ADRs, TDD, BDD, Scrum, Kanban}
\cvSkill{Operating systems}{GNU/Linux (primary), macOS, Windows}
\cvSkill{Spoken languages}{Spanish (native); English (full professional, EF SET C2 Proficient 72/100, \href{https://cert.efset.org/en/1xUWsa}{cert.efset.org/en/1xUWsa})}
```

- [ ] **Step 3: Replace `sections/education.tex` with this exact content**

```latex
\section{Education}

\cvEntry{Especialización en Inteligencia Artificial, Machine Learning \& Deep Learning}{Nov 2025}{Universidad Nacional de Ingeniería (UNI), FIQT}{Lima, Perú}
\cvNote{Diploma de Especialización con Python: 120 hours, average grade 19/20.}

\cvEntry{B.S.\ Mechatronics Engineering}{2008 - 2013}{Universidad Nacional de Ingeniería (UNI)}{Lima, Perú}
\cvNote{Activities: GISCIA, CEDIM, CTIC, python-uni. Relevant coursework: Matlab, algorithms.}

\cvEntry{Marketing \& Value Management (Summer course)}{2016}{State University of New York at New Paltz}{New Paltz, NY, USA}
```

- [ ] **Step 4: Remove the diploma from Certifications and the Languages section**

```sh
sed -i '' '/Diploma de Especialización en IA, ML/d' sections/certifications.tex
git rm sections/languages.tex
```
Delete `\input{./sections/languages.tex}` from `resume.tex`. Delete item `8. sections/languages.tex` from the numbered section list in `CLAUDE.md` (line 75) and from the *Section order in this repo* list in `.claude/skills/ats-resume/SKILL.md`.

- [ ] **Step 5: Run the check to see it pass**

Run Build+extract and the Step 1 lines. Expected: no `MISSING`/`FORBIDDEN`; heading count `0`. Then:
```sh
grep -qw 'Git' build/resume.flat.txt && echo GIT_OK    # expect GIT_OK
need "Especialización" "Ingeniería" "Perú"              # accents survive; expect no output
grep -c '\\item' sections/certifications.tex           # expect 3
```

- [ ] **Step 6: Commit**

```sh
git add sections/ resume.tex resume.pdf CLAUDE.md .claude/skills/ats-resume/SKILL.md
git commit -m "feat(resume): AI-first skills, fold languages into skills, move AI diploma to education"
```

---

### Task 5: Fit to 2 pages, full verification, owner sign-off

**Files:**
- Modify (only if Step 1 shows more than 2 pages): `resume.tex:39` (`\titlespacing`), `resume.tex:3` (font size), `.claude/skills/ats-resume/SKILL.md` density table (font row)

**Interfaces:**
- Consumes: all previous tasks; Experience bullets from Task 2.
- Produces: the committed 2-page `resume.pdf`.

- [ ] **Step 1: Measure**

Run Build+extract. If it prints `Pages: 2`, go to Step 5.

- [ ] **Step 2: Only if > 2 pages, tighten section spacing**

Re-read `resume.tex:39` first (hooks may have changed it). Set `\titlespacing*{\section}{0pt}{10pt}{4pt}`. Run Build+extract. If `Pages: 2`, go to Step 5.

- [ ] **Step 3: Only if still > 2 pages, drop to 10pt**

Set `\documentclass[10pt,letterpaper]{article}` in `resume.tex:3` (skill floor; Harvard accepts 10-12pt). In the SKILL.md density table, set the "Font size" row's "Value used" to `10pt`. Run Build+extract. If `Pages: 2`, go to Step 5.

- [ ] **Step 4: Only if still > 2 pages, stop and ask the owner**

Do not cut content on your own. Ask which of these to remove (lines saved in parentheses): Operating systems skills row (1), SUNY summer course (2), Fabrimetal project (3), 2nd Place Mechatronics Olympics (1), Ventorystack bullet folded into its heading line (1). Apply only the chosen cuts, then Build+extract until `Pages: 2`.

- [ ] **Step 5: Full verification**

Run Build+extract, then:
```sh
grep -c Overfull build/resume.log                                            # expect 0
pdffonts resume.pdf | awk 'NR>2 && ($(NF-4)!="yes" || $(NF-2)!="yes")'       # expect no output
grep -o 'Present' build/resume.flat.txt | wc -l                              # expect 1
need "AI Engineer" "Palo Alto Collaboration Company" "Jul 2026 - Present" "Oct 2024 - Jul 2026" \
     "in production with 2,000+ users" "LangGraph" "AWS Bedrock" "RAG" "chunking" "embeddings" \
     "re-ranking" "grounding" "guardrail" "evaluations" "subagent" "handoffs" "stop criteria" \
     "MCP" "context engineering" "Python" "FastAPI" "Docker" "PostgreSQL" "Pinecone" "Qdrant" \
     "OpenTelemetry" "Claude Code" "spec-driven development" "Fintech" "Mentored" \
     "Especialización en Inteligencia Artificial"
forbid "Azure" "Vertex" "CrewAI" "AutoGen" "LoRA" "vLLM" "Cursor" "Copilot" "circuit breaker" \
       "planner/executor" "hundreds of" "youtube" "Gandalf" "Cometag"
grep -v '^$' build/resume.txt | head -6
```
Expected: the counts above, no `MISSING`/`FORBIDDEN`, and the head shows name, `AI Engineer`, the two contact lines, `Summary`, then `AI Engineer with 13+ years...`.

Then run `make view` and confirm by eye: no date pushed under or over its title (Education diploma, "Earlier roles"), and no section heading alone at the bottom of page 1.

- [ ] **Step 6: Owner sign-off on every Experience claim**

The controller (not a subagent) shows the owner, verbatim, the Palo Alto and Cometa entries from `sections/experience.tex`, each bullet tagged with its source from the spec (*code*: commit evidence; *owner*: confirmed by the owner, not in local clones; *call*: stated on the recruiter call). Ask: "Is every claim true and defensible in a deep technical interview, and is the Palo Alto location Remote?" Apply the owner's edits, re-run Step 5, and do not commit until the owner says OK.

Source tags for the controller:
- Palo Alto 1: *call* (2,000+ users, 30%+ growth) and *code* (architecture). Palo Alto 2-4: *code*. Palo Alto 5: *code* (benchmarks, POC numbers).
- Cometa 1, 3, 4: *code*. Cometa 2 (Argus): *owner*. Cometa 5: *code* (payins, payment blocking, OpenTelemetry) and *owner* (Go service, Stripe). Cometa 6 (mentoring): *call*.

- [ ] **Step 7: Commit**

```sh
git add resume.tex resume.pdf sections/ .claude/skills/ats-resume/SKILL.md
git commit -m "feat(resume): fit AI Engineer resume to 2 pages"
```
