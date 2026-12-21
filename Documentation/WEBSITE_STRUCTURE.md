# Website structure

## Pages

| URL | File | Content |
|---|---|---|
| `/` | `index.html` | Hero (three programmes) · What I bring (clinical wet lab, multi-omics, AI and modelling, code) · Showcase slider (6 animated scenes) · 01 About · 02 Research (three equal programme cards, toolkit matrix, filterable projects) · 03 Bench to model (wet/dry loop, 8 stages, BSL-2/BSL-3/clinical) · 04 Omics lab (7 interactive figures A–G) · 05 Publications · 06 Experience · 07 Education & awards (incl. incoming PhD) · 08 Skills · 09 Blog preview · 10 Contact |
| `/projects/` | `projects/index.html` | Filterable project overview |
| `/projects/meningitis-host-response.html` | | Programme 01 · Host response in meningitis |
| `/projects/dmg-adapts-brain-cancer.html` | | Programme 02 · Immunity in paediatric brain cancer (planned PhD) |
| `/projects/tbm-single-cell-atlas.html` | | TBM single-cell atlas (published) |
| `/projects/flex-vs-fresh-benchmark.html` | | Fixed vs fresh benchmark (ongoing) |
| `/projects/tb-metabolic-handshake.html` | | Metabolomics × scRNA-seq framework (manuscript in preparation) |
| `/projects/equine-early-pregnancy.html` | | Programme 03 · Maternal immunity in early pregnancy (manuscript in preparation) |
| `/publications/` | `publications/index.html` | Full record, peer-reviewed vs preprints, filters by status and topic, copy-citation |
| `/blog/` | `blog/index.html` | Featured article, search, topic filters, all articles |
| `/blog/single-cell-transcriptomics.html` | | Single-cell RNA-seq of clinical samples starts before sequencing |
| `/blog/computational-immunology.html` | | From clusters to mechanisms in tuberculosis immunology |
| `/blog/bioinformatics-workflows.html` | | Reproducible bioinformatics workflows for small research groups |
| `/404.html` | | Not found |

## Navigation

- Home page: animated dividers with a **Next** link between every pair of sections, and a vertical section rail with progress on wide screens.

- Home page: sticky header with section links, active-section underline, scroll progress bar, mobile menu below 980 px, back-to-top button.
- Sub-pages: header links to Home, Research, Publications, Blog, Contact, with `aria-current` on the current section; breadcrumbs under the header.
- Projects and blog articles have previous/next links; articles also list related articles.
- The blog is independent: every article is a normal HTML file with its own URL and works without JavaScript.

## Information architecture rules

- Each fact appears in one main place. The home page shows short summaries and links to the detail page.
- Publications: home shows the list; `/publications/` adds contributions, filters and citations.
- Projects: home shows expandable summaries; project pages carry the full case study.

## Blog topic categories

Bioinformatics · Single-cell Genomics · Computational Immunology · Infectious Diseases · Data Science · Research Workflows · Methods and Tutorials (`data-cat` values: `bioinformatics singlecell immunology infectious datascience workflows methods`).

## JavaScript features (all optional)

| Feature | File |
|---|---|
| Theme toggle | `theme.js` |
| Menu, progress bar, active section, reveal, timeline line, back-to-top | `main.js` |
| Filters, search, workflow tabs, copy buttons, hero cells (pointer-reactive), slider, scene pausing, TOC highlight, kinetic type, spotlight and magnetic effects, omics lab | `interactions.js` |

## External resources

Google Fonts (Fraunces, Inter, JetBrains Mono) is the only external request. Everything else is local.

## SEO

Unique `<title>` and description per page, canonical URL, Open Graph and Twitter card tags, `og-image.png` (1200×630), `sitemap.xml`, `robots.txt`, favicon set. Article pages carry `article:published_time` and schema.org `BlogPosting` microdata.
