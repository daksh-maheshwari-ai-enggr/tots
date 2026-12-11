# Dots clone implementation plan

**Pehla demo:** User ek research question aur teen product URLs deta hai. Workspace mein teen agents parallel dikhte hain. Har agent apne E2B sandbox ke Chromium mein ek product research karta hai. Final comparison mein har finding se uska source khulta hai. Page refresh ke baad bhi run aur report milte hain.

**Abhi ka checkpoint:** Plan tayyar hai. User ke `git init` karne aur batane ke baad implementation aur local commits shuru honge.

## Stack aur run ka flow

1. **React.js + Vite** ka workspace prompt aur URLs Express ko bhejta hai. Express input validate karta hai, Neon mein run save karta hai aur turant run ID deta hai.
2. **Node.js worker** background mein run uthata hai. Pehle demo mein har URL ek research task hai. Agle milestone mein planner natural-language goal se tasks propose karega. Orchestrator allowed tools, dependencies aur remaining budget check karke child tasks save karega.
3. **E2B + Playwright** har active browser task ke liye fresh sandbox aur Chromium profile chalate hain. Agent page padhta hai, relevant links follow karta hai aur source URL, excerpt aur capture time save karta hai. Model aur database credentials worker mein rahenge. Sandbox ko task ke liye zaroori input milega.
4. **PostgreSQL on Neon + Prisma** run, task, evidence, events aur report ka durable record rakhenge. Express aur worker pooled `DATABASE_URL` use karenge. Migrations ke liye direct `DIRECT_URL` hoga. [Prisma connection guide](https://www.prisma.io/postgres/set-database-url)
5. **React agent cards** Express ke Server-Sent Events se status aur current URL dikhayenge. Browser ki latest screenshot preview on demand milegi. Reconnect par client last event ID se updates resume karega.
6. **Report agent** completed evidence padhega. Har finding ke saath evidence ID save hogi. Kisi source ka access fail hua toh report us row mein gap dikhayegi. Text evidence aur final report Neon mein rahenge. MVP mein browser preview temporary hoga.

## Browser aur task lifecycle

- Starting defaults: ek run mein teen concurrent browsers, configurable total child-task limit, per-task deadline aur per-run model budget. Worker ki global concurrency E2B account ki capacity ke andar rahegi. Idle, completed aur cancelled browsers release honge. Worker crash ki situation mein sandbox timeout usage bound karega. [E2B plan limits](https://e2b.dev/pricing)
- Worker Postgres transaction mein task claim karega. Har attempt ki lease aur heartbeat hogi. Lease expire hone par doosra worker retry kar sakega. Sirf current attempt apne results finalize kar sakega.
- Cancel par naye tasks dispatch hona band honge aur active sandboxes close honge. Refresh, retry aur reconnect par pehle se saved results available rahenge.
- Model ko bounded browser actions milenge, jaise navigate, read aur follow link. Page text research input hoga. External pages ko credentials, additional tool permissions ya naye task budgets dene ka adhikar worker ke paas hi rahega.

## Planned files aur unka role

| File | Zimmedari |
|---|---|
| `client/src/pages/Workspace.jsx` | Prompt submit karna, saved run kholna, agent cards aur report dikhana. |
| `client/src/components/AgentCard.jsx` | Ek agent ka task, status, current URL, preview aur failure reason dikhana. |
| `client/src/hooks/useRunEvents.js` | Run snapshot load karna aur reconnect ke baad streamed updates merge karna. |
| `server/src/app.js` | Express middleware aur API routes register karna. |
| `server/src/routes/runs.js` | Run create, read, cancel aur event stream endpoints dena. |
| `server/prisma/schema.prisma` | Run, Task, Evidence, RunEvent aur Report ke relations define karna. Task mein parent ID, lease, attempt aur sandbox ID rahenge. |
| `server/prisma/migrations/` | Database changes ko versioned SQL mein rakhna. |
| `server/src/db.js` | Runtime Prisma client aur Neon connection pool configure karna. |
| `server/src/worker.js` | Queued tasks claim karna, heartbeat chalana aur shutdown handle karna. |
| `server/src/orchestrator.js` | Tasks plan aur dispatch karna, limits enforce karna aur report kab banegi ye decide karna. |
| `sandbox/template.ts` | E2B browser image mein matching Chromium aur Playwright versions package karna. |
| `server/src/browser/e2b.js` | Sandbox start karna, browser actions execute karana, preview lena aur cleanup karna. |
| `server/src/agents/research.js` | Assigned question ke liye sources explore karke structured evidence lautana. |
| `server/src/agents/report.js` | Evidence IDs aur meeting timestamps ke saath final answer banana. |
| `server/src/agents/meeting.js` | Specialist milestone mein meeting join, provider status aur transcript ingestion coordinate karna. |
| `.env.example` | Neon URLs, E2B key, template ID aur model configuration ke placeholder names rakhna. |

## Google Meet specialist

User meeting link aur join time dega. Meeting agent ek visible bot schedule karega. Workspace waiting room, admitted, recording aur processing states dikhayega. Recording ke liye notice aur consent ka flow hoga. Har meeting occurrence ka provider bot ID persist hoga taaki retry par duplicate attendee create na ho.

Output mein captured conversation ka poora timestamped transcript, available speaker labels, summary, decisions aur action items honge. Summary ka har decision apne transcript segment se linked hoga. Late admission ya disconnect ki duration coverage gap ke roop mein dikhegi. Live bot provider ka selection is milestone mein hoga. Research browsers E2B par chalenge.

## Milestones aur commits

| Milestone | Verify kaise karenge | Planned local commit |
|---|---|---|
| 0. Plan | User repo initialize kare, phir plan ka baseline save ho | `docs: record implementation plan` |
| 1. Foundation | React load ho, Express health endpoint chale, Prisma migration development Neon database par apply ho | `feat: scaffold workspace and database` |
| 2. Single browser | Real E2B sandbox ek public page khole, source excerpt save kare aur completion par close ho | `feat: run research in an E2B browser` |
| 3. Parallel workspace | Teen isolated browsers overlap karein, cards progress dikhayein, refresh aur cancel kaam karein | `feat: orchestrate parallel browser tasks` |
| 4. Planner aur report | Natural-language task se bounded child tasks banein. Ek source fail karne par baaki findings aur citations available hon | `feat: plan research and produce cited reports` |
| 5. Meet specialist | Authorized test call mein ek hi bot join kare. Transcript aur timestamp-linked summary workspace mein khulein | `feat: add meeting transcripts and summaries` |

Har milestone shuru karte waqt current kaam ka short update milega. Commit ke baad update mein short commit hash, changed files ka role, verification result aur agla milestone hoga. Live verification ke liye jis milestone mein credentials chahiye honge, uska status alag se mention hoga.
