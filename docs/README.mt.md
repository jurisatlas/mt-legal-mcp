[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Malti**

# Riċerka Legali Uffiċjali għall-Assistent tal-IA Tiegħek — Malta (`mt-legal-mcp`)

Dan is-server Model Context Protocol (MCP) b'xejn u fil-modalità ta' qari jgħaqqad l-applikazzjoni tal-IA tiegħek (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) direttament ma' Legislation Malta (`legislation.mt`) u s-sistema tas-sentenzi tal-Qrati ta' Malta (`ecourts.gov.mt`).

**B'Xejn & Open Source (MIT) · Qari Biss minn Portali Uffiċjali · Ebda API Keys · Ma Jmissx Fajls Personali · Tneħħija b'1 Klikk**

---

## Installazzjoni Faċli (Mingħajr Kodiċi, Mingħajr ZIP)

> [!TIP]
> **Installatur b'Fajl Wieħed (Bla bżonn ta' ZIP):** Niżżel biss il-fajl t'hawn taħt u ikklikkja darbtejn — iniżżel awtomatikament il-fajls kollha meħtieġa minn GitHub fl-isfond u jiftaħ it-tieqa tas-setup. Iż-ZIP sħiħ (`<> Code` → `Download ZIP`) jibqa' disponibbli b'mod fakultattiv.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/mt-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/mt-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Għandek bżonn aktar minn pajjiż wieħed? Uża l-**[Installatur Unifikat (jurisatlas/cli)](https://github.com/jurisatlas/cli)** jew **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Niżżel Fajl Wieħed:** Ikklikkja fuq il-link ta' Windows (`.bat`) jew macOS (`.command`) hawn fuq (jew iż-ZIP sħiħ fakultattiv).
2. **Ikklikkja Darbtejn biex Tibda:** Il-launcher iniżżel il-fajls meħtieġa awtomatikament minn GitHub fl-isfond u jiftaħ il-wizard viżwali.
3. **Qabbad l-Apps tal-IA:** Iċċekkja l-apps tal-IA misjuba awtomatikament (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), ikklikkja **Install to Selected AI Clients** u erġa' iftaħ l-app tal-IA.

**Nota għal ChatGPT Desktop / Web & Claude Web:** Dawn l-apps jużaw URL remot HTTPS MCP (`--transport streamable-http`, ara taħt).

### Kif Tqabbad b'Link MCP jew JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `mt-legal-mcp` via `https://github.com/jurisatlas/mt-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `mt-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Qed tara twissija ta' Windows SmartScreen jew macOS Gatekeeper? (Normali & Sikur)</b></summary>

- **Windows (SmartScreen):** Ikklikkja **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Iftaħ **System Settings → Privacy & Security** u ikklikkja **Open Anyway**.

</details>

**Sigurtà & Tneħħija b'1 Klikk:** Jaħdem biss fil-modalità ta' qari ma' portali uffiċjali pubbliċi u ma jmiss l-ebda fajl personali. Biex tneħħih, erġa' iftaħ l-installatur u ikklikkja **Uninstall / Remove**.

---

## Ipprova Issa: 3 Eżempji ta' Mistoqsijiet

1. > Ivverifika ċ-ċitazzjoni `ECLI:MT:CA:2024:100 or Cap. 16` fir-reġistri uffiċjali ta' Malta u agħti sommarju tar-regola ewlenija.
2. > Fittex il-leġiżlazzjoni u l-ġurisprudenza rilevanti f'Malta dwar kwistjoni legali b'links uffiċjali.
3. > Uri l-ġerarkija tal-qrati ta' Malta u sib sentenzi riċenti mill-Qorti tal-Appell.

---

## Ġerarkija tal-Qrati u Sorsi Uffiċjali

| Grad Ġudizzjarju | Qrati Koperti |
|:---|:---|
| **L-Ewwel Grad (Qorti tal-Maġistrati & Qorti Ċivili)** | Court of Magistrates (Malta & Gozo), Civil Court (First Hall, Commercial Section, Family Section) & Administrative Review Tribunal |
| **It-Tieni Grad (Qorti tal-Appell)** | Court of Appeal (Qorti tal-Appell — Superior & Inferior Jurisdiction) & Court of Criminal Appeal |
| **Il-Qorti Kostituzzjonali ta' Malta** | Constitutional Court of Malta (Qorti Kostituzzjonali) |

- **Legislation Malta Official Portal (legislation.mt):** [https://legislation.mt](https://legislation.mt) (`legislation.mt`, `justiceservices.gov.mt`)
- **eCourts Malta Judgments Online (ecourts.gov.mt — Magistrates, Civil, Commercial, Appellate & Constitutional Courts):** [https://ecourts.gov.mt/onlineservices/Judgements](https://ecourts.gov.mt/onlineservices/Judgements) (`ecourts.gov.mt`, `justiceservices.gov.mt`, `legislation.mt`)

---

<details>
<summary><b>Referenza Teknika għall-Iżviluppaturi (6 Għodod MCP, 3 Prompts, uvx, JSON Manwali & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Malta. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Malta, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Court of Appeal (Qorti tal-Appell), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Malta. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Malta citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/mt-legal-mcp/archive/refs/heads/main.zip mt-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/mt-legal-mcp/archive/refs/heads/main.zip mt-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "mt-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/mt-legal-mcp/archive/refs/heads/main.zip",
        "mt-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "mt-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/mt-legal-mcp/archive/refs/heads/main.zip",
        "mt-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Mhux Parir Legali:** JurisAtlas huwa għodda ta' riċerka. Dejjem ivverifika s-sorsi uffiċjali. `VERIFIED_OFFICIAL_RECORD` biss jiġi minn API uffiċjali. ([MIT License](../LICENSE))
