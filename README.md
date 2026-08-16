# Doxology-releases

Release artifacts and auto-update feed for the **Doxology** desktop app.

This repo is **public on purpose**: `electron-updater` ships inside the
distributed app with no credentials, so a private feed would mean baking a
GitHub token into every install where anyone can read it out of the asar.
Only built binaries live here — the source stays private in
[Doxology](https://github.com/dwitmer06-28-89/Doxology).

Each release carries three assets, and all three are load-bearing:

| Asset | What it is for |
|---|---|
| `.dmg` | A human doing a first install by hand |
| `.zip` | The **only** thing Squirrel.Mac can apply as an update |
| `latest-mac.yml` | The manifest installed copies poll |

Publish the `.dmg` alone and every existing install silently stops updating,
with no error on any screen.

Releases are cut by `/deploy-desktop` in the source repo.
