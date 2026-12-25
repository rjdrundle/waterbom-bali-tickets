---
name: gsc-long-queries
description: Find long, conversational searches (8+ words) a site already appears for in Google Search Console, then improve or create pages that answer them. Use for "long-tail queries", "AI search queries", "get recommended in AI", "what are people asking", or when given a Search Console query export. Works for any site.
---

# Long-query mining from Search Console

People phrase searches as full questions, especially in Google's AI features.
Search Console shows some of the ones a site already appears for. Answer those
directly instead of guessing at topics.

## 1. Get the data

Use real Search Console data only. If you have no API access, ask the user to:

1. Open Search Console > Performance > Search results. Set the last 3 months (longer for a small site).
2. Add filter > Query > Custom (regex) > Matches regex, and paste:
   `^(?:\S+\s+){7,}\S+$`
3. Turn on Clicks, Impressions, CTR and Average position. Sort by impressions.
4. Export. For each promising query, click it and open the Pages tab to see which URL appears.

The export's Queries and Pages tables are separate, so it does not say which page
appears for which query. Get that from step 4 or an API query with the `query` and
`page` dimensions together.

Given an unfiltered export, apply the same regex to its query column.

If fewer than about 10 queries come back, change `7` to `4` (5+ words). If there
is still almost nothing, say so and stop: the site needs rankings and links first.
Never invent queries or volumes.

## 2. Choose

Drop queries that are off-topic, are for another brand, use search operators, or
look like automated rank checks. Group those that ask the same thing.

| Situation | Action |
|---|---|
| Position 1-20, high impressions, low clicks | Improve the page that appears. Do these first |
| Position 21+, a page covers the topic | Add a direct answer; expect slower results |
| The wrong page appears | Answer on the right page and link to it from the wrong one |
| No page fits, and several queries share the need | Create one page for the group |
| No page fits, single query | Add a section or FAQ entry to the closest page |

Never create a page per query: near-identical pages compete with each other.
Low clicks can also mean Google answered on the results page, so do not promise clicks.

## 3. Write

- Use the question, in natural wording, as a heading or FAQ question.
- Answer it in the first one or two sentences, with specifics, then add detail.
- Keep facts consistent with the rest of the site. Flag unknown facts; do not guess.
- If the page has FAQ structured data, keep it identical to the visible text.
- Update titles and descriptions only where they miss the intent.

Show the shortlist (query, impressions, clicks, position, page, proposed change)
and get approval before editing pages.

## 4. Measure

Log the date, queries, pages and starting figures. Compare the same queries after
4-6 weeks, over equal-length periods.

## Limits to state in the report

- The filter finds long queries. It does not prove that a query came from an AI tool.
- Search Console covers Google Search. It is not a report of ChatGPT or Perplexity use.
- Google hides rare queries for privacy, so many long ones never appear.

## In the Waterbom repo

- Prices and facts: check `pricing.md`, `llms.txt` and `Tickets.dc.html`.
- Record results in `GSC-GROWTH.md`.
- After page edits, update the dates in `sitemap.xml`, `llms.txt` and `pricing.md`.
