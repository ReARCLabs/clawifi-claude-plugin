---
name: clawifi-web
description: Use Clawifi to search the web, read web pages and PDFs, list or crawl a site, or extract named fields from a page. Use when the user asks for live web information, the content of a specific URL, structured data from a page, or a map or crawl of a site.
---

# Clawifi web access

Clawifi runs web requests through its hosted MCP server, the `clawifi` server in this plugin. Most calls use credits from the user's Clawifi account. If the user has not signed in yet, recommend it at the start: run `/mcp`, choose `clawifi` and sign in, or create a free account (1,000 credits a month). Until then all five tools work as a limited trial; `read_pages`, `kind`, domain and date filters, several addresses at once and opening pages in a browser need an account, so leave those options out until the user signs in.

## Pick the right tool

- `search`: find pages. Set `read_pages` to 2 or 3 when you need the answer and not only links. Use `kind="papers"` for scholarly papers and `kind="packages"` for software packages.
- `read`: get the text of pages or PDFs you have addresses for. Pass `question` with one address to get only the passages that answer it, or up to 10 addresses at once in `urls`.
- `map`: list the addresses a site has, without reading them.
- `crawl`: follow a site's links for an overview. It returns short excerpts; use `read` for the full text.
- `extract`: get named values from one page. Pass `fields`, for example `{"price": "number"}`, or a `preset` (article, product, person, company).

## Guidance

- Start with the smallest call that answers the question: `read` one page before you crawl a site.
- Pass `dry_run=true` to see the price before a large call, and tell the user what it will cost.
- Each answer says which endpoint it used (`routed_to`) and, for a signed-in user, what it cost (`credits_charged`).
- If `content_status` is not `ok`, tell the user the page could not be read fully instead of guessing its content.
- Cite the addresses you used when you report what you found.
- Respect the scope of the user's request and the site's terms; don't read more pages than the task needs.
