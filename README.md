# promptpaint gallery

Free social media templates that the [promptpaint](https://github.com/molidestroyer/promptpaint) AI fills **in your brand**.
Search them on the **[gallery page](https://molidestroyer.github.io/promptpaint-gallery/)**, or ask your AI:
*"search the gallery for a price story"* or *"install OFR-009"*.

## How it is organized

```
components/<category>/<id>/     one template: manifest.json · template.html · thumb.jpg
taxonomy.json                   categories (with their code letters), sectors and allowed tags
collections/<pack>.json         curated packs: a name and a list of codes
schema/manifest.schema.json     the format of manifest.json
```

Every template has a short, stable **code**: 3 letters of its category and a number. The index
([index.json](https://molidestroyer.github.io/promptpaint-gallery/index.json)) resolves a code to its folder,
so the app and the AI know exactly where to go.

| Category | Code | Folder |
|---|---|---|
| Offers | `OFR-…` | `components/offer/` |
| Covers | `CVR-…` | `components/cover/` |
| Carousels | `CRS-…` | `components/carousel/` |
| Announcements | `ANN-…` | `components/announcement/` |
| Events | `EVT-…` | `components/event/` |
| Quotes | `QTE-…` | `components/quote/` |
| Real estate | `RES-…` | `components/real-estate/` |
| Food | `FOD-…` | `components/food/` |
| Tips | `EDU-…` | `components/education/` |
| Other | `OTH-…` | `components/other/` |

Packs: `starter` (all 28 first templates), `stories`, `prices`, `closings`.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). In short: in the promptpaint editor, tab **Share** → **Publish to the gallery**, and follow the steps (nothing to install). Or tell your AI *"share this design with the community"*.
Every pull request is checked automatically, with no AI and no secrets: folder and category, code, taxonomy, duplicates,
thumbnail, no JavaScript, no personal data, and real renders with a short and a long title on a light and a dark brand.
Labels per category are added automatically. The maintainer reviews and merges.

## Support

[☕ buymeacoffee.com/molidestroyer](https://buymeacoffee.com/molidestroyer)

## License

[MIT](LICENSE). Thumbnails use a free sample photo from Pexels (Pexels license) and example texts.
When you send a template, you agree to share it under the MIT license.
