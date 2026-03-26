English | [简体中文](README.zh.md)

# Academic Radar Poster

Generate a premium academic “radar weekly report” as a **single, self-contained HTML poster**.

This project uses the `academic-radar-poster` skill to: search relevant papers, score and filter them, generate structured analysis, and render the final interactive poster (charts, navigation, and paper-level cards).

## Preview

![Academic Radar Poster preview (image 1)](assets/image.png)

![Academic Radar Poster preview (image 2)](assets/image-2.png)

## What you get

- **Output file:** `academic-radar-poster.html`
- **Poster sections:**
  - Cover / hero with keyword cloud and monitoring summary
  - Hotspot direction cards (expand / collapse)
  - Paper deep-dive cards (radar chart + full citation/info + results table)
  - Trends analysis (SVG charts)
  - Topic suggestions (3 direction cards)
  - Sticky navigation + paper keyword highlight search
  - Archive table of all papers (sorted by score, all >= threshold)

## Input (the only required thing)

- **Core research keywords** (English preferred, comma-separated): **5–8 terms**

Example:

`Please help me generate the latest academic radar poster on artificial intelligence and machine learning. Keywords: artificial intelligence, machine learning, deep learning, neural networks, transformers.`

## Scoring & filtering (100-point rule)

Papers are scored from **0–100** across five weighted dimensions, and only papers with a **score >= 75** are kept (sorted by score):

- Keyword match: **35%**
- Academic impact: **25%**
- Timeliness: **15%**
- Novelty: **15%**
- Source reliability: **10%**

## Notes

- The generated content must come from **real web search results**; the poster includes real, accessible URLs.
- The charts use **pure SVG / Canvas**, and the HTML is designed to work by simply opening it in a browser.

