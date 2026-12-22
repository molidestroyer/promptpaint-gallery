# Contributing a template

Thank you! A template here is available to every promptpaint user. Their AI finds it by its **code** (for example `OFR-003`).

## The easy way: from the promptpaint editor (nothing to install)

1. Open your design in the promptpaint editor, tab **Share** → **Publish to the gallery**.
   You see your design next to what goes out: your texts, photos and brand colors never leave your computer.
2. Give it a name, a kind and a sector. With a free [GitHub account](https://github.com/signup), write your user name
   and press **Prepare my template**. A folder opens with the template, its thumbnail and the next free code,
   checked with the same rules as this repository.
3. Press **Open the upload page** (if GitHub asks, press *Fork this repository*) and drag the whole folder onto the page.
4. Press the green button at the bottom, then *Create pull request*.

The checks run on the pull request. The maintainer reviews and merges it. After the merge, the template is in the
index and on the [gallery page](https://molidestroyer.github.io/promptpaint-gallery/) in about one minute.
Guide with pictures: <https://molidestroyer.github.io/promptpaint/#share-template>.

## Or ask your AI

In the same window, **Copy the message for Claude** and paste it in your chat (or just say
**"share this design with the community"**). The AI uses `share_component`: with the GitHub CLI signed in
(`gh auth login --web`) it opens the pull request for you; without it, it prepares the folder and walks you through
the steps above, one at a time.

## The manual way

Add one folder:

```
components/<category>/<id>/
  manifest.json    see schema/manifest.schema.json
  template.html    HTML and CSS only
  thumb.jpg        240-480 px wide, max 300 KB, the template with its example texts
```

| Rule | Example |
|---|---|
| The folder is the category of the manifest | `components/offer/…` for `"category": "offer"` |
| The id is lowercase with `-` and ends with the format | `price-tag-4x5`, `menu-board-9x16` |
| The code is the 3 letters of the category + the next free number | `OFR-012` (`node bin/promptpaint.js gallery next-code ../promptpaint-gallery offer` in a promptpaint clone) |
| A code is never reused, also after a template is removed | |
| Tags and sectors come from `taxonomy.json` | `"sectors": ["food"]` |
| `author` is your GitHub user name, `version` starts at `1.0.0`, `license` is `MIT` | |
| No JavaScript, no `on…=` attributes. Only Google Fonts can load from the internet; pictures come in image fields, never `https://site.com/{{title}}` | |
| No personal data: names, phones, emails, local paths, client brands | |
| Titles are elastic: `font-size: calc(110px * var(--pp-fit-title, 1))` | |
| Use the brand variables: `var(--pp-accent)`, `var(--pp-text)`, `var(--pp-bg)`… | |
| Give each movable part `data-layer-id` and `data-layer-name` | |

Check before you open the pull request (in a clone of promptpaint):

```bash
node bin/promptpaint.js gallery lint ../promptpaint-gallery --changed ../promptpaint-gallery/components/offer/price-tag-4x5
node bin/promptpaint.js check ../promptpaint-gallery/components/offer/price-tag-4x5
```

`check` renders the template with a 2-word and a 10-word title, on a light and a dark brand. A cut text, a part that goes
out of the image, an overlap or a part under the app buttons fails.

## One pull request = one kind of change

- **Templates:** only files in `components/`. One or more templates.
- **Taxonomy or packs:** only `taxonomy.json` or `collections/`. For example a new tag or a new sector. Explain why.

The checks refuse a pull request that mixes them, or that changes other files.

## Updating a template

Change the files, keep the code and the id, and increase `version` (`1.0.0` → `1.0.1` for a fix, `1.1.0` for a new field).
Never remove a field that people use: add a new one.

## Removing a template

Open an issue. The code stays reserved, so that nothing old points to another template.
