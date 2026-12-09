# md-slides-template
[![Github Actions Badge][gh_actions_badge]][actions_url]
[![Github Issues Badge][gh_issues_badge]][issues_url]
[![Github Pages Badge][gh_pages_badge]][page_url]
[![Github Releases Badge][gh_releases_badge]][releases_url]
[![License Badge][gh_license_badge]](LICENSE)

**Is used to deliver [Marp][marp_url] presentations quickly.** When you push to your default branch this workflow will render your slides, create a [release][releases_url] and [deploy][deployments_url] your [page][page_url] automatically after a [one-time setup](#setup).

This template follows the `PITCHME.md` convention introduced by GitPitch.

> **GitPitch in a nutshell:** GitPitch was a service that turned any git repository containing a `PITCHME.md` file into an online slideshow — slides were written in plain markdown and versioned alongside your code. It was discontinued in 2021, but the idea lives on here: keep your deck in `pitchme.md`, push, and let Marp and GitHub Actions do the rest.

| GitPitch | Marp |
| --- | --- |
| `---` horizontal slide separator | `---` slide separator |
| `+++` vertical slide separator | not supported, slides are linear |
| `Note:` speaker notes | `<!-- html comments -->` speaker notes |
| `PITCHME.yaml` settings (theme, slide numbers, …) | front-matter [directives][marp_directives_url] in `pitchme.md` (`theme`, `paginate`, …) and an optional `.marprc.yml`, see [configure](#configure) |

## Instructions
1. Navigate to the main page of this template repository.
2. Above the file list, click **Use this template → Create a new repository**.

   ![Use this template](data/use-this-template.png)
3. Select the owner account and name your repository.
4. Click **Create repository**.

These steps will bootstrap your presentation using this template.

## Setup
GitHub Pages has to be enabled once per repository, otherwise the `pages` job fails:
1. Go to **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.

   ![Use GitHub Actions](data/use-github-actions.png)
3. Push a commit or re-run the workflow from the **Actions** tab (**md-slides → Run workflow**).

> [!NOTE]
> Repositories created from a template have GitHub Actions enabled by default. If yours doesn't (e.g. a fork or an organization policy), enable them under **Settings → Actions → General**. The workflow declares its own `permissions`, so the default read-only `GITHUB_TOKEN` setting can stay as it is, unless your organization restricts it.

## How it works
The `md-slides` workflow runs on every push to any branch, and manually via **Run workflow** (where you can pick the branch).

| Job | Runs on | Does |
| --- | --- | --- |
| `build` | every branch | renders `pitchme.md` to pdf, pptx, html and a png preview, and uploads them as the `slides` artifact |
| `releases` | default branch only | creates a release with the pdf and pptx attached |
| `pages` | default branch only | deploys the html slides to GitHub Pages, using the png as social preview image |

On any other branch the workflow stops after `build`: download the `slides` artifact from the run summary to review your changes before merging.

## Preview locally
Install the [Marp for VS Code][marp_vscode_url] extension for a live side-by-side preview, or use the Marp CLI (requires Node.js and a Chromium based browser):
```bash
npx @marp-team/marp-cli@latest --preview --watch pitchme.md
npx @marp-team/marp-cli@latest --pdf --allow-local-files pitchme.md
```

## Configure
Most settings belong to the deck itself, as front-matter [directives][marp_directives_url] at the top of `pitchme.md`:
```yaml
---
marp: true
theme: uncover          # default, gaia or uncover
paginate: true          # slide numbers
header: md-slides       # shown on every slide
footer: '@ivoputzer'
size: 16:9              # or 4:3
math: katex             # or mathjax
title: md-slides-template           # html title, pdf and pptx metadata
description: an example slide deck  # html meta and og description
author: Ivo von Putzer Reibegg
---
```

Settings for the Marp CLI itself go into an optional [`.marprc.yml`][marp_config_url] at the root of the repository, which is picked up both locally and by the workflow:
```yaml
allowLocalFiles: true   # embed local images in pdf, pptx and png
html: true              # allow raw html tags in markdown
themeSet: ./themes      # load custom theme css files, use them via `theme: <name>`
pdfNotes: true          # add speaker notes to the pdf as annotations
pdfOutlines: true       # add pdf bookmarks from slides and headings
bespoke:
  progress: true        # progress bar in the html slides
  transition: true      # slide transitions in the html slides
```

> [!NOTE]
> Command line options win over both: the workflow always sets the output format and file, and overrides `url` and `image` (the open graph preview) to match your GitHub Pages site. Avoid `pdf`, `pptx`, `output`, `server`, `watch` or `preview` in `.marprc.yml`, as they would clash with the workflow.

## Pull changes
Setup `upstream` to whatever name you want
```bash
git remote add upstream https://github.com/ivoputzer/md-slides-template.git
```

Merge changes from `upstream` into your own repository
```bash
git fetch --all
git checkout upstream/main .github/workflows/md-slides.yml
git commit -m "Merges upstream changes from ivoputzer/md-slides-template"
```

## Customize
1. Fork this repository.
2. Apply changes you want your template to implement.
3. Remember to update instructions.
4. Use your own template when creating new presentations 🎉

Eventually consider submitting a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) to improve this project 😉 It'd be very much appreciated!

## License
[0BSD](LICENSE): do whatever you want with it, no attribution required, so your presentations don't need to carry this license.

[gh_actions_badge]: https://img.shields.io/github/actions/workflow/status/ivoputzer/md-slides-template/md-slides.yml?branch=main&style=for-the-badge
[gh_issues_badge]: https://img.shields.io/github/issues/ivoputzer/md-slides-template?style=for-the-badge
[gh_pages_badge]: https://img.shields.io/static/v1?style=for-the-badge&label=pages&message=online&color=success
[gh_releases_badge]: https://img.shields.io/github/v/release/ivoputzer/md-slides-template?style=for-the-badge&label=releases
[gh_license_badge]: https://img.shields.io/github/license/ivoputzer/md-slides-template?style=for-the-badge
[page_url]: https://ivoputzer.github.io/md-slides-template
[actions_url]: https://github.com/ivoputzer/md-slides-template/actions/workflows/md-slides.yml
[issues_url]: https://github.com/ivoputzer/md-slides-template/issues
[releases_url]: https://github.com/ivoputzer/md-slides-template/releases
[deployments_url]: https://github.com/ivoputzer/md-slides-template/deployments
[marp_url]: https://marp.app
[marp_directives_url]: https://marpit.marp.app/directives
[marp_vscode_url]: https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode
[marp_config_url]: https://github.com/marp-team/marp-cli#configuration-file
