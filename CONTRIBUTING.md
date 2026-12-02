# Contributing a template

Thank you! A template here is available to every promptpaint user. Their AI finds it by its **code** (for example `OFR-003`).

## The easy way: from promptpaint

1. Make a design in promptpaint that you like.
2. Tell the AI: **"share this design with the community"**.
3. The AI cleans the design (general texts, no names, phones, emails or prices of yours), chooses a category,
   sectors and tags, gives it the next free code, runs the same checks as this repository, and opens a pull request
   with your GitHub account (`gh auth login --web` the first time).
4. The checks run on the pull request. The maintainer reviews and merges it. After the merge, the template is in the
   index and on the [gallery page](https://molidestroyer.github.io/promptpaint-gallery/) in about one minute.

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
| No JavaScript, no `on…=` attributes, only `https:` and `data:` addresses | |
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
