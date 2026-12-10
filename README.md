# Box Rank

A minimal, black-and-white reference for the **current male world boxing champions** — all 18 weight divisions, five titles each: **WBA · WBC · WBO · IBF · The Ring**.

**Live site:** https://nattapongsindhu.github.io/box-rank/

![HTML](https://img.shields.io/badge/HTML-100%25-000000?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-100%25-000000?style=flat-square)
![No JavaScript](https://img.shields.io/badge/JavaScript-0%25-000000?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-000000?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-000000?style=flat-square)

## What it is

Nine static pages of hand-written HTML and a single stylesheet. No framework, no bundler, no JavaScript, no tracking. Black on white, hairline rules, one typeface.

- **Divisions** run heavyweight down to minimumweight, numbered 1–18 from the lightest class, each with its weight limit beneath the name: `4. Super flyweight` / `(115 lb/52.2 kg)`.
- **Columns** follow the sanctioning bodies: `WBA`, `WBC`, `WBO`, `IBF`, `The Ring`.
- **Secondary titles** (super, regular, interim, unified) sit under the primary champion in smaller type.
- **Records and reign dates** are in each name's tooltip.
- Responsive: the table becomes stacked, labelled rows under 760 px. Dark mode follows the OS setting while keeping the same black-and-white palette.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The rankings table |
| `about.html` | What the page is, data source and disclaimer |
| `cat.html` | Oleksandr Usyk profile and full fight record |
| `dog.html` | Isaac Cruz profile and full fight record |
| `fish.html` | David Morrell profile and full fight record |
| `horse.html` | Carlos Adames profile and full fight record |
| `snake.html` | Vergil Ortiz Jr. profile and full fight record |
| `tiger.html` | Sirayakorn Chamjaiharn profile, record and belt path |
| `wolf.html` | Thanongsak Simsri profile and full fight record |
| `assets/style.css` | All styling, including the mobile card layout |

## Data

Champion names, professional records and reign start dates come from the Wikipedia article [List of current world boxing champions](https://en.wikipedia.org/wiki/List_of_current_world_boxing_champions), current as of **2026-12-09**.

The site is static and does not update itself. Records are in the form `wins–losses–draws (no contests) (knockout wins)`; each figure is reproduced as published by Wikipedia.

The Cat, Dog, Fish, Horse, Snake, Tiger and Wolf tabs list fight-by-fight professional records from Wikipedia; the Wolf and Tiger pages also draw on WBA Asia. Rows marked **Projected** are belt-path estimates, not scheduled bouts or opponents.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

## Disclaimer

Unofficial project. Not affiliated with the WBA, WBC, WBO, IBF, The Ring or any promoter. Verify against the sanctioning bodies before relying on the data.

## License

[MIT](LICENSE)
