# GeoZarr status and plans

A 5-minute overview for the ESIP July 2026 session **"Cell-Based Spatiotemporal Data Standards: Where Conventions Support Each Other, Where They Diverge, and What We Should Work on Together"**. It covers the strategic reset to a profile over composable Zarr conventions, the v0.1 releases of `spatial`/`proj`/`multiscales`, the proposed OGC timeline, and coordination hooks for CF, STAC, and OGC API-EDR.

**Max Jones · Development Seed**

## Viewing the deck

The deck is a single self-contained file, `index.html`, built on [reveal.js](https://revealjs.com/) loaded from cdnjs. Open it in a browser, or serve it locally:

```bash
uv run python -m http.server 8000
# then visit http://localhost:8000/
```

Keyboard shortcuts: arrow keys to navigate, `S` for speaker view (every slide has speaker notes), `F` for fullscreen, `Esc` for the slide overview.

Note: the reveal.js assets and Google Fonts load from CDNs. Figures live in `_static/`. Everything else is embedded in the file.

## Editing

`index.html` is the source; there is no build step. All styling lives in one `<style>` block at the top of the file, organized as a small design system (CSS custom properties for the brand palette, plus reusable component classes: `.kicker`, `.band`, `.card`, `.chip`, `.cols`, `.ask`). Slide content is plain HTML `<section>` elements.

QR codes and figures live in `_static/`. Slide 3 shows `qr_charter_pr.png`, which links to the charter PR. Slide 6 shows `qr_geozarr_calendar.png`, which links to the GeoZarr events calendar.

## Publishing

Pushing to `main` publishes the deck via GitHub Pages using `.github/workflows/publish.yml`.

## References

- Revised SWG charter under public comment: [geozarr-spec PR #145](https://github.com/zarr-developers/geozarr-spec/pull/145)
- The v0.1 conventions: [spatial](https://github.com/zarr-conventions/spatial), [proj](https://github.com/zarr-conventions/proj), [multiscales](https://github.com/zarr-conventions/multiscales)
- [geozarr.org](https://geozarr.org)

## License

The slides are licensed under CC BY 4.0.
