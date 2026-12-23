# kepekepe.dev

Farai Kepekepe's offer page for agencies: white-label AI agents, n8n workflows and full-stack builds. A static site hosted free on GitHub Pages.

## Ground rules

- Edit the HTML files directly. There is no build step and no framework. Committing to `main` publishes the site: the workflow in `.github/workflows/pages.yml` deploys it to GitHub Pages in about a minute.
- The page follows Alex Hormozi's landing-page rules: one offer, one form, three objections, proof. Anything that does not raise the share of qualified visitors who send a brief stays off the page.
- Copy is British English, with no em dashes. Make no claims that are not already on the page or in the testimonial.
- The owner is not a developer. Explain changes in plain words.

## Files

- `index.html`: the whole page. Styles and the page's script are inside it.
- `privacy/index.html` and `terms/index.html`: the legal pages linked from the footer. They are plain starting points, not legal advice.
- `img/`: the two portraits, each as `.avif` (used first) and `.webp` (fallback).
- `fonts/`: JetBrains Mono, used for small labels (OFL licence alongside). Body text uses the system's Verdana.

## Where things are in index.html

1. Microsoft Clarity visitor analytics: between `CLARITY:START` and `CLARITY:END` in the head. The privacy page mentions it; remove both together.
2. Hero: headline, sub-headline and the two-step form (`id="apply"`). Briefs go to farai@kepekepe.dev through FormSubmit (formsubmit.co); the very first message triggers a confirmation email that must be clicked once.
3. Hero picture: `.stage`, a drawn workflow of a real delivered build. The script at the end draws the connecting lines from wherever the boxes sit, so boxes can move without redrawing anything.
4. The three objections: `.objections`, most common first.
5. Proof: Girish Ramjuttun's testimonial and three build cards with walkthrough videos.
6. Closing call to action and the footer. The footer year fills itself in (`.js-year`).

## Motion

Blocks with `reveal` fade up once as they scroll into view. The hero layers (`data-depth`) drift with the mouse and with scrolling, and the main button breathes. All motion switches off for visitors whose device asks for reduced motion.

## Checking a change

Serve the folder locally (`python3 -m http.server`) and take Playwright screenshots at 1440 and 390 pixels wide.
