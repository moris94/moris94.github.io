# moris94.github.io

Official sites for iPhone apps by Ryo Morishita, published with GitHub Pages at https://moris94.github.io/.

- TaskBit — `/taskbit/en/`, `/taskbit/ja/`
- GeoAlbum — `/geoalbum/en/`, `/geoalbum/ja/`
- Study Focus (勉強集中) — `/studyfocus/en/`, `/studyfocus/ja/`
- Kaeroute (カエルート) — `/kaeroute/ja/`, `/kaeroute/en/`

```sh
python3 site/build.py      # writes dist/
python3 site/validate.py   # SEO and link checks
```

Pushing to `main` builds, validates and deploys with GitHub Actions (`.github/workflows/pages.yml`).
Docs: `docs/website/` (app facts and sources, design concept, operations).

## iPhone app guides

- [GeoAlbum — Add Photos From Repeat Visits to an Existing Apple Photos Album](site/public/geoalbum-guide-en.md) · [Illustrated guide](https://moris94.github.io/geoalbum/en/guides/organize-photos-by-place/)
- [Study Focus — Block Social Apps While Studying and Reblock Them After Breaks](site/public/studyfocus-guide-en.md) · [Illustrated guide](https://moris94.github.io/studyfocus/en/guides/sns-break-focus-timer/)
- [TaskBit — Earn Coins for Completing To-Dos and Furnish a Room on iPhone](site/public/taskbit-guide-en.md) · [Illustrated guide](https://moris94.github.io/taskbit/en/guides/tasks-grow-room/)
- [Kaeroute — 步行返家路線準備：離線地圖與 A4 PDF 列印](site/public/kaeroute-guide-zh-TW.md) · [圖解指南](https://moris94.github.io/kaeroute/zh-TW/guides/prepare-walking-route/)

## Practical resources

- [Walking-home preparation checklist (Japanese, printable)](https://moris94.github.io/kaeroute/ja/checklist/)
- [Save and print a walking route with Kaeroute](https://moris94.github.io/kaeroute/ja/guides/prepare-walking-route/)
- [Organize photos by place with GeoAlbum](https://moris94.github.io/geoalbum/ja/guides/organize-photos-by-place/)
- [Reusable reply and prompt templates with ClipNote](https://moris94.github.io/clipnote/ja/)
