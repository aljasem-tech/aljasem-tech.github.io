# aljasem-tech.github.io

Personal website of Khaldoun Aljasem, plus the product pages for Mergebee and Azan Times.
Plain HTML and CSS without a build step. Every push to `main` deploys to GitHub Pages.

- `index.html`, `style.css`: homepage. German texts are in the `de` object at the end of `index.html`;
  its keys must match the English text exactly, so change both together.
- `mergebee*.html`, `azan-times-privacy.html`: product and privacy pages. All Mergebee pages share `mergebee.css`; the bar at
  the top is repeated in each page, so change it in all of them. German and English versions must be changed together.
- `student-pdf-generator*.html`: redirects from the old Mergebee addresses.
