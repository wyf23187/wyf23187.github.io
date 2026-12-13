# wyf23187.github.io

Personal website of Yanbo Wang: <https://wyf23187.github.io/>

Plain static site with no build step. GitHub Pages serves the `main` branch root as is (`.nojekyll` turns Jekyll off).

## Files

- `index.html`: all page content (bio, publications, experience, honors, service)
- `assets/css/style.css`: styles, light and dark theme tokens at the top
- `assets/js/main.js`: theme toggle, scroll reveal, nav highlight, publication filter
- `assets/fonts/`: self-hosted Newsreader and Inter (SIL Open Font License, see the `OFL-*.txt` files)
- `images/portrait.jpg`, `images/pubs/`: resized images used on the page

## Editing

- Add a paper: copy one `<li class="pub ...">` block in `index.html`, set `data-first="true"` for first or co-first author papers, and update the two counts in the filter chips.
- Add a figure to a paper: put a JPEG about 720px wide in `images/pubs/`, add the `has-fig` class and a `pub-fig` link as in the existing entries.

## Preview locally

```bash
python3 -m http.server 4173
```

Then open <http://127.0.0.1:4173/>.
