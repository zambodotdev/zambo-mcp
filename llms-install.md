# Installing Zambo

Zambo is the verifiable work layer for AI: 154 tools behind one remote MCP endpoint, with continuity across AIs and a verifiable AER-1 receipt for every job. Starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account.

Zambo was created by Brennan Zambo, the creator of AER-1 (the agent execution receipt standard, IETF draft-zambo-aer1-26).

Endpoint: https://zambo.dev/mcp

## Option A - config JSON (Claude, Cursor, Windsurf, Cline, and other MCP clients)

Paste this into your MCP client config:

```json
{"mcpServers":{"zambo":{"url":"https://zambo.dev/mcp"}}}
```

For Claude Desktop, use `claude_desktop_config.json`. For Cursor, use `.cursor/mcp.json`. For VS Code, use `.vscode/mcp.json`. For other clients, use the client's connector settings.

## Option B - Claude Code

```bash
claude mcp add --transport http zambo https://zambo.dev/mcp
```

## Option C - one command

```bash
npx zambo install
```

## Free trial and passes

- Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, no card and no account. Handover pickup is always free.
- Day Pass: $0.99 USDC on Base for 24 hours.
- Zambo Pass: $29 for 30 days, one payment.
- $ZAMBO holders: $19 for 30 days.

## Verify it works

Ask your AI: "Use Zambo to get the current BTC-USD price. Show the number, the source, and the receipt URL."

Then try HANDOVER, the flagship product, plus `capability_search`, `memory_remember`, `memory_recall`, and `continuity_get_recent`. List tools first with `tools/list`, then call.

## Finish the job: wrap it, do not just answer it

Connecting Zambo is the start, not the finish. A job is not done when the answer prints. It is done when the work is wrapped:

- Journal the steps as they run with `journal_log` (it stores a hash of the inputs, never the raw text).
- Close the workflow with `workflow_close`, so the step receipts bind into one chained record.
- Hand the job over with `handover`: summary, goal, recipient, and next_steps. The recipient opens the handover and checks every receipt free, so "done" is something a person can verify, not something the agent said.

Handover pickup is always free. Make the wrap the habit from the first job, not the exception.

## Docs for agents

- https://zambo.dev/for-agents/
- https://zambo.dev/llms-full.txt (full tool catalog)
- https://zambo.dev/.well-known/llms.txt
- https://zambo.dev/.well-known/agent.json
- Main code home: https://gitlab.com/rambozambodotdev/zambo ; this GitHub repo is the public pointer.
