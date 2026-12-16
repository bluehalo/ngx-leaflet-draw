# Changelog

## 22.1.0
Upgrade to Angular.io 22.3.3.

## 22.0.0
Support for Angular.io 22.

## 21.1.3
- CI: replaced Travis CI with GitHub Actions; upgraded to Node 24, actions/checkout and actions/setup-node to v6; added Codecov integration
- Tests: added unit tests for LeafletDrawDirective (22 tests, 100% branch coverage)
- Docs: restructured README — extracted API reference and Cookbook to docs/; added missing marker icon config to drawOptions example
- Chore: removed unused Bootstrap dependency (closes #171); updated copyright to BlueHalo LLC; added npm version badge

## 21.1.2
Fix TypeError in `deepLiteralCopy` when a nested destination property does not exist in leaflet's `drawLocal` object (fixes #155)

## 21.1.1
Add `/// <reference types="leaflet-draw" />` to library entry point to ensure `@types/leaflet-draw` module augmentations are active for consumers (fixes #163)

## 21.1.0
Support for Angular 21

## 20.0.0
Support for Angular 20

## 19.0.0
Support for Angular 19

## 18.0.0
Support for Angular 18

Note that this is the last version of the library that will be published under the namespace @asymmetrik. This and future versions will be published under the @bluehalo namespace.

## 17.0.0
Support for Angular 17

## 16.0.0
Support for Angular 16

## 15.0.0
Support for Angular 15

## 14.0.0
Support for Angular 14

## 13.0.0
Support for Angular 13

### 13.0.3
Bounced around between leaflet-draw versions for peer dependencies.
I've removed the peer dependency being locked at 1.0.2 for leaflet-draw.
Be aware that there are issues with later versions.

There are some bugs that are particularly apparent in `leaflet-draw@1.0.3` and `1.0.4`. 
`leaflet-draw@1.0.2` seems to be the latest version without the issues (drawing a sqaure is broken, label anchors broken, etc.).


## 7.0.0
Support for Angular 10

## 6.0.0
Support for Angular 9

- Renamed UMD bundle to `ngx-leaflet-draw.umd.js`. This shouldn't affect anyone unless you're manually including the bundle.
- Angular deprecated parameterless forRoot, so I removed the static function. You may need to update your import.
- Added support for localization using the `[leafletDrawLocal]` input parameter.

BREAKING CHANGES:
- We no longer automatically add the drawn items featureGroup to the map and no longer automatically add drawn items to the featureGroup. This makes the behavior of this plugin match the default behavior of Leaflet Draw.

### 6.0.1
- Fixing an error with the demo.
- Fixed an issue with generation of minified bundle to remove comments but include license.

## 5.0.0
- Angular 8

### 4.1.0
- Fixed external referenced in rollup
- Updated minor dependencies

## 4.0.0
- Angular 7
- Started using the HtmlWebpackPlugin to generate the index.html file in the dist dir, so you don't need to add `/src/demo` to the end of the URL to hit the demo.

### 3.2.0
Added [draw events](#draw-events).

### 3.1.0
Added the ```leafletDrawReady``` output. This output is used to expose the Leaflet Draw Control.

## 3.0
Support for Angular 5. Also cleaned up some of the functionality related to Angular zone management.
Added documentation to README on Zone management.

## 2.0
Support for Angular 4.
