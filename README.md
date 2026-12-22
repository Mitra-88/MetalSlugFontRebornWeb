# MetalSlugFontRebornWeb

Browser-only version of [MetalSlugFontReborn](https://github.com/Mitra-88/MetalSlugFontReborn). Built with Solid.js 1.9, Vite and Tailwind CSS in a Material 3 interface.

Live demo: https://metalslugfontrebornweb.mitra88dev.workers.dev/

This branch, `rewrite/solid-1.9-vite`, is the stable Solid 1.9 edition in plain JavaScript and is feature frozen. Active development continues in the [Solid 2 TypeScript repository](https://github.com/Mitra-88/MetalSlugFontRebornSolid2).

## Features

- Renders text to PNG on a canvas with five font variants, colors and scale. Unsupported characters are skipped and reported.
- Loads sprites lazily with timeouts and retries. Tests verify character support against the sprite files.
- Includes three palettes (Amber Forge, Verdant, Azure), each with light and dark schemes, and a sampling profiler for load, layout and draw times.
- Needs no router or server. The build is about 18 KB gzipped of JS and CSS.

## Setup

Requires Bun 1.5.0 or newer.

```
git clone https://github.com/Mitra-88/MetalSlugFontRebornWeb.git
cd MetalSlugFontRebornWeb
bun install
bun run dev      # development server
bun run build    # static build in dist/
bun run preview  # serve the build
bun run test     # self-checks
```

The build uses relative paths and works on GitHub Pages, Netlify, Cloudflare Workers, any static host, or inside a Tauri shell.

## License

[GNU General Public License v3.0](LICENSE).
