---
marp: true
theme: uncover
class: invert
paginate: true
footer: md-slides-template
title: md-slides-template
description: This is an example slide deck created with md-slides-template
---

<style>
h1, h2 {
  color: #e879f9;
}
</style>

<!-- _paginate: skip -->
<!-- _footer: '' -->

![bg left](data/tunnel.webp)

# MD-SLIDES TEMPLATE

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/ivoputzer/md-slides-template/md-slides.yml?branch=main&style=for-the-badge) ![GitHub Pages](https://img.shields.io/static/v1?style=for-the-badge&label=pages&message=online&color=success) ![GitHub Releases](https://img.shields.io/github/v/release/ivoputzer/md-slides-template?style=for-the-badge&label=releases)

This slide deck is made with ❤️ using [marp](https://marp.app), [releases](https://github.com/ivoputzer/md-slides-template/releases), and [pages](https://github.com/ivoputzer/md-slides-template/deployments).

<!--
Speaker notes live in html comments like this one.
They show up in the presenter view and are exported as a txt file with every release.
-->

---

![bg right](data/keyboard.webp)

## write markdown

```md
# a slide

---

# another slide
```

<!-- slides are separated by three dashes -->

---

![bg right](data/stairs.webp)

## images

live in `data/` and are embedded in the pdf, pptx and html

<!-- prefer webp, it keeps the repository and the pages site light -->

---

![bg right grayscale contrast:1.1 brightness:0.9](data/stairs.webp)

## image filters

```md
![bg right grayscale](data/stairs.webp)
```

also `blur`, `sepia`, `hue-rotate`, `opacity`, …

---

## custom css

```html
<style>
h1, h2 {
  color: #e879f9;
}
</style>
```

<!-- a <style> tag anywhere in the deck applies to all slides, use <style scoped> for a single slide -->

---

![bg](data/typing.webp)

<!-- _class: invert lead -->
<!-- _footer: '' -->

# push to deploy 🚀

---

## download

[PITCHME.pdf](https://ivoputzer.github.io/md-slides-template/PITCHME.pdf) · [PITCHME.pptx](https://ivoputzer.github.io/md-slides-template/PITCHME.pptx) · [releases](https://github.com/ivoputzer/md-slides-template/releases)
