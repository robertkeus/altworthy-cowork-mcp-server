# PostgreSQL MCP Server

Query and inspect PostgreSQL databases with read-only access by default.

## Setup

Update the connection string in the config to point to your database.

## Config

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
}
```
