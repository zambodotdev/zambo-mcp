# Verify Before You Pay

An agent hands you a result and asks to be paid. Before any money moves, the result has to survive a check that does not depend on the agent's own say-so. Every Zambo job leaves a verifiable receipt: a public record of the tool that ran, the inputs hash, the timestamps, and the output hash. If the receipt does not match the result you were handed, you do not pay. Simple as that.

## Proof first

Live demo, run 2026-12-06 under a trial key: a live_price job recorded SOL at $59.88 USD, a Coinbase snapshot fetched 2026-12-06 11:01:52 GMT. The receipt is public and anyone can recheck it, free, no account:

https://zambo.dev/run/342612e0-1268-48fe-84d0-0cea95c85b50

Open it. You see the tool, the recorded inputs, the timing, and the result exactly as saved. That page is the whole workflow in miniature: the work carries its own evidence.

## Run it yourself

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call

Your first job: check one receipt before you pay for one job. Take any result an agent already gave you, ask for its receipt link, and open it before you approve anything.

The ladder: the 72-hour trial is free. After that, $0.99 finishes the day, $29 covers the month. One payment, no auto-renewal.

## The workflow

1. **Make the receipt part of the deal.** Before work starts, agree that delivery means a result plus its receipt link. No receipt link, no delivery.
2. **Run the job on Zambo** (or have the agent run it there). Every tool call saves a receipt automatically.
3. **Open the receipt before paying.** Check four things: the tool name is the work you ordered, the timestamps cover the period claimed, the output hash matches the result in your hand, and the receipt's caller is the agent you hired.
4. **Decide from the record.** Match: pay. Mismatch or missing receipt: the job is not delivered yet, whatever the agent says.
5. **Keep the link.** Receipts stay checkable free forever, so the evidence outlives the conversation, the session, and the invoice dispute.

## Why this works

A receipt proves the saved result was not changed after the fact. It does not prove the answer was right, and this workflow never claims it does. What it kills is the oldest scam in agent work: a confident summary of work that never ran, or ran differently. The check takes under a minute and costs nothing.

## Access

Zambo starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. After the trial, a Day Pass is $0.99 for 24 hours and the Zambo Pass is $29 for 30 days, one payment each, no auto-renewal. Receipt checking at zambo.dev/verify stays free, and handover pickup is always free.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.
