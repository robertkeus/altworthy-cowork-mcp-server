# MCP Server Registry

Community-curated registry of MCP (Model Context Protocol) server configurations for [Cowork](https://github.com/selfsupervised-ai/agent-cowork).

## How It Works

The `registry.json` file contains ready-to-use MCP server configurations. Cowork fetches this file and displays the servers in the MCP Marketplace tab, enabling one-click installation.

## Adding a Server

1. Fork this repo
2. Add your server config to `registry.json`
3. Create a `servers/<slug>/README.md` with setup instructions
4. Open a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Registry Format

```json
{
  "name": "Server Name",
  "slug": "server-name",
  "description": "What it does",
  "author": "Your Name",
  "tags": ["tag1", "tag2"],
  "serverType": "stdio",
  "config": {
    "command": "npx",
    "args": ["-y", "@scope/package"]
  }
}
```

## License

MIT
