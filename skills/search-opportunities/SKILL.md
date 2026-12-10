---
name: search-opportunities
description: Find search queries where a LopeBase property shows up but gets few clicks, and suggest pages or articles to fix that. Use when the user asks about SEO opportunities, Search Console data, or what to write next.
---

# Search opportunities

1. Call `list_properties` to find the property, then `list_sources` to find its Search Console connection.
2. Call `read_source` with the `search_queries` dataset.
3. Pick the queries with many impressions and a low click rate, and those sitting just off page one (average position 8 to 20).
4. Call `list_articles` and `list_topics` so you do not suggest something the property already covers.

Reply with a short table: query, impressions, clicks, position, and one suggested fix each (a better title, a new section, or a new article). Ask before adding topics or writing articles, since writing spends the user's AI credits.
