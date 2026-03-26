---
name: academic-radar-poster
description: Generate an academic radar weekly report and render it as a premium visual poster. This skill must be used when the user provides research keywords or wants to generate an academic trend report, academic poster, paper tracking report, research trend visualization, or academic weekly poster. Only core keywords are required; no personal information is needed. The generated content includes: field hotspot summaries, in-depth paper analysis, trend analysis, and topic recommendations. The final output is a polished HTML academic poster file.
---

# Academic Radar Poster Generation Skill

This skill will automatically complete the following based on the **core keywords** provided by the user:
1. Search for frontier papers and trending topics in the field
2. Perform multi-dimensional scoring and filtering
3. Generate in-depth academic weekly report content
4. Render it into a polished HTML academic poster

---

## Step 1: Collect Required Information

**Only required field**: core keywords (English preferred, comma-separated, 5-8 items)

If the user does not provide keywords, ask: "Please provide the research keywords you want to track (English preferred, comma-separated, 5-8 items, for example: large language model, multimodal, reasoning)"

Use default values for all other settings:
- Report period: last 7 days
- Scoring threshold: 75 points
- Maximum items per content category: 15

---

## Step 2: Search and Content Collection

Use the `web_search` tool to conduct multiple rounds of searches around the keywords.

**Search strategy** (perform at least 6-10 searches):
```text
1. "{keyword1} {keyword2} latest paper 2026 arxiv"
2. "{keywords} Nature Science breakthrough 2026"
3. "{keywords} survey review 2026"
4. "site:arxiv.org {keywords} 2026"
5. "{keywords} NeurIPS ICML CVPR 2026"
6. "{keywords} new method state-of-the-art 2026"
```

**Fields to collect** (for each paper):
- Full title
- Authors and affiliations
- Publication venue (journal/conference/preprint) and impact factor
- Publication date
- Core abstract content
- Paper link/DOI

---

## Step 3: Multi-Dimensional Scoring

Score each paper on a 100-point scale:

| Dimension | Weight | Scoring Rule |
|------|------|---------|
| Keyword relevance | 35% | Title match x2, abstract match x1, converted proportionally |
| Academic impact | 25% | Nature/Science = 25, top conferences = 22, high-IF journals = 20, arXiv = 18 |
| Timeliness | 15% | <=1 day = 15, 1-3 days = 13, 3-7 days = 12, 7-14 days = 10, >30 days = 5 |
| Novelty | 15% | Base score 5, breakthrough +3, new method +3, interdisciplinary +2, solves a hard problem +2 |
| Source reliability | 10% | Top journals = 10, well-known institutions = 9, arXiv = 8, complete metadata +2 |

Filtering rule: **Keep only content scoring >=75, sorted from highest to lowest**

---

## Step 4: In-Depth Analysis and Content Generation

Based on the retrieved papers, generate the following structured content:

### 4.1 Field Hotspot Summary (3-5 hotspot directions)
Each direction should include:
- Research trajectory (background of current progress)
- Key breakthroughs this week (2-3 specific breakthrough points)
- Methodology evolution trends
- Representative papers (with links)

### 4.2 In-Depth Paper Analysis (>=5 papers, sorted by score)
Each paper must include all of the following fields:

```text
Paper Title (full)
|- Bibliographic Information
|  |- Publication venue + impact factor/ranking
|  |- Author list (with affiliations)
|  |- Publication date
|  |- DOI/link
|  `- Overall score + dimension-level sub-scores
|- Research Background and Motivation (150-200 words)
|- Core Research Questions (1-3 items)
|- Methods and Technical Innovations
|  |- Core methodology description
|  |- Technical innovation points (listed item by item)
|  `- Theoretical contributions
|- Experimental Design and Results
|  |- Datasets and experimental setup
|  |- Main metrics comparison table
|  `- Ablation studies/case analysis
|- Academic Value and Application Prospects
`- Limitations and Future Work
```

### 4.3 Trend Analysis
- Source distribution statistics (journal/conference share)
- Topic clustering heatmap data
- Temporal distribution
- Active institution analysis

### 4.4 Topic Recommendations (3 directions)
- Background and value of the topic
- Specific topic title
- Research entry points and technical route
- Expected innovations and feasibility analysis

---

