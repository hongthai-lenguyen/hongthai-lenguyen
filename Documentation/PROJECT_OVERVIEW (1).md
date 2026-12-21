# Project overview

**Project:** Academic research portfolio of HongThai LeNguyen
**Version:** 2.0 (redesign), 21 December 2026
**Target:** GitHub Pages, `https://hongthai-lenguyen.github.io/` (chosen 21 December 2026)

## Purpose

A professional homepage for PhD applications and research collaboration. It presents research as scientific case studies, keeps an accurate publication record, and hosts a separate long-form blog.

## Sources of content

All facts come from the CV files in `00_Personal_Information/CV`:

- `HongThai_LeNguyen_CV_2026-05.pdf` (most recent dated CV, used as the primary source)
- `HongThai_LeNguyen_CV.docx`
- `Le_Nguyen Hong Thai _CV` (Google Doc, application-style CV)
- The first version of this portfolio (kept in `Archive/previous_versions/`)

Since v6 the research content also draws on the project folders in `01-projects` (read only): `adapts-immune-profiling` (DMG-ADAPTS PhD description and proposal), `equine-early-pregnancy` (project home and the CD3G T-cell validation slides) and `tb-candida-convergence-atlas` (research framework).

The source files were read only. None were moved or edited. `CV/CV.pdf` is a copy of the 2026-05 PDF.

## Decisions on accuracy

| Topic | Decision | Action for you |
|---|---|---|
| BSc dates and GPA | The CVs disagree: 2018 and 8.59 in the .docx; 2019 and 8.5 in the 2026-05 PDF and the Google Doc. The site uses **2019 – 2023** and **8.5/10**. | Confirm the correct values. |
| Author positions | Taken from the CV author lists: 2nd (Functional Plant Biology), 3rd (J Immunol), 5th (bioRxiv). | Check against the published articles. |
| Preprint | Labelled "Preprint · not peer reviewed" everywhere. | Update when it is accepted. |
| Ongoing projects | Only aims, design and methods are shown; no unpublished results beyond what the CV states. | Add findings after publication. |
| Three programmes (v6) | Meningitis, brain cancer and pregnancy are given equal weight. DMG-ADAPTS is labelled **planned PhD research** and describes the proposal only. The equine work is labelled **manuscript in preparation**; only the design is shown (matched pregnant and non-pregnant samples from 4 mares); unpublished findings and cell counts are left out. Your role is worded as bioinformatics collaborator. | Confirm the PhD start date. |
| Skills | Since v6, tools documented in your own equine project files (Harmony, MAST, MiloR, hdWGCNA, pySCENIC, CellChat, Monocle3, SoupX, Scrublet) are listed. PhD methods (MOFA+, GNNs, foundation models) are marked as next, not as current skills. Previously: only tools named in the CV are listed. Harmony, MAST, MiloR, CellChat, hdWGCNA, Snakemake, Linux, Bash, Git, Docker, HPC and spatial transcriptomics were requested but are **not** in the CV, so they are not listed as skills. | Add any you genuinely use (see `DESIGN_SYSTEM.md`, tags). |
| Blog articles | Written as starter articles in your name, on general methods, with real literature references. They do not report unpublished data. | Read, edit and approve each article before going live. |
| CV download | Not linked on the website, because every CV contains a phone number, an institutional email and referees' emails. | If you want a download, make a public CV without those details and add it as `Website/cv/CV.pdf`. |

## Private information excluded from the website

Phone number, OUCRU email, referees' names and emails, ID documents and transcripts. The website shows only the Outlook email, LinkedIn, ORCID and GitHub.

## Folder layout on Google Drive

```text
00_Personal_Information/Portfolio/   (Drive folder currently named "Porfolio")
├── Website/          GitHub repository contents (deploy this folder)
├── CV/               CV.pdf, a copy of the most recent CV (private, not on the website)
├── Documentation/    This file, DESIGN_SYSTEM, WEBSITE_STRUCTURE, DEPLOYMENT_GUIDE
├── Resources/        Source SVGs for images, diagrams and icons
└── Archive/previous_versions/   v1 single-page portfolio
```
