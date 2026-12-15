# yonyon.ai MCP

Listing repository for the public MCP server of [Yonyon](https://yonyon.ai), an AI studio in Israel run by Yonatan Gross. This repository holds the directory manifest and this README only. The server is hosted by Yonyon and its source is not here.

| | |
|---|---|
| Endpoint | `https://yonyon.ai/mcp` |
| Transport | Streamable HTTP |
| Auth | None |
| Server card | https://yonyon.ai/.well-known/mcp/server-card.json |
| Docs server (separate) | https://yonyon.ai/api/mcp/docs |
| Version in the manifest | 1.14.0 |

## Connect

Claude Code:

```bash
claude mcp add --transport http yonyon https://yonyon.ai/mcp
```

Any client that takes a remote server URL: paste `https://yonyon.ai/mcp` and choose Streamable HTTP.

## Tools

The list below was read from the live server on 2026-12-15. The server card is the source of truth if it changes.

| Tool | What it does | Changes anything? |
|---|---|---|
| `ask_yonatan` | Answers a question about Yonatan's work, services or fit. | No |
| `browse_projects` | Lists his portfolio projects with a one-line description and link each. | No |
| `check_site_readiness` | Takes public HTML you supply and returns fixes, an llms.txt draft and business markup. Makes no web requests and publishes nothing. | No |
| `read_posts` | Lists his posts, guides and kits, or returns one as Markdown. | No |
| `explore_offers` | Describes what can be bought or hired, with published prices and links. Does not charge. | No |
| `start_checkout` | Returns the one link to continue on yonyon.ai for the offer you picked. Never charges. | Returns a link |
| `list_intro_slots` | Lists open start times for a free 15-minute intro call over the next two weeks. | No |
| `book_intro_call` | Books a free intro call, in three calls, and only after you confirm. | Yes: creates a booking |

The server's own instructions tell the assistant to confirm your choice before checkout or booking.

## What is and is not in this repository

- In: `lhm.plugin.json` (the LobeHub manifest), this README, the MIT licence.
- Not in: server code, keys, tokens or configuration. There are no secrets here and none are needed to connect.

## Licence

MIT, see `LICENSE`. The licence covers the files in this repository. The hosted service has its own terms at https://yonyon.ai.
