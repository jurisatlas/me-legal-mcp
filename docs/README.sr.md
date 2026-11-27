[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | [Crnogorski](README.cnr.md) | **Srpski**

# Službeno pravno istraživanje za vašeg AI asistenta — Crna Gora (`me-legal-mcp`)

Ovaj besplatni Model Context Protocol (MCP) server u režimu čitanja povezuje vašu AI aplikaciju (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) sa službenim glasnicima i bazama sudske prakse za **Crna Gora** (prvostepeni osnovni i privredni sudovi, drugostepeni apelacioni i viši sudovi, kao i vrhovni i ustavni sudovi).

**Besplatno i Open Source (MIT) · Samo za čitanje sa službenih portala · Bez API ključeva · Ne dira lične fajlove · Deinstalacija u 1 klik**

---

## Jednostavna instalacija (Bez programiranja, bez ZIP-a)

> [!TIP]
> **Instalater u 1 fajlu (Bez raspakivanja ZIP-a):** Preuzmite samo jednu datoteku ispod i dvokliknite — automatski preuzima sve potrebne fajlove sa GitHuba u pozadini i otvara vizuelni instalater. Kompletan ZIP (`<> Code` → `Download ZIP`) ostaje dostupan kao opcija.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/me-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/me-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Potrebno vam je više država? Koristite **[Objedinjeni instalater za više zemalja (jurisatlas/cli)](https://github.com/jurisatlas/cli)** ili **[jedinstveni server (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Preuzmite 1 datoteku:** Kliknite na Windows (`.bat`) ili macOS (`.command`) link iznad (ili opcionalno preuzmite ceo ZIP).
2. **Dvoklik za pokretanje:** Samostalni pokretač automatski preuzima sve potrebne fajlove sa GitHuba u pozadini i otvara grafički prozor.
3. **Povezivanje AI aplikacija:** Proverite automatski prepoznate AI programe (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kliknite **Install to Selected AI Clients** i ponovo pokrenite AI aplikaciju.

**Napomena za ChatGPT Desktop / Web i Claude Web:** Ove aplikacije koriste udaljeni HTTPS MCP URL (`--transport streamable-http`, videti ispod).

### Povezivanje putem MCP linka ili JSON-a

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `me-legal-mcp` via `https://github.com/jurisatlas/me-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `me-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Vidite Windows SmartScreen ili macOS Gatekeeper upozorenje? (Normalno i bezbedno)</b></summary>

- **Windows (SmartScreen):** Kliknite **More info (Više informacija)** → **Run anyway (Ipak pokreni)**.
- **macOS (Gatekeeper / Sequoia):** Otvorite **System Settings → Privacy & Security**, pomerite nadole i kliknite **Open Anyway**.
- *Zašto se prikazuje?* Open-source skripte bez komercijalnog sertifikata standardno prikazuju sistemsko obaveštenje. Sav kod je javno dostupan.

</details>

**Bezbednost i uklanjanje u 1 klik:** Radi isključivo u režimu čitanja sa javnih službenih registara i ne pristupa vašim ličnim dokumentima. Za uklanjanje ponovo pokrenite instalater i kliknite **Uninstall / Remove**.

---

## Isprobajte odmah: 3 primera upita

1. > Proveri referencu `Rev.br. 123/24 or Službeni list CG br. 15/2024` u službenim registrima za Crna Gora, navedi da li je potvrđena iz zvaničnog registra i sažmi pravni stav.
2. > Istraži relevantne zakone i sudsku praksu za Crna Gora za konkretno pravno pitanje i priloži službene linkove.
3. > Prikaži trostepenu sudsku hijerarhiju za Crna Gora za parnični ili upravni postupak i pronađi novije drugostepene odluke.

---

## Sudske instance i službeni izvori

| Sudska instanca | Obuhvaćeni sudovi |
|:---|:---|
| **1. Stepen (Prvostepeni sudovi)** | Osnovni sudovi (15 Basic Courts across Montenegro), Privredni sud Crne Gore & Sudovi za prekršaje |
| **2. Stepen (Apelacioni i viši sudovi)** | Viši sud u Podgorici, Viši sud u Bijelom Polju, Apelacioni sud Crne Gore & Upravni sud Crne Gore |
| **3. Stepen (Vrhovni i Ustavni sud)** | Vrhovni sud Crne Gore & Ustavni sud Crne Gore |

- **Službeni list Crne Gore (sluzbenilist.me) & Gov.me Legislation:** [https://www.sluzbenilist.me](https://www.sluzbenilist.me) (`sluzbenilist.me`, `gov.me`, `skupstina.me`, `paragraf.me`)
- **Centralni portal Sudovi Crne Gore - Odluke svih sudova (sudovi.me):** [https://sudovi.me/odluke-sudova](https://sudovi.me/odluke-sudova) (`sudovi.me`, `ustavnisud.me`, `gov.me`, `paragraf.me`)

---

<details>
<summary><b>Tehnička referenca za programere (6 MCP alata, 3 prompta, uvx, ručni JSON i Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Montenegro. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Montenegro, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Higher, Appellate & Administrative Courts, `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Montenegro. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Montenegro citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/me-legal-mcp/archive/refs/heads/main.zip me-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/me-legal-mcp/archive/refs/heads/main.zip me-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "me-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/me-legal-mcp/archive/refs/heads/main.zip",
        "me-legal-mcp"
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
    "me-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/me-legal-mcp/archive/refs/heads/main.zip",
        "me-legal-mcp"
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

> **Nije pravni savet:** JurisAtlas je alat za podršku istraživanju. Propise i odluke uvek proverite u službenim glasnicima. Samo `VERIFIED_OFFICIAL_RECORD` potiče iz zvaničnog API-ja; `UNCONFIRMED_WEB_MATCH` zahteva ručnu proveru. ([MIT License](../LICENSE))
