# The Handover Acceptance Check: Verify the Work Before You Accept It

Receiving work is a decision point, and most people sleepwalk through it. A handover lands, someone skims the summary, says "looks good," and the work enters the world with nobody having checked a single step. The acceptance check makes receiving deliberate: read the status, open the record, recheck the receipts, and only then pick the work up, with your own receipt proving you did.

One distinction does the heavy lifting: **pickup is not approval.** An agent picking up a handover means the work changed hands. The client's decision to accept it is a separate, recorded act. Zambo keeps those two apart on purpose, because "the agent collected it" should never silently become "the client approved it."

## Proof first

Live demo, run 2026-12-06, on a real handover with 10 recorded steps:

1. `handover_status` first: the handover read back as open and public, pickup status and the separate client decision both visible before anyone touched it.
2. `handover_accept` second: the pickup returned the full saved state, status accepted, pickup status picked_up, and the client-decision block listed all 10 step receipts for checking, with the decision itself still the client's to make.

The handover: https://zambo.dev/handover/e5b19ade-3db0-4302-8ce1-5bff74c88614

The acceptance call's receipt: https://zambo.dev/run/0e1573a2-c49d-4d87-af93-d5aaf2b9f13c

## Run it yourself

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call

Your first job: accept one handover and read its receipts before you approve the work. The next delivery you receive, check the record first and let the summary wait.

The ladder: the 72-hour trial is free. After that, $0.99 finishes the day, $29 covers the month. One payment, no auto-renewal. Handover pickup is always free.

## The workflow

1. **Status before contact.** Call `handover_status` with the handover id or resume code. Note the state: open or already picked up, and whether a client decision exists yet.
2. **Read the record, not the summary.** Open the handover page. The goal, the recorded steps, and the next steps are all there. Anything claimed but not recorded is not part of the delivery.
3. **Recheck a sample of receipts.** Open at least the first and last step receipts, plus any step the payment depends on. The hashes on the receipts are the check; they recompute or they do not.
4. **Pick it up.** Call `handover_accept`. Pickup is free, returns the full saved state, and leaves its own receipt: who picked the work up, and when, is now also on the record.
5. **Decide separately.** Approval is the client's act, recorded as the client decision, never inferred from pickup. If a step fails its check, flag it against the specific receipt instead of rejecting the whole delivery on a feeling.

## Why this works

Most bad deliveries pass because acceptance is a vibe. This workflow turns acceptance into an inspection with a paper trail: the work's receipts, your pickup receipt, and a decision that is explicitly yours. Disputes later are short, because both sides are reading the same record.

## Access

Zambo starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. After the trial, a Day Pass is $0.99 for 24 hours and the Zambo Pass is $29 for 30 days, one payment each, no auto-renewal. Saved jobs, handovers, and receipts stay available after the trial; handover pickup is always free, and receipt checking at zambo.dev/verify stays free.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.
