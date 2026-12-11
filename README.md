# Fuse Bead & DMC Cross-Stitch Color Palettes (JSON & CSV)

Open, clean, developer-ready color palettes for **Perler**, **Artkal C (2.6mm)**, **Mard**, **Hama**, **IKEA Pyssla**, and **489 DMC Embroidery Floss** shades — with normalized `code`, `name`, `hex`, `r`, `g`, and `b` values.

Maintained by **[DIY Patterns](https://diypatterns.com)** — a free browser studio for 2D/3D fuse bead models and DMC cross-stitch charts.

---

## Included Datasets

| Brand / System | Category | Colors | JSON | CSV | Online Matcher |
| :--- | :--- | ---: | :--- | :--- | :--- |
| **Perler** | 5mm Midi Fuse Beads | 42 | [`data/perler.json`](data/perler.json) | [`data/perler.csv`](data/perler.csv) | [Perler Color Matcher](https://diypatterns.com/tools/bead-matcher) |
| **Artkal C** | 2.6mm Mini Fuse Beads | 31 | [`data/artkal-c.json`](data/artkal-c.json) | [`data/artkal-c.csv`](data/artkal-c.csv) | [Artkal Color Converter](https://diypatterns.com/tools/bead-color-converter) |
| **Mard** | 2.6mm Mini Fuse Beads | 31 | [`data/mard.json`](data/mard.json) | [`data/mard.csv`](data/mard.csv) | [Mard Palette Matcher](https://diypatterns.com/tools/bead-matcher) |
| **Hama** | 5mm Midi Fuse Beads | 25 | [`data/hama.json`](data/hama.json) | [`data/hama.csv`](data/hama.csv) | [Hama Brand Guide](https://diypatterns.com/guides/fuse-bead-brands) |
| **IKEA Pyssla** | 5mm Fuse Beads | 18 | [`data/ikea-pyssla.json`](data/ikea-pyssla.json) | [`data/ikea-pyssla.csv`](data/ikea-pyssla.csv) | [IKEA Pyssla Patterns](https://diypatterns.com/tools/ikea-pyssla-patterns) |
| **DMC Floss** | 6-Strand Embroidery Floss | 489 | [`data/dmc-floss.json`](data/dmc-floss.json) | [`data/dmc-floss.csv`](data/dmc-floss.csv) | [DMC Floss Matcher](https://diypatterns.com/tools/floss-matcher) |

---

## Schema

Every JSON file is an array of objects:

```json
{
  "code": "310",
  "name": "Black",
  "hex": "#000000",
  "r": 0,
  "g": 0,
  "b": 0
}
```

Every CSV file uses standard RFC 4180 headers:

```csv
code,name,hex,r,g,b
310,Black,#000000,0,0,0
```

---

## Quick Usage (JavaScript / Python)

### JavaScript — Find Nearest Color (Weighted Redmean Distance)

```js
import dmc from './data/dmc-floss.json' with { type: 'json' }

function nearestColor(r, g, b, palette) {
  let best = palette[0]
  let bestDist = Infinity
  for (const c of palette) {
    const rmean = (r + c.r) / 2
    const dr = r - c.r, dg = g - c.g, db = b - c.b
    const dist = (2 + rmean / 256) * dr * dr + 4 * dg * dg + (2 + (255 - rmean) / 256) * db * db
    if (dist < bestDist) { bestDist = dist; best = c }
  }
  return best
}

console.log(nearestColor(227, 29, 66, dmc))
```

### Python — Load with `csv`

```python
import csv

with open("data/perler.csv", newline="", encoding="utf-8") as f:
    perler_colors = list(csv.DictReader(f))
print(f"Loaded {len(perler_colors)} Perler colors")
```

---

## Free Interactive Browser Tools

If you'd rather convert photos or build 3D models without writing code:
- **[3D Fuse Bead Pattern Studio (No Signup)](https://diypatterns.com/tools/image-to-beads)** — Image-to-beads, 3D exploded views, 1:1 printable PDFs (5mm & 2.6mm), and 60fps showcase video export
- **[Bead Brand Color Converter](https://diypatterns.com/tools/bead-color-converter)** — Convert between Perler, Artkal, Hama, Mard, and IKEA Pyssla
- **[DMC Cross-Stitch Pattern Maker & Fabric Calculator](https://diypatterns.com/tools/cross-stitch-editor)** — 489 DMC floss colors, symbol PDF charts, and Aida sizing
- **[Fuse Bead Brand Comparison Guide](https://diypatterns.com/guides/fuse-bead-brands)** — Melting temperatures, bead sizes, and brand mixing tips

---

## License

MIT License — free for personal, academic, and commercial craft tools.
