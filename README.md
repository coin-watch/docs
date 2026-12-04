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
| `api.md` | `/docs/api` | Public REST and WebSocket API reference |
| `public-api.md` | — | Cross-repo public API contract and rollout rules |

## Editing

- Markdown is rendered with the `marked` build already vendored by CoinWatch.
- Fenced code blocks, tables, and relative links are supported.
- `/docs/api` heading anchors are generated from the heading text; if you link
  to a section, keep the heading stable or update the table of contents.
- Do not put secrets, private endpoints, or production credentials in this
  repository; it is public.
- Internal engineering notes stay in the workspace and are intentionally
  ignored by Git; never publish infrastructure details in this repository.
