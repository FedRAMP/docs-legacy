# Mark the legacy Rev5 archive as historical and direct readers to CR26

## Summary

Keep the 26 existing page URLs and downloads available for audits and historical comparisons. Every page now opens with an archive warning, links to its current replacement, and tells search engines to follow links without indexing the page.

- Generate `llms.txt`, `llms-full.txt`, and 26 linked Markdown pages with Zensical’s native `llmstxt` plugin. Both combined files lead with a historical-use warning and links to current sources.
- Give each page a unique archive description in HTML and the four-section Markdown index. Fix the repeated homepage title and update the README and agent guidance.
- Stop publishing RSS feeds and remove the subscription link. Keep the legacy sitemap URL accessible with no page entries.
- Give the template downloads visible file-type links so they survive Markdown conversion. Repair the internal playbook links in the provider overview and agency authorization path.

## Link and deadline decisions

The proposed `/2026/providers/getting-started/` path returned HTTP 404. The two provider playbooks link to the published [Getting Started page](https://www.fedramp.gov/2026/providers/start/) and [Rev5 Program Closeout](https://www.fedramp.gov/20x/phase4/rev5/).

The January 1, 2027 [adoption milestone](https://www.fedramp.gov/2026/providers/updating/deadlines/) applies to new Rev5 applications. Existing certifications have [ruleset-specific deadlines](https://www.fedramp.gov/2026/providers/updating/deadlines/rev5/).

## Verification

- [x] Ran `zensical build` and clean strict builds with local Zensical 0.1.7 and the shared v1 workflow’s pinned 0.1.3 with the preview site URL.
- [x] Confirmed both `robots` and `googlebot` specify `noindex, follow` on all 26 pages and the 404 page. All 26 content pages link to `./index.md`.
- [x] Matched all 26 descriptions (137–158 characters) across frontmatter, HTML and `llms.txt`. Checked every exported warning and replacement link, including the full text of each page in `llms-full.txt`.
- [x] Verified HTTP 200 for 82 local URLs covering pages, Markdown, both combined files, the empty sitemap, 26 unchanged templates and the ZIP. Both retired RSS URLs returned 404 locally.
- [x] Verified HTTP 200 without redirects for all 26 existing public pages and 28 current guidance URLs. Found no obsolete repository references or noncanonical CR26 links.

## Companion changes for the main `fedramp.gov` repository

- [ ] Exclude `/legacy/*` from the [root sitemap](https://www.fedramp.gov/sitemap.xml), including the archive homepage.
- [ ] Replace `X-Robots-Tag: all` with `X-Robots-Tag: noindex, follow` on `/legacy/*`. Include the 26 Office and PDF templates under `/legacy/assets/*`, the ZIP and the Markdown exports. Keep the URLs crawlable so search engines can read the directive.
