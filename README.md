# iOS Maps Core map updates

Each release holds one file, `map-update.json`, with the newest map versions for the [iOS Maps Core](https://github.com/IvanChanPing/iosmaps-core) app.

- The app checks the [newest release](https://github.com/IvanChanPing/iosmaps-updates/releases/latest) each time it is opened. When a version is newer than the one it has loaded, it loads the new map by itself. No app update is needed.
- A new release is published automatically when a new map version comes out, after a check that the new version loads.
- `tiles` is the newest version of each map layer: `1` streets, `7` satellite photos, `98` and `100` 3D buildings.
- `stylesheet` is the map's style file.
- `tune` holds live app settings. Edit them in the copy of the file on the main branch; the next automatic check (every 12 hours) publishes the change as a release.
