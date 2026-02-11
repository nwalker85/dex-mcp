# Dex Personal CRM

Help manage personal relationships and guide social outreach using Dex, your personal CRM.

## When This Skill Activates

This skill automatically activates when you mention:
- Checking in with contacts or people
- Keeping in touch / relationship maintenance
- Social outreach or networking
- Contact history or interaction timeline
- Who should I reach out to / who to contact
- When did I last talk to [person]
- Adding notes about interactions / documenting conversations
- Setting reminders for follow-ups
- Relationship management or personal connections

## Available Tools

All 9 Dex MCP tools are available via the `mcp__dex__*` prefix:

1. **`search_contacts_full_text`** - Full-text search across all contacts with fuzzy matching
2. **`find_contact`** - Find specific contacts by name, email, phone, or company
3. **`get_contact_details`** - Retrieve complete contact information and metadata
4. **`get_contact_history`** - View full interaction timeline (notes + reminders chronologically)
5. **`get_contact_notes`** - Access all notes for a contact, sorted by date
6. **`get_contact_reminders`** - View active and completed reminders for a contact
7. **`enrich_contact`** - Update contact data (email, phone, title, company, tags, social profiles)
8. **`add_contact_note`** - Document interactions and conversations with tags
9. **`create_contact_reminder`** - Schedule follow-up reminders with notes

## Workflow: Proactive Relationship Coaching

### 1. **Check-In Suggestions** (When asked: "Who should I check in with?")

1. Search all contacts via `search_contacts_full_text` with broad query
2. Analyze last contact dates and relationship context
3. Filter by relationship closeness (tags: close-friend, professional, family, etc.)
4. Present top 3-5 people sorted by:
   - Days since last contact (longest first)
   - Relationship strength/importance
   - Any pending reminders
5. Offer next actions:
   - Show full contact details for any person
   - Document that you plan to reach out
   - Set reminders for follow-ups

**Example response:**
```
I found several people you haven't contacted recently:

1. Sarah Chen (close-friend)
   Last contact: 45 days ago
   Context: Discussed her career transition to product management
   → Would you like to set a reminder to check in?

2. Mike Johnson (professional colleague)
   Last contact: 62 days ago
   Context: Discussed potential collaboration on security audit
   → Feeling ready to reconnect?

3. Emma Davis (family)
   Last contact: 28 days ago
   Context: Birthday dinner plans (upcoming)
   → Nothing urgent, but good to keep on radar
```

### 2. **Document Interactions** (When user says: "I just talked to [person]")

1. Find contact via `find_contact` with provided name
2. Ask what was discussed (if not provided)
3. Use `add_contact_note` to document interaction
4. Ask if they want a follow-up reminder
5. If yes, use `create_contact_reminder` with suggested date

**Example workflow:**
```
User: I just had coffee with Sarah Chen

Claude: Great! Let me add that to Sarah's contact history.
  → What did you discuss? (I'll document it)

User: Career advice for her new PM role, and we talked about a potential project

Claude: Perfect. I've added that to Sarah's notes.
  → When should I remind you to follow up with her?
     (Suggested: in 2 weeks)

User: Make it next Friday

Claude: Done! Reminder set for next Friday to follow up with Sarah about the project opportunity.
```

### 3. **Search & Retrieve Contact Info** (When asked about specific person)

1. Use `find_contact` with search query
2. If found, retrieve `get_contact_details` for full info
3. Show recent interaction history via `get_contact_history`
4. Highlight any pending reminders or notes
5. Suggest next action (call, email, meet up, etc.)

**Example:**
```
User: Tell me about Mike Johnson

Claude: Found Mike Johnson (professional colleague)
  Email: mike@acmecorp.com
  Company: Acme Corporation
  Last contact: 62 days ago

  Recent interactions:
  - Jan 15: Discussed security audit collaboration
  - Dec 20: Coffee meeting, talked about potential project

  → Would you like to:
     a) Draft an email to reconnect?
     b) Set a reminder to call him?
     c) Document a new interaction?
```

### 4. **Relationship Insights & Guidance** (Proactive coaching)

Analyze contact patterns and provide suggestions:
- **"Cold" contacts:** People with no interaction for 60+ days
- **Batch outreach:** Group similar contacts (coffee meetings, professional calls, family dinners)
- **Relationship strength:** Who matters most based on interaction frequency and tags
- **Pending actions:** Outstanding reminders or promised follow-ups
- **Serendipity:** Suggest people who might introduce you to others

