---
name: mt-legal-mcp-skill
description: Official Malta (MT) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.0
author: JurisAtlas
license: MIT
---

# Malta Legal Research & Multi-Tier Case Law Skill (`mt-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Malta (MT)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `ECLI:MT:CA:2024:100 or Cap. 16`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** Court of Magistrates (Malta & Gozo), Civil Court (First Hall, Commercial Section, Family Section) & Administrative Review Tribunal
   - **Tier 2 — Court of Appeal (Qorti tal-Appell):** Court of Appeal (Qorti tal-Appell — Superior & Inferior Jurisdiction) & Court of Criminal Appeal
   - **Tier 3 — Supreme & Constitutional:** Constitutional Court of Malta (Qorti Kostituzzjonali)
   - **Primary Tiered Database:** eCourts Malta Judgments Online (ecourts.gov.mt — Magistrates, Civil, Commercial, Appellate & Constitutional Courts) (`https://ecourts.gov.mt/onlineservices/Judgements`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
