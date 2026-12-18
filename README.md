# Saif Akkari — Portfolio

Portfolio of **Saif Akkari**: AI Engineer · ML Engineer · Data Scientist.

**Live site:** [saif1005.github.io/portfolio_saif](https://saif1005.github.io/portfolio_saif)

## Content

- Hero: positioning, key figures, downloadable resume
- Expertise: AI Engineering, ML Engineering, Data Science, research mindset
- Experience: Onrtech, GermlineIQ (freelance), SOMA-I (Sotipapier), REDCAD
- Projects: case studies (GermlineIQ, SOMA-I) and projects filterable by discipline
- Method, tech stack, education, languages, contact

## Structure

```
portfolio_saif/
├── index.html            # Single page
├── css/styles.css        # Design system (dark theme, Geist / Instrument Serif)
├── js/main.js            # Navigation, scroll reveal, project filters, copy email
├── CV_Saif_Akkari.pdf    # Resume (generated from cv/cv.html)
├── cv/
│   ├── cv.html           # Resume source (A4, one page)
│   └── fonts/            # Inter (static TTF, embedded in the PDF)
└── saif_photo.jpg
```

## Resume

The PDF is generated from `cv/cv.html` with headless Chrome / Chromium:

```bash
chromium --headless=new --no-pdf-header-footer \
  --print-to-pdf=CV_Saif_Akkari.pdf cv/cv.html
```

Check that the PDF still fits on one page after each change.

## Deployment

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
No build step: plain HTML, CSS and JavaScript.

## License

© 2026 Saif Akkari. All rights reserved.