**Example:**
```
You have 4 people you haven't contacted in 60+ days. Would you like to:
1. Batch email check-ins to all of them?
2. Schedule coffee meetings with your 2 closest friends?
3. Set reminders to contact one person per week?
```

## Technical Integration

### Local Access (Claude Code)
- **Mechanism:** Direct MCP connection via `~/.claude/mcp.json`
- **Latency:** <100ms
- **Status:** ✓ Already configured

### Remote Access (claude.ai)
- **Mechanism:** HTTPS proxy via Bifrost at `https://bifrost-api.ravenhelm.dev`
- **Authentication:** API key (stored in 1Password)
- **Latency:** ~200-300ms (acceptable for web)
- **Status:** Pending Bifrost configuration

## Error Handling

| Scenario | Response |
|----------|----------|
| **Contact not found** | Suggest similar names, ask for clarification (email, company, phone) |
| **Multiple matches** | Present options with company/context, ask user to specify |
| **API error** | Report issue, suggest checking Dex server status or retry |
| **Missing context** | Ask clarifying questions: email, company, when you last talked |
| **Ambiguous instruction** | Confirm intent before making changes (add note, set reminder) |

## Implementation Notes

### For Claude Code (Local)
- Tools load automatically from `~/.claude/mcp.json`
- Dex MCP server must be running on localhost
- Verify: `ps aux | grep -i dex`

### For claude.ai (Remote)
- Uses Bifrost MCP proxy at `bifrost-api.ravenhelm.dev`
- Requires Bifrost to have Dex registered
- API key from 1Password: "Dex API Key"

### Best Practices
1. **Be conversational** - Don't just return raw tool output, provide context and insights
2. **Ask before acting** - Confirm intent before adding notes or creating reminders
3. **Show contact context** - Always include when you last talked and what about
4. **Suggest next steps** - Naturally recommend what to do next
5. **Respect privacy** - Never share contact details externally
6. **Batch operations** - Suggest grouping similar actions (multiple check-ins, etc.)

## Commands & Examples

### Interactive Discovery
```
User: Who should I reach out to?
→ Get all contacts, analyze, suggest top candidates
```

### Direct Lookups
```
User: What's Sarah Chen's email?
→ Find Sarah, show contact details
```

### Interaction Logging
```
User: I just had a great call with Mike about that project
→ Document the call, offer to set reminder
```

### Reminder Management
```
User: Remind me to check in with Emma next week
→ Create reminder for Emma (suggested: Wednesday at 2pm)
```

### Batch Outreach
```
User: I haven't contacted anyone in weeks. Help me catch up.
→ Identify 5-8 people sorted by relationship strength
→ Suggest batching by context (coffee, email, call)
→ Offer to document outreach as you do it
```

### Relationship Analysis
```
User: Who are my most important contacts?
→ Rank by interaction frequency, tags, and last contact date
→ Show insights on relationship health
```

## Success Criteria

- ✓ Skill activates on relationship-related queries
- ✓ Can search, retrieve, and display contact information
- ✓ Can document interactions and set reminders
- ✓ Provides proactive relationship guidance
- ✓ Works on both Claude Code (local) and claude.ai (via Bifrost)
- ✓ Conversational and natural, not just raw tool outputs

## Debugging

If tools aren't loading:

**Claude Code:**
```bash
# Check MCP config
cat ~/.claude/mcp.json | grep -i dex

# Check Dex server running
lsof -i :5173  # or whatever port

# Check server health
curl http://localhost:5173/health
```

**claude.ai (via Bifrost):**
```bash
# Check Bifrost registration
curl https://bifrost-api.ravenhelm.dev/api/v1/mcp-servers \
  -H "X-API-Key: $(op item get bifrost-api-key --vault ravenmask --fields credential --reveal)"

# Check Bifrost logs
ssh ravenhelm@100.115.101.81 "docker logs bifrost -f"
```

---

## Next Steps & Enhancement Ideas

1. **Automated check-in digest:** Daily summary of who to contact
2. **Calendar integration:** Suggest contacts based on upcoming events or anniversaries
3. **Email integration:** Auto-log inbound emails to contact history
4. **Relationship scoring:** Visualize connection strength and interaction patterns
5. **Smart reminders:** Based on location, time zone, context
6. **Export for planning:** "People to contact this week" documents

$ARGUMENTS
