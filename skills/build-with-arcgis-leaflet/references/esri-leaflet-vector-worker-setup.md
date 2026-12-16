# Esri leaflet Vector worker setup

Use this reference when configuring MapLibre GL JS worker assets for an Esri
Leaflet Vector browser application.

The package layout below was verified against `esri-leaflet-vector` 5.0.0, whose
`maplibre-gl` peer dependency range is `^6.4.1`. The examples use the MapLibre 6.x
worker filename, `maplibre-gl-worker.mjs`. Check the installed package's entry
points and peer dependencies when using another version.

## Usage pathways

### CommonJS/UMD production distribution

`require("esri-leaflet-vector")` resolves to
`dist/esri-leaflet-vector.js`; a browser script tag can load the same UMD build.
The production build bundles the MapLibre runtime and emits the companion worker
as `dist/maplibre-gl-worker.mjs`.

The plugin calls `configureBundledMaplibreWorkerUrl()` when it loads. When it can
detect a plugin script named `esri-leaflet-vector.js`, it automatically configures
the worker URL relative to that script. With the standard script name and
companion worker served alongside it, manual worker URL configuration is normally
unnecessary. Preserve that asset layout when deploying the production
distribution. An already configured worker URL is left unchanged.

The bundled build exports `getMaplibreWorkerUrl` and `setMaplibreWorkerUrl`
(available on `L.esri.Vector` for UMD). Use the getter to inspect the configured
URL and the setter to override it for a renamed or rebundled plugin, or a worker
hosted at a custom URL. Apply overrides before creating maps or vector layers,
and serve a worker matching the bundled MapLibre version. Configuring a separately
imported MapLibre instance does not configure the instance embedded in the
production bundle.

The debug distribution, `dist/esri-leaflet-vector-debug.js`, externalizes MapLibre
rather than bundling it; the production worker setup does not apply to it.

### ESM source with a MapLibre peer dependency

`import { vectorBasemapLayer } from "esri-leaflet-vector"` selects
`src/EsriLeafletVector.js` through the package's ESM entry point. This source
version imports `maplibre-gl` as a peer dependency supplied by the consuming
application.

Install a compatible MapLibre version and configure its worker URL before
creating any MapLibre-backed maps or Esri Leaflet Vector layers. Resolve the
worker from the same installed MapLibre package as the runtime. Do not substitute
the worker from the Esri Leaflet Vector production distribution: its bundled
MapLibre version can differ from the application's peer version.

The examples below apply to this ESM pathway. Use package entry points rather
than deep-importing Esri Leaflet Vector's internal source or distribution files,
which may be restricted by package exports.

## Worker URL conventions

- Prefer package resolution over a hardcoded relative path into `node_modules`.
  Package resolution avoids assumptions about dependency hoisting and directory
  layout.
- Pass a browser-accessible URL to `setWorkerUrl`, not a filesystem path.
- Configure the URL before creating maps or layers.
- Keep the worker and the MapLibre runtime on the same version.

These are minimal worker-setup examples, not complete Leaflet applications.
Preserve the application's existing CSS handling, map container, authentication,
and other build configuration when integrating them.

## Vite

Vite supports `?worker&url` without an additional worker plugin. It processes the
script through its worker bundling pipeline and returns the emitted worker URL.

Application code:

```js
import { setWorkerUrl } from "maplibre-gl";
import workerUrl from "maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url";

setWorkerUrl(workerUrl);
```

Vite's `?url` suffix is an alternative for treating the prebuilt worker as a
static asset without worker bundling. Both suffixes are Vite-specific, not
standard ESM features. Vite handles the emitted asset URL and configured
deployment base path.

## Bundler-agnostic public URL

The consuming application can instead supply a publicly served worker URL:

```js
import { setWorkerUrl } from "maplibre-gl";

setWorkerUrl("/assets/maplibre-gl-worker.mjs");
```

Serve the worker from the same installed MapLibre version at that URL. Copying
or hosting the worker is application-specific; the setup code requires no
bundler-specific syntax.

## Validation

- Confirm the build emits the worker and its configured URL returns JavaScript,
  not a missing-file response or an HTML fallback page.
- Confirm the server supplies a JavaScript MIME type and the application's
  Content Security Policy permits loading the worker.
- Confirm setup configures the same MapLibre instance used by the vector layer.
- Check for worker loading failures in browser console and network output.

## Sources

- [Esri Leaflet Vector](https://github.com/Esri/esri-leaflet-vector)
- [Esri Leaflet Vector worker URL helpers](https://github.com/Esri/esri-leaflet-vector/blob/master/src/MaplibreWorkerUrl.js)
- [MapLibre setWorkerUrl](https://maplibre.org/maplibre-gl-js/docs/API/functions/setWorkerUrl/)
- [Vite worker URL imports](https://vite.dev/guide/features#import-with-query-suffixes)
