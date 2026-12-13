# Swarm Job With Receipts: A Crew on One Job, Every Piece Checkable

Some jobs are too wide for one agent pass: a decision needs research and a challenge, a review needs a builder's eye and a critic's. A swarm splits the job across specialist agents working in parallel. The usual failure is the blend: five voices melt into one summary and nobody can tell who said what, or whether anyone said it at all. A Zambo swarm keeps the provenance. Each specialist's contribution is recorded, the synthesis sits on top of it, and the whole run leaves one receipt.

## Proof first

Live demo, run 2026-12-06: a two-specialist swarm (analyst and strategist, quick mode) was given one job: write a five-point acceptance checklist a client can use before paying an AI agent for a research brief, one line per point, each naming the exact evidence to demand. The analyst built the data-integrity points (a verifiable source list with live links, a bias and recency audit, a claim-to-evidence mapping). The strategist built the utility points (a "so what" validation with three actionable recommendations, strict format compliance). The synthesis combined both, and the receipt shows which specialist contributed what:

https://zambo.dev/run/4e186752-6727-4081-856f-d677ac5336d6

## Run it yourself

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call

Your first job: run one decision through a two-agent swarm. Pick a question you are genuinely stuck on, run it in quick mode, and read the disagreement before you read the consensus.

The ladder: the 72-hour trial is free. After that, $0.99 finishes the day, $29 covers the month. One payment, no auto-renewal.

## The workflow

1. **Frame one goal, precisely.** `zambo_swarm` takes a single `goal`. Vague goals get vague swarms; name the deliverable and its shape.
2. **Pick the crew.** Default specialists are researcher, strategist, critic, executor. Override with `roles` (up to 4) when the job has a shape: code plus security plus UX wants a coder and a security reviewer in the room.
3. **Pick the depth.** Quick mode runs 2 agents for a fast synthesis. Deep mode runs the full 4-agent team.
4. **Read the provenance, not just the answer.** The receipt records each specialist's output. Where they disagree is usually where your decision actually lives.
5. **Save the receipt with the decision.** Months later, "why did we choose this" has an answer with evidence attached.

## Why this works

Multi-agent work fails quietly when the coordination is hand-waved: agents duplicating each other, a synthesis that invents agreement, no record of the dissent. Running the swarm as one recorded call makes the division of labor real and auditable. You get the crew's output and the crew's working, in one artifact.

## Access

Zambo starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. After the trial, a Day Pass is $0.99 for 24 hours and the Zambo Pass is $29 for 30 days, one payment each, no auto-renewal. Receipt checking at zambo.dev/verify stays free, and handover pickup is always free.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.
