# The Map of CS

An interactive, three-level map of computer science: **12 fields, 67 subfields, 263 specialisms**.
No papers, authors, venues, or rankings — just the territory.

**Live:** https://alvi-uiu.github.io/The-Map-of-CS/

The page is a standalone static site with no runtime dependencies and no network calls. Fonts,
styles, scripts, and data are all local.

## Using the map

- Start at the full sheet. **Fields** are the large territories.
- **Zoom** or click a field to reveal its **subfields**; open a subfield to reveal its **specialisms**.
- Click any region for a short note: what it is, what it asks, what it connects to.
- **Search** by name or alias (`NLP`, `cybersecurity`, `quantum`), or use the **Index** for the full list.
- **Home** returns to the full map at any time.
- Deep links work, e.g. `#ml/reinforcement-learning/offline-rl`.

Area is not importance: denser fields simply hold more specialisms. This is a navigational
sketch, not a definitive taxonomy.

## Repository

```
index.html                  the map page
assets/css/atlas.css        styles
assets/js/atlas.js          map engine
assets/js/atlas-data.js     generated taxonomy + geometry
assets/fonts/               Inter (with its own licence)
assets/images/              mark and favicon
tools/atlas/taxonomy.py     taxonomy source
tools/atlas/details_*.txt   fit lines and questions for every subfield/specialism
tools/atlas/build.py        validator and geometry builder
```

## Rebuilding

The generated data is committed, so the site works without a build step. To edit the map:

```bash
python3 -m pip install -r requirements.txt
# edit tools/atlas/taxonomy.py and tools/atlas/details_*.txt
python3 tools/atlas/build.py
```

The build validates every subfield and specialism (names, ids, gloss, fit line, two questions)
and rewrites `assets/js/atlas-data.js`. See `tools/atlas/README.md` for the authoring format.

## Deploying

The repository is a standard GitHub Pages project site: deploy the `main` branch from the
repository root. `.nojekyll` keeps the asset paths untouched.

## Credit

Map and code © 2026 Riasad Alvi. The bundled Inter font is covered by its own licence in
`assets/fonts/LICENSE-Inter.txt`.
