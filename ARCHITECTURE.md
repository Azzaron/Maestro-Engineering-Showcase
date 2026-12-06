# Maestro architecture

This describes the AI-assisted engineering workflow I established, and how Maestro, the supervisor and the specialist agents work within it. Implementation detail that would expose credentials, endpoints, private repositories or full prompts is deliberately left out.

## 1. High-level view

Maestro is one Grok Bot agent with a persistent hosted Linux computer ("the box"). I set its role, its limits and the communication boundaries. It coordinates three kinds of worker and one external authority.

```mermaid
flowchart TD
    Owner["Owner (final authority)"]
    SV["Supervisor: ChatGPT conversation (OpenAI)"]
    M["Maestro: Grok Bot orchestrator"]
    subgraph Team["Project group chat (Grok Bot specialists)"]
        BE["Backend Lead"]
        FE["Frontend Lead"]
        TL["Test Lead"]
        IL["Infra Lead"]
        IR["Independent Reviewer"]
    end
    SUB["Background sub-agents (short tasks)"]
    CLI["Cursor CLI (headless coding runs)"]
    REPO["Git repository and hosting"]

    Owner <-->|"results, blockers, decisions"| M
    M <-->|"numbered reports and rulings (browser)"| SV
    M <--> Team
    M --> SUB
    M --> CLI
    Team -->|"patches in own worktrees"| M
    M -->|"commit and push after approval"| REPO
```

## 2. Roles and communication boundaries

| Role | Does | Must not |
|---|---|---|
| Owner | Designs the workflow, rules, team structure and approval gates; gives final authorisations; can override anyone | Is not messaged with ordinary status |
| Supervisor (ChatGPT) | Reviews plans and diffs against the project's frozen documents; issues rulings (and, when I delegate it, push authority) | Write code |
| Maestro | Plans, delegates, integrates, verifies, talks to the owner and supervisor | Commit before supervisor approval; push without "push" |
| Specialists | Build or test inside a written charter | Message the owner; commit; deploy; expand scope |
| Independent Reviewer | Tries to prove a change fails; issues a stamp or named fixes | Fix the code it reviews |

Key boundaries, all learned the hard way:

- **One voice to the owner.** Specialists report only to Maestro. The owner receives results, blockers and decisions, not progress pings.
- **One voice to the supervisor.** Every message Maestro sends starts by identifying itself, so the supervisor never mistakes it for the owner.
- **Separate team per project.** Each repository has its own group chat and specialist names, so context does not leak between projects.
- **Maximum depth of three:** Maestro, specialist, helper. Helpers never recruit.

## 3. Persistent operating environment

- **Hosted computer.** I required coding for this work to run on the box: Git, the GitHub CLI and the Cursor CLI are installed there. There is one canonical checkout per repository and a Git worktree plus branch per implementation specialist.
- **Owner's PC is separate.** Maestro may only touch it when I explicitly authorise a step, and only inside an allowed folder.
- **Box replacement.** The platform can replace the box. Working state is kept in named folders, not in build or cache folders that a refresh clears.

## 4. Cross-platform communication

The supervisor is a ChatGPT web conversation. I chose it because of how ChatGPT manages conversation memory. There is no API link, so Maestro reaches it through browser automation on its own computer.

```mermaid
sequenceDiagram
    participant M as Maestro
    participant B as Browser on the box
    participant SV as ChatGPT supervisor
    M->>M: Write numbered report file
    M->>B: Check the chat for an existing post (no duplicates)
    M->>B: Paste or attach the whole report in one go
    B->>SV: Report N
    SV-->>B: Ruling (approve, changes required, questions)
    B-->>M: Read reply, save as N-reply
    M->>M: Act on ruling or escalate to owner
```

Lessons built into this flow: long messages are pasted or attached in one piece (typing line by line caused partial sends), and the chat is checked before posting to avoid duplicates.

## 5. Task execution and orchestration

```mermaid
flowchart LR
    P["Plan from source documents"] --> S["Supervisor approves plan"]
    S --> W["Specialist builds in own worktree"]
    W --> T["Test Lead writes independent tests"]
    T --> R["Independent Reviewer: stamp or fixes"]
    R -->|"fixes"| W
    R -->|"stamp"| V["Maestro verifies and packages"]
    V --> F["Supervisor final approval of uncommitted diff"]
    F --> C["Commit exactly what was approved"]
    C --> O["Authorised push"]
    O --> D["Push, then check deploy and health"]
```

- Work is uncommitted until the supervisor approves the exact diff. I required an explicit push instruction before anything is landed on the shared branch.
- Long work runs as detached processes with a handoff file, because background sub-agents were observed to stop after roughly 50 minutes — an operational limitation, not an officially documented platform limit.
- During an unattended overnight phase I had a stall watchdog check about every 30 minutes for idle chains and restart the next step.

## 6. Context and knowledge management

- **Grok Bot memory** holds durable facts: the rules I have set, project status, decisions and lessons, grouped by workstream.
- **Skills** hold reusable procedures (phase execution, delegation and recovery, integration, adversarial review, team onboarding).
- **Files on the box** hold everything a restart must survive: numbered supervisor exchanges, patches, test outputs, handoff notes and run logs.
- **Repository documents** remain the source of truth; memory never overrides them.
- **Transcripts** of Maestro and its specialists can be searched when memory is incomplete.
