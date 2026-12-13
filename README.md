# Paperbyte plugins

This repository is the catalog of community plugins for Paperbyte. The app reads
`community-plugins.json` from here to list plugins, then fetches each plugin from
its own repository.

## How the app uses the catalog

1. The plugin page downloads `community-plugins.json` from this repository's `main` branch.
2. For each entry it reads `manifest.json` and `README.md` from the root of the plugin's
   `repo`. The `version` in that `manifest.json` is the latest version.
3. To install or update, it downloads `manifest.json` and `plugin.wasm` from the GitHub
   release of the plugin repository whose tag equals that version.
4. If the plugin needs a newer plugin API than the app supports, the app reads
   `versions.json` from the plugin repository to find the newest release it can run.

Release files come straight from the author's repository and are not pinned here.

## Catalog entry

```json
{
  "id": "doom",
  "name": "Doom",
  "author": "Author name",
  "description": "One line on what the plugin does.",
  "repo": "owner/repository",
  "proprietary": false
}
```

- `id` must match the `id` in the plugin's `manifest.json` and be unique in this file.
- `proprietary: true` is set only with the maintainer's permission. The app shows a lock icon
  for it. The app trusts this flag only from this catalog, never from a plugin's own manifest.

## Plugin repository layout

- `manifest.json`: `id`, `name`, `version`, `apiVersion`, `license`, `families`
- `versions.json`: maps plugin versions to the minimum plugin API version, for example `{"1.2.0": 1}`
- `README.md`: shown on the plugin's page in the app
- A GitHub release per version, tagged with the exact version, holding `manifest.json` and `plugin.wasm`

## Submitting a plugin

Open a pull request that adds one entry to the end of `community-plugins.json`.
