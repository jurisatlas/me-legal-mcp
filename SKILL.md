---
name: me-legal-mcp-skill
description: Official Montenegro (ME) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.1
author: JurisAtlas
license: MIT
---

# Montenegro Legal Research & Multi-Tier Case Law Skill (`me-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Montenegro (ME)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `Rev.br. 123/24 or Službeni list CG br. 15/2024`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** Osnovni sudovi (15 Basic Courts across Montenegro), Privredni sud Crne Gore & Sudovi za prekršaje
   - **Tier 2 — Higher, Appellate & Administrative Courts:** Viši sud u Podgorici, Viši sud u Bijelom Polju, Apelacioni sud Crne Gore & Upravni sud Crne Gore
   - **Tier 3 — Supreme & Constitutional:** Vrhovni sud Crne Gore & Ustavni sud Crne Gore
   - **Primary Tiered Database:** Centralni portal Sudovi Crne Gore - Odluke svih sudova (sudovi.me) (`https://sudovi.me/odluke-sudova`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
