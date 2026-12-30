---
title: "A repository list that took 28 seconds"
categories: [notes]
tags: [spring-boot, github-api, caching, n-plus-one]
---

In [H-DevPo](https://github.com/HGU-WALAB/2026-hdevpo-back), a student portfolio service I worked on as backend lead, students pick which GitHub repositories to show. Production logs showed that opening that list took about 28 seconds on average, and 43 seconds at the 95th percentile.

## An N+1, over HTTP

The list endpoint fetched the student's repositories from GitHub, then made two more calls per repository: one for the language breakdown and one for a commit count. The commit count was a feature I had added myself.

It's the classic N+1 query problem, except each "query" was an HTTP round trip to GitHub. A student with many repositories waited the longest.

## What changed

1. **Removed the commit count.** It needed a call per repository.
2. **Stored the list in MySQL.** Opening the screen now reads only the stored copy and never calls GitHub.
3. **Loaded details only where they're used.** The language breakdown is fetched only for repositories the student selects.
4. **Added an explicit refresh.** A refresh calls GitHub and rewrites the stored copy. It takes a few seconds.

Opening the list now takes about 10 ms.

## What I gave up

The list is only as fresh as the last refresh, and the first visit is empty until the student refreshes. A repository deleted on GitHub stays until the student disconnects the account.

I chose a manual refresh over automatic expiry because a timer would re-run up to 50 GitHub calls per student even when nothing had changed. A refresh runs only when the student asks.

## What I'd do differently

- Design the stored copy from day one, instead of adding it once the list got slow, and think through more of the outcomes up front: the empty first visit, deleted repositories, a refresh that fails halfway.
- Refresh in the background with conditional requests. GitHub answers `304 Not Modified` to a request with a matching `ETag`, so checking unchanged data costs almost nothing.
- Keep the GitHub calls outside the database transaction, so a slow refresh doesn't hold a connection.
- Measure before and after in the same place. The 28 s came from production logs; I'd want the refresh time from there too.
