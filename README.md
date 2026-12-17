# Kuniklo plugins

A catalog of Kuniklo plugins. `index.json` lists the latest version of each plugin; the `.kPlugin` files are **assets of
GitHub Releases**, not files of this repo.

```
index.json        the list of plugins
plugins/<id>/     the icon of each plugin (`kuniklo-plugin catalog add` puts it there)
```

## Use it

In the Kuniklo Helper, open the store, add a catalog and paste the address of this repo
(`https://github.com/<owner>/<repo>`) or of its `index.json`.

## Publish a plugin (or its new version: it replaces the one listed)

1. Pack it (`kuniklo-plugin pack`) and attach the `.kPlugin` to a GitHub Release of this repo (or of the plugin's own repo).
2. Add it to the index with the URL of that asset:
   `kuniklo-plugin catalog add . path/to/id.kPlugin --url https://github.com/<owner>/<repo>/releases/download/<tag>/id.kPlugin`
3. Commit `index.json` and `plugins/`.

Other commands: `catalog list`, `catalog check`, `catalog deprecate | revoke | activate <id>`, `catalog remove <id>`.
Who may change the catalog is decided by who can push to this repo.
