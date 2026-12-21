# research_homepage

Personal research homepage for Hyunho Cho. One static page (`index.html` + `style.css` + `assets/`), no build step.
Target: GitHub Pages user site `https://chohh7391.github.io/`.
Not deployed; no remote until approved.

## Local preview

```sh
cd <this directory>
python3 -m http.server 8000
# open http://localhost:8000/
```

Opening `index.html` directly in a browser also works. All asset paths are relative.

## Publishing to GitHub Pages (after approval only)

A user site is served from a repository named exactly `chohh7391.github.io`, from the root of its default branch.

1. On GitHub, create a public repository named `chohh7391.github.io` (empty, no README).
2. From this directory:
   ```sh
   git remote add origin git@github.com:chohh7391/chohh7391.github.io.git
   git push -u origin feature/homepage-draft:main
   ```
3. In the repository settings, under Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute or two the page is at `https://chohh7391.github.io/`.

`.nojekyll` is included so GitHub Pages serves the files as they are, without a Jekyll build.

## Files

- `index.html`: the page
- `style.css`: styles (serif body, sans-serif headings; mobile layout below 600 px)
- `.nojekyll`: turns off Jekyll processing on GitHub Pages
- `assets/fire-tasks.jpg`: FIRe paper Fig. 1 (three tasks), resized to 1100 px wide
- `assets/fire-overview.jpg`: FIRe paper Fig. 2 (overview), resized to 1400 px wide
  - Both come from the published FIRe project page images (copy in `~/brain/scratch/lab/fire-src/images/`).

## Placeholders still on the page

Yellow-highlighted text on the page marks everything below. Remove or fill before publishing.

Personal details ([TODO]):
- CV link
- Google Scholar
- Photo

To check ([확인 필요]):
- FIRe DOI. The final PDF only has the placeholder `10.1109/LRA.2027.XXXXXXX`.
- FIRe arXiv link. None found in the sources.
- Chemistry paper: Hyunho Cho's specific role beyond "equal contribution". The manuscript only states that Pak and Cho contributed equally.

Not marked on the page but worth a look:
- The one-line research summary under the name was written from the projects listed on the page.
- TRuCE and agent controller switching are unpublished. Descriptions are topic-level only, with no results or method details. Confirm wording before publishing.
- Chemistry paper status: the page says "Submitted to IEEE Access, 2026", copied from the public project page. Update it when the decision comes.
- The advisor name links to the RCI Lab people page (`https://rcilab.khu.ac.kr/people/`), which lists Prof. Sanghyun Kim. There is no separate personal page in the sources.

## Sources

- FIRe title, authors, venue, abstract numbers: final paper (`https://rcilab.khu.ac.kr/FIRe/paper.pdf`) and project page `https://rcilab.khu.ac.kr/FIRe/`.
- FIRe acceptance date (2026-12-18): `~/brain/areas/fire.md`.
- Chemistry paper title, authors, equal contribution, summary: revised manuscript in `~/Downloads/submission.zip` (`submission/latex/manuscript.tex`, abstract and contributions list). Status "Submitted to IEEE Access, 2026": public project page `https://rcilab.khu.ac.kr/auto_chem/`. No result numbers or figures from the manuscript are used.
- Degree, advisor, email, GitHub: provided by Hyunho Cho (2026-12-21).
- Lab home `https://rcilab.khu.ac.kr/`: page title is "RCI Lab | Robot Control and Intelligence Laboratory".
