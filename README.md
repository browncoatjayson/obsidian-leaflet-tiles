# obsidian-leaflet-tiles

**Show your Obsidian Leaflet maps on your published Quartz website.**

If you use the [Obsidian **Leaflet** plugin](https://github.com/javalent/obsidian-leaflet) to put an
interactive map in a note, you've probably noticed that when you publish your vault with
[Quartz](https://quartz.jzhao.xyz/), the map just shows up as a block of code text instead of a map.
This plugin fixes that: it makes your ` ```leaflet ` map render as a real, pannable, zoomable map on
the site — the same map your readers would see in Obsidian.

> **Status: beta.** The map rendering is solid. Markers are experimental (see below). This is an
> attempt at the long-standing Quartz request [issue #325](https://github.com/jackyzha0/quartz/issues/325)
> — feedback very welcome.

---

## New to this? Start here

A few terms, in plain English:

- **Quartz** is a free tool that turns a folder of notes into a website you can host for free (e.g.
  GitHub Pages). If you "publish your Obsidian vault with Quartz," that's what you're doing.
- **Obsidian Leaflet** is the Obsidian plugin that draws interactive maps inside your notes.
- **This plugin** is the missing bridge between the two — it teaches Quartz how to draw those maps.

You don't need to understand how Quartz works internally to use this. You add one entry to a config
file and rebuild your site.

---

## What you need

1. A **Quartz v5** site (the version configured with `quartz.config.yaml`).
2. The **Obsidian Leaflet** plugin, with a working map in a note.
3. **A tiled map.** Your ` ```leaflet ` block must use a `tileServer:` with `{z}/{x}/{-y}`-style tiles
   and `crs: simple`. Example:

   ````
   ```leaflet
   id: my-map
   crs: simple
   tileServer: https://example.com/tiles/{z}/{x}/{-y}.png
   bounds: [[0, 0], [152, 220]]
   minZoom: 3
   maxZoom: 8
   ```
   ````

   > **Not using tiles?** If your map is a single image (an `image:` instead of a `tileServer:`), you
   > don't need this plugin — use the [quartz-leaflet-bases](https://github.com/quartz-community/quartz-leaflet-bases-plugin)
   > plugin instead, which is built for single-image maps.

---

## Install

In your Quartz site's **`quartz.config.yaml`**, find the `plugins:` list and add:

```yaml
  - source: github:browncoatjayson/obsidian-leaflet-tiles
    enabled: true
    order: 35
```

Then rebuild your site:

```bash
npx quartz build
```

The first build will take a little longer while Quartz downloads and builds the plugin — that's
normal and only happens once. After that, open the page with your map and you should see it render.

That's the whole core feature. Everything below is optional.

---

## Markers (experimental)

The plugin can also show the **markers** (pins) you've placed on your Obsidian map, link them to the
notes they point at, and let visitors search and filter them. This part is rougher than the map —
read the caveats.

### 1. Make your markers visible to the build

Obsidian Leaflet stores its markers in `.obsidian/plugins/obsidian-leaflet-plugin/data.json`. Most
setups gitignore the whole `.obsidian/` folder, so that file never reaches your published site. You
need to let git track **just that one file**. In your site's root `.gitignore`, replace the line
that ignores `.obsidian` with this (adjust the path if your vault isn't in `content/`):

```gitignore
/content/.obsidian/*
!/content/.obsidian/plugins/
/content/.obsidian/plugins/*
!/content/.obsidian/plugins/obsidian-leaflet-plugin/
/content/.obsidian/plugins/obsidian-leaflet-plugin/*
!/content/.obsidian/plugins/obsidian-leaflet-plugin/data.json
```

Then commit `data.json`. (Git can't un-ignore a file inside an ignored folder directly, which is why
each level is opened up one at a time.)

### 2. Calibrate marker positions ⚠️ (the rough edge)

Obsidian stores marker coordinates in a geographic (lat/long) frame that has to be mapped onto your
tile grid. **The values bundled with this plugin are specific to the author's map and will not place
your markers correctly.** Until a per-map calibration tool is packaged, getting markers to land on
the right spot on *your* map requires deriving your own transform. If you need this, please open an
issue — prioritising a calibration tool depends on demand. For now, treat the **map** as the
finished feature and markers as a preview.

You set your values with the `markerTransform` option (see Options).

### 3. Filtering and search

If markers are placed, the site adds:

- A **search box** — type a pin's name to jump to it.
- A **type filter** — define **Marker Types** in Obsidian Leaflet's settings (Settings → Leaflet →
  *Additional Map Markers*), give each a colour, and assign them to your pins (the *Bulk Edit
  Markers* button is the fast way). The site then shows a toggle per type. Pins are coloured by type.
  No types defined? No filter — that's fine.

---

## Options

Set these under the plugin entry in `quartz.config.yaml` (`options:`):

| Option | Default | Description |
|---|---|---|
| `leafletCss` | unpkg Leaflet 1.9.4 | Override the Leaflet stylesheet URL. |
| `leafletJs` | unpkg Leaflet 1.9.4 | Override the Leaflet script URL. |
| `markerTransform` | (author's map) | `{ mode, A, B, C, D, E, F }` — the per-map marker calibration. See Markers above. |

---

## Known limitations (beta)

- **Marker calibration is manual and map-specific** — no automatic derivation yet. The map renders
  fine without it; only marker placement is affected.
- **Tile alignment is derived from your block's `bounds`.** This works for typical
  [gdal2tiles](https://gdal.org/programs/gdal2tiles.html)-style pyramids; unusual tilings may need
  tuning.
- **Single-image (non-tiled) maps are not supported** — use quartz-leaflet-bases.
- **Marker icons are coloured dots** using your Marker Type colours; the actual icon glyphs aren't
  replicated on the site yet.

## Credits & license

MIT licensed. Built on [Leaflet](https://leafletjs.com/); a companion to
[Obsidian Leaflet](https://github.com/javalent/obsidian-leaflet) by Jeremy Valentine.
