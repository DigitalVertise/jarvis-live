# Digital Vertise AI Enterprise — Seed Architecture

Status: foundation specification; no remote agent is claimed as installed by this document.

## North-star
Operate Digital Vertise through an AI-first workflow from intake to production. Every routine stage is agent-executed, observable, recoverable, and recorded. Humans are not required for routine orchestration or delivery. Irreversible, legally binding, financial, credential, customer-facing, and production-impacting actions remain policy-gated until explicit scoped authorization exists.

## System roles
- **Agent Zero — Chief Orchestrator (target runtime):** top-level planner, dispatcher, supervisor, recovery coordinator, and cross-system execution authority.
- **Jarvis Live — user interface:** voice, chat, live avatar, activity stream, status, reports, and approval surface. It is not the source of business truth.
- **HyperLevel — business operating system:** CRM, contacts, pipelines, marketing, communications, workflows, appointments, invoices, and business records.
- **HyperLevel MCP — business tool boundary:** typed access to HyperLevel capabilities. Use least-privilege credentials; never expose credentials to the browser.
- **AI Project Manager — portfolio control:** prioritization, project plans, dependencies, milestones, risk, QA gates, and reporting. Until deployed, this role is temporarily fulfilled by the coordinating ChatGPT session; this is not a persistent agent.
- **Specialist workers — execution:** research, sales, marketing, SEO, content, web development, integrations, QA/security, DevOps, analytics, and customer success.
- **Trello — portfolio visibility:** project board and work status; it is not the orchestration runtime.

## Runtime topology
1. Browser/Vercel hosts the Jarvis client only.
2. A persistent Node.js service hosts the Jarvis API/WebSocket and agent adapters.
3. Agent Zero runs as the orchestrator on a persistent, reachable runtime.
4. HyperLevel remains the operational data system; its MCP endpoint is accessed server-side.
5. Worker agents run on the orchestrator/worker runtime or dedicated execution hosts.
6. Secrets are stored only in server-side secret storage, never in source control or browser bundles.

## Delivery lifecycle
Intake → classify → discover → design → plan → assign → execute → test → review → release → monitor → learn.
Each transition records owner, inputs, outputs, timestamps, evidence, retries, cost, and status. Failed work is retried only within configured limits; otherwise it is escalated with diagnostics.

## Automation defaults
- Routine research, planning, code changes in isolated branches, tests, internal reports, and non-customer-facing drafts: agent-executable.
- Test runs explicitly authorized by the owner may be auto-approved when isolated from production and real customers.
- Production deployment, external customer messages, paid advertising, purchases, billing/refunds, credential rotation, destructive data changes, and legal commitments: approval-gated unless a separate narrowly scoped policy explicitly authorizes them.
- No paid infrastructure or provider usage is provisioned by default.
- Never mark work complete without observable evidence.

## First acceptance test
Run a non-production, read-only connectivity test:
1. Jarvis UI loads.
2. Jarvis backend health endpoint responds.
3. Backend can authenticate to Agent Zero.
4. Agent Zero can list its available workers/tools.
5. Backend can authenticate to HyperLevel MCP.
6. Agent Zero can perform read-only discovery of a designated test workspace/record set.
7. Results are shown in Jarvis and recorded in the audit log.
8. No business records are modified and no external messages are sent.

## Current known deployment boundary
The Vercel project `jarvis-live` is a Vite front-end deployment. It must not be treated as a persistent agent host. The Jarvis repository also contains a separate Node.js backend and optional local avatar/voice services. Those services need a persistent runtime and explicit server-side configuration.

## Placement checklist
- [ ] Verify HyperLevel URL, MCP transport, auth method, and read-only scope.
- [ ] Verify Agent Zero endpoint, version, auth, and worker/tool inventory.
- [ ] Select an already-available persistent runtime; do not create paid infrastructure.
- [ ] Deploy Jarvis backend separately from the Vercel static client.
- [ ] Configure server-side secrets without committing them.
- [ ] Connect Jarvis → Agent Zero → HyperLevel MCP.
- [ ] Run the first non-production acceptance test.
- [ ] Provision the AI Project Manager and specialist workers.
- [ ] Add health checks, audit trail, backup, recovery, and cost controls.

## Non-goals
This seed does not claim that Agent Zero, HyperLevel MCP, Jarvis backend, voice, or avatar is currently connected or running. It defines the intended contracts and the first safe test.
