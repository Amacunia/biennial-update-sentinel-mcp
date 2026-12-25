# Biennial Update Sentinel

Is this US motor carrier's biennial MCS-150 update due, or already missed?

Every interstate motor carrier must refresh its MCS-150 every 24 months, by the last day of the month set by the last digit of its USDOT number, in odd or even years according to the next-to-last digit (49 CFR 390.19T). Missing it exposes the carrier to civil penalties and deactivation of its USDOT number.

For 1 to 10 USDOT numbers, this MCP server and HTTP API return: the last and next filing deadlines, the days left counted in the carrier's state time zone, the date of the last MCS-150 update on file, an overdue flag (true, false, or null when the rule or the data does not settle it), the exposure to deactivation, and the USDOT status. Source: the FMCSA Company Census File (data.transportation.gov), refreshed daily. It returns a regulatory status, never a score or a ranking of carriers.

No personal data is returned (no names, phones, e-mails or officers).

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://mcs150.amacunia.fr/mcp`
- Service version: 0.4.6
- **Official MCP Registry:** `fr.amacunia/usdot-mcs150-biennial-update-deadline`
- **Free sample:** https://mcs150.amacunia.fr/v1/exemple
- **Docs for agents:** https://mcs150.amacunia.fr/llms.txt and https://mcs150.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

1 paid tool, 1 free tool.

| Tool | Price | What it does |
|---|---|---|
| `mcs150_example` | free | Free sample: a real answer for one carrier, same shape as mcs150_lookup. |
| `mcs150_lookup` | 0.005 USDC (x402) | Use this when you need to know whether a US motor carrier's biennial MCS-150 update is due or overdue. |

## Inputs

### `mcs150_lookup`

| Argument | Required | Description |
|---|---|---|
| `usdot` | yes | 1 to 10 USDOT numbers, comma-separated |
| `free_trial` | no | Set to true to ask for the free trial (3 calls per day per caller, shared with the web route, within a daily cap for the service). Without it, the tool asks for an x402 payment. |

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/mcs150` | 0.005 USDC | MCS-150 biennial update deadline and enforcement status, by USDOT number |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/mcs150`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http mcs150 https://mcs150.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://mcs150.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "mcs150": { "url": "https://mcs150.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "mcs150": { "type": "http", "url": "https://mcs150.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PAYER_PRIVATE_KEY=... X402_NETWORK=eip155:8453 python examples/pay_mcp.py https://mcs150.amacunia.fr/mcp mcs150_lookup '{"usdot": "3327"}'
```
<!-- genere:fin -->

## Disclaimer

Information only, not legal advice; it does not replace a qualified attorney. Not affiliated with or endorsed by the FMCSA, the U.S. Department of Transportation or any U.S. government agency. Not a consumer report under the FCRA: do not use it to decide on employment, credit or insurance. The file does not show State (PRISM) exemptions, and a missed deadline does not mean the number is already deactivated: the FMCSA SAFER Company Snapshot is the authoritative record. Terms of use: https://mcs150.amacunia.fr/terms. Contact: contact@amacunia.fr
