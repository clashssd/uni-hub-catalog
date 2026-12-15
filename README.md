# Uni-Hub Catalog

Marketplace catalog for [Uni-Hub](https://github.com/clashssd/uni-hub). The app fetches `catalog.json` from this repo at:

```
https://raw.githubusercontent.com/clashssd/uni-hub-catalog/main/catalog.json
```

## Structure

`catalog.json` is a single JSON document with two top-level keys:

```jsonc
{
  "version": 1,
  "sections": [
    {
      "id": "windows",          // unique section id
      "name": "Windows",        // display name
      "platform": "windows",    // "windows" | "linux" | "macos" | "all"
      "subsections": [
        { "id": "utils",   "name": "Utilities" },
        { "id": "widgets", "name": "Widgets" },
        { "id": "system",  "name": "System" },
        { "id": "os",      "name": "OS Tools" }
      ]
    }
    // ... one section per OS + an "all" section
  ],
  "plugins": [
    {
      "id": "js-weather-widget",        // must match the repo_path dir name
      "name": "Weather Widget",
      "description": "...",
      "github_url": "https://github.com/clashssd/plugins",
      "repo_path": "js-weather-widget", // top-level dir inside the repo
      "icon_url": "",                   // optional, defaults to a generated icon
      "version": "1.0.0",
      "category": "widgets",           // must match a subsection.id
      "platform": "all"               // "all" or a specific OS
    }
  ]
}
```

## How the app resolves a plugin

For a plugin entry, the app builds:

```
{github_url}/archive/refs/heads/main.zip
```

downloads it, extracts it, and looks for `{repo_path}/manifest.json` inside. If `repo_path` is empty, it falls back to a bounded recursive search (depth ≤ 4) for any `manifest.json` in the unpacked tree.

## Adding a plugin (PR checklist)

1. Create the plugin dir in [`clashssd/plugins`](https://github.com/clashssd/plugins) with a valid `manifest.json`.
2. Open a PR here adding the entry to the `plugins` array:
   - `id` = the dir name in `plugins`
   - `repo_path` = same as `id` (for top-level layout)
   - `category` = one of the `subsections[].id` values
   - `platform` = `"all"` or the OS string
   - `github_url` = `https://github.com/clashssd/plugins`
3. The catalog is picked up on the next app launch (no cache).

## Validation

The catalog is plain JSON. Run a quick check before opening a PR:

```sh
python -c "import json; json.load(open('catalog.json'))"
```
