<div align="center">

# Shravan

**Cloud & DevOps Architect · AI Engineer · Platform Engineer**

I design and run production cloud platforms and AI systems, and publish open-source reference
implementations that show how to build them so they can be tested, monitored and trusted.

[![Email](https://img.shields.io/badge/Email-shravandevopscloud%40gmail.com-0078D4?style=flat-square&logo=gmail&logoColor=white)](mailto:shravandevopscloud@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-Shravan%20Tech%20Bytes-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@shravantechbytes)
[![Open source](https://img.shields.io/badge/Open%20source-14%20reference%20projects-2ea44f?style=flat-square&logo=github&logoColor=white)](#open-source-projects)

</div>

---

## About

I work where cloud infrastructure meets AI: multi-cloud architecture, Kubernetes platforms, CI/CD and
observability, and now the agents, retrieval pipelines and ML systems that run on top of them. My focus
is the part that decides whether AI works in production: **evaluation, safety controls, human approval
for risky actions, monitoring and cost**.

| Area | Focus |
|---|---|
| **Cloud architecture** | Multi-cloud design on AWS, Azure, GCP and OCI; high availability, disaster recovery, cost optimization |
| **Platform engineering** | Kubernetes (EKS, AKS, GKE), GitOps, infrastructure as code, CI/CD, observability, SRE practices |
| **AI engineering** | Tool-using agents, multi-agent systems, RAG, MCP servers, LLM serving and AI-driven operations |
| **AI quality & safety** | Evaluation suites and CI gates, guardrails, prompt-injection defenses, PII protection, least-privilege tools |
| **LLMOps & MLOps** | Agent tracing with OpenTelemetry, semantic caching, cost and latency tuning, drift monitoring, automated retraining, promotion gates |

---

## Open-source projects

Fourteen reference implementations, each focused on one production problem. Every project runs offline in
under a minute (Python standard library, no API key), is covered by tests in CI, and documents its real
output. Add `--live` to run the same code against Claude.

```bash
git clone https://github.com/shravan2705/sql-analyst-agent && cd sql-analyst-agent
python3 ask.py "What was revenue by region?"     # the agent fixes its own failed SQL and checks the totals
```

### Agentic systems

| Project | What it demonstrates | Verified result | CI |
|---|---|---|---|
| [**multi-agent-incident-team**](https://github.com/shravan2705/multi-agent-incident-team) | Incident commander agent delegating to metrics, logs, change and comms specialists; human-approved rollback; verified recovery; written postmortem | Identifies the faulty deploy past two red herrings; commander context ~2.8K chars vs ~84K read by specialists | [![CI](https://github.com/shravan2705/multi-agent-incident-team/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/multi-agent-incident-team/actions/workflows/ci.yml) |
| [**sql-analyst-agent**](https://github.com/shravan2705/sql-analyst-agent) | Text-to-SQL analyst that inspects the schema, repairs failed queries, validates totals and shows its SQL; read-only at the database layer | 6/6 answers match hand-written gold SQL; write statements rejected by the connection itself | [![CI](https://github.com/shravan2705/sql-analyst-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/sql-analyst-agent/actions/workflows/ci.yml) |
| [**self-healing-code-agent**](https://github.com/shravan2705/self-healing-code-agent) | Coding agent in a write → test → fix loop that detects its own regressions; test files are read-only, runs are time-limited | Both tasks reach a full pass in 3 test runs, with one regression caught and fixed | [![CI](https://github.com/shravan2705/self-healing-code-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/self-healing-code-agent/actions/workflows/ci.yml) |
| [**terraform-plan-reviewer**](https://github.com/shravan2705/terraform-plan-reviewer) | Reviews `terraform plan` JSON before apply: policy-as-code decides the verdict, the agent explains impact and the safe fix, exit code gates CI | Catches a database replacement hidden in an "enable encryption" change, SSH open to the internet, public S3 and admin IAM; the model cannot approve a blocked plan | [![CI](https://github.com/shravan2705/terraform-plan-reviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/terraform-plan-reviewer/actions/workflows/ci.yml) |
| [**ai-network-troubleshooter**](https://github.com/shravan2705/ai-network-troubleshooter) | Network diagnostics agent for DNS, routing and firewall faults with approval-gated changes and post-change verification | Fixes each injected fault; makes no change on a healthy network | [![CI](https://github.com/shravan2705/ai-network-troubleshooter/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/ai-network-troubleshooter/actions/workflows/ci.yml) |
| [**memory-agent**](https://github.com/shravan2705/memory-agent) | Long-term agent memory on SQLite with relevance, recency and importance scoring, and versioned facts | Recalls the updated fact and keeps the previous value as history | [![CI](https://github.com/shravan2705/memory-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/memory-agent/actions/workflows/ci.yml) |
| [**build-ai-agents**](https://github.com/shravan2705/build-ai-agents) | Agent fundamentals without a framework: tool use, the agent loop, parallel tool calls, human approval | Four runnable lessons; the agent root-causes a checkout outage from logs and metrics | [![CI](https://github.com/shravan2705/build-ai-agents/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/build-ai-agents/actions/workflows/ci.yml) |
| [**mcp-server-starter**](https://github.com/shravan2705/mcp-server-starter) | Model Context Protocol server in plain Python exposing DevOps tools, a resource and a prompt, with path-traversal protection | Verified against the official MCP SDK client | [![CI](https://github.com/shravan2705/mcp-server-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/mcp-server-starter/actions/workflows/ci.yml) |

<details>
<summary><b>Sample output: build-ai-agents, mcp-server-starter, memory-agent, ai-network-troubleshooter</b></summary>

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

<details>
<summary><b>Sample output: multi-agent-incident-team, sql-analyst-agent, self-healing-code-agent, terraform-plan-reviewer</b></summary>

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

**terraform-plan-reviewer** · `python3 review.py plans/risky-db-and-network.json` (exits 1, so CI stops the apply)
```text
## Terraform plan review: ⛔ BLOCK
Policy verdict (decided by rules, not by the model): BLOCK, 4 high and 1 medium findings.

- Stateful resource will be replaced: aws_db_instance.orders (TF001)
  Applying this destroys `orders-db` and creates a new, empty one; the replacement is forced by
  `storage_encrypted`. `skip_final_snapshot = true`, so no final snapshot is taken on the way out.
- Ingress from the whole internet on port 22: aws_security_group_rule.bastion_ssh (TF002)
  Its description says "temp ssh for debugging": temporary rules tend to stay.
```

</details>

### Retrieval, evaluation & safety

| Project | What it demonstrates | Verified result | CI |
|---|---|---|---|
| [**rag-from-scratch**](https://github.com/shravan2705/rag-from-scratch) | Retrieval-augmented generation over runbooks: chunking, embeddings, retrieval, cited answers and refusal when unsupported | hit@1 62%, hit@3 94% across 18 evaluation questions | [![CI](https://github.com/shravan2705/rag-from-scratch/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/rag-from-scratch/actions/workflows/ci.yml) |
| [**llm-eval-harness**](https://github.com/shravan2705/llm-eval-harness) | Evaluation harness for LLM apps: test cases, deterministic graders, LLM-as-judge, and a CI gate on regressions | Blocks a prompt change that leaks an internal discount code; the corrected prompt passes 14/14 | [![CI](https://github.com/shravan2705/llm-eval-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/llm-eval-harness/actions/workflows/ci.yml) |
| [**llm-guardrails-gateway**](https://github.com/shravan2705/llm-guardrails-gateway) | Gateway in front of any LLM: injection detection (incl. base64 and RAG documents), PII redaction, prompt-leak canary, JSON repair, rate limits, audit log | Stops all 7 attack cases in its red-team suite and lets both benign questions through | [![CI](https://github.com/shravan2705/llm-guardrails-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/llm-guardrails-gateway/actions/workflows/ci.yml) |

<details>
<summary><b>Sample output: rag-from-scratch, llm-eval-harness, llm-guardrails-gateway</b></summary>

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

</details>

### LLMOps & MLOps

| Project | What it demonstrates | Verified result | CI |
|---|---|---|---|
| [**agent-trace-viewer**](https://github.com/shravan2705/agent-trace-viewer) | OpenTelemetry tracing for agents (GenAI semantic conventions, OTLP JSON), waterfall and HTML timeline, rules that find wasted time and tokens, before/after comparison | Tuning guided by the trace makes the agent 41% faster with 79% fewer input tokens, same outcome | [![CI](https://github.com/shravan2705/agent-trace-viewer/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/agent-trace-viewer/actions/workflows/ci.yml) |
| [**llm-semantic-cache**](https://github.com/shravan2705/llm-semantic-cache) | Semantic cache for LLM calls with a guard against lookalike questions (numbers, on/off, plan, topic), namespaces, TTL, and a threshold benchmark on held-out data | 0 wrong answers in a 500-request replay with 30% fewer model calls than a strict threshold; similarity alone served 28 wrong answers | [![CI](https://github.com/shravan2705/llm-semantic-cache/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/llm-semantic-cache/actions/workflows/ci.yml) |
| [**mlops-drift-pipeline**](https://github.com/shravan2705/mlops-drift-pipeline) | End-to-end MLOps loop: data vs concept drift (PSI), outcome monitoring, automated retraining, champion/challenger gate, model registry | After concept drift, retraining holds AUC at 0.73–0.75 vs 0.59–0.61 without it | [![CI](https://github.com/shravan2705/mlops-drift-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/shravan2705/mlops-drift-pipeline/actions/workflows/ci.yml) |

<details>
<summary><b>Sample output: agent-trace-viewer, llm-semantic-cache, mlops-drift-pipeline</b></summary>

**agent-trace-viewer** · `python3 run_agent.py --style naive`: where an agent's 11.6 seconds went
```text
agent order-support            |────────────────────────────────────────────────|  11,625 ms
  chat offline-naive           |███                                             |     820 ms     341 in   38 out
  tool lookup_order            |   ▒                                            |     180 ms
  chat offline-naive           |    ████                                        |     898 ms     490 in   44 out
  tool track_shipment          |       xxxxxxxxxxxxx                            |   3,000 ms  ERROR carrier API did not answer
  ...
Findings:
  [retry-after-error] track_shipment failed after 3,000 ms and was retried.
  [repeated-call] get_refund_policy({"topic": "late delivery"}) was already answered at turn 4.
  [large-tool-result] track_shipment returned ~1,829 tokens, re-sent in 4 later model calls.
  [context-growth] input tokens per model call: 341 → 490 → 584 → 2,697 → 2,814 → 2,937 → 3,062 (9.0x).
```
After the fixes, `python3 compare.py`: wall time **-41%**, model calls 7 → 4, input tokens **-79%**.

**llm-semantic-cache** · `python3 ask.py --demo`: similar is not the same
```text
[HIT  1.00] Do I get my money back within 14 days?
            similar to 'Can I get a refund within 14 days?'
[BLOCK    ] Can I get a refund within 30 days?
            guard blocked 'Can I get a refund within 14 days?' (0.62): numbers differ: {30} vs {14}
```
```text
config                           hit rate  wrong answers  model calls
similarity only, strict (0.80)        89%              0           53
similarity only, loose (0.50)         95%             28           23
similarity + guard (0.60)             93%              0           37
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

Also: [agentic-projects](https://github.com/shravan2705/agentic-projects), patterns and reference implementations for building, deploying and scaling
AI agents, and **LAZARUS** (Kiroween 2026), which translates COBOL to JavaScript and proves equivalence with differential property-based testing.

---

## Engineering approach

The same principles run through every project:

- **Verifiable:** each claim in a README comes from a real run, and tests in CI keep it true.
- **Measured:** retrieval, answers and models are scored against fixed evaluation sets, not judged by eye.
- **Least privilege:** agents get narrow tools; anything that changes state needs human approval.
- **Defense in depth:** input checks, output checks and audit logs, because no single control is enough.
- **No hidden magic:** no agent framework. The core of every agent is the same short loop:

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

---

## Tech stack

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

## Collaboration

All projects are MIT licensed. Issues and pull requests are welcome, from fixes to new scenarios, lessons
and guardrails. I'm also glad to contribute to open-source work in AI agents, MCP, LLM evaluation and
safety, MLOps, Kubernetes and cloud-native tooling. Reach me at
[shravandevopscloud@gmail.com](mailto:shravandevopscloud@gmail.com).

---

## Teaching

I run **[Shravan Tech Bytes](https://www.youtube.com/@shravantechbytes)** on YouTube: animated explainers and hands-on
labs on AI, agents, cloud and DevOps, each tied to how the system is built and operated in production.

Recent episodes: *Build Your First AI Agent* · *Why AI Runs on GPUs* · *RAG Explained* · *AI Agent Security* ·
*MCP & A2A* · *Kubernetes Explained Visually* · *Docker: What a Container Really Is*

Coming next: *AI Engineering with Hands-On Labs*, a 37-episode series in six seasons with a lab for every episode.
