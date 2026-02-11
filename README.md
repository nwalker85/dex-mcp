# Dex MCP - Personal CRM Integration for Claude Code

Connect your Dex personal CRM to Claude Code with a conversational interface for relationship management and social outreach guidance.

## Overview

This integration brings your Dex personal CRM into Claude Code, enabling:

- **Smart check-in suggestions** - Who to reach out to based on last contact date
- **Interaction logging** - Document conversations with automatic tagging
- **Reminder management** - Schedule follow-ups with context
- **Relationship coaching** - Proactive guidance on keeping connections strong
- **Contact search** - Find people, view history, and manage notes

All 9 Dex MCP tools are available through a conversational skill interface.

## Quick Start

### 1. Add to Claude Code

The skill auto-loads from your Claude Code configuration. Just mention:
- "Who should I check in with?"
- "I just talked to Sarah, add a note"
- "Remind me to contact Mike next week"

### 2. Setup

Requires:
- Claude Code (CLI)
- Dex API Key (from 1Password)
- Dex MCP Server running locally

See [Setup Guide](#setup-guide) below.

## Features

### Proactive Relationship Coaching
When you ask "Who should I check in with?", the skill:
1. Searches all your Dex contacts
2. Analyzes last contact dates and relationship strength
3. Ranks by who you haven't talked to longest
4. Suggests natural next steps (coffee, email, call, etc.)

**Example:**
```
You: Who should I reach out to?

Claude: Here are 3 people you haven't contacted recently:

1. Sarah Chen (close-friend)
   Last contact: 45 days ago
   Context: Discussed her career transition to product management
   → Would you like to set a reminder to check in?

2. Mike Johnson (professional colleague)
   Last contact: 62 days ago
   Context: Discussed potential collaboration on security audit
   → Feeling ready to reconnect?
```

### Document Interactions
When you share what you've been up to:

```
You: I just had coffee with Sarah Chen

Claude: Great! Let me add that to Sarah's contact history.
→ What did you discuss? (I'll document it)

You: Career advice for her new PM role

Claude: Perfect. I've added that to Sarah's notes.
→ When should I remind you to follow up with her?
```

### Search & Insights
- Find contacts by name, email, or company
- View full interaction history
- See pending reminders
- Get relationship health metrics
- Identify who's going "cold" (60+ days no contact)

## Available Tools

All 9 Dex MCP tools integrated:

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

See [Claude Code Skills](./claude-code-skills.md) for detailed workflow documentation.

## Setup Guide

### Prerequisites
- **Claude Code** installed and running
- **Dex API Key** from your 1Password vault
- **Node.js** (for running the MCP server)

### 1. Get Your Dex API Key

```bash
op item get "Dex API Key" --vault ravenmask --fields credential --reveal
```

Store this securely - you'll need it in the next step.

### 2. Configure Claude Code

Update or create `~/.claude/mcp-servers.json`:

```json
{
  "mcpServers": {
    "dex": {
      "command": "node",
      "args": [
        "/path/to/DexMCPServer/dist/index.js"
      ],
      "env": {
        "DEX_API_KEY": "your-api-key-here",
        "DEX_API_BASE_URL": "https://api.getdex.com/api/rest"
      }
    }
  }
}
```

### 3. Build the MCP Server

```bash
cd DexMCPServer
npm install
npm run build
```

### 4. Verify Installation

In Claude Code:
```
User: Search my Dex contacts for "Sarah"

Claude: [Dex skill activates and returns Sarah's contact info]
```

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DEX_API_KEY` | Yes | - | Your Dex API key |
| `DEX_API_BASE_URL` | No | `https://api.getdex.com/api/rest` | Dex API endpoint |

### 1Password Integration

For automatic secret resolution (recommended):

```bash
# In mcp-servers.template.json
"env": {
  "DEX_API_KEY": "op://vault-name/Dex API Key/credential"
}

# Then run
~/.claude/scripts/resolve-mcp-secrets.sh
```

## Usage Examples

### Find and View Contacts
```
User: Tell me about Mike Johnson

Claude: Found Mike Johnson (professional colleague)
  Email: mike@acmecorp.com
  Company: Acme Corporation
  Last contact: 62 days ago

  Recent interactions:
  - Jan 15: Discussed security audit collaboration
  - Dec 20: Coffee meeting about potential project
```

### Schedule Reminders
```
User: Set a reminder to call Emma next Friday

Claude: [Creates reminder for Emma next Friday at 2pm]
  → Added reminder: "Call Emma"
  → Scheduled: Friday, Feb 21 at 2:00 PM
```

### Batch Outreach Planning
```
User: Help me catch up with people. I haven't contacted anyone in weeks.

Claude: [Analyzes contacts and provides prioritized list]
  Here's who to reach out to:

  Coffee meetings (3 people):
  - Sarah Chen, Emma Davis, John Smith

  Professional calls (2 people):
  - Mike Johnson, Lisa Wu

  Quick emails (4 people):
  - David Lee, Rachel Green, Alex Park, Jordan Bell

  → Ready to start with coffee meetings?
```

## Architecture

```
Claude Code (CLI)
    ↓
Dex Claude Skill (~/.claude/skills/dex/SKILL.md)
    ↓
Dex MCP Server (subprocess via stdio)
    ↓
DexMCPServer (Node.js)
    ↓
Dex API (https://api.getdex.com)
```

The skill activates automatically when you mention:
- Contacts, people, relationships
- Checking in, keeping in touch, social outreach
- Contact history, reminders, follow-ups
- "Who should I reach out to?"

## Future Enhancements

- **claude.ai Web Support** - Use Dex in the web interface (via Bifrost)
- **Email Integration** - Auto-log emails to Dex
- **Calendar Integration** - Suggest contacts based on events
- **Relationship Scoring** - Visualize connection strength
- **Automated Digests** - Daily "who to contact" summary

## Troubleshooting

### MCP Server Not Found
```bash
# Verify the server path exists
ls -la /path/to/DexMCPServer/dist/index.js

# Check your mcp-servers.json path
cat ~/.claude/mcp-servers.json | jq '.mcpServers.dex'
```

### API Key Errors
```bash
# Verify your API key works
curl -H "Authorization: Bearer YOUR_KEY" \
  https://api.getdex.com/api/rest/contacts
```

### Skill Not Activating
- Make sure `mcp-servers.json` is properly formatted (valid JSON)
- Restart Claude Code
- Check that Dex MCP server is built: `npm run build`

## Documentation

- **[Claude Code Skills Guide](./claude-code-skills.md)** - Detailed skill workflows and features
- **[Integration Guide](./docs/integration.md)** - Setup and configuration details
- **[API Reference](./docs/api.md)** - Dex API endpoints and parameters

## Support

For issues:
1. Check [Troubleshooting](#troubleshooting) section
2. Verify configuration in `~/.claude/mcp-servers.json`
3. Test API connectivity: `curl https://api.getdex.com/api/rest/contacts`
4. Check Claude Code logs for MCP server errors

## License

MIT - Feel free to adapt this integration for your own use!

## Credits

- **Dex API** by [davidswolf/DexMCPServer](https://github.com/davidswolf/DexMCPServer)
- **Claude Code** by Anthropic
- **Integration & Skill** by @nwalker85

---

**Last Updated:** February 2026
**Status:** Production Ready (Claude Code) | Pending (claude.ai)
