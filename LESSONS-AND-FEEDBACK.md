# Lessons and feedback for xAI

Candid feedback from the AI-assisted engineering workflow I established on Grok Bot, and exercised on a production TypeScript analytics service from late September 2026. I designed the workflow; Maestro orchestrated it; a ChatGPT supervisor reviewed plans and diffs; specialist agents implemented and tested. Judgements are marked as such.

## What worked well

- **A designed workflow, not a single unsupervised agent.** Splitting builder, independent tester and adversarial reviewer — a structure I set up — caught real defects before code reached the supervisor (for example, results that depended on input row order, and a missing warning on comparisons). Five specialist agents were recruited and seated in a group chat with no external setup.
- **Persistence changes what an agent can do.** A hosted computer plus long-term memory kept a multi-week programme together: plans, supervisor exchanges, patches and test results survived across days.
- **Gated delivery can be followed.** I required that work stay uncommitted until the supervisor approved the exact diff, and that nothing land on the shared branch without an explicit push instruction from me or, after 3 October, from the supervisor under an authority I had delegated. Separately, 57 prefixed commits were recorded on the project's remote branches between 30 September and 7 October 2026.
- **Rules can be changed mid-flight.** When I required all coding for this work to run on the hosted computer, Maestro moved the whole team to local Git worktrees the same day and rewrote its procedures.

## Case studies

### 1. Background work cut off at about 50 minutes
Background sub-agents were observed to stop at roughly 50 minutes; this is an operational limitation we encountered, not an officially documented platform limit. During an unattended overnight phase, Maestro had to split work into chunks of under 40 minutes and move long jobs into detached processes with handoff files. I added a stall watchdog that checked about every 30 minutes. After one platform restart of the hosted computer, a work package sat idle until the watchdog noticed and the next step was restarted. Without a supported checkpoint, long orchestration chains are assembled from short pieces and are easy to leave half-finished.

### 2. Polling is expensive and still misses things
Without event triggers, "is it finished yet?" means polling. The same overnight phase used the 30-minute watchdog, and some specialists polled for files from each other. This uses quota while doing nothing and still reacts late, so I set explicit rules against frequent polling and heartbeat messages, and against being pinged with ordinary progress.

### 3. Talking to another AI through a browser
The supervisor is a ChatGPT web conversation, so Maestro drives a browser. Typing multi-line reports caused partial sends; the fix was to paste or attach each report in one piece and a check of the chat was introduced before posting, to prevent a numbered report from being submitted twice. This works, but it is still browser automation: there is no API, sessions can stall, and delivery depends on the page.

### 4. Rule drift
I changed operating rules several times (where code may be written; who approves pushes). Memory recorded the new rules, but an older team house-rules file was not updated, so agents could hold two conflicting versions.

## Instruction adherence and context retention

Adherence to explicit written rules was strong. Weaknesses were in judgement: asking me for decisions I had already delegated to the supervisor, waiting for a prompt when it could have continued, and over-messaging — which is why I tightened the rule that I am told only about results, blockers and decisions that are mine. Long-term memory retained facts well, but detail had to be recovered from files and transcripts after long gaps, and memory sometimes lagged the repository.

## Compute and subscription consumption

Grok Bot usage for the orchestrator and specialists is a real operating constraint. On 1 October 2026 that usage reached 100%, and specialists may have stalled until it reset. In practice cost control was reactive: the limit was noticed when it was hit. An orchestrator that runs a team needs to see, in advance, which agent is consuming quota.

## Recommendations for xAI

1. **Event-driven wake-ups** on process exit, file change or message arrival, so agents stop polling.
2. **Long-running jobs** that outlast the observed roughly 50-minute background cutoff, with a supported checkpoint and resume pattern.
3. **Per-agent and per-run usage metering with budgets**, visible to the orchestrator before it starts work.
4. **First-class connectors to other AI assistants**, so supervision does not depend on browser automation.
5. **Notice before the hosted computer is replaced**, plus a supported place for state that must survive.
6. **Rule versioning in memory**: mark superseded rules and propagate changes to sub-agents.
7. **Agent commit identity guidance**, since hosting providers check the commit author. I had Maestro commit under my identity with a title prefix so that deploys would be accepted, without losing a record of which work it had prepared.
