# DayOneLead MCP

Compare weekly business registrations across Florida, New York, California, Colorado, Texas and Connecticut. Connect a DayOneLead account to find businesses by location, industry and filing date, then review the matches before starting outreach.

[View the weekly report](https://dayonelead.com/spotlight/weekly?utm_source=github&utm_medium=referral&utm_campaign=weekly_filings#counts) · [Download 12 weeks of counts](https://dayonelead.com/spotlight/weekly/filings.json) · [Setup guides](https://dayonelead.com/ai-agents#how-it-works)

## Try a research brief

> Compare the latest two published weeks for Florida and Texas. Include filing dates, observed counts and the source for each figure.

The public report works without an account. Assistants with web access can read the table or its JSON feed. Counts include multiple entity types and can change when records arrive. The new-business-brief skill focuses on research and keeps contact details masked. The connected server also offers account actions.

The hosted MCP server uses Streamable HTTP and OAuth. Users sign in to their own DayOneLead account in the browser; no API key is stored in this repository.

## Install

### Claude Code

Run each command separately inside Claude Code.

```text
/plugin marketplace add mbarnard09/dayonelead-mcp
/plugin install dayonelead@dayonelead-tools
```

Use `/mcp` to sign in when prompted. [Claude setup](https://dayonelead.com/ai-agents?utm_source=claude&utm_medium=plugin&utm_campaign=weekly_filings#agent-kit)

### Gemini CLI

```sh
gemini extensions install https://github.com/mbarnard09/dayonelead-mcp
```

Restart Gemini CLI after installation, then run `/mcp auth dayonelead` if the browser authorization flow does not open automatically. [Gemini CLI setup](https://dayonelead.com/ai-agents?utm_source=gemini&utm_medium=plugin&utm_campaign=weekly_filings#agent-kit)

### Cursor

Follow the [Cursor setup guide](https://dayonelead.com/ai-agents?utm_source=cursor&utm_medium=plugin&utm_campaign=weekly_filings#agent-kit) or merge this server into `~/.cursor/mcp.json`. Preserve any existing servers.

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
