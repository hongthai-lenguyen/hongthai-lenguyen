# Design system

Direction: minimalist scientific editorial. Serif headings, sans-serif interface text, restrained colour, thin rules, modest radii (8–12 px), light glass only on the hero panel and sticky header.

All tokens are CSS custom properties at the top of `Website/assets/css/main.css`. Change them there and every page follows.

## Colour

Two soft-contrast palettes with five surface layers each, so sections, cards and insets read as stacked layers rather than one flat colour. Tokens live in `main.css` (base) and `v6.css` (layers).

| Token | Light (warm parchment) | Dark (navy, Dracula-inspired) | Use |
|---|---|---|---|
| `--bg-sunk` | `#e9e0cb` | `#191c2b` | Insets: figure wells, fact boxes, chips |
| `--bg` | `#f3ecdc` | `#1e2233` | Page base (with soft colour vignettes) |
| `--layer-alt` | `#ece3cf` | `#23283b` | Alternating section base |
| `--bg-elev` | `#fbf7ee` | `#282d42` | Cards and panels (bottom of gradient) |
| `--layer-raised` | `#fffcf4` | `#30364f` | Top of card gradient, selected tabs |
| `--ink` | `#2b2a33` | `#e4e2ee` | Primary text (not pure black or white) |
| `--ink-2` | `#4a4855` | `#c3c1d4` | Body text |
| `--muted` | `#615d65` | `#9a99b4` | Secondary text (≥ 4.5:1 on every layer) |
| `--blue` | `#3a5d8c` | `#8db4ea` | Programme 01 · meningitis |
| `--purple` | `#6a55a0` | `#bba6ef` | Programme 02 · brain cancer, AI and models |
| `--amber` | `#7a5818` | `#e6c98d` | Programme 03 · pregnancy, "preprint" |
| `--teal` | `#2a6e6a` | `#84cfd6` | Default accent, BSL-2 |
| `--rose` | `#8a4862` | `#eba3c0` | BSL-3, "in preparation" |
| `--green` | `#3f6a3d` | `#92d3a2` | Wet lab, "published" |

Depth: cards use a vertical gradient from `--layer-raised` to `--bg-elev`, a 1 px top highlight (`--edge-hi`), a bottom edge (`--edge-lo`) and a two-part shadow. Sections alternate between `--bg` and `--layer-alt` and carry a soft inner shadow at each seam; dividers blend the two tints.

Domain classes: `.d-infection`, `.d-brain`, `.d-repro`, `.d-methods` set `--c` for dots, tags, programme cards and case-study borders.

Theme: follows the system setting; the header button switches manually and remembers the choice (`localStorage`).

## Typography

- Headings: **Fraunces** (variable, optical sizing), weight 520–560, tight tracking, `text-wrap: balance`.
- Interface and body: **Inter**; paragraphs use `text-wrap: pretty`.
- Labels, eyebrows, code and data: **JetBrains Mono**.
- Loaded from Google Fonts with `display=swap`; if they cannot load, the system fallbacks (Georgia, system UI, Menlo) keep the layout intact.
- Fluid type scale tokens `--fs-xs` … `--fs-3xl` (ratio ≈ 1.25, 360–1280 px viewports).
- Blog articles use the serif face at ~1.1 rem with 1.75 line height and a 720 px reading column.

## Spacing and layout

- Content width `--maxw: 1120px`; reading width `--readw: 720px`; side gutter 16–32 px.
- Section padding 64–112 px; section header is a two-column grid (label | title) on desktop.

## Components (in `components.css`)

| Component | Class |
|---|---|
| Buttons | `.btn .btn-primary`, `.btn-ghost`, `.btn-link` |
| Tags | `.tag`, `.tag-domain .d-*` |
| Status | `.status-published`, `.status-preprint`, `.status-ongoing`, `.status-drafting` |
| Card | `.card`, `.card-hover`, `.glass` |
| Filters | `.filters[data-filter-for][data-filter-key]` + `.filter-btn[data-filter]` |
| Case study | `details.case` with `.case-facts` |
| Workflow diagram | `[data-workflow]` with ARIA tabs |
| Publication | `.pub-list > .pub` |
| Timeline | `.timeline > .tl-item` |
| Credentials | `.cred-grid > .cred` |
| Article | `.article-layout`, `.toc`, `.prose`, `.equation`, `pre[data-lang]` |

## Animated illustrations (`visuals.css`)

Four original SVG scenes, drawn for this site and generated as inline SVG so they follow the light/dark colour tokens:

