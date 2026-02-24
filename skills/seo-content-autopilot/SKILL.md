---
name: seo-content-autopilot
description: End-to-end SEO workflow for website articles: analyze source text, compare against top search competitors, detect semantic/content gaps, generate actionable improvement recommendations, and optionally produce a more human rewrite draft. Use when users ask to improve article quality, increase behavioral metrics, audit competitors in SERP, or automate recurring content optimization tasks.
---

# SEO Content Autopilot

Run the bundled script to produce a practical SEO report for one article and one target query.

## 1) Prepare input

- Provide article content from URL (`--article-url`) or local file (`--article-file`).
- Provide target keyword/topic via `--keyword`.
- Choose competitor source:
- Use SerpAPI (`SERPAPI_API_KEY`) for automatic top SERP URLs.
- Or pass a manual competitor list via `--competitors-file`.

## 2) Run analysis

Use:

```bash
python3 skills/seo-content-autopilot/scripts/seo_pipeline.py \
  --article-url "https://example.com/my-article" \
  --keyword "best project management software for small teams" \
  --top-n 7 \
  --country us \
  --language en
```

Alternative with manual competitors:

```bash
python3 skills/seo-content-autopilot/scripts/seo_pipeline.py \
  --article-file ./article.txt \
  --keyword "crm for local business" \
  --competitors-file ./competitors.txt
```

## 3) Generate rewrite draft (optional)

Set `OPENAI_API_KEY` and run with `--rewrite`:

```bash
OPENAI_API_KEY=... python3 skills/seo-content-autopilot/scripts/seo_pipeline.py \
  --article-url "https://example.com/my-article" \
  --keyword "seo audit checklist" \
  --rewrite \
  --site-notes "Friendly expert tone, B2B audience, no hype."
```

## 4) Read output

The script writes one Markdown report (default: `outputs/seo_report_<slug>.md`) with:

- source article metrics;
- competitor snapshot;
- content/semantic gap list;
- prioritized improvements;
- media recommendations (images/videos);
- optional rewrite draft.

## Notes

- Prefer SerpAPI for reliable competitor discovery.
- Re-run after edits and compare reports to track improvement cycles.
