# GitHub MCP Server

Interact with GitHub repositories, issues, pull requests, and more.

## Setup

1. Create a GitHub Personal Access Token
2. Set `GITHUB_PERSONAL_ACCESS_TOKEN` in the server config

## Config

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "your-token"
  }
}
```
