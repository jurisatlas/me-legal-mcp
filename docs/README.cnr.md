[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Crnogorski** | [Srpski](README.sr.md)

# Službeno pravno istraživanje za vašeg AI asistenta — Crna Gora (`me-legal-mcp`)

Ovaj besplatni Model Context Protocol (MCP) server u režimu čitanja povezuje vašu AI aplikaciju (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) sa Službenim listom Crne Gore (`sluzbenilist.me`) i centralnom bazom sudskih odluka (`sudovi.me`) za **Crna Gora** (osnovni sudovi, Privredni sud, viši sudovi, Apelacioni sud, Upravni sud, Vrhovni sud i Ustavni sud Crne Gore).

**Besplatno i Open Source (MIT) · Samo za čitanje sa službenih portala · Bez API ključeva · Ne dira lične fajlove · Deinstalacija u 1 klik**

---

## Jednostavna instalacija (Bez programiranja, bez ZIP-a)

> [!TIP]
> **Instalater u 1 datoteci (Bez raspakivanja ZIP-a):** Preuzmite samo jednu datoteku ispod i dvokliknite — automatski preuzima sve potrebne fajlove sa GitHuba u pozadini i otvara prozor za podešavanje. Kompletan ZIP (`<> Code` → `Download ZIP`) ostaje dostupan kao opcija.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/me-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/me-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Želite više država odjednom? Koristite **[Objedinjeni instalater (jurisatlas/cli)](https://github.com/jurisatlas/cli)** ili **[jedinstveni server (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Preuzmite 1 datoteku:** Kliknite na Windows (`.bat`) ili macOS (`.command`) link iznad (ili opcionalno preuzmite kompletan ZIP).
2. **Dvoklik za pokretanje:** Pokretač automatski preuzima sve potrebne datoteke sa GitHuba u pozadini i otvara grafički prozor.
3. **Povezivanje AI aplikacija:** Provjerite automatski prepoznate AI programe (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kliknite **Install to Selected AI Clients** i restartujte AI aplikaciju.

**Napomena za ChatGPT Desktop / Web i Claude Web:** Ove aplikacije koriste udaljeni HTTPS MCP URL (`--transport streamable-http`, vidjeti ispod).

### Povezivanje putem MCP linka ili JSON-a

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `me-legal-mcp` via `https://github.com/jurisatlas/me-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `me-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Vidite Windows SmartScreen ili macOS Gatekeeper upozorenje? (Normalno i sigurno)</b></summary>

- **Windows (SmartScreen):** Kliknite **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Otvorite **System Settings → Privacy & Security** i kliknite **Open Anyway**.

</details>

**Sigurnost i uklanjanje u 1 klik:** Alat ne pristupa vašim ličnim dokumentima; pretražuje isključivo javne pravne registre. Za uklanjanje pokrenite instalater i kliknite **Uninstall / Remove**.

---

## Isprobajte odmah: 3 primjera upita

1. > Provjeri referencu `Rev.br. 123/24 or Službeni list CG br. 15/2024` u službenim registrima za Crna Gora i sažmi pravni stav.
2. > Istraži relevantne zakone i sudsku praksu za Crna Gora uz službene linkove.
3. > Prikaži sudske instance u Crna Gora za građanski ili upravni spor i pronađi novije odluke Apelacionog suda.

---

## Sudske instance i službeni izvori

| Stepen suda | Obuhvaćeni sudovi u Crnoj Gori |
|:---|:---|
| **Prvostepeni sudovi (Osnovni i Privredni sud)** | Osnovni sudovi (15 Basic Courts across Montenegro), Privredni sud Crne Gore & Sudovi za prekršaje |
| **Viši sudovi, Apelacioni i Upravni sud** | Viši sud u Podgorici, Viši sud u Bijelom Polju, Apelacioni sud Crne Gore & Upravni sud Crne Gore |
| **Vrhovni i Ustavni sud Crne Gore** | Vrhovni sud Crne Gore & Ustavni sud Crne Gore |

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

> **Nije pravni savjet:** JurisAtlas služi za pravno istraživanje. Uvijek provjerite tekstove u Službenom listu i sudskim registrima. Samo `VERIFIED_OFFICIAL_RECORD` potiče iz zvaničnog API-ja; `UNCONFIRMED_WEB_MATCH` zahtijeva ručnu provjeru. ([MIT License](../LICENSE))
