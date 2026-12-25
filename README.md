# Nowmic Lighting Remote MCP Server

Official Streamable HTTP Model Context Protocol (MCP `2025-03-26`) server for **[Nowmic Lighting](https://www.nowmic.com/)** — architectural Spanish alabaster chandeliers, pendant lights, and wall sconces engineered for **US 120V / EU 230V dual-voltage wiring**, **ELV/TRIAC dimming**, and **sloped/vaulted ceilings**.

## Remote MCP Endpoint

- **Streamable HTTP Endpoint:** `https://www.nowmic.com/api/mcp`
- **Authentication:** None (public read-only tools)
- **Discovery Manifest:** `https://www.nowmic.com/.well-known/mcp.json`
- **OpenAPI Spec:** `https://www.nowmic.com/openapi.json`
- **LLMs Context:** [`llms.txt`](https://www.nowmic.com/llms.txt) | [`llms-full.txt`](https://www.nowmic.com/llms-full.txt)

## Available Tools

1. `search_lighting_catalog` — Search published Nowmic fixtures by category (chandelier, pendant, wall sconce, table lamp), material (Spanish alabaster, aged brass, opal glass), room, or voltage.
2. `get_product_specs` — Fetch full technical specifications, dual-unit dimensions (inches & cm), 110V–240V / US 120V / EU 230V wiring compatibility, dimmer compatibility (ELV / TRIAC), and damp/GFCI ratings.
3. `calculate_fixture_sizing` — Compute recommended chandelier diameter, hanging clearance, sloped-ceiling downrod drop, and lumen targets for dining rooms, kitchen islands, foyers, and vaulted ceilings.
4. `get_brand_and_trade_info` — Retrieve warranty, shipping timelines, voltage compliance, and trade/designer support details.

## Client Configuration (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "nowmic-lighting": {
      "type": "streamable-http",
      "url": "https://www.nowmic.com/api/mcp"
    }
  }
}
```

## Interactive Engineering Tool

- [Sloped & Vaulted Ceiling Downrod Length Calculator](https://www.nowmic.com/sloped-vaulted-ceiling-downrod-length-calculator/) — Free imperial/metric interactive calculator for ceiling pitch (0/12 to 12/12) and downrod length.

## Contact & Verification

- Website: https://www.nowmic.com/
- Support: customerservice@nowmic.com
- Glama Verification: `https://www.nowmic.com/.well-known/glama.json`
