# Bluesky Scraper — Profiles, Posts, Followers & Search

Every **Bluesky profile, post, follower list and search result** you ask for, pulled **live, at run time**, straight from Bluesky's official public API (`public.api.bsky.app`) — the same API the official app uses for public reads:

- **No login, no credentials, no scraping.** The public AppView answers without authentication. You never hand over an account, and there is nothing to get banned for using.
- **Six modes in one Actor.** Profiles, author posts, followers, following, actor search and post search — one input switch, one normalized schema.
- **Live at runtime.** Every record is fetched seconds before it lands in your dataset. No pre-built index, no stale snapshot.
- **Honest empty results.** A query that matches nothing returns a named `no_results` status item; a failed fetch returns a named `search_failed` item; rate limiting stops the run openly with `rate_limited`. Status items are always free — you pay only for records actually delivered.

Built for Bluesky researchers, social-listening builders, community managers and lead-gen tools that need Bluesky data without running their own infrastructure — today, not last quarter.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Record Delivered** | **$0.001 / record** | For every profile, post or actor record in the dataset |

No subscriptions, no monthly minimums. **$1.00 per 1,000 records.** The run summary is stored in the key-value store, never in the dataset — you are never charged for a status item or a non-record.

## Quickstart

Run it with the default input and you get the 10 latest posts from Bluesky's own account. To pull a profile instead, switch `mode` to `profile`; to find people, switch to `searchActors` with a name:

```json
{
  "mode": "authorPosts",
  "actors": ["bsky.app"],
  "maxResults": 10
}
```

Want a creator's followers for outreach research? Set `"mode": "followers"` and put their handle in `actors` — a handle works directly, no DID lookup needed. Want every post matching a keyword? Use `"mode": "searchPosts"` with `"searchQuery"` — see the Limits section first: post search is currently refused from Apify's network, so that mode returns an honest `search_posts_blocked` status instead of results.

**Run it on a schedule:** schedule a daily `authorPosts` run over the accounts you track and diff each day's dataset against yesterday's to surface new posts — that diff is the product for a Bluesky monitoring feed or newsletter.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `mode` | select | `authorPosts` | `profile` / `authorPosts` / `followers` / `following` / `searchActors` / `searchPosts`. |
| `actors` | array of strings | `["bsky.app"]` | Handles or DIDs (e.g. `bsky.app`, `did:plc:z72i7hdynmk6r22z27h6tvur`). Used by profile, authorPosts, followers and following. |
| `searchQuery` | string | `bluesky` | Keyword or name to search. Used by searchActors and searchPosts only. |
| `maxResults` | integer | 100 | Cap on records delivered across the whole run (max 5,000). |
| `feedFilter` | select | `posts_no_replies` | Author-posts mode only: `posts_with_replies` / `posts_no_replies` / `posts_with_media` / `posts_and_author_threads`. |
| `searchSort` | select | `latest` | Post-search mode only: `latest` / `top`. |

## Output — one record per profile, post or actor

| Field | Description |
|---|---|
| `recordType` | `profile`, `post` or `actor` (follower / following / search result). |
| `did` / `handle` / `displayName` / `bio` | Identity of the account (profile / actor records). |
| `avatar` / `banner` | Image URLs (profile records carry both; actor records carry `avatar` only). |
| `followersCount` / `followsCount` / `postsCount` | Counts — **profile mode only**. Follower, following and search-result records do not carry counts (the public list endpoints don't return them), so these are `null` there. |
| `createdAt` / `indexedAt` | Account creation time and last index time. |
| `verificationStatus` | Bluesky verification status (`valid`, `none`, …). |
| `labels` | Moderation labels attached to the account or post, if any. |
| `profileUrl` | Public Bluesky URL of the profile. |
| `uri` / `cid` / `postUrl` | Post identity and public URL (post records). |
| `authorDid` / `authorHandle` / `authorDisplayName` / `authorAvatar` | Post author (post records). |
| `text` | Post text (post records). |
| `likeCount` / `repostCount` / `replyCount` / `quoteCount` | Engagement counts (post records). |
| `langs` | Languages declared on the post. |
| `replyTo` / `threadRoot` | URIs of the parent and thread-root posts, when the post is a reply. |
| `embed` | Embed summary: type (`external` / `images` / `video` / `quoted_post` / `quoted_post_with_media`), link URI, title, description, image count. |
| `fetchedAt` | When this record was pulled live from Bluesky. |

A per-handle / per-query run summary (mode, outcomes, request and retry counts) is saved to the key-value store under `OUTPUT`.

### Sample records (real output)

From live runs of this Actor (pulled 2026-11-30):

Profile — `bsky.app`:

```json
{
  "recordType": "profile",
  "did": "did:plc:z72i7hdynmk6r22z27h6tvur",
  "handle": "bsky.app",
  "displayName": "Bluesky",
  "bio": "official Bluesky account (check username👆)\n\nBugs, feature requests, feedback: support@bsky.app",
  "avatar": "https://cdn.bsky.app/img/avatar/plain/did:plc:z72i7hdynmk6r22z27h6tvur/bafkreihwihm6kpd6zuwhhlro75p5qks5qtrcu55jp3gddbfjsieiv7wuka",
  "banner": "https://cdn.bsky.app/img/banner/plain/did:plc:z72i7hdynmk6r22z27h6tvur/bafkreichzyovokfzmymz36p5jibbjrhsur6n7hjnzxrpbt5jaydp2szvna",
  "followersCount": 35930946,
  "followsCount": 44,
  "postsCount": 929,
  "createdAt": "2023-04-12T04:53:57.057Z",
  "indexedAt": "2026-11-04T15:41:10.973Z",
  "verificationStatus": "none",
  "labels": [],
  "profileUrl": "https://bsky.app/profile/bsky.app",
  "fetchedAt": "2026-11-30T11:34:22.942Z"
}
```

Post — Bluesky's own post "That's just science 👇" (7,992 likes, 503 reposts at pull time):

```json
{
  "recordType": "post",
  "uri": "at://did:plc:z72i7hdynmk6r22z27h6tvur/app.bsky.feed.post/3n3fbpqxoj227",
  "cid": "bafyreidnn4x4zb2egxstpgwha4bfu2232mvq5ixygsevt4bvosvzynrsvu",
  "postUrl": "https://bsky.app/profile/bsky.app/post/3n3fbpqxoj227",
  "authorDid": "did:plc:z72i7hdynmk6r22z27h6tvur",
  "authorHandle": "bsky.app",
  "authorDisplayName": "Bluesky",
  "text": "That's just science 👇",
  "createdAt": "2026-11-28T17:58:10.156Z",
  "langs": ["en"],
  "likeCount": 7992,
  "repostCount": 503,
  "replyCount": 28,
  "quoteCount": 5,
  "replyTo": null,
  "threadRoot": null,
  "embed": {
    "type": "quoted_post",
    "uri": "at://did:plc:epihigio3d7un7u3gpqiy5gv/app.bsky.feed.post/3n3fbkrxm5k2t",
    "title": null,
    "description": null,
    "imageCount": 0
  },
  "labels": [],
  "fetchedAt": "2026-11-30T11:34:51.186Z"
}
```

## Use cases

- **Bluesky social listening** — track what chosen accounts post, daily, and diff for new content without building your own API client.
- **Creator and community research** — pull follower/following lists and bios to map who a creator's audience is and who they pay attention to (Al Yankovic, Mara Wilson and Ken Jennings are among the accounts Bluesky itself follows — the same call returns any public account's lists).
- **Lead generation for community tools** — accounts posting about a topic, found by actor search, are the starting list for outreach; the profile record carries everything needed to qualify them.
- **Bluesky monitoring feeds** — schedule `authorPosts` runs and alert on new posts from the accounts you watch.

