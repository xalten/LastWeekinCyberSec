# LastWeekinCyberSec

Curated discovery sources for a weekly practitioner-focused offensive-security brief.

The project was inspired by and initially seeded from the source ecosystem maintained by **Bad Sector Labs**, whose blog stopped publishing in April 2026. The original Bad Sector Labs blog list remains an important historical source pool:

- https://blog.badsectorlabs.com/files/blogs.txt
- https://x.com/i/lists/1239330068461244424

This repository is independently maintained and is intended to evolve as researchers move, projects change, and new areas of offensive security emerge.

## Files

### `blogs.txt`

Active/high-signal research sources used for discovery.

The emphasis is on:

- Active Directory and internal penetration testing
- Web application exploitation
- Adversary simulation and post-exploitation
- Cloud and identity attack paths
- Vulnerability research and exploit development
- AI/LLM, MCP, and agent security

A source does **not** need to publish frequently to remain useful. Low-volume researchers are retained when their work is consistently high quality.

### `tools.txt`

GitHub Atom release feeds for offensive-security tools and projects worth monitoring.

Routine maintenance releases are normally ignored by the weekly brief. Releases are surfaced when they add meaningful capability, change testing methodology, fix consequential compatibility problems, or otherwise deserve practitioner attention.

### `reddit.txt`

The maintained Reddit discovery pool and the aggregate OffSec multireddit used for weekly signal collection.

The file is split into two tiers:

- **Core subreddits** are closely aligned with hands-on offensive security, exploit development, web exploitation, red teaming, reversing, and practitioner research.
- **Secondary discovery** communities can surface valuable material but contain more learning, career, general discussion, or aggregated news content.

Reddit is treated as a lead-generation source. Items surfaced there should be traced to the underlying research, repository, advisory, or primary source before being promoted into the weekly brief.

The current aggregate feed is:

https://www.reddit.com/user/xalten/m/offsec/

### `mastodon.txt`

The maintained Mastodon/Fediverse discovery roster for offensive-security researchers, tool authors, and projects.

Mastodon is used as a real-time discovery channel rather than an authority. Accounts may live on any federated instance; the full `@user@instance` address is stored so the roster remains portable and auditable.

The list is intentionally selective. Historical Mastodon security lists are useful for discovery, but accounts are added only when they remain relevant to hands-on offensive security. Dormant accounts should be removed or demoted during source reviews rather than retained solely because the person or organization is well known.

## Curation principles

1. Prefer original research over aggregation.
2. Prefer primary advisories/repositories when corroborating claims.
3. Do not remove a researcher solely because they publish infrequently.
4. Demote or archive sources that are abandoned, consistently low-signal, or no longer relevant to hands-on testing.
5. Treat social feeds and aggregators as discovery mechanisms, not unquestioned authorities.
6. Preserve provenance when replacing or retiring inherited sources.
7. Keep the Reddit core tier intentionally narrow; use secondary communities for discovery without treating their full output as equally high-signal.

## Maintenance

The source pool is reviewed periodically for:

- dead or redirected URLs
- duplicate entries
- dormant/abandoned projects
- new practitioner-grade researchers
- new offensive-security tools
- emerging AI/LLM attack research
- gaps in Active Directory, web, cloud, and adversary-tradecraft coverage
- Reddit communities that have become inactive, overly noisy, or materially more useful
- Mastodon accounts that have gone dormant, moved instances, or become materially more/less relevant

The active lists are deliberately conservative. The much larger historical Bad Sector Labs list is used as a reservoir for future promotion rather than being discarded simply because a source is old.


## Access and ingestion notes

### Reddit

The aggregate OffSec multireddit is convenient for human browsing, but automation should not depend on that page being publicly retrievable.

Reddit ended RSS feed support on November 13, 2026. The durable automation input is therefore the list of constituent subreddits in `reddit.txt`. Weekly research should inspect those communities individually and follow promising submissions to their original sources.

### Mastodon / Fediverse

Mastodon list timelines are account-specific and may require authentication. Failure to load the aggregate list URL is **not** considered a source-coverage failure.

Mastodon accounts and tag pages expose public syndication feeds. The durable automation input is the list of full `@user@instance` handles in `mastodon.txt`. Weekly research should inspect those accounts individually using public account pages or syndication feeds where available, with exact-handle web search as fallback.

This is intentionally different from X/Twitter: the account roster remains portable across the Fediverse and public account feeds do not require a paid X-style API subscription.
