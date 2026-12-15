# Calvin Kwong's website

Source for <https://calvinK587.github.io>, built with Jekyll from the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT license, see `LICENSE`).

## Run it locally

Requires Ruby 3.3 with Bundler, and Node.js.

```bash
bundle install
npm install
npm run build:js
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## Deploy

Pushing to `main` runs `.github/workflows/jekyll.yml`, which builds the site and publishes it to GitHub Pages.
In the repository, set **Settings → Pages → Source** to **GitHub Actions**.

## Where to edit

| What | File |
| --- | --- |
| Name, contact, sidebar | `_config.yml` |
| Home page | `_pages/about.md` |
| Projects | `_pages/projects.md` |
| CV page | `_pages/cv.md` |
| Resume PDF | `files/Calvin_Kwong_Resume.pdf` |
