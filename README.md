<p align="center"><img src="twinethos-shield.png" alt="TwinEthos" width="96"></p>

# TwinEthos for Claude Code

For building: sign in with GitHub, review your app's AI features against AI law, with guards to add.

TwinEthos MCP provides your coding agent with technology signals related to AI laws, what rules apply and the suggested guards your code should have. You can use TwinEthos tools during design, code development, QA tests or code level audits.

TwinEthos MCP serves the context data layer, read-only: the same question gets the same rules from the same data. They return what to look for in code: file globs, SDK calls, data flows, settings and missing artifacts. TwinEthos never receives your code.

This repository is a Claude Code plugin marketplace with one plugin, `twinethos`: the hosted TwinEthos MCP server (`https://api.twinethos.com/mcp`, GitHub sign-in) and three skills that tell Claude Code which TwinEthos tools to call, and in what order, for AI related law and regulatory questions (with web search, if needed, for additional detail). There is no server code or data here.

## Install

In Claude Code:

```
/plugin marketplace add twinethos/claude-plugins
/plugin install twinethos@twinethos
```

Or in a terminal: `claude plugin marketplace add twinethos/claude-plugins`, then `claude plugin install twinethos@twinethos`.

Then run `/mcp`, choose `plugin:twinethos:twinethos` and sign in with GitHub in the browser it opens.

If you added the server before with `claude mcp add --transport http --scope user twinethos https://api.twinethos.com/mcp`, Claude Code keeps using that copy and skips the plugin's; the skills work with either.

## GitHub sign-in

Sign-in uses short-lived tokens that your editor keeps and renews; we keep your GitHub account id, name, email, your
market and when you accepted which terms, never a GitHub password or token (see the terms' Privacy section).

## Skills

Claude Code loads a skill when your question matches it, or you type it; each takes the feature and the market, both
optional:

- `/twinethos:laws_for_feature`: What AI laws apply to this feature (a short, ranked answer)
- `/twinethos:check_ai_feature`: Check this app's AI feature against the law (a review with file:line evidence)
- `/twinethos:guards_to_build`: Which guards to build first, and what starts applying soon

## The MCP tools

All tools are read-only.

| Tool | Returns |
| --- | --- |
| `review_checklist` | In a chat app (Claude.ai, Claude Desktop, ChatGPT) the default is view: laws, the answer to "which laws apply": each binding law that applies, in force first, with its name, status, why it applies and its rules (title, citation, when it applies, official link), no guards; the first page names every law (up to 40). Every other client (a coding agent, an IDE, the GitHub Action) gets view: overview by default, and an explicit view always wins. view: overview is a short answer that fits in the chat: the controls that apply, ranked by where binding law on them is in force, each with its rule count per lane and where its law is in force or coming; the rules limited to sectors you did not name, counted by sector (name the app's sectors to add them); and the exact calls for the records of the top controls (conditions) and the full text (get_rules). view: full gives the detectors to apply, most-exposed first (binding law, then standards, then recommended guardrails): the citation, who each duty applies to, whether code can show it, and the concrete sources, sinks, settings, and patterns to look for. Paged: call again with next_offset until it is absent. compact: true gives one record per rule with every critical field whole and no detector definitions, best for smaller models; the guard that a control's rules share comes once per page (guards), named by each record's guard_ref. A rule whose own fix narrows or replaces that shared guard says so (overrides_guard), and its own fix and specifics come first. Start every review here. |
| `get_rule` | One rule in full: citation, official URL, retrieval date, verbatim text for government-edict sources (never licensed standards text) with the terms it is reproduced on and any notice they require, who it applies to, lifecycle, and for recommended guardrails the incident evidence; and the code level, its detectors and the guard to add, which a chat app gets only with include_guard: true (the answer names what it left out and the call). An anchor without its text says so (text_omitted) and why. |
| `get_rules` | Several rules in one call, each the same whole record get_rule returns, in the order given; ids not in the corpus are listed in unknown, never left out. |
| `find_rules` | Rule summaries matching a jurisdiction (ISO codes such as EU or US-CA; US matches every state, and an EU member state such as IT also matches EU law), integration pattern, control condition, enforceability tier, or free text. Binding law first. A page ends before about 7,000 characters, whole rows only, so it fits in the chat. |
| `get_condition` | A control condition or family with computed convergence: which authorities address it, where binding law is in force, and which recommended guardrails build on it. |
| `list_guardrails` | TwinEthos recommended guardrails (opinion, not law), filtered by set or class, each with a computed evidence grade: whether law on the same control is in force or coming and where, the standards that recommend it, and graded incidents. |
| `build_plan` | Fix once, cover many jurisdictions: by default the same ranked overview of controls as review_checklist; with view: full and conditions, each control's whole entry: the applicable items grouped by control, so each entry is one guard to add, the rules it addresses, and where binding law on it is in force or coming. A rule whose own fix narrows or replaces the guard is marked (overrides_guard), carries its own fix, and is counted apart. Ranked by reach; paged by next_offset. |
| `coming_into_force` | Binding obligations that start applying soon, by date, each with its law, citation and (outside chat apps, or with include_guard: true) the guard to add. |
| `recently_in_force` | Binding obligations that started applying recently, newest first, each with its law, citation and (outside chat apps, or with include_guard: true) the guard to add. |
| `changes_since` | What changed on or after a date: rule changes since then, plus rules authored and official sources re-captured since then; given controls, all three are scoped to them. |

## Links

- [Quickstart](https://www.twinethos.com/docs/quickstart/)
- [How to use TwinEthos](https://www.twinethos.com/docs/how-to-use/)
- [Terms](https://www.twinethos.com/terms/)
- [Privacy](https://www.twinethos.com/terms/#privacy)

## Not legal advice

Informational data only — not legal advice. Rules are not reviewed by a lawyer one by one (the terms and this notice cover the data); recommended guardrails (tier recommended_guardrail) are TwinEthos's opinion, not law. Detection findings are evidence, not legal conclusions.

© FloatingKey LLC. The files in this repository (the plugin manifests, skills, README and logo) are under the MIT
licence (`LICENSE`); the TwinEthos service and data they connect to are not, and are provided under the
[TwinEthos Terms](https://www.twinethos.com/terms/).