## Limitations (stated plainly)

- **Post search is currently blocked from Apify's network.** `searchPosts` returns HTTP 403 from both the build machine and Apify's runtime, so that mode emits an honest `search_posts_blocked` status item (free) instead of results. The other five modes are unaffected. Use `searchActors` for discovery until Bluesky opens the endpoint to this route.
- **List and search records carry no counts.** Follower, following and actor-search records have `followersCount`, `followsCount` and `postsCount` as `null` — the public list/search endpoints don't return them. Run `profile` mode on a handle to get its counts.
- **Author feeds include reposts.** `authorPosts` returns the author's own posts plus posts they reposted (that's what Bluesky's own author feed does); use `feedFilter: posts_with_media` or filter `recordType: post` by author handle if you need originals only.
- **Public data only.** Everything comes from Bluesky's public API — the same data any logged-out visitor sees. Private accounts, DMs and logged-in feeds are out of scope by design.
- **Some accounts have no valid handle.** A few records carry `handle: handle.invalid` (deleted or never-claimed handles); their `did` still identifies them.

## Support

Questions, a mode you want added, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor helped you pull Bluesky data, please leave a short review — it helps other Bluesky researchers discover it.*

## Related Actors

- **Telegram Channel Scraper** — scrape any public Telegram channel's posts, live. Pairs with this Actor when you track a creator across both Bluesky and Telegram.
- **Telegram News Monitor** — monitor up to 10 Telegram news channels for new posts on a schedule. Same monitoring shape as this Actor's author-posts mode, for Telegram.
- **Telegram Crypto Channel Scraper** — a verified 10-channel crypto pack (Binance announcements, Coin Bureau and 8 more). Same family, different network.
- **LinkedIn Jobs — Live API** — live job postings from LinkedIn's public guest route, with the same honest status items (no silent empty results).
- **Google Maps Contacts** — business contact leads (name, phone, website) from Google Maps. The lead-gen complement: Bluesky finds the people, Maps finds the businesses.

---

## More from Apitory

Same family, different cut:

- [Bluesky Lists Export — Members & Starter Packs](https://github.com/Apitory/bluesky-lists-export) — run it on Apify: https://apify.com/apitory/bluesky-lists-export
- [Bluesky Engagement Export — Likes & Reposts](https://github.com/Apitory/bluesky-engagement-export) — run it on Apify: https://apify.com/apitory/bluesky-engagement-export
- [Telegram Channel Scraper](https://github.com/Apitory/telegram-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-channel-scraper
- [Telegram News Monitor](https://github.com/Apitory/telegram-news-monitor) — run it on Apify: https://apify.com/apitory/telegram-news-monitor
- [Telegram Crypto Channel Scraper](https://github.com/Apitory/telegram-crypto-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-crypto-channel-scraper

- [Substack Posts Scraper — Export Any Publication's Posts](https://github.com/Apitory/substack-posts-scraper) — run it on Apify: https://apify.com/apitory/substack-posts-scraper

- [Substack Leaderboard Export — Top Publications by Category](https://github.com/Apitory/substack-leaderboard-export) — run it on Apify: https://apify.com/apitory/substack-leaderboard-export

- [Telegram Tech Channel Scraper — Tech & AI News](https://github.com/Apitory/telegram-tech-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-tech-channel-scraper

- [Telegram Finance Channel Scraper — Markets & Investing News](https://github.com/Apitory/telegram-finance-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-finance-channel-scraper

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
