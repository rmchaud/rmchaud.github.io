# Stories of Design

My portfolio! Hi, I'm Riya Chaudhari, a Human Centered Design & Engineering master's student at the University of Washington. It brings together research, design, data, and digital fabrication projects as stories, each with its context, process, and what I learned.

**Live site:** https://rmchaud.github.io

## What's inside

- **About** and **Skills**, with links to the stories that show each skill
- **Stories**, newest first, including:
  - Digital Fabrication: laser cutting, 3D printing, and molding and casting projects from HCDE 533, plus personal makes
  - Maker's Notebook: an AI fabrication notebook built with Next.js and the Claude API ([code](https://github.com/rmchaud/makers-notebook))
  - Computational Concepts in HCDE, Forterra, Bay Area housing counter-visualization, the ORIS usability study, and more
- **Contact** links, including [LinkedIn](https://www.linkedin.com/in/riyachaudhari/)

## How it's built

The whole site is one self-contained file, `index.html`: plain HTML and CSS with a small script for the image lightbox. There's no build step and no framework.

- Images are embedded in the page as WebP data URIs, so the site needs no image folder.
- Fonts are Roboto Slab and Lato from Google Fonts.
- The page supports light and dark mode and respects reduced-motion settings.
- The Fibonacci-spiral artwork in the header, story banners, and footer is drawn in inline SVG.

## Updating the site

1. Edit `index.html`. Each story is an `<article class="story">` with an entry in the Stories list near the top of the page.
2. Commit to `main`. GitHub Pages republishes the site automatically, usually within a minute or two.
