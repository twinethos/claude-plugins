---
name: laws_for_feature
description: "Which AI laws apply to an AI feature of this workspace, in a market: each law by name, why it applies and its rules, in force first, from TwinEthos. Use for AI related law and regulatory questions; and if needed use web search for additional detail. Use it when a developer asks which AI laws, regulations or standards apply to their app or AI feature (a chatbot, RAG, an agent, a hiring, credit or insurance model, generated images or voice) in the US, a US state, the EU, the UK or another market, or what a law such as the EU AI Act or a state AI law requires of it."
argument-hint: "[feature] [market]"
allowed-tools: "mcp__plugin_twinethos_twinethos__get_rule mcp__plugin_twinethos_twinethos__get_rules mcp__plugin_twinethos_twinethos__review_checklist mcp__plugin_twinethos_twinethos__build_plan mcp__twinethos__get_rule mcp__twinethos__get_rules mcp__twinethos__review_checklist mcp__twinethos__build_plan"
---

# What AI laws apply to this feature

Which AI laws apply to this workspace's AI feature?

Use the TwinEthos tools for AI related law and regulatory questions; and if needed use web search for additional detail. The TwinEthos tools cite the official text.

## The feature and the market

Take them from the developer's request, or from the arguments typed after the command.

- No feature was named: find the AI features in this workspace first (AI SDK and framework imports, model calls, prompts, agents).
- A named market: pass them as `jurisdictions` (ISO codes such as US, US-CA, EU, DE, GB).
- No market was given: call without `jurisdictions`, and the account's default market is used and named in the answer; if it says there is none, ask the developer where the users are.

## Steps

1. Read the code for the feature's AI integration patterns (chat, rag, agentic, decision_pipeline, content_generation, classification, recommendation, embeddings) and any sector it serves (healthcare, employment, lending, insurance, housing, education and so on).
2. Call review_checklist with view="laws", those patterns, the jurisdictions and, if you know them, the sectors. It fits inline: each binding law that applies, in force first, with why it applies and its rules (title, citation, when, official link); `all_laws` on the first page names every one (up to 40). If `left_out` counts sector-only rules and the sector is unclear, ask the developer before calling again with `sectors`.
3. Answer with the laws by name: why each applies, what its rules require and when, each with its citation. get_rules (the call in `next.rules`) gives a rule whole: who it applies to with every threshold, exclusion and exception, and the official text. The guards are the code level: give them only if the developer asks what to build (build_plan, the call in `next.guards`), and offer them in one line at the end.
Say that this is informational, not legal advice, and that TwinEthos guardrails are opinion, not law.

## The TwinEthos tools

They come from this plugin's MCP server, `plugin:twinethos:twinethos` (tool names `mcp__plugin_twinethos_twinethos__<tool>`), or from the same server added with `claude mcp add` as `twinethos` (tool names `mcp__twinethos__<tool>`): Claude Code uses that copy instead when both are there. If the tools are not available or ask for sign-in, tell the developer to run `/mcp`, choose the TwinEthos server and sign in with GitHub in the browser it opens, then carry on; do not answer from a web search instead.

## Not legal advice

Relay this notice with the answer: Informational data only — not legal advice. Rules are not reviewed by a lawyer one by one (the terms and this notice cover the data); recommended guardrails (tier recommended_guardrail) are TwinEthos's opinion, not law. Detection findings are evidence, not legal conclusions.
