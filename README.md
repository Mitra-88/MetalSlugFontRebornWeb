# MetalSlugFontRebornWeb (legacy Flask)

Legacy web version of [MetalSlugFontReborn](https://github.com/Mitra-88/MetalSlugFontReborn). It uses Python, Flask and Pillow with vanilla HTML, CSS and JavaScript. This version is outdated and no longer maintained.

The [Solid 2 TypeScript edition](https://github.com/Mitra-88/MetalSlugFontRebornSolid2) replaces it: https://metalslugfontrebornweb.mitra88dev.workers.dev/

This branch is kept for reference and may be removed later.

## Run the legacy app

Requires Python 3.10+ and [uv](https://docs.astral.sh/uv/).

```
git clone -b legacy/flask https://github.com/Mitra-88/MetalSlugFontRebornWeb.git
cd MetalSlugFontRebornWeb
uv sync
uv run python src/app.py
```

The app runs at `http://localhost:5000`. It used [Flask](https://flask.palletsprojects.com/), [Pillow](https://pillow.readthedocs.io/) and PythonAnywhere.

## License

[GNU General Public License v3.0](LICENSE).
