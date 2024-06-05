The VS Code debugger can be used to start a process in debug mode (i.e. with `-debugReady` parameter), but the vast majority of OpenEdge applications need database connections, startup parameters, propath, so the easiest way to work with the debugger is the "Attach" mode. In this mode, an external process is started in debug mode, and the VSCode debugger is attached to this process.

First, let's create a new task to start an OpenEdge application. Add this section to `.vscode/tasks.json`:

```json
{
    "label": "My GUI Application - Debugger",
    "type": "process",
    "command": "/path/to/nowhere",
    "args": [
        "-basekey",
        "INI",
        "-ininame",
        "conf/gui.ini",
        "-db",
        "sports2000",
        "-H",
        "localhost",
        "-S",
        "12345",
        "-cpinternal",
        "iso8859-15",
        "-p",
        "test2.p",
        "-nosplash", "-debugReady", "3099"
    ],
    "windows": {
        "command": "C:\\Progress\\OpenEdge-12.8\\bin\\prowin.exe"
    },
    "presentation": {
        "reveal": "silent",
        "panel": "new",
        "focus": true
    },
    "options": {
        "env": {
            "DLC": "C:\\Progress\\OpenEdge-12.8"
        }
    },
    "problemMatcher": []
}
```

And then execute it. You'll see this message:

[[img/10-01.png]]

Click on OK to discard the message. Open ProEnv, and execute `prodebugenable -enable-all`:
```
proenv>prodebugenable -enable-all
OpenEdge Release 12.8 as of Fri Apr 21 08:42:13 EDT 2023

==============================================================================
        PROGRESS Debug Enabler
==============================================================================

Debugging is enabled for the Progress 4GL installed in
C:\Progress\OPENED~2.8.
proenv>
```

Note that the proDebugEnable requires process elevation (you need administrator rights on your machine). As you're using an administrator account in this workshop, you didn't see the usual dialog box.

You can now restart the task ; you'll see this message:

[[img/10-02.png]]

Click on OK to discard the message and execute the procedure. You should see a message window.

[[img/10-03.png]]

We'll now create the debugger configuration in VS Code ; create `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to ABL process",
      "type": "abl",
      "request": "attach",
      "hostname": "localhost",
      "mode": "legacy",
      "port": 3099,
      "pause": true,
      "localRoot": "${workspaceFolder}"
    }
  ]
}
```

Open the "Run and Debug" view (Ctrl + Shift + D), you will see an entry in the combo-box at the top of the view.

[[img/10-04.png]]

Start the GUI task again in debugger mode. Once you see the "Use port 3099..." dialog box, click on the green arrow next to "Attach to ABL process". VS Code will switch to the "Debug Console" view. Click on the "Pause" button at the top of the window.

[[img/10-05.png]]

Then click on the OK button in the "Use port 3099..." dialog box. The AVM session is suspended at line 12, as shown in the "Call stack". The content of the variables can also be inspected.

[[img/10-06.png]]

You can control the execution of the process using the controls in the top right corner, and with the following keyboard shortcuts:

[[img/10-07.png]]

* F5: continue until next breakpoint
* F10: step over (execute next statement in current procedure)
* F11: step into (execute next statement in current procedure or in subprocedures)
* Shift-F11: step out (execute until next statement in calling procedure)

Breakpoints can be set by clicking in the left gutter:

[[img/10-08.png]]

You can now play with the debugger. A few examples:
* Add executable statements in include file. The debugger will follow the include stack.
* Add buffers to temp-tables or database tables, and watch the content of those buffers
* Add procedures, functions, objects, and watch the call stack, parameters and variables
* ...

---

[Next chapter](11-Remote)
