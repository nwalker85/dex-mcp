# Dex MCP - Personal CRM as an MCP Server

A Model Context Protocol (MCP) server for Dex personal CRM, enabling AI assistants and applications to access your contact information, interaction history, and relationship management tools.

## Overview

This MCP server connects your Dex personal CRM to any MCP-compatible application, enabling:

- **Smart contact discovery** - Search and filter your contact database
- **Interaction logging** - Document conversations with automatic tagging
- **Reminder management** - Schedule follow-ups with context
- **Contact enrichment** - Update and maintain contact information
- **Relationship history** - View full interaction timeline with notes and reminders

All 9 Dex tools are available through the standard MCP protocol.

## Quick Start

### 1. Prerequisites

- Dex API Key (from your Dex account)
- Node.js 18+
- MCP-compatible application (e.g., Claude Code, custom tools, etc.)

### 2. Installation

```bash
# Clone repository
git clone https://github.com/nwalker85/dex-mcp.git
cd dex-mcp

# Install dependencies
npm install

# Build
npm run build
```

### 3. Configuration

Set environment variables:

```bash
export DEX_API_KEY="your-dex-api-key"
export DEX_API_BASE_URL="https://api.getdex.com/api/rest"
```

### 4. Run

```bash
# Direct execution (stdio mode)
node dist/index.js

# Or via your MCP client configuration
```

## Available Tools

All 9 Dex MCP tools:

| Tool | Purpose |
|------|---------|
| `search_contacts_full_text` | Full-text search across contacts |
| `find_contact` | Find specific person by name/email |
| `get_contact_details` | Get complete contact information |
| `get_contact_history` | View interaction timeline |
| `get_contact_notes` | Access contact notes |
| `get_contact_reminders` | View reminders for contact |
| `enrich_contact` | Update contact data |
| `add_contact_note` | Document interactions |
| `create_contact_reminder` | Schedule follow-ups |

See [MCP Tools Reference](./docs/tools.md) for detailed documentation.

## Usage Examples

### Search Contacts

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_contacts_full_text",
    "arguments": {
      "query": "Sarah"
    }
  }
}
```

### Get Contact Details

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_contact_details",
    "arguments": {
      "contact_id": "123"
    }
  }
}
```

### Add a Note

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "add_contact_note",
    "arguments": {
      "contact_id": "123",
      "content": "Discussed project collaboration",
      "date": "2026-02-11"
    }
  }
}
```

## Integration Guide

See [Integration Guide](./docs/integration.md) for:
- Detailed setup instructions
- Environment configuration
- Troubleshooting
- Multiple client examples

## MCP Protocol

This server implements the Model Context Protocol (MCP) over stdio. It communicates via JSON-RPC 2.0 messages.

### Tools

- **search_contacts_full_text** - Full-text search with fuzzy matching
- **find_contact** - Targeted contact lookup
- **get_contact_details** - Complete contact information
- **get_contact_history** - Chronological interaction timeline
- **get_contact_notes** - Contact notes with dates
- **get_contact_reminders** - Active and completed reminders
- **enrich_contact** - Update contact information
- **add_contact_note** - Create new contact note
- **create_contact_reminder** - Schedule reminder

See [Tools Reference](./docs/tools.md) for full schema documentation.

## Architecture

```
MCP Client Application
    ↓ (stdio)
Dex MCP Server (Node.js)
    ↓ (HTTPS)
Dex API (api.getdex.com)
```

The server:
- Runs as a subprocess communicating via JSON-RPC over stdout/stdin
- Caches results for 5 minutes to improve performance
- Validates all inputs before API calls
- Returns structured error responses

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DEX_API_KEY` | Yes | - | Dex API key for authentication |
| `DEX_API_BASE_URL` | No | `https://api.getdex.com/api/rest` | Dex API endpoint |
| `NODE_ENV` | No | `development` | Runtime environment |

### API Key

Get your Dex API key from:
1. Dex app → Settings → API Keys
2. Or securely from your password manager

## Development

### Build

```bash
npm run build
```

### Test

```bash
npm test
```

### Linting

```bash
npm run lint
npm run format
```

## Integration Examples

### With Custom Application

```javascript
const { spawn } = require('child_process');

const server = spawn('node', ['dist/index.js'], {
  env: {
    DEX_API_KEY: 'your-key',
    DEX_API_BASE_URL: 'https://api.getdex.com/api/rest'
  }
});

server.stdout.on('data', (data) => {
  // Handle MCP responses
  console.log(JSON.parse(data));
});

server.stdin.write(JSON.stringify({
  jsonrpc: '2.0',
  id: 1,
  method: 'tools/list',
  params: {}
}));
```

### With MCP Client Framework

```json
{
  "mcpServers": {
    "dex": {
      "command": "node",
      "args": ["/path/to/dex-mcp/dist/index.js"],
      "env": {
        "DEX_API_KEY": "your-key"
      }
    }
  }
}
```

## Performance

- **Tool response time:** < 2 seconds (cached) / < 5 seconds (API call)
- **Cache duration:** 5 minutes
- **Memory usage:** ~50-100 MB typical
- **API rate limit:** Respects Dex API limits

## Security

- API keys never logged or stored except in memory
- All requests to Dex API use HTTPS
- Input validation on all tool parameters
- No contact data cached to disk

## Troubleshooting

### "API Key not set"

```bash
# Verify environment variable
echo $DEX_API_KEY

# Set it
export DEX_API_KEY="your-key"
```

### "Failed to connect to API"

```bash
# Test API connectivity
curl -H "Authorization: Bearer $DEX_API_KEY" \
  https://api.getdex.com/api/rest/contacts
```

### "Invalid tool name"

Verify tool name matches exactly (see [Tools Reference](./docs/tools.md)):
- `search_contacts_full_text`
- `find_contact`
- etc.

See [Integration Guide](./docs/integration.md#troubleshooting) for more help.

## Related Projects

- **Dex** - Personal CRM (https://getdex.com)
- **MCP** - Model Context Protocol (https://modelcontextprotocol.io)
- **DexMCPServer** - Original MCP server (https://github.com/davidswolf/DexMCPServer)

## License

MIT

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## Support

For issues:
1. Check [Troubleshooting](#troubleshooting) section
2. Review [Integration Guide](./docs/integration.md)
3. Open a GitHub issue with:
   - Error message
   - Steps to reproduce
   - Environment details (Node version, etc.)

---

**Last Updated:** February 2026
**Status:** Production Ready
