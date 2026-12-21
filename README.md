# research_homepage

Personal research homepage for Hyunho Cho. One static page (`index.html` + `style.css` + `assets/`), no build step, ready for GitHub Pages.
Not deployed; no remote until approved.

## Local preview

```sh
cd <this directory>
python3 -m http.server 8000
# open http://localhost:8000/
```

Opening `index.html` directly in a browser also works.

## Files

- `index.html`: the page
- `style.css`: styles (serif body, sans-serif headings; mobile layout below 600 px)
- `assets/fire-tasks.jpg`: FIRe paper Fig. 1 (three tasks), resized to 1100 px wide
- `assets/fire-overview.jpg`: FIRe paper Fig. 2 (overview), resized to 1400 px wide
  - Both come from the published FIRe project page images (copy in `~/brain/scratch/lab/fire-src/images/`).

## Placeholders still on the page

Yellow-highlighted text on the page marks everything below. Remove or fill before publishing.

Personal details ([TODO]):
- Email
- CV link
- Google Scholar
- GitHub profile
- Photo

To check ([확인 필요]):
- Degree program (MS / PhD / integrated) and whether to name the advisor. "Graduate student" comes from the IEEE member grade on the FIRe paper.
- FIRe DOI. The final PDF only has the placeholder `10.1109/LRA.2027.XXXXXXX`.
- FIRe arXiv link. None found in the sources.
- LLM-guided chemistry experiments: no record exists. The section holds only a heading and a placeholder.

Not marked on the page but worth a look:
- `https://rcilab.khu.ac.kr/` is assumed to be the lab home page (the FIRe page is hosted under it).
- The one-line research summary under the name was written from the projects listed on the page.
- TRuCE and agent controller switching are unpublished. Descriptions are topic-level only, with no results or method details. Confirm wording before publishing.

## Sources

- FIRe title, authors, venue, abstract numbers: final paper (`https://rcilab.khu.ac.kr/FIRe/paper.pdf`) and project page `https://rcilab.khu.ac.kr/FIRe/`.
- Acceptance date (2026-12-18): `~/brain/areas/fire.md`.
