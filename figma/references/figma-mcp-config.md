# Figma MCP config reference

Use this guide to configure the Figma MCP server in flow.

## Setup via flow Settings (Recommended)

1. Open flow Settings → MCP Servers
2. Click "Add Server" and enter:
   - Name: `figma`
   - URL: `https://mcp.figma.com/mcp`
3. Follow the OAuth authentication flow when prompted
4. The server will be automatically configured and enabled

## Manual Setup via mcp.json

Add the following to `~/.flow/mcp.json`:

```json
{
  "mcpServers": {
    "figma": {
      "url": "https://mcp.figma.com/mcp",
      "enabled": true
    }
  }
}
```

## Notes

- OAuth authentication is handled automatically through the flow MCP settings panel
- Restart flow after making manual changes to `mcp.json`

## Setup + verification checklist

- Configure the Figma MCP server via Settings or mcp.json
- Restart flow if you made manual config changes
- Ask flow to list Figma tools or run a simple call to confirm the server is reachable

## Troubleshooting

- Server not connecting: Ensure the server is enabled in MCP settings
- OAuth errors: Try re-authenticating through flow Settings → MCP Servers
- Tools not available: Restart flow after configuration changes

## Usage reminders

- The server is link-based: copy the Figma frame or layer link, then ask flow to implement that URL
- If output feels generic, restate the project-specific rules from the main skill and ensure you follow the required flow (get_design_context → get_metadata if needed → get_screenshot)
