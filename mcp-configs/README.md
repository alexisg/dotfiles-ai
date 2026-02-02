# MCP Server Configurations

Pre-configured MCP (Model Context Protocol) server setups for design engineering workflows.

## Available Configurations

| Config | Servers | Use Case |
|--------|---------|----------|
| `figma.json` | Figma | Design-to-code workflows |
| `react-spectrum.json` | React Spectrum S2 | Adobe design system |
| `combined.json` | All of the above | Full design engineer setup |

## Setup Instructions

### For Cursor

1. Open Cursor Settings (Cmd+,)
2. Navigate to Features > MCP
3. Click "+ Add New MCP Server"
4. Choose "stdio" transport type
5. Enter the command and args from the config file

**Or manually edit settings:**

The MCP configuration is stored in your Cursor settings. You can copy the server configurations from these JSON files into your settings.

### For Claude Code

Claude Code uses a similar MCP configuration format. Add the server configs to your Claude Code settings.

## Figma MCP

### What It Does

- `get_code_for_selection` - Generate code from selected Figma elements
- `create_design_system_rules` - Create AI rules from your design system
- `map_selection_to_code_connect` - Link Figma components to code

### Setup

1. Get a Figma access token:
   - Go to Figma > Account Settings > Personal Access Tokens
   - Generate a new token with read access

2. Set the environment variable:
   ```bash
   # Add to your shell profile (.zshrc, .bashrc, etc.)
   export FIGMA_ACCESS_TOKEN="your-token-here"
   ```

3. Add the MCP server to Cursor:
   - Command: `npx`
   - Args: `-y @anthropic/mcp-server-figma`

### Usage

With Figma open and elements selected:
- Ask: "Generate code for the selected Figma elements"
- Ask: "Create design system rules from my Figma file"

## React Spectrum S2 MCP

### What It Does

- `list_s2_pages` - Browse React Spectrum documentation
- `get_s2_page` - Get detailed component documentation
- `search_s2_icons` - Find icons by name
- `search_s2_illustrations` - Find illustrations
- `get_style_macro_property_values` - Get available style properties

### Setup

No authentication required.

Add the MCP server to Cursor:
- Command: `npx`
- Args: `-y @anthropic/mcp-server-react-spectrum-s2`

### Usage

- Ask: "What React Spectrum components are available for forms?"
- Ask: "Show me how to use the Button component"
- Ask: "Find icons related to settings"

## Combined Setup

For design engineers, use `combined.json` to get all MCP servers at once.

### Quick Setup Script

```bash
# Set your Figma token
export FIGMA_ACCESS_TOKEN="your-token-here"

# Test the servers manually
npx -y @anthropic/mcp-server-figma
npx -y @anthropic/mcp-server-react-spectrum-s2
```

## Troubleshooting

### Server Not Starting

1. Ensure Node.js is installed (v18+)
2. Check that `npx` is in your PATH
3. Try running the command manually in terminal

### Figma Token Issues

1. Verify token is set: `echo $FIGMA_ACCESS_TOKEN`
2. Ensure token has correct permissions
3. Regenerate token if expired

### Permission Errors

Some tools may require explicit approval. In Cursor, you can configure auto-approval for trusted tools in the MCP settings.

## Adding More Servers

To add additional MCP servers, follow the same pattern:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@scope/mcp-server-name"],
      "env": {
        "API_KEY": "${ENV_VAR_NAME}"
      }
    }
  }
}
```
