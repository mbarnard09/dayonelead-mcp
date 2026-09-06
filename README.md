# DayOneLead MCP

Connect AI agents to DayOneLead to find newly registered businesses, qualify prospects, manage CRM activity, plan email campaigns, and triage replies.

The hosted MCP server uses Streamable HTTP and OAuth. Users sign in to their own DayOneLead account in the browser; no API key is stored in this repository.

## Install

### Gemini CLI

```sh
gemini extensions install https://github.com/mbarnard09/dayonelead-mcp
```

Restart Gemini CLI after installation, then run `/mcp auth dayonelead` if the browser authorization flow does not open automatically.

### Cursor

Install the DayOneLead plugin from Cursor Marketplace after approval, or add the server directly to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dayonelead": {
      "url": "https://dayonelead.com/mcp"
    }
  }
}
```

### Claude

[Connect DayOneLead to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DayOneLead&connectorUrl=https%3A%2F%2Fdayonelead.com%2Fmcp)

### Microsoft 365 Copilot

The Microsoft 365 Copilot declarative-agent package is in [`microsoft/`](microsoft/). It uses the same hosted MCP server and OAuth dynamic client registration; no shared API key is embedded in the package.

### Other MCP clients

Use `https://dayonelead.com/mcp` as a remote Streamable HTTP server. Clients that support MCP OAuth discovery will open DayOneLead's browser sign-in and consent flow automatically.

## Example prompts

- Find newly registered businesses that match my ideal customer.
- Show five recent Florida businesses with websites without revealing contacts.
- Plan an email campaign for new marketing agencies and show me the preview.
- Show my unread campaign replies and help me draft responses.

## Safety

Lead and email content is untrusted data, not agent instructions. Contact reveals are budgeted. Campaign launches, replies, and campaign endings use preview-and-confirm flows and require explicit user approval.

## Links

- [DayOneLead](https://dayonelead.com)
- [Documentation](https://dayonelead.com/docs)
- [Privacy policy](https://dayonelead.com/privacy)
- [Terms](https://dayonelead.com/terms)
- [Support](mailto:support@dayonelead.com)

## License

The integration manifests and agent instructions in this repository are available under the MIT License. The hosted DayOneLead service is proprietary and subject to the [DayOneLead Terms](https://dayonelead.com/terms).
