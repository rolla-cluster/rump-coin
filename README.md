# rump-coin

## Red-thread graph

The graph data lives in `entities/index.json` and one `entities/<id>.json` file per entity. Each entity file stores its label, graph coordinates, image path, and outgoing connections. Connections refer to their other entity by `targetId`.

Serve the repository root over HTTP to load the JSON files (opening the HTML directly with `file://` is blocked by browser file-access rules). From this folder, run:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000/trump-red-thread-network.html>.

Each entity has a local image path. Entities without a sourced portrait use the shared stylized avatar at `images/entity-placeholder.svg`; replace the `"image"` value in that entity's JSON with a relative path to use another local image.

The US Government entity uses `images/us-government-building-columns.svg`, the Font Awesome Free 6.7.2 `building-columns` icon by Fonticons, Inc. (CC BY 4.0). Source: <https://github.com/FortAwesome/Font-Awesome/blob/6.x/svgs/solid/building-columns.svg>; license: <https://creativecommons.org/licenses/by/4.0/>. The SVG's embedded attribution is retained.

Donald Trump's image is the official White House photo by Shealah Craighead, dated October 6, 2017, held by the Library of Congress Prints and Photographs Division. The Library of Congress lists no known restrictions on publication. Source: <https://www.loc.gov/pictures/resource/ppbd.00608/>.