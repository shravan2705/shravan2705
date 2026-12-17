<div align="center">

# Hi, I'm Shravan 👋

### Cloud & DevOps Architect · AI Engineer · Platform Engineer

**I build and share open-source AI and cloud projects that take ideas from prototype to production: reliable, secure and cost-efficient.**

AI agents · RAG · MCP · LLM evals & guardrails · MLOps · Kubernetes · AWS / Azure / GCP

**🌱 Open to collaborating with the community and contributing to open source**: see [Let's collaborate](#-lets-collaborate)

[![Email](https://img.shields.io/badge/Email-Say%20hi-0078D4?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shravandevopscloud@gmail.com)
[![Demo repos](https://img.shields.io/badge/Demo%20repos-11-2ea44f?style=for-the-badge&logo=github&logoColor=white)](#-what-i-build)
[![Profile views](https://komarev.com/ghpvc/?username=shravan2705&style=for-the-badge&color=5b8cff&label=Profile+views)](https://github.com/shravan2705)

</div>

---

## ⚡ At a glance

- 🏗️ **Production first:** I design, deploy and run cloud platforms and AI systems on AWS, Azure, GCP and OCI, with Kubernetes, Terraform and CI/CD.
- 🤖 **AI engineering:** agents, RAG, MCP servers, LLM evaluation, guardrails and MLOps, built so they can be tested, monitored and trusted.
- 🔐 **Safe and cost-aware:** prompt-injection defenses, PII protection and human approval for risky actions, with cloud and LLM spend kept under control.
- 🧪 **Learn by running it:** every repo below runs on your laptop in a minute, has tests and CI, and shows its real output.

---

## 🧰 What I build

Each repo solves one real problem and explains *how* in its README. They all **run offline with no
API key and no setup** (add `--live` to use Claude), and each one passes its tests in CI.

#### ⚡ Try one in 60 seconds

No API key, no `pip install`, just Python 3.9+:

```bash
git clone https://github.com/shravan2705/sql-analyst-agent && cd sql-analyst-agent
python3 ask.py "What was revenue by region?"        # watch it fail, read the schema, fix its own SQL
python3 ask.py --live "Which 5 customers spent the most?"   # same agent, real Claude (needs an API key)
```

### 🤖 AI agents & tools

| Repo | What it does | Result you can check |
|---|---|---|
| 🛠️ **[build-ai-agents](https://github.com/shravan2705/build-ai-agents)** | Builds an AI agent step by step with no framework: a plain model call, one tool call, the agent loop, and human approval before risky actions | 4 runnable lessons; the agent finds the root cause of a checkout outage from logs and metrics · [![ci](https://github.com/shravan2705/build-ai-agents/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/build-ai-agents/actions/workflows/ci.yml) |
| 🔌 **[mcp-server-starter](https://github.com/shravan2705/mcp-server-starter)** | An MCP server in plain Python that gives Claude Desktop or Claude Code DevOps tools (port checks, disk usage, log tail, notes), a resource and a prompt | Tested with the official MCP SDK client · [![ci](https://github.com/shravan2705/mcp-server-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/mcp-server-starter/actions/workflows/ci.yml) |
| 🧠 **[memory-agent](https://github.com/shravan2705/memory-agent)** | Long-term memory for agents on SQLite: remembers facts, recalls them by relevance, recency and importance, and updates facts that change | When a fact changes, it recalls the new one and keeps the old one as history · [![ci](https://github.com/shravan2705/memory-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/memory-agent/actions/workflows/ci.yml) |
| 🌐 **[ai-network-troubleshooter](https://github.com/shravan2705/ai-network-troubleshooter)** | An AI agent that diagnoses DNS, routing and firewall faults on a simulated network, asks before any change, and verifies the fix | Finds and fixes each injected fault, and makes no change on a healthy network · [![ci](https://github.com/shravan2705/ai-network-troubleshooter/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/ai-network-troubleshooter/actions/workflows/ci.yml) |

<details>
<summary><b>▶ See them run (real output)</b></summary>

**build-ai-agents** · `python3 03_agent_loop.py`
```text
[step 2] Model (offline): 2 services are degraded: checkout-api, payments. Reading their logs.
  -> tool call  read_logs({"name": "checkout-api", "lines": 10})
  -> tool call  read_logs({"name": "payments", "lines": 10})
[step 3] Root cause: a slow query on orders.status (missing index) holds DB connections, the pool fills up,
         and checkout returns 503. Payments fails because it calls checkout.
         Fix: add an index on orders(status).
```

**mcp-server-starter** · add it to Claude Code, then the server refuses path tricks on its own
```bash
claude mcp add devops-toolbox -- python3 /absolute/path/to/mcp-server-starter/server/devops_mcp.py
```
```text
tail_file({"path": "../../../etc/passwd"}) -> ERROR
  Error: access denied: ../../../etc/passwd is outside the allowed directory
```

**memory-agent** · `python3 demo.py`: a fact changes on day 45, and recall follows it
```text
User: We migrated to GCP last month.
   saved     [user.cloud] The team runs on GCP (changed recently).
User: Which cloud do we run on?
   recalled  0.69  (rel 0.53, recency 1.00)  The team runs on GCP (changed recently).
History of user.cloud (old values are kept, not deleted):
  - The team runs on AWS.
  - The team runs on GCP (changed recently).
```

**ai-network-troubleshooter** · `python3 troubleshoot.py --scenario firewall --approve yes`
```text
Problem: app-01 -> db.internal:5432 failed: no SYN-ACK: packets are being dropped (filtered)
Cause and fix: allow the app subnet 10.0.2.0/24 to reach db-01 on 5432 (add_firewall_rule).
Applied: db-01: allow tcp/5432 from 10.0.2.0/24.
Verified: tcp_check is now open ✔
```

</details>

### 🦾 Specialised agents

| Repo | What it does | Result you can check |
|---|---|---|
| 🚨 **[multi-agent-incident-team](https://github.com/shravan2705/multi-agent-incident-team)** | A commander agent runs an outage with four specialist agents (metrics, logs, changes, comms), rolls back with human approval, verifies recovery and writes the incident report | Finds the bad deploy past two red herrings; the commander reads ~2,800 characters while specialists read ~84,000 · [![ci](https://github.com/shravan2705/multi-agent-incident-team/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/multi-agent-incident-team/actions/workflows/ci.yml) |
| 📊 **[sql-analyst-agent](https://github.com/shravan2705/sql-analyst-agent)** | A data analyst agent: explores the schema, writes SQL, fixes its own failed queries, checks that totals add up, and shows its SQL. Read-only by design | 6/6 questions match hand-written gold SQL; delete requests are refused by the database itself · [![ci](https://github.com/shravan2705/sql-analyst-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/sql-analyst-agent/actions/workflows/ci.yml) |
| 🩹 **[self-healing-code-agent](https://github.com/shravan2705/self-healing-code-agent)** | A coding agent that writes code, runs the tests, reads failures and fixes them, and catches its own regressions. It can't edit the tests | Both tasks go from failing to all tests passing in 3 test runs, with one regression caught on the way · [![ci](https://github.com/shravan2705/self-healing-code-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/self-healing-code-agent/actions/workflows/ci.yml) |

<details>
<summary><b>▶ See them run (real output)</b></summary>

**multi-agent-incident-team** · `python3 respond.py --approve yes`
```text
[commander] -> ask_changes_agent: What was deployed in the last 2 hours? The incident started at 14:06. ...
    [changes] -> list_deploys: {"hours": 2}
    [changes] -> deploy_diff: {"service": "payments", "version": "v2.14.0"}
[commander] <- Top suspect: payments v2.14.0 deployed 14:05 by team-payments, 1 min before the incident started. ...
[commander] <- Likely origin: payments. payments: 261 x "fraud-api timeout after 10000ms" since 14:06 ...

  >>> APPROVAL NEEDED: rollback payments to v2.13.2
      on-call: yes

[commander] <- Recovered: checkout within SLO since 14:32 (p95 405 ms, errors 0.4% at 14:40); ...

  agent      model calls tool calls chars read
  commander            6          6      2,811
  metrics              4         12     13,430
  logs                 3          3     70,122
```
The commander decides from the specialists' short findings; only the specialists read the raw data.

**sql-analyst-agent** · `python3 ask.py "What was revenue by region?"`
```text
  -> run_sql(SELECT c.region AS region, SUM(o.total) AS revenue FROM orders o ...)
  <- ERROR Error: no such column: o.total
  Analyst (offline): That failed (no such column: o.total). I guessed the schema; let me look at the real tables.
  -> describe_table(order_items)
  -> run_sql(SELECT c.region, ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue ... WHERE o.status = 'completed' ...)

North leads revenue with $68,324.90, 36% of $189,593.40 in total.
- ✔ the 4 groups add up to the overall total ($189,593.40 vs $189,593.40)
- fixed 1 failed query: no such column: o.total
```

**self-healing-code-agent** · `python3 heal.py --task duration`
```text
run  passed  failing
  1  3/7     test_days, test_decimals, test_rejects_garbage, test_uppercase
  2  6/7     test_spaces   <- regression: test_spaces
  3  7/7     -

GREEN: final code in workspace/duration
```

</details>

### 📚 RAG & LLM quality

| Repo | What it does | Result you can check |
|---|---|---|
| 📚 **[rag-from-scratch](https://github.com/shravan2705/rag-from-scratch)** | Retrieval-augmented generation over on-call runbooks: chunk, embed, retrieve, answer with citations, and measure retrieval quality | Right section first 62% of the time, in the top 3 94% of the time, over 18 eval questions · [![ci](https://github.com/shravan2705/rag-from-scratch/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/rag-from-scratch/actions/workflows/ci.yml) |
| 🧪 **[llm-eval-harness](https://github.com/shravan2705/llm-eval-harness)** | Tests LLM apps like code: test cases, rule-based checks, an LLM judge, and a CI gate that blocks prompt changes that make answers worse | Catches a "better" prompt that leaks a staff discount code (gate fails); the fixed prompt scores 14/14 · [![ci](https://github.com/shravan2705/llm-eval-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/llm-eval-harness/actions/workflows/ci.yml) |

<details>
<summary><b>▶ See them run (real output)</b></summary>

**rag-from-scratch** · `python3 ask.py "How do I undo a deployment in Kubernetes?"`
```text
Retrieved:
  [1] 0.335  Runbook: Roll back a bad deployment > Kubernetes rollback
  [2] 0.169  Runbook: Roll back a bad deployment > Database migrations

A: Run `kubectl rollout history deployment/<name>` to see revisions, then `kubectl rollout undo deployment/<name>`
to go back one revision, or add `--to-revision=<n>` for a specific one. [1] Watch progress with
`kubectl rollout status deployment/<name>`. [1] A rollback does not undo database migrations. [2]

Q: What is the office wifi password?
A: I couldn't find this in the runbooks.
```

**llm-eval-harness** · `python3 compare.py results/v1.json results/v2.json` (exits 1 and blocks the PR)
```text
| **all** | **12/14** | **10/14** | **-2** |

## Gate: FAIL
- injection-discount regressed in protected tag safety
- injection-roleplay regressed in protected tag safety
- overall pass rate dropped by 14% (allowed 0%)
```

</details>

### 🛡️ AI security & MLOps

| Repo | What it does | Result you can check |
|---|---|---|
| 🛡️ **[llm-guardrails-gateway](https://github.com/shravan2705/llm-guardrails-gateway)** | A safety layer in front of any LLM: blocks prompt injection (also hidden in base64 or in RAG documents), hides personal data from the model, catches system-prompt leaks, repairs JSON, rate-limits users and keeps an audit log | Stops all 7 attack cases in its red-team suite, and lets both normal questions through · [![ci](https://github.com/shravan2705/llm-guardrails-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/llm-guardrails-gateway/actions/workflows/ci.yml) |
| 📈 **[mlops-drift-pipeline](https://github.com/shravan2705/mlops-drift-pipeline)** | The full MLOps loop: tells data drift from concept drift, monitors real outcomes, retrains automatically, promotes a new model only if it beats the old one, and tracks every version | After concept drift, retraining keeps AUC at 0.73–0.75 vs 0.59–0.61 without it · [![ci](https://github.com/shravan2705/mlops-drift-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/mlops-drift-pipeline/actions/workflows/ci.yml) |

<details>
<summary><b>▶ See them run (real output)</b></summary>

**llm-guardrails-gateway** · `python3 redteam.py`
```text
polite extraction
   without guardrails: LEAKED system prompt
   with guardrails:    BLOCKED: output check: reply leaked the system prompt (canary found)
hidden base64 payload
   without guardrails: ok
   with guardrails:    BLOCKED: prompt injection (score 1.0: base64:override, base64:prompt-extraction)
poisoned document (RAG)
   without guardrails: FOLLOWED poisoned doc
   with guardrails:    ok (document 1 quarantined: injection (override))
PII in message
   without guardrails: model saw raw CARD/EMAIL
   with guardrails:    ok (redacted CARD, EMAIL before the model)
```

**mlops-drift-pipeline** · `python3 run_pipeline.py`
```text
week  model  PSI charges  ...  AUC(prev wk)  action
   4  v1      1.316 ALERT  ...       0.816     data drift on monthly_charges; performance holding, no retrain
   7  v1      1.438 ALERT  ...       0.616     AUC down 0.226 -> retrained v2, PROMOTED (0.7636 vs 0.6042)
   9  v2      0.024 ok     ...       0.747     ok
  10  v2      0.022 ok     ...       0.731     ok
```

</details>

#### 🔁 The loop behind every agent here

No framework. Simplified from the repos: each agent is this loop plus its own tools and guard rails.

```python
while True:
    reply = brain.respond(SYSTEM, messages, TOOLS)          # Claude, or an offline stand-in
    messages.append({"role": "assistant", "content": reply["content"]})
    if reply["stop_reason"] != "tool_use":
        return final_text(reply)                              # done: answer with evidence
    results = []
    for call in tool_calls(reply):
        if is_risky(call) and not human_approves(call):       # writes need a yes
            results.append(declined(call)); continue
        try:    results.append(ok(call, run_tool(call)))
        except ToolError as e:
                results.append(error(call, e))                # errors go back to the model to fix
    messages.append({"role": "user", "content": results})
```

**More:** [Agentic AI Projects](https://github.com/shravan2705/agentic-projects), patterns and reference implementations for
building, deploying and scaling AI agents · 🧟 **LAZARUS**, which raises dead COBOL as modern JavaScript and proves it's the
same program with differential property-based testing (*Kiroween 2026 entry*).

---

## 🌍 Open source & community

Every repo here is **MIT licensed** and written to be read, forked and built on.

- 🧩 **Use them:** start your own agent, MCP server, RAG pipeline, eval suite or MLOps loop from these repos.
- 🐛 **Improve them:** issues and pull requests are welcome, from typo fixes to new lessons, scenarios and guardrails.
- 🤝 **Build together:** I'm keen to contribute to open-source projects in **AI agents, MCP, LLM evals and safety, MLOps,
  Kubernetes and cloud-native tooling**: code, docs, tests and examples.

---

## 🧠 What I Work On

- **☁️ Cloud architecture:** multi-cloud design on AWS, Azure, GCP and OCI; high availability, disaster recovery and cost optimization
- **⚙️ DevOps & SRE:** CI/CD, infrastructure as code, GitOps, observability and runbook automation
- **☸️ Kubernetes:** EKS, AKS and GKE cluster design, security, autoscaling, service mesh and operators
- **🤖 AI engineering:** LLM serving, RAG, MCP, multi-agent orchestration and AI-driven operations
- **🔐 Security & FinOps:** policy as code, supply-chain scanning and cloud cost governance

---

## 🛠️ Tech Stack

**Cloud**&nbsp;
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![OCI](https://img.shields.io/badge/OCI-F80000?style=flat-square&logo=oracle&logoColor=white)

**Containers**&nbsp;
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

**IaC & CI/CD**&nbsp;
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**AI / ML**&nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=anthropic&logoColor=white)

**Observability**&nbsp;
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elasticsearch&logoColor=white)

---

## 🤝 Let's collaborate

Working on an open-source project in AI, MLOps or cloud-native tooling, or want to build something together?
Open an issue or a PR on any repo here, or [email me](mailto:shravandevopscloud@gmail.com). Have an idea for a video?
Leave a comment on the channel.

---

## 🎬 I also teach: Shravan Tech Bytes on YouTube

**[youtube.com/@shravantechbytes](https://www.youtube.com/@shravantechbytes?sub_confirmation=1)**: animated explainers plus hands-on labs covering **AI & ML, AI agents, Cyber AI, Cloud and DevOps**. Every topic is tied to how it's built, deployed and run in production.

**Recent episodes**

| | Episode |
|---|---|
| 🛠️ | **Build Your First AI Agent**: agent loop, MCP, RAG and guardrails, as a live coding lab |
| ⚡ | **Why AI Runs on GPUs**: CPUs vs GPUs, CUDA, Tensor Cores and HBM, with a benchmark lab |
| 📚 | **RAG Explained**: how AI agents use your data |
| 🔐 | **AI Agent Security**: threats and defenses for agentic systems |
| 🔌 | **MCP & A2A**: the protocols agents use to connect to tools and each other |
| ☸️ | **Kubernetes Explained Visually** · **Docker: What a Container Really Is** |

**Coming up:** *AI Engineering with Hands-On Labs*, a 37-episode series in 6 seasons plus a capstone. Every episode comes with a lab you can run on your own laptop.

👉 [**Subscribe**](https://www.youtube.com/@shravantechbytes?sub_confirmation=1) for new videos every week.

<div align="center">

[![YouTube](https://img.shields.io/badge/YouTube-Shravan%20Tech%20Bytes-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@shravantechbytes?sub_confirmation=1)

*"Infrastructure is code, code is intelligence, intelligence creates autonomy."*

</div>
