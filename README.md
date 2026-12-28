# Mohammad Hosseini — academic research website

A single-page academic website built with static HTML and CSS. The portrait was supplied by the owner.

Website: https://mohamad-hoseini.github.io/

## Update the site

- Edit the introduction, research summaries, publications and contact details in `docs/index.html`.
- Change typography, colors and mobile layout in `docs/styles.css`.
- Replace `docs/assets/Mohammad_Hosseini_CV.pdf` to update the downloadable CV without changing the links. Keep `docs/assets/Mohammad_Hosseini_CV_Public.pdf` synchronized for existing shared links.
- Publication posters live in `docs/assets/research/` as paired PDFs and WebP previews. Each publication's `paper-media` figure in `docs/index.html` links to the full PDF and offers a download. Add a separate Slides PDF link there when a final public slide deck is available; do not publish draft decks automatically. Thumbnail clicks open the PDF, hover/keyboard focus reveals the preview action, and download links remain visible on touch screens.
- Commit and push changes to `main`. GitHub Pages republishes the site automatically.

Use the CV as the source of truth and distinguish submitted work from accepted publications. The public PDF excludes the personal phone number. The ICLR 2027 intracranial EEG paper leads the conference publications, with its full author list, co-first markers, a short summary and the public arXiv link. The PDF preserves the current CV's publication titles, author markers and statuses. Personal CVs, editable CV sources and review files are not included in this repository.

The December 28, 2026 CV update uses the current December 27 blue-section master layout, including distributed training/data-pipeline skills and the ICLR 2027 arXiv link. Both CV download filenames contain the same two-page public PDF, with the personal phone number omitted. Preparation, validation and the public-PDF source are saved outside this public repository in `E:/code/academic_site_review/2026_12_28/`.

## Local preview

```powershell
python -m http.server 4388 --bind 127.0.0.1 --directory docs
```

Open http://127.0.0.1:4388/. Stop the server with Ctrl+C.

## Hosting

GitHub Pages is configured to deploy from branch `main`, folder `/docs`. Keep `docs/.nojekyll` so GitHub serves the static files directly. No build tools or package installation are required.

After updates, check the live page and CV download.
