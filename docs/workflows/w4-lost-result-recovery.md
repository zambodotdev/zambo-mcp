# Lost-Result Recovery: The Call Timed Out, the Work Did Not

Every agent operator knows this one. A tool call runs, the response never arrives, and you are stuck between two bad options: run it again and risk paying twice or doing the work twice, or assume it failed and lose work that actually completed. On Zambo there is a third option, because the result was saved when the call ran. You recover the record by its operation key instead of re-running the job.

## Proof first

Live demo, run 2026-12-06, in two receipts:

1. An action was logged with a stable operation key (`journal_log`, job id and operation set to the same value). Receipt: https://zambo.dev/run/5cc3427d-c4d6-4380-8c1f-117112758dae
2. Then, pretending the response had been lost, the saved result was recovered with nothing but that operation key (`continuity_get_recent`). It came back status: found, with the original entry (entry id 9d894a23-882e-4b29-8537-66fb43d24736), its inputs hash, and its timestamps. Recovery receipt: https://zambo.dev/run/54d9c2ad-3725-4ddd-8a95-b84aae26f05d

Same entry, same hash, no second execution. Anyone can open both receipts and compare them.

## Run it yourself

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call

Your first job: recover one timed-out call instead of re-running it. Next time a response goes missing, look the job up by its key before you spend anything twice.

The ladder: the 72-hour trial is free. After that, $0.99 finishes the day, $29 covers the month. One payment, no auto-renewal.

## The workflow

1. **Give every job a stable key.** Use one job id per unit of work, and for logged actions set the operation to the same value as the job id. Identical retries then return the original receipt instead of executing twice.
2. **When a response is lost, stop.** Do not re-run the call. A missing response is a transport fact, not a result.
3. **Recover by the key.** Call `continuity_get_recent` with the job id (or the operation key as the session id). You get the saved result, the original receipt id, and the output hash.
4. **Verify, then continue.** The recovered entry's hash matches the original receipt or it does not. If it matches, continue from the recovered result. The work ran once; you just hold the proof now.
5. **If nothing is found, then re-run.** Recovery first is free and instant. Re-running becomes the last resort instead of the reflex.

## Why this works

Zambo saves the result and its receipt when the call executes, independent of whether the response survives the trip back to you. The record is keyed, hashed, and retrievable. Double-paying for a job that already ran is a process failure, and this is the process that fixes it.

One honesty note: `journal_log` entries are agent-reported claims about actions performed outside Zambo, and the receipt says so (provenance class: logged by agent). Receipt-backed tool calls Zambo ran itself carry the stronger class. The recovery mechanics are identical; the provenance label tells you which kind of record you are holding.

## Access

Zambo starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. After the trial, a Day Pass is $0.99 for 24 hours and the Zambo Pass is $29 for 30 days, one payment each, no auto-renewal. Receipt checking at zambo.dev/verify stays free, and handover pickup is always free.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.
