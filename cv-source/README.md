# CV source

`cv.tex` is a self-contained LaTeX CV template — no exotic packages, just things that ship with any standard TeX distribution (including MacTeX). It's pre-populated with placeholder text in `[brackets]` matching your fields (X-ray astronomy, PWNe, Chandra) so you can see the layout, then swap in your real details.

## Compiling

```bash
cd ~/Documents/GitHub/sethgagnon-gwu.github.io/cv-source
pdflatex cv.tex
```

This produces `cv.pdf`. Run it again if you add cross-references (not needed for the current template).

## Customizing

- **Color**: change the single `\definecolor{accent}{HTML}{2A6F97}` line near the top — it's already matched to your website's accent color.
- **Entries** (Education, Positions, etc.): each uses `\cventry{dates}{title}{organization}{location}` followed by an optional bulleted `cvitems` block for details.
- **Publications**: currently a plain numbered list — fine for a normal-length CV. If your list gets long, consider generating it from an ADS BibTeX export with `natbib`/`bibtex` instead of hand-editing.

## Publishing to the site

Once you're happy with it, copy the compiled PDF into `assets/CV.pdf` (overwriting the placeholder there) and commit/push — `cv.md` already links to that path.
