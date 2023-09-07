The ABL plugin for VS Code always requires a configuration file ; it is not meant to be a replacement for the procedure editor in which you can open files and directly compile them. The ABL plugin for VS Code is much more like Progress Developer Studio. The `.project` and `.classpath` files are required to do anything.

In VS Code, the configuration file is called openedge-project.json, and is always in the root directory of your project. As a JSON file, it is considered a good practice to store it in your code repository.

The JSON file in the project is not valid, and there are two ways you can see that:
* First, status bar shows "No project found"

[[img/04-01.png]]

* Or the language server output shows an error
[[img/04-02.png]]


Open `openedge-project.json`, then use code completion to add the missing attributes, or copy and paste the following lines:
```json
{
 "name": "Chapter3",
 "version": "1.0",
 "oeversion": "12.7",
 "graphicalMode": false,
 "charset": "utf-8",
 "buildPath": [],
 "dbConnections": []
}
```

Then restart the language server, either by restarting VS Code, and by using the command "ABL: Restart Language Server" (remember that commands can be accessed with `Ctrl Shift P`). As the configuration should now be correct, the language server should be started. In case there is an error, there are several locations where you can search for errors. Errors are almost always reported in the `.builder` directory.
* File `builder.lock` is held by the language server. If you try to open multiple instances of VS Code in a project, the language server about this file being locked
* clientlog0.log and stdout0.log: as an AVM is required to compile procedures, standard output of the AVM is redirected to stdout0.log. AVM is started with -clientlog clientlog0.log. You can find very useful information in those files.

[[img/04-03.png]]

You can now open `src/test1.p` in VS Code. Add code in the procedure, save the file. Even if there are syntax errors, nothing will be reported in VSCode. The reason is that the language server monitors source directories for file changes, and no source directories have been defined in the configuration file. You can add one in openedge-project.json:
```json
  "buildPath": [
    {
      "path": "src",
      "type": "source",
      "build": "target/build"
    }
  ]
```

Once modified, restart the language server. The output will show that the source entry has been added:
[[img/04-04.png]]

The language server output will also show that files are compiled at startup:
[[img/04-05.png]]

Procedures and classes are always compiled at startup if there's no rcode in the build directory. There's also no "Check syntax" button ; use Ctrl + S to save the file, the language server will compile in the background. Compilation errors are visible in the file (underlined in red). The problems view also shows the compilation errors.

[[img/04-06.png]]

It can be useful to filter the "Problems" with just the active file:
[[img/04-07.png]]

---

[Next chapter](05-Database)