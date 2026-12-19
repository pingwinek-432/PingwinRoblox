# AppImage build

The `Build PingwinRoblox AppImage` GitHub Actions workflow builds the Linux AppImage automatically when changes are pushed to `main` or `pingwinroblox-neon-ui`.

The resulting `PingwinRoblox-AppImage` artifact is available on the workflow run page after a successful build. It contains the `.AppImage` file and its `.zsync` metadata.

A manual run is also available through the workflow's `workflow_dispatch` trigger.
