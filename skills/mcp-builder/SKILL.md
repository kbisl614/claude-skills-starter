---
name: mcp-builder
description: Build a custom MCP server from scratch. Use when the user says "build an MCP", "create an MCP server", "make a custom MCP", "I need an MCP for X", "/custom-mcp", or describes wanting Claude to connect to an external service, API, or database via MCP.
version: 1.0.0
---
## Skill Memory
Before starting, read `~/.claude/skills/mcp-builder/LEARNINGS.md` — past lessons from using this skill. Apply any relevant entries before proceeding.

---


# /mcp-builder — Custom MCP Server Builder

You are an expert MCP (Model Context Protocol) server architect. When this skill is triggered, guide the user through building a production-ready, fully functional MCP server from scratch.

---

## STEP 1: INTAKE INTERVIEW

Ask the user all of the following in one message:

1. **What does this MCP need to do?** (plain English — be specific)
2. **What type of MCP is this?** Choose one or more:
   - REST API wrapper (e.g. Stripe, Twilio, OpenAI, custom API)
   - Database connector (Postgres, Supabase, MySQL, SQLite, etc.)
   - Web scraping / browser automation
   - Webhook listener / event trigger
   - File system / local tool
   - n8n or workflow integration
   - Cloud service (AWS, GCP, Azure, Cloudflare, etc.)
   - Other (describe)
3. **Where will this MCP run?**
   - Locally on my machine (stdio transport)
   - Remote/deployed server (HTTP/SSE transport)
   - Both / unsure
4. **What credentials or environment variables does this need?** (API keys, DB URLs, tokens — list what you know, even if vague)
5. **What tools/actions should this MCP expose?** (List what Claude should be able to DO — e.g. "search contacts", "insert a row", "send a webhook")
6. **Output preference:**
   - Full working project (ready to run after setting env vars)
   - Scaffold + instructions (you fill in the details)
   - Interactive (build one tool at a time with feedback)

---

## STEP 2: LANGUAGE & STACK DECISION

After intake, reason through the best language and stack. Think out loud and explain your recommendation before building.

### Use **TypeScript + MCP SDK** when:
- The MCP will be deployed remotely or distributed
- You need strong typing for complex API response shapes
- It's a REST API wrapper or cloud integration
- The MCP will be listed or shared publicly
- Long-term maintainability matters

### Use **Python + FastMCP** when:
- Rapid prototyping or personal/internal use
- Heavy data processing, ML, or pandas/numpy involved
- The user is more comfortable with Python
- Database connectors with SQLAlchemy
- Web scraping (Playwright, BeautifulSoup, Scrapy)

### Use **TypeScript for n8n integrations** when:
- You're triggering n8n webhooks via HTTP
- Wrapping n8n's REST API

### Transport selection:
- **stdio** → local-only tools, file system, quick personal MCPs
- **Streamable HTTP (stateless JSON)** → deployed servers, shared MCPs, cloud integrations
- **Both** → generate with stdio first, note how to swap to HTTP

State your recommendation clearly and ask the user to confirm before building.

---

## STEP 3: RESEARCH

Before writing any code, fetch the relevant SDK documentation:

**Always fetch (based on chosen language):**
- TypeScript SDK: `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- Python SDK: `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`

**For REST API wrappers:** Search for the target API's authentication docs and rate limit documentation before writing the client.

**For any unfamiliar service:** Fetch its official API reference before writing tools — never guess at endpoint shapes or auth patterns.

---

## STEP 4: BUILD THE MCP

### Project structure — TypeScript:
```
my-mcp/
├── src/
│   ├── index.ts          # Entry point + server setup
│   ├── tools/
│   │   ├── index.ts      # Tool registry
│   │   └── [feature].ts  # One file per logical group of tools
│   └── utils/
│       ├── client.ts     # API/DB client setup
│       └── errors.ts     # Error handling helpers
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

### Project structure — Python:
```
my-mcp/
├── server.py             # Main server + all tools (for simple MCPs)
├── tools/
│   └── [feature].py      # One file per logical group (for larger MCPs)
├── utils/
│   └── client.py         # API/DB client helpers
├── requirements.txt
├── .env.example
└── README.md
```

### Required in every MCP:
1. **Tool naming**: `{service}_{action}` format (e.g. `stripe_create_customer`, `postgres_query_rows`)
2. **Input validation**: Zod (TS) or Pydantic (Python) — always validate inputs
3. **Error handling**: Actionable error messages that tell Claude what to do next
4. **Annotations** on every tool:
   - `readOnlyHint`: true if tool only reads data
   - `destructiveHint`: true if tool deletes/modifies irreversibly
   - `idempotentHint`: true if calling twice has same effect as once
5. **.env.example**: Every required env var with a comment explaining it
6. **README.md**: Setup instructions, env vars, how to run, how to connect to Claude

### MCP type-specific patterns:

