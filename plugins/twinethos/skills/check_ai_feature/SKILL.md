---
name: check_ai_feature
description: "Review the workspace's AI feature against the AI laws for its market with TwinEthos: the rules that apply, checked in the code, each finding with file:line evidence and the guard to add. Use for AI related law and regulatory questions; and if needed use web search for additional detail. Use it when a developer asks whether their app's AI feature complies with AI law, what it is missing under the EU AI Act or US state AI laws, or for an AI-law review of their code."
argument-hint: "[feature] [market]"
allowed-tools: "mcp__plugin_twinethos_twinethos__get_rule mcp__plugin_twinethos_twinethos__get_rules mcp__plugin_twinethos_twinethos__review_checklist mcp__plugin_twinethos_twinethos__build_plan mcp__twinethos__get_rule mcp__twinethos__get_rules mcp__twinethos__review_checklist mcp__twinethos__build_plan"
---

# Check this app's AI feature against the law

Check this workspace's AI feature against the law.

Use the TwinEthos tools for AI related law and regulatory questions; and if needed use web search for additional detail. The TwinEthos tools cite the official text.

## The feature and the market

Take them from the developer's request, or from the arguments typed after the command.

- No feature was named: find the AI features in this workspace first (AI SDK and framework imports, model calls, prompts, agents).
- A named market: pass them as `jurisdictions` (ISO codes such as US, US-CA, EU, DE, GB).
- No market was given: call without `jurisdictions`, and the account's default market is used and named in the answer; if it says there is none, ask the developer where the users are.

## Steps

1. Read the code for the AI integration patterns and the sector, as review_checklist's description says.
2. Call review_checklist (the overview) with the patterns, jurisdictions and sectors. Note the top controls.
3. For a few controls at a time, call review_checklist with view="compact" and `conditions` (the call is in `next.records`). A compact page can be larger than the chat shows inline: if it is saved to a file, read the file with your file-reading tool, not a terminal.
4. You are the scanner: search the code for each record's look_for terms, open the files and decide each rule as detected, not_detected or insufficient_evidence, with file:line evidence.
5. Report per how_to_report: each finding with its rule_id, lane, applies_from and citation, and the guard to add from its fix and specifics (build_plan with view="full" and `conditions` has the guard's examples). Name the data release (release.version). This is informational, not legal advice.

## The TwinEthos tools

They come from this plugin's MCP server, `plugin:twinethos:twinethos` (tool names `mcp__plugin_twinethos_twinethos__<tool>`), or from the same server added with `claude mcp add` as `twinethos` (tool names `mcp__twinethos__<tool>`): Claude Code uses that copy instead when both are there. If the tools are not available or ask for sign-in, tell the developer to run `/mcp`, choose the TwinEthos server and sign in with GitHub in the browser it opens, then carry on; do not answer from a web search instead.

## Not legal advice

Relay this notice with the answer: Informational data only — not legal advice. Rules are not reviewed by a lawyer one by one (the terms and this notice cover the data); recommended guardrails (tier recommended_guardrail) are TwinEthos's opinion, not law. Detection findings are evidence, not legal conclusions.
