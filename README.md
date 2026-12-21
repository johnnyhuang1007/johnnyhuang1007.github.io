# Yu-Hsiang Huang

Static academic homepage for Yu-Hsiang Huang (黃鈺翔), laid out in the style of [Jon Barron's template](https://github.com/jonbarron/jonbarron.github.io). The site is plain HTML and CSS at the repository root, so GitHub Pages can serve it with no build step.

## Preview locally

From this directory:

```bash
python3 -m http.server 8000
```

Then open http://127.0.0.1:8000/.

## GitHub Pages

The intended public address is https://johnnyhuang1007.github.io/.

1. Create a GitHub repository named `johnnyhuang1007.github.io` under the account `johnnyhuang1007`.
2. Push the `main` branch of this site to that repository. `index.html` must stay at the repository root.
3. In the repository settings, set Pages to deploy from the `main` branch and the root folder.

`.nojekyll` is included so GitHub Pages serves every file as-is.

## Files

| Path | Contents |
|---|---|
| `index.html` | Homepage |
| `stylesheet.css` | Layout and type |
| `images/profile.jpg` | Portrait (600×600), cropped from the canyon photo |
| `images/iccad26_framework.png` | ICCAD 2026 framework figure |
| `data/CV_YuHsiang_Huang.pdf` | Two-page CV, updated 20 Dec 2026 |
| `data/ICCAD26_paper_1133.pdf` | ICCAD 2026 paper |
| `fonts/noto-sans-tc-subset.ttf` | Three-glyph subset for 黃鈺翔 |

## Draft notes

- The portrait is a 600×600 crop and is shown at 210px on desktop (160px on a phone), so it stays sharp on high-DPI screens.
- The CV file is the 20 Dec 2026 two-page CV. It does not include a phone number, and it still predates the TSMC Ph.D. Scholarship.
- The DOI printed on the paper (`10.1145/3831252.3834159`) did not resolve on 18 Dec 2026. The page links the local PDF, and the BibTeX entry leaves the DOI out until ACM activates it.
- There is no Google Scholar link. A profile for this name was not verified.
- The 2023 ICCAD Contest award is listed as First Place (Domestic), matching the contest bullet on the CV. The public repository README says first place without that qualifier.
- Fall 2026 teaching for Introduction to EDA is listed without a teaching evaluation. The 5.0/5.0 and 4.67/5.0 scores are only for Spring 2025 and Fall 2025.
