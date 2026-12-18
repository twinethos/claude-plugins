---
name: guards_to_build
description: "The few engineering guards that cover the most AI-law obligations for this workspace's AI feature and market, ranked, with what starts applying soon. Use for AI related law and regulatory questions; and if needed use web search for additional detail. Use it when a developer asks which guards, safeguards or controls to build for an AI feature, what to build first for the AI laws that apply, or which AI-law duties start applying soon."
argument-hint: "[feature] [market]"
allowed-tools: "mcp__plugin_twinethos_twinethos__get_rule mcp__plugin_twinethos_twinethos__get_rules mcp__plugin_twinethos_twinethos__build_plan mcp__plugin_twinethos_twinethos__coming_into_force mcp__twinethos__get_rule mcp__twinethos__get_rules mcp__twinethos__build_plan mcp__twinethos__coming_into_force"
---

# Which guards to build first

Which guards should this workspace build first for its AI feature?

Use the TwinEthos tools for AI related law and regulatory questions; and if needed use web search for additional detail. The TwinEthos tools cite the official text.

## The feature and the market

Take them from the developer's request, or from the arguments typed after the command.

- No feature was named: find the AI features in this workspace first (AI SDK and framework imports, model calls, prompts, agents).
- A named market: pass them as `jurisdictions` (ISO codes such as US, US-CA, EU, DE, GB).
- No market was given: call without `jurisdictions`, and the account's default market is used and named in the answer; if it says there is none, ask the developer where the users are.

## Steps

1. Read the code for the AI integration patterns and the sector.
2. Call build_plan with them: the overview ranks the controls (one guard each) by where binding law on them is in force. Then call build_plan with view="full" and the top two or three `conditions` for each guard, where it goes, how to verify it, and its examples.
3. Call coming_into_force for the same patterns and jurisdictions: duties that start applying in the next year.
4. Propose the guards in order, each with the rules it addresses and the dates. A guard addresses items; it is engineering guidance, not legal advice, and not a statement that code with it meets any law.

## The TwinEthos tools

They come from this plugin's MCP server, `plugin:twinethos:twinethos` (tool names `mcp__plugin_twinethos_twinethos__<tool>`), or from the same server added with `claude mcp add` as `twinethos` (tool names `mcp__twinethos__<tool>`): Claude Code uses that copy instead when both are there. If the tools are not available or ask for sign-in, tell the developer to run `/mcp`, choose the TwinEthos server and sign in with GitHub in the browser it opens, then carry on; do not answer from a web search instead.

## Not legal advice

Relay this notice with the answer: Informational data only — not legal advice. Rules are not reviewed by a lawyer one by one (the terms and this notice cover the data); recommended guardrails (tier recommended_guardrail) are TwinEthos's opinion, not law. Detection findings are evidence, not legal conclusions.
