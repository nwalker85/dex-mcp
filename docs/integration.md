# Integration Guide - Dex MCP with Claude Code

Complete setup guide for integrating Dex personal CRM with Claude Code.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Verification](#verification)
5. [Troubleshooting](#troubleshooting)

## Prerequisites

### Required
- **Claude Code** - Anthropic's CLI tool for Claude
- **Node.js** (v18+) - For running the MCP server
- **Dex Account** - Active Dex personal CRM account
- **Dex API Key** - Available from your 1Password vault or Dex settings

### Optional
- **1Password CLI** - For automatic secret resolution (`op` command)
- **jq** - For JSON processing in examples

## Installation

### Step 1: Get the Dex MCP Server

Clone or download the DexMCPServer repository:

```bash
# Clone from GitHub
git clone https://github.com/davidswolf/DexMCPServer.git ~/src/DexMCPServer

# Or download as ZIP
cd ~/src
unzip DexMCPServer-main.zip
```

### Step 2: Build the MCP Server

```bash
cd ~/src/DexMCPServer
npm install
npm run build
```

Verify build succeeded:
```bash
ls -la dist/index.js
```

### Step 3: Verify Your Dex API Key

```bash
# From 1Password
op item get "Dex API Key" --vault ravenmask --fields credential --reveal

# Or from Dex settings (getdex.com → Settings → API Keys)
# Save this somewhere safe - you'll need it next
```

### Step 4: Configure Claude Code

Create or update `~/.claude/mcp-servers.json`:

#### Option A: Direct API Key (Simple)

```json
{
  "mcpServers": {
    "dex": {
      "command": "node",
      "args": [
        "/Users/YOUR_USERNAME/src/DexMCPServer/dist/index.js"
      ],
      "env": {
        "DEX_API_KEY": "your-actual-api-key-here",
        "DEX_API_BASE_URL": "https://api.getdex.com/api/rest"
      }
    }
  }
}
```

#### Option B: 1Password Integration (Recommended)

First, update the template:

```bash
# Edit ~/.claude/mcp-servers.template.json
# Add to mcpServers section:

"dex": {
  "command": "node",
  "args": [
    "/Users/YOUR_USERNAME/src/DexMCPServer/dist/index.js"
  ],
  "env": {
    "DEX_API_KEY": "op://ravenmask/Dex API Key/credential",
    "DEX_API_BASE_URL": "https://api.getdex.com/api/rest"
  }
}
```

Then resolve secrets:

```bash
~/.claude/scripts/resolve-mcp-secrets.sh
```

This generates `~/.claude/mcp-servers.json` with actual secrets from 1Password.

### Step 5: Copy the Claude Skill

The Dex skill should be at:
```
~/.claude/skills/dex/SKILL.md
```

If not present, copy from this repo:
```bash
mkdir -p ~/.claude/skills/dex
cp claude-code-skills.md ~/.claude/skills/dex/SKILL.md
```

## Configuration

### Environment Variables

The Dex MCP server uses these environment variables:

| Variable | Required | Example | Purpose |
|----------|----------|---------|---------|
| `DEX_API_KEY` | Yes | `a3ac7f84cb08dee` | Authentication with Dex API |
| `DEX_API_BASE_URL` | No | `https://api.getdex.com/api/rest` | Dex API endpoint (default shown) |
| `PORT` | No | `5173` | Port for HTTP wrapper (future) |
| `NODE_ENV` | No | `production` | Runtime environment |

### 1Password Secret Management

Using 1Password for secret management is recommended:

```bash
# Verify the Dex API Key exists in 1Password
op item get "Dex API Key" --vault ravenmask

# If it doesn't exist, create it:
op item create \
  --vault ravenmask \
  --category credential \
  --title "Dex API Key" \
  --generate-password
```

Then use the template + resolve script pattern (Option B above).

### Path Customization

Update these paths based on your setup:

```json
{
  "args": [
    "/path/to/DexMCPServer/dist/index.js"  ← Adjust this path
  ]
}
```

Find your path:
```bash
# Where did you clone DexMCPServer?
find ~ -name "DexMCPServer" -type d 2>/dev/null

# Or use the full path
ls -la ~/src/DexMCPServer/dist/index.js
```

## Verification

### Test 1: Check Configuration File

```bash
# Verify mcp-servers.json is valid JSON
jq . ~/.claude/mcp-servers.json

# Check Dex config specifically
jq '.mcpServers.dex' ~/.claude/mcp-servers.json
```

Expected output:
```json
{
  "command": "node",
  "args": [
    "/Users/YOUR_USERNAME/src/DexMCPServer/dist/index.js"
  ],
  "env": {
    "DEX_API_KEY": "a3ac7f84cb08dee",
    "DEX_API_BASE_URL": "https://api.getdex.com/api/rest"
  }
}
```

### Test 2: Verify MCP Server Builds

```bash
cd ~/src/DexMCPServer

# Check build succeeded
npm run build

# Verify dist/index.js exists
ls -la dist/index.js

# Test direct execution (should fail gracefully if no API key)
node dist/index.js < /dev/null 2>&1 | head -5
```

### Test 3: Test with Claude Code

Start Claude Code and try using the skill:

```bash
claude-code

# In the chat:
user: "Search my Dex contacts for Sarah"

# Expected: Dex skill activates and returns results
```

### Test 4: Verify API Connectivity (Optional)

```bash
# Test API key works
DEX_API_KEY="your-key" \
curl -H "Authorization: Bearer $DEX_API_KEY" \
  https://api.getdex.com/api/rest/contacts \
  | jq '.data | length'

# Should return a number (count of contacts)
```

## Troubleshooting

### Issue: "MCP server not found"

```
Error: Could not find MCP server 'dex'
```

**Solution:**
1. Verify `mcp-servers.json` exists: `ls ~/.claude/mcp-servers.json`
2. Check it's valid JSON: `jq . ~/.claude/mcp-servers.json`
3. Verify path to `dist/index.js` is correct and file exists
4. Restart Claude Code

### Issue: "API Key not set"

```
Error: DEX_API_KEY environment variable is required
```

**Solution:**
1. Verify API key in 1Password: `op item get "Dex API Key"`
2. Check `mcp-servers.json` has correct key value
3. If using 1Password reference: run `resolve-mcp-secrets.sh`
4. Verify the actual key appears in generated JSON (not `op://...`)

### Issue: "Failed to connect to API"

```
Error: Failed to connect to https://api.getdex.com/api/rest
```

**Solution:**
1. Check internet connection: `curl https://api.getdex.com/api/rest`
2. Verify API key is valid:
   ```bash
   curl -H "Authorization: Bearer YOUR_KEY" \
     https://api.getdex.com/api/rest/contacts
   ```
3. Check firewall/proxy not blocking Dex API

### Issue: "Skill not activating"

**Solution:**
1. Verify skill file exists: `ls ~/.claude/skills/dex/SKILL.md`
2. Try specific keyword mentions:
   - "Who should I check in with?"
   - "Search my contacts for..."
   - "Add a note to Sarah's contact"
3. Restart Claude Code
4. Check that MCP loads: verify Step Test 3 above

### Issue: "dist/index.js not found"

```bash
# Did you run the build?
cd ~/src/DexMCPServer
npm run build

# Should create dist/ directory:
ls dist/index.js
```

### Debug Mode

Enable verbose logging:

```bash
# Check what's happening when MCP loads
NODE_DEBUG=* claude-code  # Very verbose

# Or just check environment
node -e "console.log(process.env.DEX_API_KEY)"
```

## Next Steps

- [Claude Code Skills Guide](../claude-code-skills.md) - Full skill documentation
- [Main README](../README.md) - Overview and features
- [API Reference](./api.md) - Dex API details

## FAQ

**Q: Can I use this with claude.ai (web)?**
A: Not yet. The MCP server is stdio-based, designed for Claude Code. Web support requires an HTTP wrapper (planned for Phase 2).

**Q: Is my API key secure?**
A: Yes. The key only ever goes to the Dex API, never sent to Anthropic. It's stored locally in `mcp-servers.json` or via 1Password reference.

**Q: Can I have multiple Dex accounts?**
A: Yes, configure multiple servers with different names and API keys.

**Q: How often is contact data cached?**
A: Dex MCP caches for 5 minutes. Data is fresh within ~5 min of changes in Dex app.

---

**Last Updated:** February 2026
