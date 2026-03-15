# Brave Search MCP Server

Web and local search using the Brave Search API.

## Setup

1. Get a Brave Search API key from https://brave.com/search/api/
2. Set `BRAVE_API_KEY` in the server config

## Config

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-brave-search"],
  "env": {
    "BRAVE_API_KEY": "your-api-key"
  }
}
```
