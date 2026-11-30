# VibeShield — Agentic Security Architecture

*Technical workflow, terminology, agent communication, API flow, and technology stack*

> Source: [`VibeShield_Agentic_Security_Workflow.docx`](VibeShield_Agentic_Security_Workflow.docx) (kept in this folder). This file is the full content of that document converted to Markdown — nothing summarized or omitted.

## 1. System Definition

VibeShield is an agentic security platform for authorized, user-owned vibe-coded web applications. It analyzes source code and dependencies, investigates suspected vulnerabilities, validates findings in an isolated environment, generates remediation patches, runs regression tests, and presents the result for human approval.

## 2. Core Workflow

The platform follows one controlled loop:

> Repository → Application Mapping → Detection → Investigation → Validation → Remediation → Testing → Verification → Human Review → PR

## 3. Main Components

- **Next.js Frontend:** Dashboard for repositories, scans, findings, agent activity, patches, approvals, and reports.
- **Django Backend:** Main API, authentication, project/scan management, orchestration control, GitHub integration, and persistence.
- **PostgreSQL:** Primary relational database for projects, scans, tasks, findings, agent runs, tool calls, patches, tests, and approvals.
- **pgvector:** Stores embeddings for relevant code/document retrieval when semantic retrieval is useful.
- **Redis:** Queue broker/cache and lightweight event transport for asynchronous agent jobs.
- **Celery:** Executes long-running asynchronous jobs such as repository analysis, scans, validation, and test runs.
- **Agent Orchestrator:** Controls agent lifecycle, task creation, dependencies, retries, state transitions, and approval gates.
- **LLM Gateway:** A provider-agnostic service/module that sends structured prompts and tool definitions to the selected LLM.
- **Tool Executor:** Controlled layer through which agents perform operations such as reading code, running scanners, tests, or sandbox requests.
- **Sandbox:** Isolated Docker-based environment for building and testing authorized applications without executing repository code on the main server.
- **Security Tools:** Deterministic scanners such as Semgrep, dependency scanners, secret scanners, linters, and custom rules.
- **GitHub Integration:** Clones repositories, reads metadata, creates branches, and opens pull requests after human approval.

## 4. Agent Roles (The 6 Agents)

- **Application Mapper Agent:** Identifies framework, routes, APIs, authentication, database interactions, dependencies, configuration, and important data flows.
- **Security Analyzer Agent:** Correlates static-analysis and dependency findings with application context and creates structured vulnerability candidates.
- **Investigation Agent:** Investigates a finding using source-code retrieval and approved tools; determines whether evidence supports the finding.
- **Validation Agent:** Runs controlled tests against the isolated application environment to confirm or reject suspected vulnerabilities.
- **Remediation Agent:** Creates a minimal proposed patch based on the confirmed finding and intended application behavior.
- **Test/Verification Agent:** Runs existing tests plus security regression tests and verifies that the vulnerability is fixed without unacceptable regressions.

## 5. Important Terminology

- **Agent:** An LLM-driven component with a defined role, instructions, tools, permissions, and state.
- **Orchestrator:** The controller that decides which agent/task runs next and enforces workflow rules.
- **Task:** A structured unit of work assigned to an agent.
- **Finding:** A structured potential or confirmed security issue.
- **Evidence:** Concrete output supporting or rejecting a finding, such as source-code lines, scanner output, or sandbox behavior.
- **Tool Call:** A structured request from an agent to execute a predefined backend function.
- **Tool Executor:** The trusted backend component that validates and performs tool calls.
- **Agent State:** Current status and context of an agent/task, such as queued, running, waiting_approval, failed, or completed.
- **Shared State:** Persisted workflow data stored in PostgreSQL rather than relying on agent-to-agent conversation history.
- **Sandbox:** An isolated runtime used for authorized application execution and security validation.
- **Human-in-the-Loop:** A control point where a human must approve high-impact actions such as applying a patch or creating a PR.
- **Security Regression Test:** A test designed to prove that a previously confirmed vulnerability no longer reproduces.

## 6. How Agents Communicate

