# Session Handover: Pass the Job, Keep the Record

Sessions end. Context windows fill, laptops close, a different AI picks the work up tomorrow. What usually crosses that boundary is a summary the first agent wrote about itself, which is exactly the part you cannot trust. A Zambo HANDOVER crosses the boundary differently: the goal, the recorded steps, every receipt, and the next steps travel together, and picking it up is free.

## Proof first

Live demo, run 2026-12-06: a working session ran real jobs (live price snapshots, a prompt-injection screen, recovery drills), then wrapped the session as a handover. The saved job carries 10 recorded work steps, each with its own receipt:

https://zambo.dev/handover/e5b19ade-3db0-4302-8ce1-5bff74c88614

Open it in any AI with Zambo added, or just read it in a browser. Nothing about it depends on the session that created it still existing.

## Run it yourself

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call

Your first job: wrap your current session before you close it. One handover call at the end of the day, and tomorrow's session starts from the record instead of from your memory of the record.

The ladder: the 72-hour trial is free. After that, $0.99 finishes the day, $29 covers the month. One payment, no auto-renewal. Handover pickup is always free, trial or not.

## The workflow

1. **Work on one session id.** Pass the same session identifier on your calls so the job's steps collect in one ledger.
2. **Wrap before you stop.** Call `handover` with the session, the goal in plain words, who it is for, and ordered `next_steps` written for a stranger: what to read first, what not to redo, what comes next.
3. **Hand over the link.** The handover page is the delivery: goal, steps, receipts, next steps, one URL.
4. **Pick it up anywhere.** The next session (yours, a teammate's, a different AI) calls `handover_accept` with the handover id. Pickup is free and returns the full saved state.
5. **Check before continuing.** The receiving side reads the receipts first. Work that is on the record does not get re-run; work that is not on the record does not get assumed.

## Why this works

A handover is not a summary. The steps are the tool calls themselves, each with a receipt whose output hash anyone can recheck. The receiving agent inherits evidence, not a story, and the person paying for the work can open the same page and see the same record.

## Access

Zambo starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. After the trial, a Day Pass is $0.99 for 24 hours and the Zambo Pass is $29 for 30 days, one payment each, no auto-renewal. Saved jobs, handovers, and receipts stay available after the trial; handover pickup is always free, and receipt checking at zambo.dev/verify stays free.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.
