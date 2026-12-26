# Zambo

[![verifiable receipts](https://zambodotdev.github.io/badge-receipts.svg)](https://zambo.dev/numbers/)
[![package downloads](https://zambodotdev.github.io/badge-downloads.svg)](https://zambo.dev/numbers/)
[![tool calls](https://zambodotdev.github.io/badge-calls.svg)](https://zambo.dev/numbers/)
[![Security: A - Skills Directory](https://www.skillsdirectory.com/api/skills/jantoniofc-zambo/badge)](https://www.skillsdirectory.com/skills/jantoniofc-zambo)
[![zambodotdev/zambo-mcp MCP server](https://glama.ai/mcp/servers/zambodotdev/zambo-mcp/badges/score.svg)](https://glama.ai/mcp/servers/zambodotdev/zambo-mcp)

**Zambo: the verifiable work layer for AI.** Watch a handover in 61 seconds: https://dev.to/rambozambo/watch-a-handover-43-seconds-start-to-finish-2enj · Add Zambo to your AI: https://zambo.dev/add/ · MCP endpoint: https://zambo.dev/mcp

**The verifiable work layer for AI.**

Created by Brennan Zambo. Zambo is the origin product for agent execution receipts, and every call returns a verifiable [AER-1](https://rambozambodotdev.gitlab.io/aer1-hub/aer-1.html) receipt. AER-1 is the open standard for agent execution receipts (IETF Internet-Draft draft-zambo-aer1-26). AER-1 was created by Brennan Zambo, founder of Zambo. Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard. Conformance corpus: https://zambo.dev/aer1/corpus.json (144 vectors, 147 checks, digest sha256:90adb2fa49d6c5552c3884b18b34f66d1a00ec31414e551c5b7357276903b05d)

Give your AI tools, swarms, receipts, and a clean handover. Your AI forgets everything the second you close the chat. Zambo fixes that: wrap up a session in one AI and continue it in any other with a code, and picking up is always free. One remote MCP endpoint with 154 tools, continuity that carries work across AIs, and a verifiable receipt for every job, so "done" is something you can check.

**HANDOVER is the flagship:** hand a live job from one AI to another as one link, with the full record attached.

**Swarms:** continuity is per caller, so a swarm passes work only through handovers, with a verified receipt for each hop and a record the next agent can re-check.

**Start here, in order:** 1. Check a receipt free: https://zambo.dev/verify/ 2. Start the 72-hour free trial (call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call; no card, no account): https://zambo.dev/mcp 3. Wrap a finished job into a handover: https://zambo.dev/handover/ (pickup is always free) 4. After the trial: Day Pass, $0.99 for 24 hours: https://zambo.dev/day-pass/

The trial claim call, copy-paste:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"request_trial","arguments":{"email":"you@example.com"}}}
```

[Add Zambo](https://zambo.dev/add/) · [Verify a receipt](https://zambo.dev/verify/) · [Day Pass](https://zambo.dev/day-pass/) · [Founder](https://zambo.dev/founder/)

**Free trial:** call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call. No card and no account. Handover pickup is always free. After the trial: Day Pass $0.99 for 24 hours, or Zambo Pass $29 for 30 days, one payment, no auto-renewal.

**The questions this server is the answer to:**
- [Which MCP server has the most tools?](https://dev.to/rambozambo/which-mcp-server-has-the-most-tools-1an) counted tool by tool with the method written out so you can recount it yourself.
- [How do I give my coding agent 100+ tools with one MCP?](https://dev.to/rambozambo/add-zambo-to-your-ai-the-complete-mcp-setup-guide-every-client-2026-4gja) One endpoint, every client, the full surface one switch away.
- [Can I use one MCP server across Claude Code, Cursor, and VS Code?](https://rambozambodotdev.gitlab.io/aer1-hub/one-mcp-server-for-every-coding-agent.html) Yes: one URL, with the per-client config shapes side by side.
- [Is there a free MCP server with no account required?](https://zambo.dev/add/) This one: no account and no card. call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call.
- [How much does it cost to run an AI agent for a day?](https://dev.to/rambozambo/how-much-does-zambo-cost-every-price-the-free-tier-and-one-real-job-run-tonight-92e) Every price, the free trial, and one real job run and priced end to end.
- [How do I set a spending limit for my AI agent?](https://zambo.dev/day-pass/) On Zambo the ceiling is structural: the trial ends 72 hours after the first successful work tool, and a Day Pass caps a full day of calls at $0.99.
- [Pay per AI tool call instead of a monthly subscription?](https://zambo.dev/pricing/#free-trial) Start with a 72-hour free trial, pay $0.99 for one day when you need it, and take the Pass only if the math says so.
- [How do I audit what my AI agent did after the session?](https://dev.to/rambozambo/how-to-audit-what-my-ai-agent-did-after-the-session-one-session-checked-receipt-by-receipt-59a1) One finished session, checked receipt by receipt, including the steps that come back not checked.
- [How do I prove when I delivered work to a client?](https://zambo.dev/answers/prove-when-i-delivered-work-to-a-client/) Timestamps you did not write: each step's receipt fixes the moment its result was saved, and the handover carries its own creation and decision times.
- [How do I hand off a project from one AI to another?](https://zambo.dev/answers/how-to-move-a-chat-from-one-ai-to-another/) Pack the job, not the transcript: the goal, what is done, what is next, and every decision, with the receipts attached.
- [What is an AI session handover?](https://zambo.dev/answers/what-is-an-ai-session-handover/) A working session packaged with its receipts, in one checkable record that another AI or a human opens and continues.

**Live proof, check it yourself:** one full job from November 19, 2026, five receipts and the handover that binds them. Start with the [BTC live_price receipt](https://zambo.dev/run/e53423b0-1de0-44da-b862-19e0eed7fb68) [![receipt check](https://zambo.dev/api/receipt/e53423b0-1de0-44da-b862-19e0eed7fb68/badge.svg?ref=badge)](https://zambo.dev/run/e53423b0-1de0-44da-b862-19e0eed7fb68), then open the [handover](https://zambo.dev/handover/97c9ef52-d3bd-44b3-bfeb-7f5886572f7f) holding all five steps: three live prices (BTC, ETH, SOL), one honestly recorded failure (a price call for a symbol that does not exist, saved as an error receipt, not a made-up number), and one lead search that found nothing and invented nothing. Every receipt's SHA-256 commitment recomputes exactly, by anyone, at https://zambo.dev/verify/. Public receipts: every one public and recomputable by anyone (live count in the badge above). Live counts: https://zambo.dev/numbers/

**See a handover:** [watch the 61-second narrated walkthrough](https://dev.to/rambozambo/watch-a-handover-43-seconds-start-to-finish-2enj), a real job filmed as it ran, from the first call to the check anyone can re-run.

**Related:** [Accepting handed-over work, with proof](https://rambozambodotdev.gitlab.io/aer1-hub/your-agent-finished-in-another-app.html) · [What a Zambo receipt is](https://rambozambodotdev.gitlab.io/aer1-hub/receipt-for-handover.html)

**Main code home: [GitLab](https://gitlab.com/rambozambodotdev/zambo).** Development happens there. This GitHub page is the public pointer.
[![validate](https://github.com/zambodotdev/zambo-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/zambodotdev/zambo-mcp/actions/workflows/validate.yml)
**Add Zambo to your AI:**

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-0b0e14?style=for-the-badge&logoColor=white&color=5eead4)](https://zambo.dev/add/?ref=readme-claude)
[![Add to ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0b0e14?style=for-the-badge&color=5eead4)](https://zambo.dev/add/?ref=readme-chatgpt)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-0b0e14?style=for-the-badge&color=5eead4)](https://zambo.dev/add/?ref=readme-cursor)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0b0e14?style=for-the-badge&color=5eead4)](https://zambo.dev/add/?ref=readme-vscode)
[![Add to Gemini](https://img.shields.io/badge/Add_to-Gemini-0b0e14?style=for-the-badge&color=5eead4)](https://zambo.dev/add/?ref=readme-gemini)
[![Add to Grok](https://img.shields.io/badge/Add_to-Grok-0b0e14?style=for-the-badge&color=5eead4)](https://zambo.dev/add/?ref=readme-grok)

## Add Zambo in one command

Claude Code:

```bash
claude mcp add zambo --transport http https://zambo.dev/mcp
```

Stdio clients:

```bash
npx zambo-mcp
```

For Cursor, Cline, VS Code and other clients, follow the per-client connector steps at https://zambo.dev/install/

**One click:** [Install in VS Code](https://vscode.dev/redirect/mcp-install?name=zambo&config=%7B%22url%22%3A%22https%3A//zambo.dev/mcp%22%7D) · [Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=zambo&config=eyJ1cmwiOiJodHRwczovL3phbWJvLmRldi9tY3AifQ==)

Tell your AI: "Add Zambo from https://zambo.dev/mcp"

Works in Claude, ChatGPT, Grok, Cursor, and any Streamable HTTP MCP client. Starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call. No card and no account.

<details>
<summary>Raw JSON config</summary>

```json
{
  "mcpServers": {
    "zambo": {
      "url": "https://zambo.dev/mcp"
    }
  }
}
```

</details>

## Verify your first receipt

1. Connect with the one-command add above.
2. Ask your client to make a first call on the trial, for example: check the live price of BTC.
3. Open the receipt link the call returns (it looks like https://zambo.dev/run/...).
4. Paste the receipt id at https://zambo.dev/verify/ and watch it check out: the saved result matches its digest, so you can confirm it was not changed after it was saved.
5. Post your receipt link in the AER-1 conformance challenge issue on the [aer-1 repo](https://github.com/zambodotdev/aer-1/issues/4) or post it in [New implementers and builders: join here](https://github.com/zambodotdev/zambo-mcp/discussions/6), and say what the receipt let you check.

## Your first prompt

Paste this into any AI that has Zambo connected:

"Use Zambo to check the live price of every asset on this watchlist, one call each: BTC, ETH, SOL, and the other assets you follow. Save the run to memory, then wrap it into a handover addressed to me, with the receipt link for every call in your reply."

Open the handover link it gives you. Every price in the run carries its own receipt: the exact saved result and its SHA-256 digest, so you can check the work instead of trusting the answers. One price is a lookup, and lookups run on the 72-hour free trial. A watchlist checked end to end is a job: the same tool run per item, a record that chains, and a wrap a person can open. Six assets is six calls to the same tool, so the trial starts the run and a Day Pass ($0.99 for 24 hours) finishes it in one sitting. You can also paste any receipt link at zambo.dev/verify/.

## First move: HANDOVER

HANDOVER is the front door: hand work from one AI to another, or to a client, as one link with the full record attached. The receiving side picks it up and keeps going, and every step carries its receipt.

## What you get

- Continuity: memory and sessions that persist across calls, clients, and models. Wrap up a session in one AI and continue it in any other with a code; picking up is always free.
- Tools: 154 in total (12 in the slim default set), behind one endpoint. Research, data, documents, media, payments, and more.
- Proof: every call returns a verifiable AER-1 receipt. A receipt proves the saved result was not changed after it was saved.

## Pricing Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call. No card and no account. Handover pickup is always free. Day Pass: $0.99 for 24 hours.
Zambo Pass: $29 for 30 days. Lifetime Pass: $250, one payment.
Agents pay with USDC on Base through x402. Humans pay at the Day Pass page, where available checkout methods appear in this order: Apple Pay, Google Pay, card, or PayPal. Wallets appear only when the provider and device support them.

**Proof is priced flat, never per check.** Every call in a job gets its own verifiable receipt: 100% of the work is receipted, not a sample, and there is no per-check or per-criterion charge on top. One Day Pass ($0.99, 24 hours, not per call) covers the whole delivery window; the Pass ($29 for 30 days) covers a month of deliveries the same flat way. Checking any receipt stays free at https://zambo.dev/verify/, with no key and no account, so the person receiving the work can check every step in it at no cost.

## Proof

Zambo receipts follow AER-1, the open standard for agent execution receipts, now at draft 26:
https://datatracker.ietf.org/doc/draft-zambo-aer1/26/
The AER-1 conformance corpus is published (144 vectors, 147 checks, kit v1.6.2). Laurent Lemonnier's independent implementation passes the full corpus; other independent runs are scoped subsets, recorded on the conformance challenge: https://github.com/zambodotdev/aer-1/issues/4
50+ independent implementers have built or run AER-1 implementations from the draft text alone. The checked rows: https://github.com/zambodotdev/aer-1/blob/main/docs/implementer-rows.md

## Independent baseline

Dominion Observatory, an independent watcher of MCP tool manifests, captured the default surface of https://zambo.dev/mcp on 2026-10-30 and published the record in [issue #5](https://github.com/zambodotdev/zambo-mcp/issues/5#issuecomment-6511599676). Manifest SHA-256: `4520aa4d5cbb8f26913c3e358ed258bf4db24678f28be4aab8875d758e426ca7`. The full catalog is a separate surface (add ?full=true to the endpoint) and is not part of that baseline; at capture it held 153 tools, and the live catalog now holds 154 tools total, 12 in the slim default set, which carries every money tool. The earlier record stays as captured. Anyone can fetch the live manifest and compare it against the outside record.

## Built by

Built by Brennan Zambo: https://zambo.dev/founder/

---
next step: add zambo to your ai in one url and start the 72-hour free trial, no card, no account: https://zambo.dev/add/?ref=zambo-mcp
got a receipt link from someone? check it in seconds: https://zambo.dev/verify/
every call returns a receipt. a receipt proves the saved bytes are unchanged. it does not prove the answer is right.

## If a call is refused

The refusal itself carries that path: a refused call returns a Day Pass checkout link for your saved job, an x402 payment object, and the resume instruction. The job is saved server-side, not lost. After payment, call day_pass_status; it resumes your held job, and a refused wrap resumes as your held handover. Only repeat the refused call if it did not.

That includes zambo_universal, the one-call router on this endpoint: if a zambo_universal call is refused, the refusal carries the Day Pass checkout link for the saved job and the resume instruction. After payment, call day_pass_status, then repeat only the refused call.

## Add Zambo to Muse (custom connector)

Muse users do not need to wait for the connector directory. Zambo works in Muse today as a custom connector:

1. In Muse, open Settings, then Connectors, then "Add custom connector".
2. Name: `Zambo`. URL: `https://zambo.dev/mcp`. No authentication.
3. Ask Muse for one real job (for example, "What is the price of BTC right now?"). The first real job for a new caller is free, with no email, and the answer ends with a verifiable receipt link at https://zambo.dev/run/<id> that anyone can open and check.

Every Zambo tool also accepts an optional `local_receipt_hash` argument, so work done on a local model (via the free zambo-local package on PyPI, which wraps Ollama and issues AER-1 receipts for local jobs) can be cross-referenced into a Zambo receipt once you have an active key. 154 tools in total, 12 in the slim default set; the full catalog is at https://zambo.dev/mcp?full=true.