Agents should not communicate primarily through free-form natural-language conversations. They communicate through structured task objects and shared persistent state. This makes execution traceable, retryable, testable, and easier to debug.

**Communication model:**

> Orchestrator → creates Task → Celery/Redis queue → Agent Worker → Tool Executor/LLM → writes Result → PostgreSQL Shared State → Orchestrator schedules next Task

**Example task envelope:**

```json
{
  "task_id": "T-1042",
  "scan_id": "S-88",
  "type": "VALIDATE_FINDING",
  "finding_id": "F-17",
  "agent": "validation_agent",
  "input": {
    "endpoint": "/api/orders/{id}",
    "method": "GET"
  },
  "constraints": {
    "sandbox_only": true,
    "max_attempts": 3
  }
}
```

The agent returns a structured result containing status, evidence, tool calls, confidence, and next-action recommendations. The orchestrator—not the LLM—decides whether the next workflow transition is permitted.

## 7. API Flow

1. POST /api/projects/ — create a VibeShield project.
2. POST /api/projects/{id}/repository/ — connect an authorized GitHub repository.
3. POST /api/scans/ — create a security scan.
4. Django creates a Scan record and dispatches a Celery job.
5. Mapper/analysis workers inspect the repository and write structured findings.
6. Orchestrator creates investigation tasks for relevant findings.
7. Validation tasks are queued and execute against the Docker sandbox.
8. Confirmed findings are passed to the remediation worker.
9. A patch is created in an isolated branch/workspace.
10. Test worker runs normal tests and security regression tests.
11. Verification worker records the final status.
12. Human reviews the proposed change; only then may Django create a GitHub Pull Request.

## 8. Django Backend Structure

A practical Django project can be divided into apps/modules rather than putting all logic in views.

- **projects:** Repositories, projects, users, scan configuration.
- **scans:** Scan lifecycle and scan results.
- **agents:** Agent definitions, prompts, tasks, runs, and orchestration state.
- **findings:** Vulnerability findings, evidence, severity, confidence, and status.
- **tools:** Tool registry, permissions, execution records, and validation.
- **sandbox:** Docker job creation, lifecycle, logs, and cleanup.
- **remediation:** Patch generation, patch records, test status, and approval.
- **integrations:** GitHub and future integrations.

## 9. Suggested Data Model

Core tables/models: User, Project, Repository, Scan, Agent, AgentTask, AgentRun, Finding, Evidence, Tool, ToolExecution, SandboxRun, Patch, TestRun, Approval, and PullRequest.

Relationships are centered around Scan and Finding. A Scan produces Findings; a Finding can create multiple AgentTasks, Evidence records, SandboxRuns, Patch versions, and TestRuns.

## 10. LLM + Tool Calling

Each agent receives a system instruction defining its role, a compact task context, relevant retrieved code/evidence, and a whitelist of tools. The LLM may request a tool using structured arguments. The Django Tool Executor validates the requested tool and parameters before executing it.

The LLM never receives unrestricted shell access. High-risk operations are exposed only through narrowly scoped tools with explicit permissions.

## 11. Tool Categories

- **Repository:** list_files, read_file, search_code, inspect_git_diff.
- **Application:** detect_framework, discover_routes, inspect_dependencies, inspect_config.
- **Security:** run_semgrep, run_secret_scan, run_dependency_scan.
- **Runtime:** start_sandbox, send_http_request, read_sandbox_logs, stop_sandbox.
- **Testing:** run_unit_tests, run_integration_tests, run_security_regression.
- **Remediation:** create_patch, apply_patch_to_workspace, generate_diff.
- **GitHub:** create_branch, create_pull_request — approval required before PR creation.

## 12. Queue and Execution Model

Django should remain responsive while heavy work executes asynchronously. Celery workers consume jobs from Redis.

Example queues: scan_queue, analysis_queue, investigation_queue, validation_queue, remediation_queue, testing_queue.

Every task should have an ID, timeout, retry limit, status, start/end timestamps, and error record. This prevents agent loops and makes every operation auditable.

## 13. Security and Isolation

