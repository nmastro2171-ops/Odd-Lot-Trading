# Automatic blog posts: Odd Lot Trading Co.

Claude writes and publishes a new **Collector's Guide** here every **Tuesday and Thursday** (a scheduled task). This file is the playbook it follows. Edit it to change topics, tone or rules; the next run picks up the changes.

(The item posts, one per eBay listing, are separate and generated from `build/content_items_*.py` and the hourly eBay sync. Don't touch those.)

## This site

- **What it is:** Odd Lot Trading Co. (oddlottrading.com) sells vintage and modern sports cards (baseball, basketball, football), sealed packs, coins and paper currency, antique stock certificates, comics and sports memorabilia through its eBay store (https://www.ebay.com/usr/oddlottrading).
- **Readers:** collectors of all levels, from beginners and parents buying for kids to seasoned vintage collectors.
- **Topics:** card grading (PSA, BGS, SGC, CGC) and whether it's worth it, how condition is judged (corners, edges, centering, surface), spotting reprints and fakes, storing and protecting cards, coins and paper, the history of famous sets (1952 Topps, 1960s Topps, T206, Fleer, Bowman), rookie cards explained, parallels and inserts, how to read eBay sold prices, collecting on a budget, scripophily (collecting old stock certificates), banknote and coin basics, Hall of Fame and season milestones, set anniversaries, gift guides for collectors. Keep it hobby-focused; no investment or financial advice and no price predictions.
- Where it fits, link to related **item posts** on this blog (look up slugs in `site/data/posts.json`, URL `/blog/<slug>/`), so readers can see real examples for sale.

## Where posts go

`build/articles/<slug>.md` (the URL is `/blog/<slug>/`; it appears at the top of the blog under the "Collector's Guides" filter). Front matter:

```
---
title: "Your Title Here"
date: 2026-12-01
description: "140–160 characters for Google."
image: "https://images.unsplash.com/photo-…?w=1600&q=80&auto=format&fit=crop"
imageAlt: "What the photo shows"
imageCredit: "Photo: Name / Unsplash"
---
```

Write the body in Markdown (no `#` title). Then rebuild: `pip install markdown` (if needed) and `python3 build/build_site.py data/listings-snapshot.txt site`. **Commit the article and the regenerated `site/` files.** Images are hotlinked; always fill in `imageCredit`. Don't use photos of real players (those are not royalty-free); use photos of cards, coins, collections, storage supplies and so on.

## Internal links to use

`/#shop` (the shop), `/blog/`, related item posts `/blog/<slug>/`, other guides, and the eBay store link above.

Closing call to action example: "Looking for your next piece? [Browse the shop](/#shop) — every listing has real photos of the actual item, and we're always open to offers."

## Every post: the rules

**Voice.** Friendly, warm and genuinely useful, like a knowledgeable local pro talking to a customer. Plain English, short paragraphs, no hype, no filler. Write for the reader first and search engines second.

**Length and shape.** 900–1,400 words. A hook intro (2–3 short paragraphs), 4–7 `##` sections (with `###` where it helps), at least one bulleted or numbered list, practical tips the reader can use today, and a short closing section with a soft call to action. No `#` H1 in the body (the page adds the title).

**Topic.** Pick a topic that fits this site's industry (see below) and is useful right now (season, holidays, recent news in the field). Before writing, list the existing posts and do **not** repeat a topic or title that already exists. Vary the format from post to post: how-to guides, checklists, myth-busters, "X vs Y" comparisons, seasonal guides, beginner explainers, FAQs.

**Research and sources.** Use WebSearch/WebFetch to check facts. Every statistic, date, rule or claim of fact must come from a source you actually opened, and gets an inline link to it. Include **2–4 links to reputable outside sources** (government/.gov and .edu sites, industry associations, manufacturers, museums, major publications). Never invent statistics, quotes or studies. Paraphrase; never copy more than a short phrase from a source.

**Internal links.** Include **3–5 links to this site's own pages**: service pages, the contact/estimate page, and 1–2 related existing posts. Use descriptive link text (not "click here"). Only link to pages that exist (check the repo).

**Images.** Use 1–2 royalty-free photos: a hero image in the front matter, and optionally one more inside the post.
- Allowed sources only: **Unsplash, Pexels, Pixabay, or Wikimedia Commons** (public domain, CC0, or CC BY/BY-SA with credit). Never use images from Google Images, news sites, stock sites with watermarks, or anyone's own website.
- Find one with WebSearch (e.g. `unsplash office cleaning`, `site:commons.wikimedia.org Boston Tea Party`), then WebFetch the photo's page to get the **direct image URL** and the **photographer/author and license**. Unsplash direct URLs look like `https://images.unsplash.com/photo-…`; add `?w=1600&q=80&auto=format&fit=crop`. Wikimedia direct URLs are on `upload.wikimedia.org`.
- Write real alt text describing the picture. Add a credit line under any in-post image, e.g. `*Photo: Jane Doe / Unsplash*` (Wikimedia: author, license, "via Wikimedia Commons").
- If you cannot confirm a direct URL and license, publish without an image rather than guessing.
- Never use photos of real, identifiable people as if they were the business's staff or customers.

**SEO.** Title under ~65 characters with the main keyword near the front. `description` 140–160 characters. Use the keyword naturally in the intro and one heading; no keyword stuffing. File name = URL slug: lowercase-words-with-dashes, under ~70 characters.

**Honesty.** Don't promise prices, discounts, guarantees or services the business doesn't list on its site. Don't make health, legal or safety claims you can't source.

## Publishing

1. Write the post file (see the site section for where and the exact front matter). Use today's date.
2. Run `python3 build/build_site.py data/listings-snapshot.txt site` and make sure it succeeds with no new warnings.
3. Commit to `main` with the message `Blog: <post title>` and push. Cloudflare rebuilds and the post is live in a minute or two.
4. Check the live URL loads (WebFetch it a few minutes later); if it doesn't, check the build and fix it.