## Step 5: Render the Academic Poster

> Important: Before this step, you must first read `references/frontend-design.md` to obtain the frontend design guidelines. Follow its design principles strictly to ensure the poster feels premium and distinctive.

Generate a single HTML file (output to `academic-radar-poster.html`) with the following requirements:

### Design Direction
- **Style**: academically rigorous x modern and refined, following a "high-end technology magazine" direction
- **Color palette**: dark theme, based on deep blue/indigo tones with warm gold accents; avoid the common cyberpunk cyan-purple palette
- **Typography**: use Playfair Display or Cormorant Garamond for headings, Source Serif or Lora for body text, and monospaced fonts for data
- **Layout**: multi-column magazine-style composition, asymmetric grid, rich visual hierarchy

### Required Functional Modules

**1. Cover Hero Section**
- Magazine-style main title: "Academic Radar - Frontier Tracking"
- Keyword tag cloud (visualized display)
- Report metadata (date, issue number, paper count statistics)
- Core data dashboard (papers monitored, average score, top-publication ratio, number of hotspot directions)

**2. Hotspot Directions Section**
- One independent card for each hotspot direction
- Includes: direction name, paper count, heat progress bar, breakthrough point list, representative papers
- Supports click-to-expand/collapse for detailed content

**3. In-Depth Paper Analysis Section (core area)**
- One complete detailed display card per paper
- Each card must display: score dashboard (radar chart or donut chart), full bibliographic information, research background, methodological innovations, experiment results table, academic value
- Score radar charts must be drawn with Canvas or SVG (5 dimensions)
- Paper titles must be clickable
- Clear visual separation between cards

**4. Trend Analysis Section**
- Source distribution bar chart (drawn with SVG)
- Topic clustering bubble chart (drawn with SVG)
- Timeline-based publication distribution chart

**5. Topic Recommendations Section**
- Card-based presentation for three directions
- Includes feasibility score, innovation tags, and reference paper list

**6. Full-Text Search and Navigation**
- Fixed top navigation bar (anchor links to each section)
- Paper cards support keyword-highlighted search

### Technical Specifications
```html
- Use native HTML/CSS/JS with no external frameworks
- Load fonts from Google Fonts (Playfair Display, Source Serif 4)
- Draw all charts with pure SVG/Canvas, without external charting libraries
- Use CSS Grid + Flexbox for responsive multi-column layout
- Manage colors and spacing through CSS variables
- Smooth scrolling + entrance animations (Intersection Observer)
- Paper card collapse/expand interactions
- Print style optimization (@media print)
```

### Data Population Requirements
- **All content must come from real search results**; do not fabricate papers
- Paper links must be real and accessible URLs
- Scoring values must be calculated according to the rules in Step 3
- Experimental result figures must come from the abstract or original paper

---

## Output Deliverables

1. **HTML poster file**: `academic-radar-poster.html`
   - Fully self-contained and can be opened directly in a browser
   - Includes in-depth analysis of all retrieved papers
   - All charts and interactive features work correctly

---

## Quality Checklist

After generation, verify the following items:

- [ ] All fields for every paper have been filled in (no "to be filled" placeholders)
- [ ] Score radar charts render correctly (5 dimensions, reasonable values)
- [ ] All paper links are real URLs (not fabricated)
- [ ] Experimental result data comes from real abstracts
- [ ] Navigation bar anchor links work correctly
- [ ] Search highlight functionality is usable
- [ ] Color palette matches the design direction (not cyberpunk cyan-purple)
- [ ] Overall visual quality meets the "high-end technology magazine" standard
- [ ] The file can be opened independently in a browser with no external dependency errors

---

## Appendix: Reference Keywords for Common Research Fields

| Field | Reference Keywords |
|------|-----------|
| Large language models | LLM, transformer, instruction tuning, RLHF, reasoning, chain-of-thought |
| Computer vision | diffusion model, ViT, object detection, 3D reconstruction, CLIP |
| Biomedicine | CRISPR, protein structure, drug discovery, genomics, single-cell |
| Materials science | battery, perovskite, catalyst, energy storage, 2D materials |
| High-energy physics | dark matter, black hole, quantum gravity, particle physics |
| Climate science | climate model, carbon capture, renewable energy, extreme weather |
