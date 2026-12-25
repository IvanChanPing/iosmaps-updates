# iOS Maps Core map updates

`map-update.json` holds the newest map versions for the [iOS Maps Core](https://github.com/IvanChanPing/iosmaps-core) app.

- The app reads this file each time it is opened. When a version is newer than the one it has loaded, it loads the new map by itself. No app update is needed.
- The file is updated automatically when a new map version comes out, after a check that the new version loads.
- `tiles` is the newest version of each map layer: `1` streets, `7` satellite photos, `98` and `100` 3D buildings.
- `stylesheet` is the map's style file.
- `tune` holds live app settings. It can be edited here by hand, and the automatic updates keep those edits.
