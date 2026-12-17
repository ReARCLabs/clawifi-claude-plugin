# Clawifi plugin for Claude

[![HOL Guard verified](https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fplugin%3Fslug%3Drearclabs%252Fclawifi%26metric%3Drelease)](https://hol.org/registry/plugins/rearclabs%2Fclawifi)

Connects Claude to [Clawifi](https://clawifi.dev/?utm_source=github&utm_medium=readme&utm_campaign=clawifi-claude-plugin), web access for AI agents. Claude can search the web, read pages and PDFs, extract data, and map and crawl sites through Clawifi's hosted MCP server.

## Requirements

- A Clawifi account. Sign in from Claude after installing, or create a free account there (1,000 credits a month, no card). You can also sign up at https://clawifi.dev/signup.
- Nothing to install. The plugin connects to the hosted MCP server at `https://api.clawifi.dev/mcp`.
- Before you sign in, all five tools work as a short trial (12 calls a minute, 50 a day, with lower limits; a crawl counts as 4 calls).

## What it adds

- The `clawifi` MCP server: Clawifi's hosted MCP server, reached over HTTPS.
- The `clawifi-web` skill, which tells Claude which tool fits which request.

## Tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `search` | Find pages on the web, scholarly papers or software packages; `read_pages` also reads the top results | 1, plus 1 for each page read |
| `read` | Read up to 10 pages, PDFs, repositories or papers; pass a question with one address to get only the passages that answer it | 1 a page, 3 in a browser, 2 for each started 50 PDF pages |
| `map` | List the addresses a site has | 1 for each started 10 addresses |
| `crawl` | Follow a site's links and return an excerpt of each page | 1 a page, 3 in a browser |
| `extract` | Get named values from one page | 1, or 3 in a browser |

Clawifi picks the endpoint for each call and says in the answer which one it used. Pass `dry_run=true` to see the price without running the call. The tool names of earlier versions (`search_free`, `fetch_url` and others) are no longer listed and still answer.

## Setup

In Claude Code, install the plugin from this repository:

```
/plugin install clawifi --marketplace ReARCLabs/clawifi-claude-plugin
```

Then sign in:

1. Run `/mcp` and choose `clawifi`.
2. Sign in with your Clawifi account, or create a free one on the page that opens (1,000 credits a month).

Once you are signed in, the trial limits are gone and calls use your credits.

## Data and privacy

- **What it runs:** nothing on your machine. The plugin declares one remote MCP server, and Claude connects to it at `https://api.clawifi.dev/mcp` over HTTPS. It has no hooks and no local code.
- **What it sends:** when Claude calls a Clawifi tool, it sends that tool's arguments (search queries, questions, URLs, crawl and extraction settings) to the Clawifi MCP server. After you sign in, requests are tied to your Clawifi account. Clawifi then fetches the requested public web pages on its own infrastructure. The plugin sends no other files or data from your machine.
- **What is stored:** Clawifi keeps request history and credit usage for your account, which you can view in the console at https://clawifi.dev/console.
- Privacy policy: https://clawifi.dev/privacy
- Terms: https://clawifi.dev/terms

## Support

Docs: https://clawifi.dev/docs · Remote MCP: https://clawifi.dev/docs/remote-mcp
Email: support@clawifi.dev
Issues: https://github.com/ReARCLabs/clawifi-mcp/issues
Security: see [SECURITY.md](SECURITY.md)

## License

MIT
