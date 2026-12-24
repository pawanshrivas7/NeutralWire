# Adding a news outlet

NeutralWire collects articles from the outlets listed in `src/lib/news-sources.ts`. Most outlets are added by registering one source and its public RSS feeds.

## 1. Check before adding

- Search `NEWS_SOURCES` for the outlet first. Do not add a duplicate.
- Confirm the outlet publishes a public RSS or Atom feed that can be fetched without an API key or login.
- Open each feed URL and confirm it returns a valid feed with recent articles.
- Prefer the outlet's own feed URL over an unofficial aggregator.

## 2. Add the source

Edit `src/lib/news-sources.ts` and add an object to the `NEWS_SOURCES` array:

```ts
{
  id: 'example-news',
  name: 'Example News',
  homepage: 'https://example.com',
  leaning: 'center',
  country: 'US',
  feeds: [
    { url: 'https://example.com/rss.xml', category: 'top' },
    { url: 'https://example.com/world/rss.xml', category: 'world' },
  ],
},
```

Replace the example values with verified information:

| Field | What to provide |
| --- | --- |
| `id` | Unique, lowercase slug. Use hyphens where needed. |
| `name` | Outlet's public display name. |
| `homepage` | Canonical HTTPS homepage. |
| `leaning` | One of `left`, `center`, or `right`. Use the project's existing approach and reliable public assessments; treat this as an approximate label, not an objective fact. |
| `country` | Two-letter country code for the outlet's origin, consistent with nearby entries. |
| `feeds` | Array of verified feed URLs and supported categories. |

## 3. Choose feed categories

Each feed entry has a `url` and a `category`. Use the closest matching category already supported by the project:

- `top` — general headlines or the outlet's main feed.
- `world` — international news.
- `politics` — government, elections and policy.
- `business` — business and markets.
- `technology` — technology.
- `science` — science and research.
- `health` — health and medicine.
- `sports` — sports.

Use only categories supported by the source registry. An outlet can have multiple feeds, including multiple feeds in the same category. Avoid adding the same URL more than once for one outlet.

## 4. Verify the change

Before opening a pull request:

1. Check that the source ID is unique and all required fields are present.
2. Re-open the feed URLs and confirm they return current entries.
3. Run the repository checks:

```bash
bun run lint
bunx tsc --noEmit
```

The full production build is also part of CI and requires `VAPID_PRIVATE_KEY` to be set in the environment. See [CONTRIBUTING.md](../CONTRIBUTING.md) for local setup and build details.

## 5. Open a focused pull request

Describe the outlet added, include the feed URLs and their categories, and mention how you verified the feeds. If the change addresses an existing issue, reference it in the PR description (for example, `Fixes #33`).
