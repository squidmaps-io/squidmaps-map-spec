# Map

_Last updated December 23, 2026_

> A map is one JSON object, holding its own fields and its features.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `$schema` | `string` | No | The spec's JSON Schema, for editors and other tools to check the map against: "https://raw.githubusercontent.com/squidmaps-io/squidmaps-map-spec/main/schema/map.schema.json". Optional, and not kept with the map; exports include it. |
| `name` | `string` (1 to 100 characters) | Yes | Shown at the top of the map's page and in link previews. Its page's address is made from it. |
| `description` | `string` (at most 100000 characters) | Yes | Markdown, shown under the name in the panel over the published map. HTML is escaped. |
| `kind` | `MapKind` | No | What the map is: "map", features over a basemap, or "image", one picture (its only feature, an image) on a background color, for showing a map made elsewhere. An image map has no basemap, and the editor and map lists treat it as a picture. Left out, it's "map". |
| `basemap` | `Basemap or null` | Yes | The map under the features. Null shows none. |
| `background` | `Color or null` | No | A color filling the map behind everything, seen where there's no basemap, like around an image map's picture. Null, or left out, leaves it blank. |
| `extent` | `Extent` | Yes | Where the published map opens, and how far visitors can zoom and pan it. |
| `view` | `View or null` | Yes | Where the published map opens, unless its extent has initialBounds. Null until the map is first viewed in the editor; it then fits the features. |
| `legend` | `Legend or null` | Yes | A panel in the corner explaining the map's symbols. Null shows none. |
| `panel` | `Panel` | No, `{"visible":true,"featureList":false,"search":false}` | The panel over the published map, with its name and description: whether it's shown, and whether it lists and searches the features. Left out, it's shown, without either. |
| `controls` | `Controls` | No, `{"zoom":true,"fullscreen":false}` | Buttons over the published map, top right: zoom buttons and a fullscreen button. Left out, it has zoom buttons and no fullscreen button. |
| `features` | `array of Feature` | Yes | The map's features, top of the list first. Points (and text) are drawn above lines, areas and images; within each, features earlier in the list are drawn on top. |

## Image maps

