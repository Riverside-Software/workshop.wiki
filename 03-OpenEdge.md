ℹ️ OpenEdge is installed on `C:\Progress\OpenEdge-12.8`

Open a command prompt, change the work directory to `C:\Workshop\Chapter3`, and execute `code .`
[[img/03-01.png]]

Open the extensions tab, and search for ABL extensions.
[[img/03-02.png]]

Choose the one from "Riverside Software", and install it.
[[img/03-03.png]]

You'll see a notification telling you that you have to configure the OpenEdge runtime paths. 
[[img/03-04.png]]

Open the VS Code settings, then select ABL configuration, and click on the "Edit in settings.json" link for ABL runtimes:
[[img/03-05.png]]

```json
"abl.configuration.runtimes.default": "12.8",
"abl.configuration.runtimes": [
  {
    "name": "12.8",
    "path": "C:\\Progress\\Openedge-12.8"
  }
]
```

Note that even if there's content assist for version numbers, you can specify any value here. The value can then be reused in any project configuration file.

---

[Next chapter](04-OpenEdgeProject)