# market/index.json

A DSH plugin market index (format 1) for the plugins in this repository.

Add it once in DSH under **Plugins → Discover → Index sources**:

```
https://cdn.jsdelivr.net/gh/Roambus/dsh-display-manager@main/market/index.json
```

Every entry installs from a pinned commit, so what the card shows is what gets installed.
`build-index.mjs` in the author's workspace regenerates the file; the version a card offers
is exactly the commit listed under `versions[].source.commit`.