A map with `"kind": "image"` is an [image map](https://squidmaps.io/docs/image-maps): one
picture to drag and zoom, rather than features over a basemap. It has no
basemap, a `background` color around the picture, and one
[image feature](https://squidmaps.io/docs/spec/features#feature-image). Its extent holds
visitors to the picture: `bounds` and `initialBounds` are the picture's. This one is 1,600 × 1,000 pixels.

```json
{
  "name": "Trail map",
  "description": "Drawn for the 2026 race.",
  "kind": "image",
  "basemap": null,
  "background": "#f4efe6",
  "extent": {
    "zoom": { "mode": "range", "min": 0, "max": 8 },
    "bounds": [-20, -12.402005, 20, 12.402005],
    "initialBounds": [-20, -12.402005, 20, 12.402005],
    "scrollZoom": true
  },
  "view": null,
  "legend": null,
  "features": [
    {
      "type": "Feature",
      "id": "picture",
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[-20, 12.402005], [20, 12.402005], [20, -12.402005], [-20, -12.402005], [-20, 12.402005]]]
      },
      "properties": {
        "name": "Trail map",
        "@feature-type": "image",
        "@image": { "…": "an image uploaded in the editor" }
      }
    }
  ]
}
```

Pictures are uploaded in the editor, so image maps are made there rather
than through the API or an AI assistant.

## Custom basemaps

A `"CUSTOM"` basemap names a [custom basemap](https://squidmaps.io/docs/custom-basemaps) saved
to the map owner's account by its `id`. A map can't use anyone else's. Its colors and layers aren't in the
map document. To carry them with it, add `customBasemap` beside the map's
other fields, with the basemap's definition. A map exported from the
editor has it, and so can a map sent to the
[ephemeral maps API](https://squidmaps.io/docs/api/ephemeral-maps#with-a-custom-basemap), or to
[one of your maps](https://squidmaps.io/docs/api/maps#with-a-custom-basemap), where it's saved to your account.

```json
{
  "name": "Blueprint",
  "description": "Starts from Dark: deep blue land, navy water, pale blue roads, and no buildings.",
  "base": "dark",
  "customizations": {
    "land": { "color": "#1C3D63" },
    "water": { "color": "#0F2742" },
    "parks": { "color": "#22507A" },
    "buildings": { "visible": false },
    "highways": { "color": "#BFE0FF" },
    "major_roads": { "color": "#8EC1F0" },
    "streets": { "color": "#4D7DAD" },
    "road_outlines": { "color": "#1C3D63" },
    "city_labels": { "color": "#DCEBFA" },
    "neighborhood_labels": { "color": "#9CC3E8" },
    "street_labels": { "color": "#9CC3E8" },
    "water_labels": { "color": "#6E9CC9" },
    "label_outlines": { "color": "#0F2742" }
  }
}
```

```json
{
  "name": "Harbor ferries",
  "basemap": { "type": "CUSTOM", "labelVisibility": false },
  "customBasemap": {
    "name": "Blueprint",
    "base": "dark",
    "customizations": {
      "land": { "color": "#0B2A55" },
      "water": { "color": "#061A38" },
      "buildings": { "visible": false },
      "streets": { "color": "#3A6EA5", "opacity": 0.6 }
    }
  },
  "features": []
}
```

| Field | What it is |
| --- | --- |
| `name` | What the basemap is called, up to 60 characters. Required. |
| `description` | What it's for, up to 500 characters. |
| `base` | The basemap it starts from: `streets`, `light`, `gray`, `dark` or `terrain`. Required. |
| `customizations` | What it changes, by control. Each control can have a `color` (`"#RRGGBB"`), an `opacity` from 0 to 1, and `visible`, as the table below says. Required, and can be `{}`. |

With `customBasemap`, the map's `basemap` can name the saved basemap by
its `id`, as an exported map does. It can also leave the `id` out, or
leave `basemap` out altogether, for a basemap that isn't saved yet. Either
way, `opacity` and `labelVisibility` stay on the map's `basemap`.

Customizations change the basemap they start from: anything you leave out
keeps its color in that basemap. Some controls do nothing on some basemaps,
which don't draw what they style:

| Control | What it styles | Can change | Does nothing on |
| --- | --- | --- | --- |
| `land` | Land | `color` |  |
| `water` | Water | `color`, `opacity` |  |
| `parks` | Parks and nature | `color`, `opacity` |  |
| `beaches` | Beaches and sand | `color` |  |
| `areas` | Built-up areas | `color`, `opacity`, `visible` |  |
| `buildings` | Buildings | `color`, `opacity`, `visible` |  |
| `highways` | Highways | `color`, `opacity`, `visible` |  |
| `major_roads` | Major roads | `color`, `opacity`, `visible` |  |
| `streets` | Streets | `color`, `opacity`, `visible` |  |
| `road_outlines` | Road outlines | `color` |  |
| `railways` | Railways | `color`, `opacity`, `visible` |  |
| `boundaries` | Boundaries | `color`, `opacity`, `visible` |  |
| `country_labels` | Countries and states | `color`, `visible` |  |
| `city_labels` | Cities and towns | `color`, `visible` |  |
| `neighborhood_labels` | Neighborhoods and islands | `color`, `visible` |  |
| `street_labels` | Street names | `color`, `visible` |  |
| `water_labels` | Water names | `color`, `visible` |  |
| `address_labels` | House numbers | `color`, `visible` |  |
| `label_outlines` | Label outlines | `color` |  |
| `hillshade` | Hillshade | `color`, `opacity`, `visible` | Streets, Light, Gray, Dark |
| `contours` | Contour lines | `color`, `opacity`, `visible` | Streets, Light, Gray, Dark |
| `shields` | Highway shields | `visible` |  |
| `pois` | Points of interest | `color`, `visible` | Light, Gray, Dark |

## Types

The objects inside a map. Where a type has several forms, one field (like
`type`) says which.

### Basemap

The map under the features, chosen by its type.

#### `type: "SQUIDMAPS"`

One of squidmaps' own basemaps, by name.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"SQUIDMAPS"` | Yes |  |
| `style` | `"streets" \| "light" \| "gray" \| "dark" \| "terrain"` | Yes | Which of squidmaps' basemaps. |
| `opacity` | `number` (0 to 1) | No, `1` | From 0 (invisible) to 1 (opaque). |
| `labelVisibility` | `boolean` | No, `true` | Whether the basemap's own labels are shown. |

#### `type: "CUSTOM"`

A custom basemap: one of squidmaps' basemaps with its colors and layers changed, saved to the map owner's account (a map can't use anyone else's). Changes to it reach the maps that use it.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"CUSTOM"` | Yes |  |
| `id` | `string` (a UUID) | Yes | The custom basemap's id. |
| `opacity` | `number` (0 to 1) | No, `1` | From 0 (invisible) to 1 (opaque). |
| `labelVisibility` | `boolean` | No, `true` | Whether the basemap's own labels are shown. |

#### `type: "STYLE"`

A MapLibre style, by its style JSON's URL.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"STYLE"` | Yes |  |
| `name` | `string` (1 to 100 characters) | Yes | What the editor calls the basemap. |
| `url` | `string` (a URL) | Yes | Where the basemap is served. |
| `opacity` | `number` (0 to 1) | No, `1` | From 0 (invisible) to 1 (opaque). |
| `provider` | `string` | No | Who provides the style, for credit. |

#### `type: "XYZ"`

Raster tiles, by a URL template with {z}, {x} and {y} in it.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"XYZ"` | Yes |  |
| `name` | `string` (1 to 100 characters) | Yes | What the editor calls the basemap. |
| `url` | `string` (a URL) | Yes | Where the basemap is served. |
| `opacity` | `number` (0 to 1) | No, `1` | From 0 (invisible) to 1 (opaque). |
| `token` | `string` | No | An access token for the tiles, if they need one. |
| `tms` | `boolean` | No, `false` | Whether tile rows count up from the south (TMS). |

#### `type: "TILEJSON"`

Raster tiles described by a TileJSON URL.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"TILEJSON"` | Yes |  |
| `name` | `string` (1 to 100 characters) | Yes | What the editor calls the basemap. |
| `url` | `string` (a URL) | Yes | Where the basemap is served. |
| `opacity` | `number` (0 to 1) | No, `1` | From 0 (invisible) to 1 (opaque). |
| `token` | `string` | No | An access token for the tiles, if they need one. |

### Extent

Where the published map opens, and how far visitors can zoom and pan it.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `zoom` | `ZoomLimit` | Yes | The zoom levels the published map can be viewed at. |
| `bounds` | `Bounds or null` | No, `null` | An area visitors can't pan the middle of the map out of, so anything in it can be brought to the middle of the screen, and they can't zoom out past where it fills the screen. Null lets them pan anywhere. |
| `initialBounds` | `Bounds or null` | No, `null` | An area the published map opens with fully in view. Null opens it at the saved view. |
| `scrollZoom` | `boolean` | No, `true` | Whether scrolling over the published map zooms it. Off, visitors hold Ctrl or ⌘ while scrolling to zoom, and a notice says so, so a map embedded in a page doesn't catch the page's scrolling. In an embed, touch screens also move the map with two fingers. |

### ZoomLimit

The zoom levels the published map can be viewed at.

#### `mode: "range"`

Visitors zoom between two levels.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `mode` | `"range"` | Yes |  |
| `min` | `number` (0 to 22) | Yes | The farthest out. Below max. |
| `max` | `number` (0 to 22) | Yes | The farthest in. |

#### `mode: "fixed"`

Visitors see one zoom level, and can't zoom.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `mode` | `"fixed"` | Yes |  |
| `level` | `number` (0 to 22) | Yes | The only zoom level. |

### View

Where the map is looking. The editor saves where it was left, and the published map opens there.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `center` | `[number, number]` (items in turn: -180 to 180; -90 to 90) | Yes | [longitude, latitude], in degrees. |
| `zoom` | `number` (0 to 22) | Yes | A zoom level, as in MapLibre. |

### Legend

A panel in the bottom right corner of the published map, with a row for each symbol worth explaining.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` (at most 100 characters) | Yes | Shown above the rows. Empty for none. |
| `rows` | `array of LegendRow` (1 to 50 items) | Yes | In display order. |

### LegendRow

A symbol and its label.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `label` | `string` (at most 100 characters) | Yes | Shown beside the symbol. |
| `symbol` | `LegendSymbol` | Yes | How a row's symbol is drawn: a copy of a feature's style, with the same fields as the feature properties for its kind. It stays as drawn when features change. |

### LegendSymbol

How a row's symbol is drawn: a copy of a feature's style, with the same fields as the feature properties for its kind. It stays as drawn when features change.

#### `type: "circle"`

A circle point's style.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"circle"` | Yes |  |
| `fill` | `Color` | Yes | The circle's color. |
| `radius` | `number` (2 to 40) | Yes | In pixels, not counting the stroke. |
| `stroke` | `Color` | Yes | The ring around the circle. |
| `strokeWidth` | `number` (0 to 10) | Yes | The ring's width in pixels, outside the radius. |
| `icon` | `Icon or null` | Yes | A Font Awesome icon in the circle. |
| `iconColor` | `Color or null` | Yes | The icon's color. Without one, white or dark ink, whichever contrasts the fill. |

#### `type: "emoji"`

An emoji point's style.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"emoji"` | Yes |  |
| `emoji` | `Emoji` | Yes | One emoji, drawn as its Twemoji image. |
| `size` | `number` (12 to 64) | Yes | The emoji's width and height in pixels. |

#### `type: "marker"`

A marker pin's style.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"marker"` | Yes |  |
| `shell` | `Color` | Yes | The pin's outer color. |
| `disc` | `Color` | Yes | The disc in the pin's head. |
| `icon` | `Icon or null` | Yes | A Font Awesome icon on the disc. Without one, it's empty. |
| `iconColor` | `Color or null` | Yes | The icon's color. Without one, white or dark ink, whichever contrasts the disc. |
| `size` | `number \| "small" \| "medium" \| "large"` | No | The pin's width in pixels, 16 to 96; it's 1.14 times as tall. Or a preset: small, medium or large. |

#### `type: "custom"`

A custom icon's style.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"custom"` | Yes |  |
| `icon` | `CustomIcon or null` | Yes | The picture, from the account's custom icons. Without one, a placeholder. |
| `shape` | `"round" \| "original"` | Yes | round: cropped to a circle from its center, on the point, with a stroke. original: uncropped with any transparency, standing on the point with its bottom center there, like a pin. |
| `size` | `number \| "small" \| "medium" \| "large"` | Yes | Its size in pixels, 16 to 96: a round icon's diameter, inside its stroke, or the height of one drawn as is. Or a preset: small, medium or large. |
| `stroke` | `Color` | Yes | The ring around a round icon. |
| `strokeWidth` | `number` (0 to 10) | Yes | The ring's width in pixels, outside the picture. |

#### `type: "line"`

A line's style.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"line"` | Yes |  |
| `color` | `Color` | Yes | The line's color. |
| `width` | `number` (0.5 to 20) | Yes | In pixels. |
| `opacity` | `number` (0 to 1) | Yes | From 0 (invisible) to 1 (opaque). |
| `dasharray` | `array of number` (at most 8 items, each 0 to 100) | Yes | Dash and gap lengths in turn, in line widths, like [4, 2]. Empty is solid. |
| `cap` | `"butt" \| "round" \| "square"` | Yes | How the line's ends are drawn. |

#### `type: "area"`

An area's style.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"area"` | Yes |  |
| `color` | `Color` | Yes | The line's color. |
| `width` | `number` (0.5 to 20) | Yes | In pixels. |
| `opacity` | `number` (0 to 1) | Yes | From 0 (invisible) to 1 (opaque). |
| `dasharray` | `array of number` (at most 8 items, each 0 to 100) | Yes | Dash and gap lengths in turn, in line widths, like [4, 2]. Empty is solid. |
| `cap` | `"butt" \| "round" \| "square"` | Yes | How the line's ends are drawn. |
| `fillColor` | `Color` | Yes | The area's inside color. |
| `fillOpacity` | `number` (0 to 1) | Yes | From 0 (no fill) to 1 (opaque). |

### CustomIcon

A picture from an account's custom icons, uploaded in the editor.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` (a UUID) | Yes |  |
| `url` | `string` (a URL) | Yes | Its WebP file. |
| `width` | `integer` (above 0) | Yes | The file's width in pixels. |
| `height` | `integer` (above 0) | Yes | The file's height in pixels. |

### Panel

The panel over the published map: whether it's shown, and what it offers visitors besides the map's name and description.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `visible` | `boolean` | No, `true` | Whether the published map has the panel at all. Off, visitors see just the map, and its legend in the corner. |
| `featureList` | `boolean` | No, `false` | A list of the map's features by folder, with a checkbox to hide each folder. |
| `search` | `boolean` | No, `false` | A box to find features by name or description. |

### Controls

Buttons over the published map, top right: zoom buttons, on by default, and a fullscreen button, off by default.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `zoom` | `boolean` | No, `true` | Buttons to zoom in and out. Visitors can still zoom by scrolling, pinching or double-clicking, as the extent allows. A fixed zoom has none. |
| `fullscreen` | `boolean` | No, `false` | A button that fills the screen with the map, and back. In an embed, the iframe needs allowfullscreen, as squidmaps' embed code has. |

### Feature

A GeoJSON Feature with a required string id. Other members, like bbox, are kept.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `"Feature"` | Yes |  |
| `id` | `string` (not empty) | Yes | Unique within the map. |
| `geometry` | `Geometry or null` | Yes | Where the feature is. Null for a feature without one. |
| `properties` | `object` | Yes | Everything about the feature: its data, and how it looks and behaves, under "@"-prefixed keys. See Feature properties. |

### Geometry

A GeoJSON geometry (RFC 7946): Point, MultiPoint, LineString, MultiLineString, Polygon, MultiPolygon or GeometryCollection. Coordinates are [longitude, latitude] with at most six decimal places.
