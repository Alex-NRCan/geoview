# 03 — Config Validation

Config parsing, duplicate handling, and error layer behavior.

> **Progress tracking**: Use the [Release Testing Issue Template](../../.github/ISSUE_TEMPLATE/release-testing.md) to track pass/fail status per release.
>
> **Test page**: [rt-03-config.html](https://canadian-geospatial-platform.github.io/geoview/public/rt-03-config.html) — Map 1 (duplicate UUIDs), Map 2 (error layers: wrong type + bad URL + bad sublayer ID with partial loading), Map 3 (defaults — omits UI), Map 4 (empty arrays, no navBar), Map 5 (duplicate panels across app bar and footer bar)

## Duplicate UUIDs

UI
Config: `configs/navigator/layers/geocore-duplicates.json`

| Test                   | Description                       | Steps                                                                                                                               | Expected Result                                                                                                                       | Implemented | Auto |
| ---------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ---- |
| Duplicate geocore UUID | Same UUID appears twice in config | 1. On Map 1, both layers load                                                                                                       | Both layers appear in legend; `orderedLayers` has `:suffix` on duplicate; non-geocore duplicate type only appears once (filtered out) | — | C |
| GeoCore UUID validation | Duplicate UUIDs are disambiguated | 1. Run `testDuplicateGeoCoreLayerIdsAreSuffixed` in `suite-config`                                                                  | The first UUID remains unchanged; the duplicate gets a unique `:suffix` and corresponding layer path                                  | `suite-config` / `testDuplicateGeoCoreLayerIdsAreSuffixed` | A |
| Layer paths are unique | No duplicate paths in store       | 1. On Map 1, click "Show Layer Paths" (or run `cgpv.api.getMapViewer('map1').getMapLayerOrderPaths()` in console)<br>2. Check paths | All layer paths are unique (duplicate UUID has a `:suffix` appended)                                                                  | — | C |

> Automated config validation checks duplicate GeoCore UUID suffixing and invalid-type filtering in `suite-config`. The rendered legend and actual ordered map paths remain manual integration checks.

## Duplicate Layer via Add Layer

| Test                | Description           | Steps                                                                                                   | Expected Result                                                                                              | Implemented | Auto |
| ------------------- | --------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------- | ---- |
| Add same UUID twice | Prevent duplicate add | 1. On Map 1, enter UUID `ccc75c12-5acc-4a6a-959f-ef6f621147b9` in Add Layer after the layer is loaded. | The UI reports a duplicate-UUID error and disables adding another copy; the layer count remains unchanged. | — | M |

## Bad Layer ID

| Test                  | Description                 | Steps                                                                                              | Expected Result                                                                                                      | Implemented | Auto |
| --------------------- | --------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------- | ---- |
| Non-existing layer ID | Bad sublayer shows as error | 1. Run `testAddEsriDynamicMissingSublayerKeepsValidSibling` in `suite-layer`                       | Bad sublayer reaches error; valid sibling and root layer load successfully                                           | `suite-layer` / `testAddEsriDynamicMissingSublayerKeepsValidSibling` | A |

> Error layer reload tested in [20 — Edge Cases](20-edge-cases.md#error-layer-reload).

## Wrong Layer Type

| Test                     | Description                | Steps                                                     | Expected Result                                                                              | Implemented | Auto |
| ------------------------ | -------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------- | ---- |
| Invalid geoviewLayerType | Wrong type is filtered out | 1. Run `testInvalidGeoviewLayerTypeIsFiltered` in `suite-config` | Invalid type is reported and filtered; the valid GeoCore entry beside it remains in config | `suite-config` / `testInvalidGeoviewLayerTypeIsFiltered` | A |

## Error Layer Configs

The suite covers individual bad-URL failures for the layer types marked A below. Static Image and GeoCore tests reproduce the navigator error cases individually; the complete navigator configurations and healthy siblings are not tested together.

| Test                   | Description                 | Steps                                                 | Expected Result                                               | Implemented | Auto |
| ---------------------- | --------------------------- | ----------------------------------------------------- | ------------------------------------------------------------- | ----------- | ---- |
| Esri Dynamic errors    | Bad URL is handled gracefully | Run the `suite-layer` Esri Dynamic bad-URL test       | The layer errors; a valid Esri Dynamic layer is tested separately | `suite-layer` / `testAddEsriDynamicBadUrl` | A |
| Esri Feature errors    | Bad URL is handled gracefully | Run the `suite-layer` Esri Feature bad-URL test       | The layer errors; a valid Esri Feature layer is tested separately | `suite-layer` / `testAddEsriFeatureBadUrl` | A |
| Esri Image errors      | Bad URL is handled gracefully | Run the `suite-layer` Esri Image bad-URL test         | The layer errors; a valid Esri Image layer is tested separately | `suite-layer` / `testAddEsriImageBadUrl` | A |
| WMS errors             | Bad URL is handled gracefully | Run the `suite-layer` WMS bad-URL test                | The layer errors; a valid WMS layer is tested separately       | `suite-layer` / `testAddWMSBadUrl` | A |
| WFS errors             | Bad URL is handled gracefully | Run the `suite-layer` WFS bad-URL test                | The layer errors; a valid WFS layer is tested separately       | `suite-layer` / `testAddWFSBadUrl` | A |
| GeoJSON errors         | Bad URL is handled gracefully | Run the `suite-layer` GeoJSON bad-URL test            | The layer errors; a valid GeoJSON layer is tested separately   | `suite-layer` / `testAddGeoJSONBadUrl` | A |
| OGC Feature API errors | Bad URL is handled gracefully | Run the `suite-layer` OGC Feature bad-URL test        | The layer errors; a valid OGC Feature layer is tested separately | `suite-layer` / `testAddOGCFeatureWithBadUrl` | A |
| GeoTIFF errors         | Bad URL is handled gracefully | Run the `suite-layer` GeoTIFF bad-URL test            | The layer errors; a valid GeoTIFF layer is tested separately  | `suite-layer` / `testAddGeoTIFFWithBadUrl` | A |
| XYZ Tile errors        | Bad URL is handled gracefully | Run the `suite-layer` XYZ Tile bad-URL test           | The layer errors; a valid XYZ Tile layer is tested separately | `suite-layer` / `testAddXYZTilesBadUrl` | A |
| Static Image errors    | Bad image URLs are handled gracefully | Run `testAddImageStaticBadUrl` and `testAddImageStaticBadFile` in `suite-layer` | Bad directory and filename produce layer errors and notifications | `suite-layer` / `testAddImageStaticBadUrl / testAddImageStaticBadFile` | A |
| Geocore errors         | Missing record is handled gracefully | Run `testAddGeoCoreNoLayers` in `suite-layer` | Missing GeoCore record is reported and not added | `suite-layer` / `testAddGeoCoreNoLayers` | A |

## Layer Loading Status

> Tested from the Layers panel in [08 — Layers](08-layers.md#loading-status) and the Legend panel in [07 — Legend](07-legend.md#loading-status).

## Notifications on Error

| Test                       | Description                         | Steps                                                                                           | Expected Result                                                       | Implemented | Auto |
| -------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ----------- | ---- |
| Error notification appears | Failed layers trigger notifications | 1. Run the `suite-layer` bad-URL tests and inspect their assertions                              | Each failure appears as an error entry in the notification panel | `suite-layer` / `testAddEsriDynamicBadUrl` and other bad-URL tests above | A |

> Notification stacking (repeated errors) tested in [01 — Global](01-global.md#notifications-panel) using the notification buttons.

## Default Config Behavior

Test how the viewer handles missing or empty config properties.

### footerBar / appBar Defaults

| Test                  | Description                   | Steps                                                  | Expected Result                                                           | Implemented | Auto |
| --------------------- | ----------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------- | ----------- | ---- |
| No footerBar property | Defaults applied when omitted | 1. Check Map 3 (omits `footerBar`, `appBar`, `navBar`) | Viewer uses default footer bar tabs (layers, data-table)                  | `suite-map-config` / `testNoFooterBarAppBarConfigHasDefaults` | A |
| No appBar property    | Defaults applied when omitted | 1. Check Map 3                                         | Viewer uses default app bar tabs (geolocator, legend, details, export)    | `suite-map-config` / `testNoFooterBarAppBarConfigHasDefaults` | A |
| Empty footerBar tabs  | Empty array hides tabs        | 1. Check Map 4 (`footerBar.tabs.core: []`)             | No footer bar tabs appear (empty footer)                                  | `suite-map-config` / `testEmptyFooterBarAppBarTabsHasNoFooter` | A |
| Empty appBar tabs     | Empty array hides tabs        | 1. Check Map 4 (`appBar.tabs.core: []`)                | No app bar tabs appear (empty app bar)                                    | `suite-map-config` / `testEmptyFooterBarAppBarTabsHasNoFooter` | A |
| No navBar property    | Only default buttons shown    | 1. Check Map 3 (omits `navBar`)                        | Default buttons appear (zoom, rotation, fullscreen, home, basemap-select) | `suite-map-config` / `testNoNavBarHasDefaults` | A |
| Empty navBar array    | Empty array hides all buttons | 1. Check Map 4 (`navBar: []`)                          | No navbar buttons appear                                                  | `suite-map-config` / `testEmptyNavBarHasZoomRotate` (checks config, not rendered buttons) | A |

## Duplicate Panels Across Bars

When the same panel is declared in both `appBar.tabs.core` and `footerBar.tabs.core`, the viewer keeps the app bar occurrence and removes the duplicate from the footer bar (see issue #3648). Map 5 declares all overlapping panels (`legend`, `layers`, `details`, `data-table`, `guide`) in both bars.

| Test                           | Description                                     | Steps                                      | Expected Result                                                                                                             | Implemented | Auto |
| ------------------------------ | ----------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- | ----------- | ---- |
| Duplicates removed from footer | Overlapping panels kept in app bar only         | 1. Check Map 5 app bar and footer bar tabs | Overlapping panels appear only in the app bar; footer bar shows none of the duplicated panels                               | `suite-map-config` / `testDuplicatedPanelsRemovedFromFooter` | A |
| Single duplicate-panel warning | One specific warning, no generic schema warning | 1. On Map 5, open the notifications panel  | A single warning names the removed panels (`legend, layers, details, data-table, guide`); no generic schema warning appears | `suite-map-config` / `testDuplicatedPanelsRemovedFromFooter` | A |