| Scene | Shows | Used on |
|---|---|---|
| `synapse` | A cytotoxic T cell approaches a tumour cell, forms a contact (flash) and releases granules; the tumour cell shrinks and blebs | Home slider 01 |
| `phago` | A macrophage morphs its pseudopods (SMIL path animation) and engulfs rod-shaped mycobacteria into phagosomes | Home slider 02, TBM project page |
| `umap` | Grey, scattered cells settle into coloured, labelled immune clusters on a UMAP | Home slider 03, Flex and equine project pages, blog featured card |
| `wetlab` | A pipette loads a sample plate; a microfluidic chip pairs cells with barcoded beads in oil droplets | Home slider 03 |
| `terminal` | An R terminal types a Seurat pipeline line by line while a QC histogram grows | Home slider 04, metabolomics project page |

The hero background is a canvas of drifting immune cells (round, with receptors), bacteria (rods) and tumour cells (irregular, wobbling), linked by faint dashed contacts.

Showcase slider: ARIA tabs, autoplay every 8 s with a progress bar, pause button, previous/next, swipe on touch screens, pauses on hover and keyboard focus. Without JavaScript the slides scroll sideways.

Performance and accessibility: scenes pause when off screen; with reduced motion they show a still frame and the slider does not autoplay. Each SVG has a `<title>` describing the animation, and every scene carries the note that it is a schematic, not data.

Standalone copies with embedded styles are in `Resources/images/scene-*.svg` for slides or posters.

## Kinetic type and pointer effects (`enhance.css`, `interactions.js`)

- Hero name rises line by line; a terminal-style "typer" cycles short commands that summarise the research (`scrna-seq --tissue CSF,PBMC`, `containment --level BSL-3` …).
- Section labels (eyebrows) decode from random code characters into text when they scroll into view.
- Cards, case studies, the slider and the omics lab have a pointer-following spotlight and glowing edge; primary buttons follow the pointer slightly (magnetic).
- Hero cells move away from the pointer.
- A marquee of tools runs under Skills and pauses on hover or focus.

## Omics lab (interactive figures)

Three SVG figures with simulated, seeded data, clearly labelled as such: (A) UMAP of seven immune populations with colour-by cell type or blood vs CSF, legend toggles and tooltips with canonical markers; (B) volcano plot with a live fold-change threshold slider and up/down counts; (C) marker dot plot. All work with keyboard (tabs with arrow keys) and stay readable without JavaScript.

## Section themes, animated backgrounds and dividers (`backgrounds.js`)

Every home-page section has its own tint (`--tint`) and an animated canvas background that matches its content:

| Background | Motion | Sections |
|---|---|---|
| `code` | Columns of code tokens drift upward | Experience, Skills, Code tile |
| `ai` | Layered neural network with signals travelling along edges | Omics lab, Contact, AI tile |
| `data` | Scrolling line series, rising bars, moving cursor | Research, Blog, Data tile |
| `lab` | Rising bubbles, rotating molecules, falling droplets | About, Education, Wet-lab tile |
| `dna` | Rotating double helix | Showcase, Publications |

Between sections, a divider blends the previous tint into the next one, with two waves moving in opposite directions, a falling "drip" on a central line and a **Next** button that links to the following section. A vertical section rail (screens ≥ 1280 px) shows every section, the current one and scroll progress.

"What I bring" (after the hero) presents four tiles, Code, AI-ready data, Data analysis and Wet lab, each with its own animated background and a link to the related section.

## Motion

- Reveal on scroll (fade and 14 px rise, staggered 80 ms), timeline progress line, hover lift on cards, slow node network in the hero, pulsing domain dots.
- All motion stops when the visitor's system asks for reduced motion; the hero network then draws once and stays still.

## Accessibility

Semantic landmarks, skip link, visible focus rings, ARIA states on filters (`aria-pressed`), menu (`aria-expanded`) and diagram tabs, live region counts after filtering, alt text on figures, colour contrast chosen for WCAG AA in both themes. Without JavaScript every section, project and article is still fully visible.

## Programmes, bench-to-model and new figures (v6, `v6.css`)

- **Programme cards** (`.prog`): three equal cards with an animated mini illustration, the question, clinical material, containment level, omics chips and dashed "AI" chips.
- **Toolkit matrix** (`.matrix`): rows are omics layers and models, columns the three programmes; filled circle = in use, open circle = planned. Row and column highlight on hover.
- **Bench to model** (`#integration`): animated loop scene (`scenes.loop`) with a token travelling wet lab → dry lab → validation, an 8-stage tab strip and BSL-2 / BSL-3 / clinical cards.
- **Omics lab D–G** (`omics.py`): spatial niches (switch niche / T-cell / myeloid signal), TCR clonotypes by compartment with shared clones outlined, multi-omics factor heatmap (MOFA-style), and a longitudinal predictor whose simulated AUROC rises as more sampling days are included. All simulated and labelled as such.
- **Showcase slide 6** (`scenes.integrate`): omics layers → encoder network → latent space → forecast curve.
