ARCore-Location places AR content at real-world coordinates on Android. This wiki covers version 2.0. The [README](https://github.com/appoly/ARCore-Location#readme) has installation steps and a quick start.

## Pages

- [[Migrating from 1.x|Migrating-from-1.x]]: every 1.x API and what replaces it.
- [[How placement works|How-placement-works]]: how GPS, compass and ARCore tracking are combined, and what accuracy to expect.
- [[Geospatial API|Geospatial-API]]: setting up ARCore's Geospatial API for much better accuracy.
- [[Sceneform markers|Sceneform-markers]]: height, scaling, overlap and visibility options for `LocationMarker` and `LocationScene`.
- [[Using another renderer|Using-another-renderer]]: using the core module with SceneView, Filament or your own OpenGL code.
- [[Troubleshooting]]: markers in the wrong place, status messages and common errors.
- [[Releasing]]: how maintainers publish a new version.

## Which module do I need?

Use `arcore-location-sceneform` if your app already uses Sceneform, for example if you're upgrading from 1.x. It gives you `LocationScene` and `LocationMarker` and handles anchors and rendering for you.

Use `arcore-location` on its own for a new app. Sceneform is archived and its native libraries can't be published to Google Play for apps targeting Android 15 or later, so pair the core with a maintained renderer.
