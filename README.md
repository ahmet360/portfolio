# Ahmet Elci — portfolio (IS117)

Plain HTML and CSS, with no build step. It's meant for GitHub Pages as the `portfolio` repository.

- `index.html`: the homepage. After [issue #1](https://github.com/ahmet360/portfolio/issues/1) it used Layout B (profile sidebar plus project list). After [issue #2](https://github.com/ahmet360/portfolio/issues/2) ("plain white theme") it has:
  - a charcoal and signal-orange palette with an "AE" monogram
  - Space Grotesk headings and a dotted blueprint texture
  - a dark hero that features the main project (Common Thread, with a screenshot)
  - every other project in a "More work" sidebar
- `images/common-thread-store.png`: screenshot of the store used in the hero
- `a.html`: Layout A (one page)
- `b.html`: redirects to `index.html` so old links still work
- `resume.html`: résumé draft
- `projects/common-thread.html`, `projects/group-business.html`, `projects/portfolio.html`: case-study articles. Each one is the URL submitted for its Canvas final.

Run locally: `python -m http.server 8000`, then open http://localhost:8000/.

Yellow `[FILL]` boxes mark facts only Ahmet can supply: real classmate tests, peer issues, LinkedIn, major and graduation year, and group details. Remove every one before publishing.
