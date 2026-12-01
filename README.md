# Simengxu Qiao — Academic Homepage

Live site: https://joss0623.github.io/

This is the single maintained personal-homepage repository for **Simengxu Qiao (乔斯梦旭)**, a doctoral student in Control Science and Engineering at Zhejiang University. It consolidates the former separate profile README.

[Research and publications](https://joss0623.github.io/#publications) · [ORCID](https://orcid.org/0009-0007-3082-9708)

MechCast is the canonical public project repository for the former GreyFerm-LLM / VarBridge work. TTW follows its published Pattern Recognition article; EventTimeAlignment is submitted to WWW 2027 and under review.

## Maintain content

Edit `research.json` to update the biography, paper titles, venue/status, summaries, repository links, and display order. One paper maps to one project page and one GitHub repository. CAC is intentionally omitted. SCF uses the ICDE 2027 manuscript version. MechCast is in progress, targeting the KDD AI for Sciences Track, and has not been submitted.

```bash
python3 build.py
python3 -m http.server 8765
```

The generated `index.html` and `projects/*/index.html` are committed for buildless GitHub Pages hosting. Core page assets are local; GitHub star badges are provided by Shields.io. There are no analytics or external font dependencies. Paper links point to author manuscripts or publisher DOI pages. Do not add a publication status, author-contribution marker, or benchmark result without checking its source.

## Structure

- `research.json`: maintained content source.
- `build.py`: static page generator.
- `assets/`: styling, portrait, and method figures.
- `papers/`: available author manuscripts, published with the owner's authorization.
- `citations/`: DOI-resolved BibTeX for published papers.
- `projects/`: one generated landing page per paper.

## Attribution

Original layout and implementation by Simengxu Qiao's research portfolio maintenance. The owner provided https://livioni.github.io/, https://dai818.github.io/, and https://lifuguan.github.io/ as academic-homepage references; their source code and text were not copied. Paper figures and manuscripts retain their authors' rights.

## Repository archive policy

Only published or accepted paper repositories are marked as GitHub archives. Under-review and in-progress projects remain active. Duplicate development repositories are merged into the canonical project history before removal; their sources remain accessible through named legacy branches.
