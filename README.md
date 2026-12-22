# AI for Database — Gemini CLI Extension

Ask your Postgres, MySQL, SQL Server, MongoDB, and Snowflake databases questions in plain English, run read-only SQL, inspect schemas, and set up scheduled data alerts — directly from Gemini CLI.

## Install

```bash
gemini extensions install https://github.com/barotdhrumil21/aifordatabase-gemini-extension
```

## What's Included

- **Remote MCP Server**: Connects via Streamable HTTP to `https://mcp.aifordatabase.com/mcp` (OAuth 2.1 + PKCE).
- **Database & Analytics Tools**: Connection and schema discovery (`list_connections`, `get_schema`), safe read-only querying (`run_query`, `ask_database`), dashboards and usage (`list_dashboards`, `get_usage`), and scheduled data alerts (`list_workflows`, `create_workflow`, `run_workflow`).
- **Context Playbook (`GEMINI.md`)**: Guides Gemini CLI to verify schemas first, execute read-only SQL safely, and confirm before creating or running alert workflows.

## Example Prompts

- *"Which customers signed up last week but never paid?"*
- *"Show revenue by month for this year from the orders table."*
- *"Inspect the schema for my production Postgres database."*
- *"Alert me by email when daily signups drop below 20."*

## Links

- Website: [aifordatabase.com](https://www.aifordatabase.com)
- AI Connector Guide: [aifordatabase.com/ai-connector](https://www.aifordatabase.com/ai-connector)
- MCP Server Repo: [barotdhrumil21/aifordatabase-mcp](https://github.com/barotdhrumil21/aifordatabase-mcp)
- MCP Registry: `com.aifordatabase/aifordatabase`
