# The Done-Check

Your agent says "done." The branch has zero changes, the tests never ran, or the fix touches files that do not exist. The done-check is the habit that ends that: before you trust any "done," run an independent audit on the work and read what it finds. On Zambo that audit is provibe_audit, and it leaves a receipt, so the check itself is checkable.

## Proof first

Live demo, run 2026-12-06: provibe_audit on a public repository (github.com/zambodotdev/aer-1) returned a score of 87/100, verdict SOLID, with a breakdown of security 95, maintainability 90, dead code 88, architecture 75, and one high finding: no test files detected in the tree. That finding is the point. An agent can say "all good" all day; the audit names the gap.

The full run, on a public receipt anyone can recheck free:

https://zambo.dev/run/d578c2b5-f725-41a4-8686-45a6f39b6116

## Run it yourself

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call

Your first job: audit the repo your agent just claimed it finished. Paste the repo URL, read the score and the findings, then decide if "done" was true.

The ladder: the 72-hour trial is free. After that, $0.99 finishes the day, $29 covers the month. One payment, no auto-renewal.

## The workflow

1. **Get the claim in writing.** What exactly is done: which repo, which change, which tests.
2. **Run provibe_audit on the repo.** One call: `provibe_audit` with `repo_url` set to the public GitHub URL. Add `vibe_context` if there is a specific concern (auth paths, payments, a recent refactor).
3. **Read the breakdown, not just the score.** Security, maintainability, dead code, architecture. A high total with a high-severity finding is not a pass.
4. **Compare against the claim.** Tests claimed but no test files found: not done. "No security issues" with a security finding open: not done.
5. **Send the receipt back.** The agent fixes against a public record, not against your opinion. When it claims done again, re-run and compare receipts.

## Why this works

The audit is deterministic static analysis over the actual repository tree, and its receipt freezes what it saw. You are not grading effort or tone; you are reading evidence. An agent that knows every "done" gets audited starts writing "done" only when it is true.

## Access

Zambo starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. After the trial, a Day Pass is $0.99 for 24 hours and the Zambo Pass is $29 for 30 days, one payment each, no auto-renewal. Receipt checking at zambo.dev/verify stays free, and handover pickup is always free.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.
