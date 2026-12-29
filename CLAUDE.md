# kepekepe.dev

Farai Kepekepe's personal site. The one offer is the free Busywork Audit for business owners: they tell Farai how their business runs, and within a week he sends a plan with the 3 jobs a computer should be doing for them, the hours each one costs, and the fix for each. They can fix it themselves with the plan, or ask for the fixes to be built for them. A static site hosted free on GitHub Pages.

Copy rules from Farai: the simplest words possible, short first-principles sentences in Hormozi's style ("There are only 3 ways to grow a business"). The offer is king: every section answers one of three questions: what is offered, why it is valuable, what exactly will happen. Lead with outcomes, not with AI; AI is a supporting point, never the headline. Page order: problem and offer, why it pays, what it looks like, how it works, why listen to me, quick answers, close.

The site has two layers, on purpose:

1. For people: the home page. Visual first, very little text. Farai asked for this explicitly; keep it that way and put detail on the profile page instead.
2. For AI assistants and search engines: the profile page (`about/`), the notes (`notes/`), `llms.txt`, `robots.txt`, `sitemap.xml` and the structured data (JSON-LD, a block of machine-readable facts) in each page's head. AI tools that look for people read text, not pictures, so every fact a machine should know lives in plain text here.

## Ground rules

- Edit the HTML files directly. There is no build step and no framework. Committing to `main` publishes the site: the workflow in `.github/workflows/pages.yml` deploys it to GitHub Pages in about a minute.
- The page follows Alex Hormozi's landing-page rules: one offer (the free Busywork Audit), one form, three objections, proof. Anything that does not raise the share of the right visitors who ask for an audit stays off the page.
- Two numbers are promises Farai must be able to keep: "4 audits a month" and "plan within a week". They appear in the form box, How it works, the terms strip, the close, the profile page and `llms.txt`. Change them everywhere at once, and only when Farai says so.
- Who builds the fixes. Never name Build My System, buildmysystem.co, Build with Jeremy or Jeremy as the builder, as a party to the audit or as part of the offer, anywhere: the pages, the JSON-LD, `llms.txt`, privacy or terms. On the page, say "we" ("we build it for you"). In third-person text for machines, say the owner can "ask for the fixes to be built for them". Do not write "I build it for you": it reads as Farai selling services personally. The privacy page must stay honest that, if someone asks for a build, their details go to the team that quotes and builds it.
- Contract rules. Farai works for Build Suite LLC (trading as Build with Jeremy and Build My System) under a contractor agreement from 1 January 2027. This site must keep to these:
  1. Never name or hint at any Company client, and never show client data, client work, or screens or code from Build Suite or another Company system.
  2. His title is "engineering and delivery lead at Build My System" (from SOW-001). It may appear as a plain fact about his job (the eyebrow, the role card, the profile), never as the business behind the offer. Describe the relationship accurately and no further.
  3. Farai speaks only for himself. Keep the "views are my own" line in the footer, on the profile and notes pages, and in the terms.
  4. No link to buildmysystem.co, buildwithjeremy.com or any other of Jeremy's sites.
- Copy is British English, with no em dashes. Make no claims that are not already on the page or in the testimonial.
- The owner is not a developer. Explain changes in plain words.

## Files

- `index.html`: the home page. Styles and the page's own script are inside it.
- `js/scrollcraft.js`: the scroll effects engine (MIT licence, by Nate Herk, from github.com/nateherkai/scroll-craft), copied unchanged from the Sculpt Gym site. Do not edit.
- `about/index.html`: the full text profile, with an FAQ. The facts on it must match `llms.txt` and the JSON-LD on the home page; change all three together.
- `notes/`: short notes, one job and one fix each. `notes/index.html` lists them; `notes/_template/` is the page to copy for each new note (the steps are in a comment at the top of `notes/index.html`). Every video should get a note with its tidied transcript, so machines can read what the video says. Examples are rebuilt from scratch, never from client work.
- `llms.txt`: a short plain-text summary for AI assistants, with links to the main pages.
- `robots.txt` and `sitemap.xml`: tell crawlers, including AI ones, that they may read everything, and list the pages. Add each new note to the sitemap.
- `img/og.jpg`: the picture shown when the link is shared on LinkedIn, WhatsApp and similar.
- `privacy/index.html` and `terms/index.html`: the legal pages linked from the footer. They are plain starting points, not legal advice.
- `img/`: the two portraits and the University of Namibia award poster (`unam`), each as `.avif` (used first) and `.webp` (fallback).
- `fonts/`: JetBrains Mono, used for small labels (OFL licence alongside). Body text uses the system's Verdana.

## Where things are in index.html

1. Microsoft Clarity visitor analytics: between `CLARITY:START` and `CLARITY:END` in the head. The privacy page mentions it; remove both together.
2. Hero: the problem ("Your team wastes hours on work a computer can do."), the offer in one line, and the two-step audit form (`id="apply"`). Step 1 asks name and email; step 2 asks team size and what the business does and which jobs eat the week. Requests go to Farai's inbox through FormSubmit (formsubmit.co); the very first message triggers a confirmation email that must be clicked once. The header button and the closing button both say "Get my free audit".
3. Hero picture: `.stage`, a drawn workflow of one of Farai's own agents (not Company or client work), labelled in plain words. The script at the end draws the connecting lines from wherever the boxes sit.
4. Why it pays (`.ways`): the three ways to grow a business, with the third (keep more of every sale) marked "I help here".
5. What it looks like (`.ba`): a pinned scene. The page holds still while four jobs done by hand flip, one by one, to done for you. Each row has its own `--at` value, the point in the scroll where it flips.
6. How it works (`.get`): the three steps (You tell me, I find the busywork, You choose) and the terms strip (Free, The plan is yours to keep, No call needed, 4 audits a month).
7. Why listen to me (`.proof`): Farai's role card, the award poster with its gold "Early to AI" tag and caption, Girish Ramjuttun's review with the stars, and three build tiles (from before the Build Suite work) with walkthrough videos.
8. Quick answers (`.faq`): Is it really free? Why is it free? Do I need to be technical? Then the closing call to action, and the footer, which carries the "views are my own" line (`.own-views`). The footer year fills itself in (`.js-year`).

## Motion

The scrollcraft engine drives the scroll effects: `data-sc-in` fades a block up once, `data-sc-kinetic` builds a heading word by word, `data-sc-tilt` tilts a card towards the mouse, `data-sc-magnet` pulls the last button towards it, and the thin line at the top shows how far down the page you are. The hero layers (`data-depth`) drift with the mouse and with scrolling, and the main button breathes. All motion switches off for visitors whose device asks for reduced motion.

## Checking a change

Serve the folder locally (`python3 -m http.server`) and take Playwright screenshots at 1440 and 390 pixels wide. Check the JSON-LD still parses, there are no em dashes, and the hero headline lines fit the column at 1440 and 1024.
