# Awesome Procreate [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **Procreate** resources, open-source file format libraries, free browser utilities, iPad RAM layer benchmarks, and independent brush creators for iPad illustrators.

## Contents

- [Official Resources](#official-resources)
- [File Formats & Open-Source Libraries](#file-formats--open-source-libraries)
- [Free In-Browser Utilities](#free-in-browser-utilities)
- [iPad RAM & Max Layer Benchmarks (2026)](#ipad-ram--max-layer-benchmarks-2026)
- [Color Palette Tools](#color-palette-tools)
- [Independent Brush Creators & Learning](#independent-brush-creators--learning)
- [Communities](#communities)

---

## Official Resources

- [Procreate Handbook](https://help.procreate.com/procreate/handbook) — Complete official manual covering Brush Studio, Animation Assist, ColorDrop, and gestures.
- [Procreate Folio](https://folio.procreate.com/) — Official community forum for free user-shared brushes, palettes, and technical discussions.
- [Procreate Education](https://education.procreate.com/) — Official beginner tutorials and classroom curricula.

---

## File Formats & Open-Source Libraries

Procreate uses documented and ZIP-based archive formats that developers can inspect and generate programmatically:

- **`.swatches`** — Standard ZIP archive containing a single `Swatches.json` file with HSB/HSV color arrays (30 slots in a 3×10 grid, `null` for spacer slots) and color profile metadata.
- **`.brushset` / `.brush`** — ZIP archive containing `brushset.plist` plus per-brush folders with `Brush.archive` (binary plist), `Shape.png`, `Grain.png`, and `QuickLook/Thumbnail.png`.
- [procreate-swatches-js](https://github.com/jjjjjj12210/procreate-swatches-js) — Zero-dependency JS/TS encoder & parser for Procreate 5+ `.swatches` files (HEX, RGB, Coolors URLs → `.swatches` ZIP, works in Node.js and browsers).

---

## Free In-Browser Utilities

Client-side utilities that run locally in the browser with no signup and no server uploads:

- [Brusher Procreate Canvas Size & Layer Calculator](https://www.brusher.art/tools/canvas-size-calculator/) — Exact pixels, print DPI, 3 mm bleed and max Procreate layers across 3 GB–16 GB iPad RAM tiers.
  - [Procreate Layer Limit Calculator (by iPad Model)](https://www.brusher.art/tools/procreate-layer-limit-calculator/) — Side-by-side layer comparison + 6 ways to unlock more layers.
  - [Procreate DPI & Print Size Calculator](https://www.brusher.art/tools/procreate-dpi-print-calculator/) — A4, A3, US Letter, stickers & posters at 300 DPI with 3 mm bleed.
  - [Instagram, TikTok & Webtoon Canvas Calculator](https://www.brusher.art/tools/procreate-canvas-size-social-webtoon/) — Exact 2026 ratios and 2× crisp export sizes.
- [Brusher .brushset Viewer & Contact Sheet Maker](https://www.brusher.art/tools/brushset-viewer/) — Inspect `.brushset` / `.brush` strokes, shapes and grains on Mac, Windows or iPhone and export clean PNG contact sheets.
- [Brusher .brushset → .abr Converter](https://www.brusher.art/tools/brushset-to-abr/) — Convert Procreate brush shapes into `.abr` v6 files for Photoshop and Clip Studio Paint.
- [Brusher .abr → Procreate Fixer](https://www.brusher.art/tools/abr-to-procreate/) — Extract clean brush tips when complex Photoshop `.abr` brushes flatten on native Procreate import.
- [Brusher Stamp Brush Maker](https://www.brusher.art/tools/stamp-brush-maker/) — Convert any PNG, JPG, or scan into a ready `.brush` stamp file.

---

## iPad RAM & Max Layer Benchmarks (2026)

Procreate keeps active layers uncompressed in RAM, so **RAM capacity** (not the M-series CPU) determines your layer ceiling (sRGB IEC61966-2.1, Procreate 5.3+ with Increased Memory Limit):

| iPad RAM Tier | Example Models | 3000 × 3000 px | A4 (300 DPI) | 4000 × 4000 px |
|---|---|---:|---:|---:|
| **16 GB RAM** | iPad Pro M1 / M2 / M4 / M5 (1 TB & 2 TB) | ~204 | ~211 | ~114 |
| **12 GB RAM** | iPad Pro M5 (256 / 512 GB), iPad Air M4 | ~145 | ~150 | ~81 |
| **8 GB RAM** | iPad Pro M1–M4 (256 / 512 GB), iPad Air M1–M3, iPad mini (A17 Pro) | ~100 | ~103 | ~56 |
| **6 GB RAM** | iPad Pro 2018 / 2020, iPad 11th gen (A16) | ~70 | ~72 | ~39 |
| **4 GB RAM** | iPad 10th gen, iPad Air 4, iPad mini 6 | ~55 | ~56 | ~30 |
| **3 GB RAM** | iPad 7th / 8th / 9th gen, iPad Air 3, iPad mini 5 | ~28 | ~28 | ~15 |

*(Display P3 uses ~5% more memory per layer; CMYK uses ~15% more.)*

---

## Color Palette Tools

- [Brusher Procreate Color Palette Generator](https://www.brusher.art/tools/palette-generator/) — Extract colors from photos or paste Coolors URLs, HEX, or RGB to export ready `.swatches` files with spacer slots.
- [Coolors](https://coolors.co/) — Fast color scheme generator (paste any Coolors palette URL directly into `.swatches` tools).
- [Adobe Color](https://color.adobe.com/) — Color wheel harmonies, contrast checker, and theme extraction.
- [Color Hunt](https://colorhunt.co/) — Curated community color palettes for illustration and design.

---

## Independent Brush Creators & Learning

- [Jingsketch](https://jingsketch.gumroad.com/) — Popular sketching, ink, and rendering brushes (including the free Basic 10 set).
- [Devin Elle Kurtz (Tamberella)](https://dekurts.gumroad.com/) — Free environment, foliage, fur, cloud, and rake brush packs.
- [Bardot Brush](https://bardotbrush.com/) — Procreate illustration tutorials, brush sets, and daily drawing prompts.
- [Freya Courses](https://freya.courses/) — Structured Procreate painting courses and brush guides.
- [True Grit Texture Supply](https://www.truegrittexturesupply.com/) — Halftone, distress, risograph, and print-texture brushes.
- [Art with Flo](https://artwithflo.com/) — Step-by-step beginner Procreate tutorials and follow-along projects.
- [Brusher Free Procreate Brushes](https://www.brusher.art/procreate/free-brushes/) — Studio free `.brushset` packs plus 67 curated free indie packs with real stroke previews.

---

## Communities

- [r/ProCreate](https://www.reddit.com/r/ProCreate/) — Active Reddit community for Procreate tips, brush recommendations, and troubleshooting.
- [r/iPad](https://www.reddit.com/r/ipad/) — Hardware, Apple Pencil, and iPad RAM buying advice.

## Contributing

Pull requests for genuinely useful free tools, open-source Procreate libraries, format documentation, and quality community resources are welcome.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
