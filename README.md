# sethgagnon-gwu.github.io

Personal academic website, built with [Jekyll](https://jekyllrb.com/) and the [Minima](https://github.com/jekyll/minima) theme (Observatory Log color/type overrides on top), hosted for free on GitHub Pages.

## How this works

Because this repo is named exactly `sethgagnon-gwu.github.io`, GitHub automatically builds it with Jekyll and publishes it at **https://sethgagnon-gwu.github.io/** on every push to `main` — no separate deploy step required. A build usually takes under a minute; check the "Actions" tab on GitHub if a page doesn't update after a push.

## Editing the site

- `index.md` — home / about page
- `research.md`, `publications.md`, `cv.md`, `contact.md` — the other nav pages
- `_config.yml` — site title, description, nav, social links
- `assets/images/` — put a profile photo here (e.g. `profile.jpg`) and reference it from `index.md`
- `assets/CV.pdf` — put your CV PDF here (linked from `cv.md`)
- `assets/main.scss` — the theme: colors, fonts, masthead/footer styling. This is the file minima's asset pipeline actually compiles to `/assets/main.css` — don't rename it or move it elsewhere, that's the one path Jekyll looks for.
- `_includes/head.html`, `_includes/header.html`, `_includes/footer.html` — override the theme's default head/header/footer (Jekyll uses a site's own `_includes/` file over the theme's when both exist with the same name)

Pages are written in Markdown with a small YAML header (the `---` block) — you don't need to know HTML to edit content.

## Previewing locally (optional)

You don't need this to publish — GitHub builds it for you. But if you want to preview changes before pushing:

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Enabling GitHub Pages (one-time)

After the first push, go to the repo on GitHub → **Settings → Pages**, and under "Build and deployment" set Source to **Deploy from a branch**, branch **main**, folder **/(root)**. Save. The site will be live at the URL above within a minute or two.
