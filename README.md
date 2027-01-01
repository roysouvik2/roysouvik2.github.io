# Souvik Roy — academic website

A fully static, responsive academic website prepared from the January 1, 2027 CV and the existing website archive. It requires no paid hosting, JavaScript framework, Jekyll installation or GitHub Actions workflow. The committed HTML is ready to publish on GitHub Pages.

## Preview locally

Apply the update to version 6 and open `index.html` in a browser. To preview through a local HTTP server, open Terminal in the extracted repository folder and run:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. The publication filters work from static HTML. No backend or external dependencies are required.

## Publish on GitHub Pages

1. Back up or commit any local changes. Use a separate branch for review, for example `website-redesign`.
2. For the version 7 update, extract the changed files into the root of your version 6 repository, preserving paths and replacing matching files. Keep all other files in place.
3. Review the changes and test locally. Confirm you are comfortable publishing the latest CV and all submitted manuscript entries; remove any nonpublic material before committing. Confirm the book announcement and all academic information.
4. Commit the changes. Merge to the branch currently configured under **Settings → Pages** (typically `master`, if that is still your current source). Set source to **Deploy from a branch**, the chosen branch, and `/(root)` if necessary. The included `.nojekyll` file allows plain static hosting.
5. Check the published site at `https://roysouvik2.github.io/` after GitHub reports a successful deployment. The previous Quantum.html and index2.html addresses use the GitHub Pages 404 fallback with JavaScript. Remove obsolete files from an older deployment when replacing the website, keeping your Git metadata and any personal changes.

For a local Git workflow (after copying the files onto a review branch):

```sh
git status
git add -A
git commit -m "Redesign academic website"
git push -u origin website-redesign
```

Merge the review branch only when satisfied. The existing live site is not changed by extracting or previewing this archive.

## Maintain the content

Edit the appropriate JSON file in `data/` and run `python3 tools/build.py` in the repository root, then commit the changed data and generated HTML. Python 3 standard library is sufficient. The homepage research summaries and selected-publication highlights are in `tools/build.py`. Numeric references in the build script use the suffix of each `journal-articles-N` ID. Preserve existing IDs when changing the order or status of publications so that links continue to work. The bibliography is rendered as HTML, with no runtime JSON fetch required.

- `data/publications.json`: bibliography (84 records including 53 journal articles and 14 submitted manuscripts, other publications and one provisional patent). Give each new record a unique ID; use appropriate year, category, status, tags and URL. Status and topic filters are generated automatically.
- `data/profile.json`: people, awards, contact details and portrait filename.
- `data/quantum.json`: quantum section under Research, project summaries, research objectives, conceptual workflow and quantum advantage evidence. The paper is accepted. The numerical conditioning values and conditional coherence-query bounds are from the manuscript, not claims of measured hardware speedup. Publication references use stable IDs from `data/publications.json`.
- `data/media.json`: news coverage cards, dates, outlets, descriptions and topic grouping.
- `data/news.json`: dated academic and research milestones (including separately labeled future talks).
- `data/grant_details.json`: short project names, descriptions, research section cross-links, and related journal references. Related papers are topical, not verified funding acknowledgments. Numeric references use the suffix of each stable journal article ID.
- Funding and news use plain text agency identifiers and original schematic illustrations; official logos and third-party press photos require appropriate permissions.
- `data/talks.json`, `courses.json`, `research_courses.json`, `awards.json`, `fellowships.json`, `professional_service.json`, `university_service.json`: other content.
- `assets/site/style.css`, `assets/site/site.js`: styling and interactions.
- `Souvik_CV.pdf`: current public CV (replace when updated). Change `updated` in `profile.json` and the dated references in `tools/build.py` as appropriate.

## Design and verification notes

- Research diagrams are original schematic graphics, not scientific results. The old portrait from the original website and typographic book preview are provisional; replace with an updated portrait, figures you can publicly share, and official cover when available.
- Funding metric is the full award amounts of eight accepted projects ($2,774,907), including collaborative awards. The declined fellowship is excluded. The journal article count includes the accepted quantum paper. The presentation count excludes the January 2027 scheduled presentation. Alumni placements reflect positions immediately after graduation, not verified current appointments.
- External links are carried over from the CV and original site; their present availability has not been independently verified. No live GitHub deployment has been performed.
- All linked downloads are included. The active styles and scripts are under `assets/site/`.
