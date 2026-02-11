# Integration Guide - Dex MCP Server

Complete setup guide for running and integrating the Dex MCP server with your application.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Running the Server](#running-the-server)
5. [Verification](#verification)
6. [Troubleshooting](#troubleshooting)
7. [Integration Examples](#integration-examples)

## Prerequisites

### Required
- **Node.js** (v18+) - JavaScript runtime
- **npm** or **yarn** - Package manager
- **Dex Account** - Active Dex personal CRM account
- **Dex API Key** - Available from Dex app settings

### Optional
- **MCP Client** - Any application that supports MCP protocol
- **curl** - For testing API connectivity
- **jq** - For JSON processing in examples

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/nwalker85/dex-mcp.git
cd dex-mcp
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Build the Server

```bash
npm run build
```

Verify the build succeeded:
```bash
ls -la dist/index.js
```

### Step 4: Get Your Dex API Key

From the Dex app:
1. Go to Settings → API Keys
2. Copy your API key
3. Store it securely (password manager, environment variable, etc.)

Alternatively, if using 1Password:
```bash
op item get "Dex API Key" --vault your-vault --fields credential --reveal
```

## Configuration

### Environment Variables

The Dex MCP server requires these environment variables:

```bash
export DEX_API_KEY="your-api-key-here"
export DEX_API_BASE_URL="https://api.getdex.com/api/rest"  # Optional, default shown
```

### Option A: Direct Execution

```bash
DEX_API_KEY="your-key" node dist/index.js
```

### Option B: From Configuration File

Create `.env` file:
```
DEX_API_KEY=your-api-key-here
DEX_API_BASE_URL=https://api.getdex.com/api/rest
```

Then run:
```bash
npm start
```

### Option C: From Application Configuration

For applications that support MCP configuration (JSON):

```json
{
  "mcpServers": {
    "dex": {
      "command": "node",
      "args": ["/path/to/dex-mcp/dist/index.js"],
      "env": {
        "DEX_API_KEY": "your-api-key",
        "DEX_API_BASE_URL": "https://api.getdex.com/api/rest"
      }
    }
  }
}
```

## Running the Server

### Direct Execution (Stdio Mode)

```bash
DEX_API_KEY="your-key" node dist/index.js
```

The server will:
1. Validate the API key
2. Wait for JSON-RPC messages on stdin
3. Send responses to stdout
4. Log errors to stderr

### With npm Script

```bash
npm start
```

### With Process Manager (PM2)

```bash
# Install PM2
npm install -g pm2

# Create ecosystem config
cat > ecosystem.config.js << 'EOF'
module.exports = {
  apps: [{
    name: 'dex-mcp',
    script: 'dist/index.js',
    env: {
      DEX_API_KEY: 'your-key',
      DEX_API_BASE_URL: 'https://api.getdex.com/api/rest'
    }
  }]
};
EOF

# Start
pm2 start ecosystem.config.js

# View logs
pm2 logs dex-mcp
```

## Verification

### Test 1: Server Starts

```bash
# Start the server in the background
DEX_API_KEY="your-key" node dist/index.js &
SERVER_PID=$!

# Give it a moment to start
sleep 2

# Test basic MCP call
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | \
  DEX_API_KEY="your-key" node dist/index.js

# Kill the background process
kill $SERVER_PID
```

Expected output: JSON response with list of available tools.

### Test 2: API Connectivity

```bash
# Test your API key works
curl -H "Authorization: Bearer $DEX_API_KEY" \
  https://api.getdex.com/api/rest/contacts

# Should return JSON with contact list
```

### Test 3: Tool Execution

Start the server in one terminal:
```bash
DEX_API_KEY="your-key" node dist/index.js
```

In another terminal, send an MCP request:
```bash
# Search for a contact
echo '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_contacts_full_text",
    "arguments": {"query": "Sarah"}
  }
}' | nc localhost 5173  # Or pipe to stdin if direct process
```

## Troubleshooting

### Issue: "DEX_API_KEY environment variable is required"

**Solution:**
```bash
# Verify environment variable is set
echo $DEX_API_KEY

# If not set, export it
export DEX_API_KEY="your-actual-key"

# Or pass directly
DEX_API_KEY="your-key" node dist/index.js
```

### Issue: "Failed to connect to Dex API"

```bash
# Test API connectivity
curl -v https://api.getdex.com/api/rest/contacts \
  -H "Authorization: Bearer YOUR_KEY"

# Check for:
# - 401 Unauthorized: Invalid API key
# - 403 Forbidden: API key lacks permissions
# - Network error: Check firewall/proxy
```

### Issue: "Invalid JSON-RPC message"

Ensure your request follows the JSON-RPC 2.0 standard:

```json
{
  "jsonrpc": "2.0",      // Required: Must be exactly "2.0"
  "id": 1,               // Required: Unique identifier
  "method": "tools/call", // Required: Method name
  "params": {            // Required: Parameters object
    "name": "...",
    "arguments": {...}
  }
}
```

### Issue: "Tool not found"

Verify the exact tool name:
```bash
# List available tools
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | \
  DEX_API_KEY="your-key" node dist/index.js

# Tool names are case-sensitive:
# ✓ search_contacts_full_text
# ✗ SearchContactsFullText
# ✗ search_contacts
```

### Issue: Build Error

```bash
# Clean and rebuild
rm -rf dist node_modules
npm install
npm run build

# Check Node version
node --version  # Should be 18+

# Check TypeScript
npm list typescript
```

## Integration Examples

### Node.js Application

```javascript
const { spawn } = require('child_process');

class DexMCPClient {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.server = null;
    this.requestId = 0;
    this.pendingRequests = new Map();
  }

  start() {
    this.server = spawn('node', ['dist/index.js'], {
      env: {
        ...process.env,
        DEX_API_KEY: this.apiKey
      }
    });

    this.server.stdout.on('data', (data) => {
      const response = JSON.parse(data.toString());
      const handler = this.pendingRequests.get(response.id);
      if (handler) {
        handler(response);
        this.pendingRequests.delete(response.id);
      }
    });

    this.server.stderr.on('data', (data) => {
      console.error('MCP Error:', data.toString());
    });
  }

  async call(toolName, args) {
    return new Promise((resolve, reject) => {
      const id = ++this.requestId;
      this.pendingRequests.set(id, (response) => {
        if (response.error) {
          reject(new Error(response.error.message));
        } else {
          resolve(response.result);
        }
      });

      this.server.stdin.write(JSON.stringify({
        jsonrpc: '2.0',
        id,
        method: 'tools/call',
        params: { name: toolName, arguments: args }
      }));
    });
  }

  stop() {
    if (this.server) {
      this.server.kill();
    }
  }
}

// Usage
const client = new DexMCPClient(process.env.DEX_API_KEY);
client.start();

client.call('search_contacts_full_text', { query: 'Sarah' })
  .then(results => console.log(results))
  .catch(err => console.error(err))
  .finally(() => client.stop());
```

### Python Application

```python
import subprocess
import json
import threading

class DexMCPClient:
    def __init__(self, api_key):
        self.api_key = api_key
        self.process = None
        self.request_id = 0

    def start(self):
        env = os.environ.copy()
        env['DEX_API_KEY'] = self.api_key

        self.process = subprocess.Popen(
            ['node', 'dist/index.js'],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True,
            env=env
        )

    def call(self, tool_name, args):
        self.request_id += 1
        request = {
            'jsonrpc': '2.0',
            'id': self.request_id,
            'method': 'tools/call',
            'params': {'name': tool_name, 'arguments': args}
        }

        self.process.stdin.write(json.dumps(request) + '\n')
        self.process.stdin.flush()

        response = self.process.stdout.readline()
        return json.loads(response)

    def stop(self):
        if self.process:
            self.process.terminate()
            self.process.wait()

# Usage
client = DexMCPClient(os.environ['DEX_API_KEY'])
client.start()

result = client.call('search_contacts_full_text', {'query': 'Sarah'})
print(result)

client.stop()
```

## Next Steps

- Review [README](../README.md) for feature overview
- Check [Tools Reference](./tools.md) for detailed tool documentation
- See [Examples](./examples.md) for more integration patterns

---

**Last Updated:** February 2026
