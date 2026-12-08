# Sourcetrail plugin: Python

The Python language plugin of [Sourcetrail](https://github.com/5hif7y/sourcetrail).
Sourcetrail checks it out as the submodule `plugins/python`.

## Contents

| Path | What |
|---|---|
| `src/` | `sourcetrail_plugin_python`: the Python source group settings, their factory module and the plugin manifest (`makePythonPluginManifest`). It registers both with the core through reversible effects. |
| `indexer/` | SourcetrailPythonIndexer, the Python script that indexes (jedi and numbat, see `indexer/requirements.txt`). The Sourcetrail build copies it to `<app>/data/python/SourcetrailPythonIndexer`; the Odin plugin's Python fallback imports its `sourcetraildb.py` from there. |

## Building

The plugin library builds inside a Sourcetrail checkout; Sourcetrail's
`CMakeLists.txt` adds it with `add_subdirectory(plugins/python)`. The indexer
needs its Python dependencies:

```powershell
python -m pip install -r indexer/requirements.txt
```

## Tests and CI

The Sourcetrail repository's CI builds the plugin and runs the Python unit
tests and the tutorial-py sample with the core it belongs to.

## License

The plugin code is GPL-3.0, like Sourcetrail. The indexer keeps its own license
(`indexer/LICENSE.txt`).