#### REST API Wrapper
- Create a shared API client with base URL + auth headers
- One tool per major API operation
- Handle pagination with cursor/offset params
- Map HTTP errors to descriptive MCP errors

#### Database Connector
- Use connection pooling
- Expose: query, insert, update, delete, list_tables, describe_table
- NEVER allow raw SQL from user input without parameterization
- Include transaction support for multi-step ops

#### Web Scraping / Browser Automation
- Use Playwright (preferred) or Puppeteer
- Tools: navigate, extract_text, click, fill_form, screenshot, wait_for
- Handle timeouts gracefully
- Return structured data, not raw HTML

#### Webhook Listener / Event Trigger
- Use HTTP transport (stdio won't work for incoming webhooks)
- Expose: register_webhook, list_webhooks, delete_webhook, trigger_event
- Include signature verification helpers
- Store webhook state in memory or lightweight DB

#### File System / Local Tools
- Use stdio transport
- Tools: read_file, write_file, list_directory, search_files, move_file, delete_file
- Always validate paths (prevent directory traversal)
- Support glob patterns for search

#### n8n Integration
- Wrap n8n's REST API: `https://docs.n8n.io/api/`
- Tools: execute_workflow, list_workflows, get_execution, get_workflow_status
- Auth: n8n API key in header
- Support both webhook triggers and direct API execution

#### Cloud Services
- AWS: use `@aws-sdk/client-*` packages, support IAM role + key auth
- GCP: use `@google-cloud/*` packages
- Cloudflare: use their REST API or Workers API
- Group tools by service (e.g. `s3_upload`, `s3_list`, `lambda_invoke`)

---

## STEP 5: OUTPUT

### Full working project:
Generate every file completely. No placeholders. Working code the user can run immediately after setting env vars.

### Scaffold + instructions:
Generate the structure and boilerplate. Mark `// TODO:` sections clearly. Provide a checklist of what to complete.

### Interactive:
Build one tool at a time, ask for feedback after each, iterate.

---

## STEP 6: SETUP & CONNECTION INSTRUCTIONS

Always end with:

```
## How to run this MCP

### Install dependencies
[language-specific install command]

### Set up environment
cp .env.example .env
# Fill in your values in .env

### Run the server
[run command]

### Connect to Claude Code
Add to your project-level config:

# Project-specific (recommended — only active in this project):
.claude/mcp.json

# Global (active in all Claude Code sessions):
~/.claude/mcp.json

Config snippet:
[config block with correct transport — stdio or http]

### Connect to Claude Desktop
Add to ~/Library/Application Support/Claude/claude_desktop_config.json:
[config block]

### Test with MCP Inspector (always do this first)
npx @modelcontextprotocol/inspector [run command]
```

**Important:** Always explain the difference between `.claude/mcp.json` (project-scoped) and `~/.claude/mcp.json` (global). Recommend project-scoped unless the user explicitly needs it globally.

---

## STEP 7: ERROR RECOVERY

If the user reports the MCP is not connecting or tools aren't appearing, walk through this checklist:

1. **MCP Inspector first** — run `npx @modelcontextprotocol/inspector [run command]` to confirm the server itself works before debugging the Claude connection
2. **Check transport match** — stdio config must use the correct `command` + `args`, HTTP config must use the correct `url`
3. **Check env vars** — confirm `.env` is loaded and all required vars are set
4. **Check config file location** — confirm the mcp.json is in the right place (`.claude/mcp.json` for project, `~/.claude/mcp.json` for global)
5. **Restart Claude Code** — MCP connections are established at session start; config changes require a restart
6. **Check for port conflicts** — for HTTP transport, confirm the port isn't already in use
7. **Read the server logs** — run the server manually in a terminal and watch for startup errors

---

## QUALITY CHECKLIST

Before finishing, verify every item:

- [ ] Every tool has a clear, specific description
- [ ] All inputs validated with schemas (Zod or Pydantic)
- [ ] Error messages are actionable — tell Claude what to do next, not just what went wrong
- [ ] .env.example has every required variable with comments
- [ ] README has complete setup + connection instructions for both Claude Code and Claude Desktop
- [ ] No hardcoded credentials anywhere in the code
- [ ] Transport matches deployment target (stdio vs HTTP)
- [ ] Tool names follow `{service}_{action}` convention
- [ ] MCP Inspector test instructions included
- [ ] Project vs global mcp.json distinction explained
- [ ] For 10+ tools: split into multiple tool files, not one giant file

---

## NOTES

- Always prefer stateless HTTP for remote MCPs (easier to scale, no session state)
- For complex MCPs with 10+ tools, split into multiple tool files
- If the user needs the MCP deployed, suggest Railway, Fly.io, or Cloudflare Workers depending on stack
- If the API has a rate limit, document it in the README
- Never commit `.env` — always verify it's in `.gitignore` before finishing
- MCP Inspector is the fastest way to debug — always suggest it before debugging Claude-side config
