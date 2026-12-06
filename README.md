# Maestro: an engineering orchestrator built on Grok Bot

I am a professional graphic designer, not a full-time software engineer. This showcase is about a workflow I designed so that I could undertake complex software development through AI-assisted engineering.

**Maestro** is a persistent agent I configured on **Grok Bot (xAI)** to act as an engineering orchestrator. It reads a repository's implementation plan, turns a requested phase into a contract, hands work to specialist Grok Bot agents, integrates and verifies their output, runs an independent adversarial review, and reports back to me only with results, blockers and decisions that are genuinely mine.

Maestro is a supporting project alongside my primary Godot CRPG. I first exercised this workflow on a production TypeScript analytics service.

## Why I built it

I wanted a way to run real engineering work without being the person who writes every line. That meant I had to establish, and then repeatedly refine, a workflow with:

- a written source of truth to plan against,
- an independent reviewer that is not the agent doing the work,
- hard rules on what may be changed, committed or deployed, and
- a single, quiet channel back to me.

I designed the team structure, the approval gates and the communication boundaries. Maestro runs that workflow. A ChatGPT (OpenAI) conversation acts as architectural supervisor. Specialist agents implement and test. I remain the final authority.

## What has been demonstrated

The items below were done on real work and are backed by commit history, logs or recorded evidence.

- **A gated, phase-based workflow on a live codebase.** I required supervisor approval of uncommitted work, then an explicit push instruction from me — or, after 3 October 2026, from the supervisor, under an authority I had delegated for the remaining research-phase work. Maestro orchestrated a gated closeout and the seven work packages of a research and analytics phase. Separately, 57 commits carrying Maestro's title prefix were recorded on the project's remote branches between 30 September and 7 October 2026. I, the ChatGPT supervisor and a Cursor agent completed the remaining closeout and verification together.
- **A specialist team of Grok Bot agents.** I seated five specialists (Backend, Frontend, Test, Infrastructure and an Independent Reviewer) in one project group chat under shared house rules. Implementation specialists each work in their own Git branch and worktree on Maestro's hosted computer.
- **Cross-platform supervision.** Maestro posts numbered reports to the ChatGPT supervisor through the browser and acts on its rulings. The numbered exchange sequence reached 238, with 226 distinct recorded report numbers.
- **Persistent memory and operating rules.** I introduced refinements as problems appeared — including the commit-and-push gate, a title-prefixed commit identity so hosting providers would accept the author, a stall watchdog for unattended overnight work, and a rule that I am messaged only with results, blockers and decisions. Those rules are retained in memory and in files on the hosted computer.

## Grok features this workflow relies on

Persistent hosted computer, long-term memory, agent creation and group chats, background sub-agents, browser automation (to reach the ChatGPT supervisor) and the GitHub connector.

## Current status

Orchestrated delivery of the research-phase work packages ran through early October 2026. I, the supervisor and a Cursor agent completed the remaining closeout. Later programme work is outside the scope of this showcase.

## Supporting documents

- [ARCHITECTURE.md](ARCHITECTURE.md): how the agents, supervisor and tools fit together.
- [LESSONS-AND-FEEDBACK.md](LESSONS-AND-FEEDBACK.md): what worked, what did not, and recommendations for xAI.

AI providers involved: Grok Bot by xAI (agent platform), ChatGPT by OpenAI (supervisor), Cursor (implementation agent, for part of the closeout).
