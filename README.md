# chohh7391.github.io

Personal research homepage of Hyunho Cho. A single static page (`index.html`, `style.css`, `assets/`) with no build step.
Live at https://chohh7391.github.io/.

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

Opening `index.html` directly in a browser also works. All asset paths are relative.

## Publishing

GitHub Pages serves the root of the `main` branch. Commit to `main` and push; the site rebuilds in a minute or two.
`.nojekyll` turns off Jekyll processing so the files are served as they are.

## Files

- `index.html`: the page. Items not yet available (photo, CV, Google Scholar, FIRe DOI and arXiv) are HTML comments marked `later:`.
- `style.css`: styles, with a single-column layout below 640 px.
- `assets/fire-thumb.jpg`: crop of FIRe paper Fig. 1, from the FIRe project page (https://rcilab.khu.ac.kr/FIRe/).
- `assets/chem-thumb.jpg`: crop of a video still from the chemistry project page (https://rcilab.khu.ac.kr/auto_chem/).

## Credits

The layout is adapted from Jon Barron's website (https://github.com/jonbarron/jonbarron.github.io), with a link back in the page footer.
