# research_homepage

Personal research homepage for Hyunho Cho. One static page (`index.html` + `style.css` + `assets/`), no build step.
Live at https://chohh7391.github.io/ (repository `chohh7391/chohh7391.github.io`, branch `main`, root).

## Local preview

```sh
cd <this directory>
python3 -m http.server 8000
# open http://localhost:8000/
```

Opening `index.html` directly in a browser also works. All asset paths are relative.

## Publishing to GitHub Pages

This repository is the GitHub Pages user site. Pages serves the root of the `main` branch.
To update the live page, commit to `main` and run `git push origin main`. The site rebuilds in a minute or two.

`.nojekyll` is included so GitHub Pages serves the files as they are, without a Jekyll build.

## Files

- `index.html`: the page
- `style.css`: styles (serif body, sans-serif headings; mobile layout below 600 px)
- `.nojekyll`: turns off Jekyll processing on GitHub Pages
- `assets/fire-tasks.jpg`: FIRe paper Fig. 1 (three tasks), resized to 1100 px wide
- `assets/fire-overview.jpg`: FIRe paper Fig. 2 (overview), resized to 1400 px wide
  - Both come from the published FIRe project page.

## Items to add later

Nothing is shown on the page for these. Each has an HTML comment marked `later:` in `index.html` where it goes.

- CV link
- Google Scholar
- Photo (`assets/photo.jpg`; the header layout already handles it)
- FIRe DOI and arXiv links (the final PDF only has the placeholder `10.1109/LRA.2027.XXXXXXX`)

Worth a look later:
- TRuCE and agent controller switching are unpublished. Descriptions are topic-level only.
- Chemistry paper status is "Submitted to IEEE Access, 2026", copied from the public project page. Update it when the decision comes.

## Sources

- FIRe: final paper (`https://rcilab.khu.ac.kr/FIRe/paper.pdf`) and project page `https://rcilab.khu.ac.kr/FIRe/`.
- Chemistry paper: manuscript text and the public project page `https://rcilab.khu.ac.kr/auto_chem/`. No result numbers or figures from the manuscript are used.
