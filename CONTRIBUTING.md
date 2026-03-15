# Contributing

Thanks for contributing to the MCP Server Registry!

## Adding a New Server

1. **Fork and clone** this repository
2. **Add your server entry** to `registry.json` with all required fields:
   - `name` — Human-readable name
   - `slug` — URL-safe identifier (lowercase, hyphens)
   - `description` — What the server does
   - `author` — Your name or organization
   - `tags` — Relevant keywords
   - `serverType` — One of `stdio`, `sse`, or `http`
   - `config` — The configuration object (command, args, env, etc.)
3. **Create a README** at `servers/<slug>/README.md` with:
   - What the server does
   - Prerequisites (API keys, dependencies)
   - Configuration details
4. **Open a pull request** with a clear description

## Guidelines

- Only submit servers you have tested and verified working
- Environment variables that need user input should have empty string defaults
- Include clear documentation for any required setup steps
- Prefer official MCP server packages when available
