# UI.DOC

UI.DOC is a static HTML5 and CSS3 school project I built in GitHub Codespaces. There is no JavaScript, no CSS framework, and no external font library in this repo. Instead, the site uses plain HTML and one shared stylesheet (`styles.css`) to document how its own layout and code work.

Since the Google Form does not support putting links, here is the GitHub repository: https://github.com/itsucloudy/UI.DOC

## Project Structure

```text
project-root/
├── index.html
├── styles.css
├── README.md
└── pages/
    ├── mechanics.html
    ├── structure.html
    └── legals.html
```

## Pages and Stylesheet

- `index.html` is the landing screen. On desktop, it locks to `100dvh` with Flexbox and hides vertical scrolling, pairing the intro text and two action buttons with a clickable `.hero-card` wrapped in a single `<a>` tag.
- `pages/mechanics.html` walks through how the CSS behaves in practice: switching between the locked `.stationary-viewport` home page and scrollable `.subpage` views, spacing the top nav with Flexbox, styling the active `aria-current="page"` link, building the 2-column CSS Grid and the pure-CSS 65/35 bar, handling relative paths between the root and `pages/`, and stacking the layout under `768px`.
- `pages/structure.html` maps out the directory layout, the shared `header` / `main` / `footer` landmarks, the `1200px` vs. `740px` container limits, the top-to-bottom rule order inside `styles.css`, all 11 `:root` color tokens, and the system font stacks.
- `pages/legals.html` breaks down the 65% / 35% authorship split with a CSS-only bar and states the zero-dependency scope of the project.
- `styles.css` holds every token, reset, layout rule, component style, and mobile override shared across all four pages.

## How It Was Built

I understand how every file, selector, and layout rule in this project works. If you check the commit history under *Activity*, you can trace how the site came together piece by piece rather than being blindly "vibe coded" in one prompt.

### My Part (65%)

I looked at an early AI layout reference to get a direction, then rebuilt the site myself by eye instead of copying generated code straight into the editor. I only looked back when I hit a bug I could not figure out alone. I planned the four pages, set up the `pages/` folder, and wrote the core rules in `styles.css` (the `100dvh` home lock, Flexbox layout, button and card hover states, and `:root` colors). I also tested the site in the browser, fixed broken links and spacing issues, and replaced an earlier test form with `legals.html`.

### AI's Part (35%)

AI helped with the early visual reference, repetitive HTML boilerplate, file naming, and first drafts of the page text. It also helped catch a few relative path mistakes between the root folder and `pages/` and put together the `.split-bar` markup. At the end, I used AI to polish and organize the finished repo without rewriting the core code: matching the written explanations to the actual CSS, cleaning up the wording and this README, and adding small stylesheet fixes (`aria-current="page"` highlighting, block display on `.back-link`, inline code styling in `.page-lead`, and mobile hero padding and footer stacking).

## Viewing and Running Locally

To view the live site right away, open: https://itsucloudy.github.io/UI.DOC/

You can also reach the published site from GitHub by opening the repository **Settings**, going to *Pages*, and clicking *View Site*.

To run it locally, clone or download the folder and open `index.html` directly in your browser. Since everything is plain HTML and CSS, no build tool or backend is needed.
