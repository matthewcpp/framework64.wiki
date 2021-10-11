Raw files copied as is into the Asset bundle.  They can be used to load game data that is needed by your own game logic.  These files are accessed using the [filesystem functions](https://framework64.readthedocs.io/en/latest/filesystem_8h.html) of the API.

In the asset manifest, the raw files are just simply enumerated as a string array of paths.

```json
"raw": [
    "sample.txt"
]
```