Only applications that the user owns or is authorized to test should be scanned. Repository code should execute only inside a constrained Docker sandbox. Apply CPU/memory/time limits, restrict network access where possible, avoid exposing host credentials, and destroy the sandbox after the run.

Production changes are never performed directly by an agent. The intended workflow is: generate patch → test → human review → PR.

## 14. Example End-to-End Flow

A scanner identifies a possible broken-access-control issue in /api/orders/{id}. The Investigation Agent reads the route, authentication middleware, service, and database query. It creates a validation task. The Validation Agent runs two test accounts in the sandbox and confirms that User A can access User B's test order. The Remediation Agent proposes a server-side ownership check. The Test Agent applies the patch in an isolated workspace, runs the application tests and repeats the exploit. The exploit now returns 403. The Verification Agent marks the finding fixed. After human approval, Django creates a GitHub PR.

## 15. Recommended MVP

Keep the first implementation narrow: Next.js/Node-style web applications, GitHub repositories, Docker sandboxing, PostgreSQL + pgvector, Redis + Celery, Django REST API, and five vulnerability categories: broken access control, injection, exposed secrets, authentication weaknesses, and vulnerable dependencies.

The most important demonstration is not the number of vulnerabilities detected. It is the complete closed loop:

> Detect → Investigate → Reproduce → Fix → Test → Verify → Human Approval

## 16. Technology Stack — Quick Reference

- **Frontend:** Next.js, TypeScript, Tailwind CSS
- **Backend:** Django + Django REST Framework
- **Async jobs:** Celery
- **Broker/cache:** Redis
- **Database:** PostgreSQL
- **Vector search:** pgvector
- **Sandbox:** Docker
- **Security analysis:** Semgrep + dependency/secret scanners + custom rules
- **AI:** LLM provider behind a provider-agnostic AI service
- **Repository integration:** GitHub API
- **Real-time UI:** Django Channels/WebSockets, if required
- **Deployment:** Docker Compose initially; production deployment can be decided later

## 17. Feature List (The 20 Features)

VibeShield has 20 features: 16 core features from this design, 2 decided extras (17–18), and 2 uniqueness features (19–20).

### A. Core platform

**1. Project & repository management**
- Create VibeShield projects
- Connect an authorized GitHub repository (clone and read its metadata)
- Configure scan settings per project

**2. User authentication**
- Sign up / log in
- Only the owner can scan their own connected repositories

**3. Application mapping (Mapper Agent)**
- Detect the framework, routes and API endpoints
- Identify authentication setup, database interactions, dependencies and config files
- Build an application map of the important data flows

**4. Static vulnerability detection**
- Run Semgrep, a secret scanner and a dependency scanner
- Custom rules for common vibe-coding mistakes

**5. AI security analysis (Security Analyzer Agent)**
- Combine scanner output with the application map
- Create structured findings, each with a severity and a confidence score

**6. Finding investigation (Investigation Agent)**
- Read the relevant code (route, middleware, service, query)
- Use pgvector semantic search to find related code
- Record evidence for or against each finding

**7. Sandboxed exploit validation (Validation Agent)**
- Build and run the app inside an isolated Docker sandbox
- Attempt the suspected exploit (e.g. two test users for access-control checks)
- Enforce CPU, memory, time and network limits; destroy the sandbox after each run
- Mark each finding as confirmed or rejected
- Runtime validation covers broken access control, injection and authentication weaknesses; exposed secrets and vulnerable dependencies are confirmed from static evidence

**8. Automatic patch generation (Remediation Agent)**
- Create a minimal fix for each confirmed finding
- Apply it in an isolated branch or workspace and generate a diff

**9. Testing & verification (Test/Verification Agent)**
- Run the app's existing unit and integration tests
- Run a security regression test that re-tries the exploit
- Mark the finding as fixed only if the exploit fails and the tests still pass

**10. Human approval & GitHub PR**
- The user reviews the patch and diff, then approves or rejects it
- A GitHub pull request is created only after approval

**11. Agent orchestrator**
- Creates tasks, manages dependencies, controls state transitions, retries and timeouts
- Enforces approval gates (the LLM never decides workflow steps)

