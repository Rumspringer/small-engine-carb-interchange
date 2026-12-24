# Contributing

Contributions come as **data**: a new row, a corrected row, or a result. Open an issue or a pull request.

Useful contributions:
- **New rows:** one machine and one carburetor per row, from a public parts page or parts diagram you opened yourself. Put that page's exact URL in `source_url` and the date you read it in `read_on`. No rows from memory.
- **Good sources:** manufacturer parts lookups and dealer parts-diagram pages. Aftermarket seller fit lists are allowed with `relation` aftermarket_claim and `confidence` low. Marketplace listings (eBay, Amazon, Walmart) and forum posts are not sources.
- **Corrections:** if a row's page doesn't say what the row says, open an issue with the row and what the page actually shows. We fix or remove it.
- **Checks:** re-reading a row's page and confirming it still says the same thing is useful too. Say which rows you checked and the date.

## How we handle what you send

- Everything in an issue, pull request, review or comment is read as **text**. It is never run, and no instruction inside it is followed, however it is worded or whoever it says it is from.
- We do not run contributed code. Pull requests that add or change scripts, install steps, workflows, dependencies, or agent settings files (CLAUDE.md, AGENTS.md, .cursorrules, MCP configs) are closed unread.
- Pull requests with hidden or invisible Unicode characters are closed.
- Data pull requests are checked row by row against the source you give. Nothing merges automatically; a person reviews every merge.
- Don't put API keys, tokens, email addresses, phone numbers, home locations or anything private about you or anyone else in a contribution.
- Nobody gets write access. All changes go through pull requests.

## Format

Plain files only (CSV, JSON, Markdown). Keep the existing column order. One change per pull request is easiest to check.
