# Superdog Maps

A static website for exploring Tribal Wars maps across English-language worlds. Visitors can browse player and tribe rankings, compare recent village gains and losses, and open full-size maps from each world’s gallery.

[Open the live site](https://superdogmaps.com/) · [World registry](https://github.com/mitchellmos/tribalwars-config) · [Map generator](https://github.com/mitchellmos/tribalwars-map)

[![Example tribe map for Tribal Wars World 156](https://raw.githubusercontent.com/mitchellmos/maps-website/80fba6b8f85707d3f7c712483935a5c3c90b8f11/maps/en156/topTribes.png)](https://superdogmaps.com/)

## How it works

- The [world registry](https://raw.githubusercontent.com/mitchellmos/tribalwars-config/main/worlds.json) supplies the English world list. The build validates the registry before changing generated files.
- The [map generator](https://github.com/mitchellmos/tribalwars-map) publishes PNGs under `maps/<world-id>/`. Its deployment workflow tests and rebuilds this site before committing the images and generated pages together.
- Node.js combines HTML templates, world data, and image metadata into static pages and JSON. The browser uses plain JavaScript and CSS for world navigation, map previews, and the full-size image viewer.

When a world leaves the registry, the build removes its generated page, metadata, and image directory. Update the registry for world additions, renames, and retirements.

## Run locally

To browse the committed site, use Python 3.

```bash
git clone https://github.com/mitchellmos/maps-website.git
cd maps-website
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/).

To test and regenerate the site, use Node.js 18 or later. The build fetches the live registry.

```bash
npm test
npm run build
```

| Path | Role |
| --- | --- |
| [`scripts/`](scripts/) | Registry validation, page generation, and map metadata generation. |
| [`templates/`](templates/) | Shared header, navigation, and footer. |
| [`maps/`](maps/) | Published map images and generated metadata. |
| [`test/`](test/) | Registry validation and build tests, including retired-world cleanup. |

## License

[MIT](LICENSE). Tribal Wars is a trademark of InnoGames GmbH.
