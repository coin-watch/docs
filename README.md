# CoinWatch docs

Content for the documentation pages served at `https://coinwat.ch/docs`.

The CoinWatch site imports these markdown files at build time from a checkout of
this repository placed next to it:

```
cw/
├── coinwatch/   # the SvelteKit site
└── docs/        # this repository
```

`coinwatch` reads `../docs` directly. Keep the two checkouts side by side when
running `pnpm dev`, `pnpm build`, or `pnpm deploy`. CoinWatch's CI (on its `test`
branch) clones the `testnet` branch of this repository into `../docs` before
building the site; promote content to `main` for a release ref.

## Files

| File | Route | Purpose |
| --- | --- | --- |
| `index.md` | `/docs` | Documentation hub and guide index |
| `getting-started.md` | `/docs/getting-started` | Account, exchange keys, first layout |
| `api/index.md` | `/docs/api` | API reference: auth, credits, conventions, errors, endpoint index |
| `api/catalog.md` | `/docs/api/catalog` | Exchange and symbol catalog |
| `api/market-data.md` | `/docs/api/market-data` | Unified live/history trades, order book L1/L2, delta, footprint, profile |
| `api/live-market-data.md` | `/docs/api/live-market-data` | Ticker and OHLCV; order book/trades are unified |
| `api/history.md` | `/docs/api/history` | Deprecated `/history` aliases |
| `api/feeds.md` | `/docs/api/feeds` | Market caps, Fear & Greed, newsfeed, market-cap stream |
| `api/websocket.md` | `/docs/api/websocket` | `/ws` handshake, frames, requirement kinds, leases |
| `api/websocket-payloads.md` | `/docs/api/websocket-payloads` | Per-kind snapshot and delta payloads |
| `api/operations.md` | `/docs/api/operations` | Caches, retries, lag, retention, versioning |
| `public-api.md` | — | Cross-repo public API contract and rollout rules |

## Editing

- Markdown is rendered with the `marked` build already vendored by CoinWatch.
- Fenced code blocks, tables, and relative links are supported.
- Each page is one file with a single H1; the site uses that H1 as the page
  title and builds the table of contents from the H2/H3 headings.
- Heading anchors are generated from the heading text; if you link to a section,
  keep the heading stable or update the link.
- Adding or renaming a page under `api/` also needs a matching entry in
  CoinWatch (`src/lib/docs/docs-nav.ts` and `src/lib/server/docs-content.ts`).
- Do not put secrets, private endpoints, or production credentials in this
  repository; it is public.
- Internal engineering notes stay in the workspace and are intentionally
  ignored by Git; never publish infrastructure details in this repository.
