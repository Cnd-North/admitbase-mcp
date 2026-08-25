# AdmitBase MCP Server

Admissions data for professional schools — law, medical, dental, MBA, pharmacy,
veterinary and optometry — exposed to AI assistants over the
[Model Context Protocol](https://modelcontextprotocol.io/).

Ask an assistant *"what LSAT do I need for Georgetown?"* or *"compare my 3.7/512
to US MD programs"* and it can answer from published admitted-student figures
rather than guessing.

- **Website:** <https://admitbase.com>
- **Endpoint:** `https://admitbase.com/api/mcp` (Streamable HTTP)
- **Install guide:** <https://admitbase.com/mcp>
- **Discovery manifest:** <https://admitbase.com/.well-known/mcp.json>

This repository holds the server's public manifest and documentation. The
endpoint is hosted; there is nothing to run locally.

## Install

### Claude Code

```bash
claude mcp add --transport http admitbase https://admitbase.com/api/mcp
```

### Claude Desktop

```json
{
  "mcpServers": {
    "admitbase": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://admitbase.com/api/mcp"]
    }
  }
}
```

### Cursor and other clients that take a URL directly

```json
{
  "mcpServers": {
    "admitbase": {
      "url": "https://admitbase.com/api/mcp"
    }
  }
}
```

### With an API key (optional)

Two of the five tools are personal and need a bearer token. Generate one at
<https://admitbase.com/profile#api-keys>:

```json
{
  "mcpServers": {
    "admitbase": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://admitbase.com/api/mcp",
        "--header",
        "Authorization: Bearer amb_YOUR_KEY_HERE"
      ]
    }
  }
}
```

## Tools

| Tool | Auth | What it does |
| --- | --- | --- |
| `search_schools` | none | Search by program, name, or ranking range. Returns admissions stats and links. |
| `get_school_stats` | none | Full statistics for one school: GPA/test percentiles, acceptance rate, class size, tuition, employment outcomes. |
| `calculate_match_score` | none | Given a GPA and test score, returns match category (Safety / Target / Reach / Far Reach), admission probability and percentiles, for one school or a ranked list. |
| `save_my_stats` | Bearer | Saves your GPA and test score per program under your API key. |
| `compare_to_applicants` | Bearer | Compares your saved stats against anonymous community outcome reports (accepted / waitlisted / rejected). |

`tools/list` is filtered by authentication — without a key you are shown the
three public tools rather than five, two of which would fail.

### Programs and tests

`law` (LSAT) · `medical` (MCAT) · `dental` (DAT) · `veterinary` (GRE) ·
`optometry` (OAT) · `business` (GMAT) · `pharmacy` (GPA only — the PCAT was
retired)

Schools outside the US are frequently scored on a local entrance exam
(UCAT, GAMSAT, ATAR, IMAT, NEET) rather than a US test, and on a local GPA
scale. Both are handled explicitly rather than converted silently.

## Example

```jsonc
// tools/call → calculate_match_score
{
  "program": "law",
  "gpa": 3.72,
  "test_score": 168,
  "limit": 5
}
```

Returns each school with its match category, modelled admission probability,
and where the applicant sits against that school's published quartiles.

## About the data

Figures come from each school's own published disclosures — ABA 509 reports for
US law, AACP/ADEA/AAVMC/ASCO for the health professions, and per-school class
profiles elsewhere. Every row carries its own citation.

Two things we deliberately do **not** do:

- **No figures from rankings publishers or compilations.** US News, FT, MSAR and
  similar are not sources for per-applicant admissions data. Where a school
  publishes nothing, the field stays null and the page says so.
- **No silent conversion between incomparable scales.** GMAT Classic and GMAT
  Focus are tracked separately; the UCAT's 2025 rescale to 900–2700 is not
  mapped onto old-scale figures; the Quebec cote R is not turned into a 4.0 GPA.

A school that publishes only a median is scored using a program-typical spread
applied at read time — the estimate lives in the scoring code, never written
back into the data under a source it did not come from.

## Contact

Corrections and questions: <support@admitbase.com>

## License

Documentation and manifest: [MIT](LICENSE). The underlying admissions data
belongs to the institutions that published it.
