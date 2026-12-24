# Next Big: US search trends for your assistant

Ask Claude, ChatGPT, Copilot, Gemini or another assistant which US searches are rising, cooling or fading. Every answer comes with the numbers behind it, the date of the data and a link to the search's page on [nextbig.io](https://nextbig.io).

Free, with no account and no key. It only reads.

## Ask it

- Which beauty searches are rising fastest right now?
- Is interest in smart glasses still growing?
- Compare PDRN and peptides: which is bigger, and which is growing?
- Which health searches are fading?

## Install

**Any assistant that takes a remote MCP server** (Streamable HTTP, no authentication):

```
https://app.nextbig.io/mcp
```

**Claude Code**, the plugin with the server and the skill:

```bash
claude plugin marketplace add zeshutmax/next-big
claude plugin install next-big@next-big
```

Or the server alone:

```bash
claude mcp add --transport http next-big https://app.nextbig.io/mcp
```

**Gemini CLI**:

```bash
gemini extensions install https://github.com/zeshutmax/next-big
```

**The skill alone**, for agents that read skills (connect the server too):

```bash
npx skills add zeshutmax/next-big
```

## Tools

| Tool | What it does |
|---|---|
| `search_trends` | Finds published searches by words |
| `get_trend` | Reads one search in full |
| `list_rising_trends` | Lists what is rising, in one category or all |
| `list_fading_trends` | Lists what is falling beyond its usual ups and downs |
| `compare_trends` | Puts two to five searches side by side |
| `list_categories` | Names the categories, with how many searches rise and fade in each |

## What it covers

US searches that Next Big has published a page for. A search without a page gets "no page" and the closest ones, never a guess. Searches a month are estimates, and projections are forecasts, not financial or medical advice.

## What's in this repository

The plugin manifests, the server's registry entry and the skill, under the [MIT license](LICENSE). The server itself is hosted by Next Big and its code is not public.

## Privacy

Your assistant sends the words it looks up, and nothing else from your conversation. Details: [nextbig.io/privacy](https://nextbig.io/privacy).

Something wrong? Open an issue here or write to ask@nextbig.io.
