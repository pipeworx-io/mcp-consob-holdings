# @pipeworx/consob-holdings

Who holds a significant stake in an Italian listed company: the relevant shareholdings (partecipazioni rilevanti) that Consob, the Italian securities regulator, publishes for each listed issuer, with percentage and date.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `consob_holdings(isin | issuer, min_total_pct?)` — the holders that crossed a Consob disclosure threshold for one issuer. Each holder row carries the percentage of capital, voting rights from shares (direct and indirect), voting rights through financial instruments, total voting rights and the date of the operation. Controlled entities a holding runs through come in `chain`, and `notification_url` links the notification PDF where Consob publishes one. The issuer's LEI is returned when GLEIF or a Consob notification names it. `as_of` is the date Consob states the register was updated to. `issuer_match` says how the issuer was found: `kind` is `exact_tokens` (same name once legal-form words are dropped) or `contains_all_tokens` (one issuer whose name contains all the words asked for), `matched_from` is `gleif_isin_name` or `issuer_argument`, and `matched_name` is the string that matched. `holders_complete` is true only when every holder Consob lists is returned (no `min_total_pct` cut, no parse warning). Only the issuer page is fetched: controlled-entity chains are on it, and notification PDFs are links, never opened. An unknown issuer, an ISIN from another market or a name that matches several issuers answers `found:false` with a `reason` and a hint, never an empty success.
- `consob_issuers(query?, limit?)` — the Italian listed issuers Consob publishes a shareholdings page for (183 on 2026-12-21), by name as Consob prints it. Use it to find the exact name before `consob_holdings`.

## Auth

Keyless.

## Data sources

- Consob, "Partecipazioni rilevanti per emittente" (Società quotate). Public pages, no login.
- GLEIF, ISIN-to-LEI mapping, to turn an ISIN into the issuer's legal name and LEI (Consob's own pages carry no ISIN).

## Notes

- A percentage is the figure at the operation date. Consob notifies when a holding crosses a threshold (voting rights: 3% when the issuer is not an SME, then 5, 10, 15, 20, 25, 30, 50, 66.6 and 90; capital: 5 to 66.6), not on every movement in between.
- Consob's site sits behind a bot challenge that lets some addresses through and not others. A challenged request is returned as `reason: "upstream_refused"`; it does not mean the issuer has no holders.
- Notifications filed before 2026-06-15 are listed but their PDFs are not linked; Consob keeps those in a separate archive.
- `reason: "isin_unmapped"` means GLEIF answered with no record for the ISIN; `reason: "isin_lookup_failed"` means GLEIF did not answer (network, timeout, non-OK), which says nothing about the ISIN.
- Consob's pages name the issuer, not the ISIN. The match from ISIN to issuer goes through the legal name, so an issuer whose name GLEIF spells very differently comes back `ambiguous_issuer` or `issuer_not_in_register` with the candidates; pass `issuer` then.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "consob-holdings": {
      "url": "https://gateway.pipeworx.io/consob-holdings/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/consob-holdings/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/consob-holdings/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/consob-holdings/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/consob_holdings \
  -H 'Content-Type: application/json' \
  -d '{"isin":"IT0003128367"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/consob_holdings`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-consob-holdings` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/consob-holdings/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "consob-holdings": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-consob-holdings"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Consob Holdings data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
