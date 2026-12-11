# 04 — Basemap

> **Progress tracking**: Use the [Release Testing Issue Template](../../.github/ISSUE_TEMPLATE/release-testing.md) to track pass/fail status per release.
>
> **Test page**: [rt-04-basemap.html](https://canadian-geospatial-platform.github.io/geoview/public/rt-04-basemap.html) — Map 1 (LCC with basemap buttons + labeled/shaded toggles), Map 2 (WM), Map 3 (Circumpolar with `useAsBasemap`).

Basemap selector and basemap options.

LCC (EPSG:3978), WM (EPSG:3857), and North Pole LAEA (EPSG:3573) support transport, simple, imagery, OSM, and no geometry. The navbar selector offers Transport, Simple, Imagery, and No Geom; OSM is available through the API and the separate buttons above Map 1.

## Basemap Selector

| Test                     | Description                             | Steps                                                                                                    | Expected Result                                                                 | Implemented | Auto |
| ------------------------ | --------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------- | ---- |
| All basemap types (LCC)  | Verify selection in LCC                 | 1. Use Map 1's navbar selector; select OSM via the API                                                  | Options, attached basemap sources, and attribution match each selection         | `suite-map-functions` / `testBasemapSelector(3978)` | A |
| All basemap types (WM)   | Verify selection in WM                  | 1. Use Map 2's navbar selector; select OSM via the API                                                  | Options, attached basemap sources, and attribution match each selection         | `suite-map-functions` / `testBasemapSelector(3857)` | A |
| All basemap types (3573) | Verify selection in North Pole LAEA     | 1. Switch Map 1 to North Pole LAEA<br>2. Use its navbar selector; select OSM via the API                | Options, attached basemap sources, and attribution match each selection         | `suite-map-functions` / `testBasemapSelector(3573)` | A |
| Basemap image quality    | Inspect basemaps across the projections | 1. Select each basemap in each projection using the selector and, for OSM, the Map 1 buttons or the API | Tiles render without blank areas; imagery, labels, and attribution are legible | — | M |

## Labels & Shaded Relief

Use the toggle buttons above Map 1 to dynamically change `labeled` and `shaded` properties via the API.

The automated checks apply the same options through the map controller; they do not click the page-owned toggle buttons or verify pixels.

| Test                    | Description                           | Steps                                             | Expected Result                                                   | Implemented | Auto |
| ----------------------- | ------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------- | ----------- | ---- |
| Labels disabled         | Disable `labeled`                     | 1. On Map 1, toggle "Labeled" OFF                 | Label source is absent from the basemap                           | `suite-map-functions` / `testBasemapLabelsAndShading` | A |
| Labels enabled          | Enable `labeled`                      | 1. Toggle "Labeled" ON                            | Label source is attached to the map                               | `suite-map-functions` / `testBasemapLabelsAndShading` | A |
| Shaded disabled         | Disable `shaded`                      | 1. Toggle "Shaded" OFF                            | Shaded-relief source is absent from the basemap                   | `suite-map-functions` / `testBasemapLabelsAndShading` | A |
| Shaded enabled          | Enable `shaded`                       | 1. Toggle "Shaded" ON                             | Shaded-relief source is attached to the map                       | `suite-map-functions` / `testBasemapLabelsAndShading` | A |
| Both disabled           | Use the bare transport basemap        | 1. Toggle both "Labeled" and "Shaded" OFF         | Neither the label nor shaded-relief source is attached           | `suite-map-functions` / `testBasemapLabelsAndShading` | A |
| Labels and relief image | Inspect rendering of labels and relief | 1. Toggle each option on and off in combination | Labels and terrain shading appear only when enabled and are clear | — | M |

## Basemap with Projection Switch

| Test                               | Description                             | Steps                                                                                           | Expected Result                                                                 | Implemented | Auto |
| ---------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------- | ---- |
| Basemap persists across projection | Equivalent basemap is set after switch   | 1. On Map 1, select Transport or Imagery<br>2. Switch from LCC to WM                          | Options persist and the destination basemap sources and service URLs are used   | `suite-map-functions` / `testBasemapProjectionSwitch` | A |
| Projection-switch image quality    | Inspect basemap after projection switch | 1. Switch projections with a basemap selected<br>2. Inspect the map                            | Basemap tiles render correctly after the switch                                 | — | M |

The automated test changes projection through the controller. Transport uses different service URLs for LCC and WM; Imagery uses the same service URL in both.

## `useAsBasemap` Layer Property

| Test                 | Description                              | Steps                        | Expected Result                                                                                      | Implemented | Auto |
| -------------------- | ---------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------- | ----------- | ---- |
| Custom basemap layer | Check WMTS basemap isolation and ordering | 1. Check Map 3 (Circumpolar) | WMTS layer is below a regular layer and excluded from the legend and feature-query registration      | `suite-map-functions` / `testUseAsBasemap` | A |
| Custom basemap image | Inspect the Arctic WMTS image            | 1. Check Map 3 (Circumpolar) | The Arctic WMTS tiles render correctly beneath the map's other content                               | — | M |

The automated test uses the World Timezones WMTS fixture and a queryable GeoJSON comparison layer, rather than the Arctic service on Map 3. It checks query-layer registration and queries the comparison layer directly; it does not inspect tile pixels.