**12. Controlled tool execution**
- Each agent may only use whitelisted tools
- Every tool call is checked by the Tool Executor before it runs (no raw shell access)

**13. Async job processing**
- Celery + Redis queues for scans, analysis, investigation, validation, remediation and testing

**14. Audit trail**
- Every task, agent run, tool call, sandbox run, patch and test is logged with timestamps, status and errors
- Built into the Tool Executor and Orchestrator from the start, not added later

**15. Dashboard (Next.js)**
- Views for projects, scans, findings, evidence, agent activity, patches, approvals and reports
- Progress shown by polling first; live WebSocket updates only if time allows

**16. LLM gateway**
- A provider-agnostic interface, so the LLM can be swapped (including free or local models)

### B. Extra features (decided)

**17. Exportable proof-backed reports**
- Export reports as PDF or HTML
- Map every finding to an OWASP Top 10 category and a CWE ID
- Each finding includes the evidence: the exploit request, the response before the fix (e.g. 200) and after it (e.g. 403), and the patch diff
- Summary section: total, confirmed, fixed and pending findings, broken down by severity

**18. Impact-aware diff-based rescans**
- Rescan only the code that changed since the last scan (git diff against the last scanned commit)
- Use the application map to also re-check routes and data flows affected by the change, even in other files
- Re-run previously fixed exploits to catch regressions
- Show the result as new / fixed / unchanged / regressed

### C. Uniqueness features

**19. AI security memory (rules-file generation)**
- Turn confirmed findings into project-specific security rules
- Auto-generate or update rules files for AI coding tools (.cursorrules, CLAUDE.md, AGENTS.md, Copilot instructions)
- Purpose: stop the developer's AI assistant from writing the same vulnerability again

**20. Benchmark & evaluation**
- Build vulnerable vibe-coded test apps with known, manually recorded vulnerabilities (start with 8–10, grow toward 20 if time allows)
- Compare Semgrep-only vs LLM-only vs VibeShield on detection, false positives, confirmed exploits and working fixes
- Start early: the first benchmark apps double as the test targets for the sandbox and agents
- Results go into the synopsis, the final report and possibly a paper

## 18. Priority and Build Order

Must-have (the demo depends on these): Features 1–16, with the dashboard using polling instead of live updates.

Should-have: 17 Reports, 19 AI security memory, 20 Benchmark (8–10 apps first).

Stretch: 18 Diff-based rescans, and live WebSocket updates in the dashboard.

Foundation first: 12 Tool Executor (with 14 audit logging), 16 LLM Gateway, 11 Orchestrator and 13 queues come before any agent, because every agent runs on them.

First vertical slice: before adding more categories, take one vulnerability type (broken access control) through the complete loop on one benchmark app. Each new category after that is an addition, not a risk.

> Detect → Investigate → Validate in sandbox → Patch → Re-test → Approve → PR

Main risks: sandbox builds of arbitrary repositories (limit validation to apps that start with docker compose up or a standard npm start), patch quality on unseen code (keep patches minimal and within the 5 categories), and LLM cost and rate limits (choose the provider early; the gateway allows a cheaper model for testing).

## 19. Work Split

Two developers, one shared repository, one branch per feature. Both developers build Feature 0 together: Docker Compose (PostgreSQL + pgvector, Redis), the Django skeleton with its apps, the Next.js skeleton, the data model, and the shared CLAUDE.md and docs/ files.

| Chitresh: agent engine | Teammate: platform, UI, benchmark |
| --- | --- |
| 12 Tool Executor + 14 audit logging | 2 Auth + 1 Projects + GitHub connect |
| 16 LLM Gateway | 13 Scan API + Celery queues |
| 11 Orchestrator | 20 First 3 benchmark apps |
| 4 Static scanners | 15 Dashboard pages |
| 3 Mapper + 5 Analyzer | 10 Approval UI + PR creation |
| 6 Investigation + 7 Validation | 17 Reports |
| 8 Remediation + 9 Verification | 19 AI security memory |
| 18 Diff-based rescans (stretch) | 20 Benchmark comparison |

The split can be swapped. Whoever owns a feature also updates docs/progress.md in the same pull request.
