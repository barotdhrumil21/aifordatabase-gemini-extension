# AI for Database MCP Playbook

AI for Database connects to `https://mcp.aifordatabase.com/mcp` to let you query your connected databases (Postgres, MySQL, SQL Server, MongoDB, Snowflake, and more) in plain English, inspect schemas, run read-only SQL, list dashboards, and create scheduled data-alert workflows.

All SQL queries run inside a **read-only transaction** — write statements are rejected by the database.

## Recommended Workflow

1. **Discover connected databases**: Call `list_connections` to see which databases are available in the workspace, and `get_usage` if you need to check AI credit balance.
2. **Inspect schemas before writing SQL**: Call `get_schema` for a connection to verify exact table and column names before running queries.
3. **Query data safely**:
   - Call `run_query` to execute your own SQL inside a read-only transaction (does not consume AI credits).
   - Call `ask_database` to ask a question in plain English and receive the answer, generated SQL, and rows (uses workspace AI credits).
4. **Explore dashboards & alerts**: Call `list_dashboards` and `list_workflows` to inspect existing KPI dashboards and scheduled data checks.
5. **Create or trigger alerts**: Ask the user to confirm before calling `create_workflow` (scheduled email or webhook data alert) or `run_workflow`.

## Links

- Website: https://www.aifordatabase.com
- AI Connector & MCP Docs: https://www.aifordatabase.com/ai-connector
- MCP Registry: `com.aifordatabase/aifordatabase`
