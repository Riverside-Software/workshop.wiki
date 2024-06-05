CABL stands for Code Analyzer for ABL, and can report bugs, vulnerabilities and other bad practices on your source code. CABL is written and maintained by Riverside Software, and requires a license to execute the entire set of rules. When no license is available, CABL will execute sample rules from the commercial set, such as unused variables. Open any procedure, and add a new variable, then save the file. The `define variable` line will be highlighted in blue, meaning that an information message is available on this line. You can use the problems view or put the cursor over the line to display the message:

[[img/09-01.png]]

Enabling the commercial set of rules requires two steps:
* license key configuration
* rules configuration

## License key configuration

Open VS Code settings, then go to the Extensions -> ABL configuration, and copy & paste this value to the CABL License entry.
```
AAECAQAAAY/9R18MAAAAAABMS0BXb3Jrc2hvcABMYW5ndWFnZVNlcnZlcgBQUk9HUkVTUwByc3N3LW9lLW1haW4ACizfcgzFFPgYDvqIUgr4/LYa4R79kWEpAWnx65R+/KsDuSo6keQyh3bEKFhdSZdmsMxJo9ZwnHrMzLoRO9cX/IbCf5DKgluc7iI6rL0w1DEp0VZPYOwLv+YT7QII7Gewip3477W/khPi5ZPcW9j0P+BZJZEuNEFM5D618fajyYOCOc7PiZMFRjkHtCWHF2qtdlA/fF1hPz/SRxVtPf+ULNX276NA/EQhJzeQN0JufrSIA5NpCjooIr+zsUZw+NntPi7NhrULdb9rfQI+2aYvbjNm9E8cnLflt+yDwaTikYsMdmQj99t1YAC+XJoChKqHZj3pvlIP6TBL/G2gpegIgQ==
```

## Rules configuration

While it's possible to connect to your SonarQube instance from Progress Developer Studio and automatically inherit from the project settings, it is currently not possible to do that in VS Code. This means that the CABL rules have to be configured directly in the project. Create a new file `.vscode/cabl.json`, and copy & paste this content:

```json
{
  "activeRules": [
    {
      "name": "UnusedVariable",
      "repository": "rssw-oe-main",
      "class": "eu.rssw.antlr.proparse.checks.UnusedVariable",
      "parameters": [
        {
          "name": "skipSharedVars",
          "value": false
        },
        {
          "name": "skipVarInFrames",
          "value": false
        }
      ]
    },
    {
      "name": "VariableAssignedButNotRead",
      "repository": "rssw-oe-main",
      "class": "eu.rssw.antlr.proparse.checks.VariableAssignedButNotRead"
    },
    {
      "name": "VariableReadButNotAssigned",
      "repository": "rssw-oe-main",
      "class": "eu.rssw.antlr.proparse.checks.VariableReadButNotAssigned"
    },
    {
      "name": "ExpressionNoEffect",
      "repository": "rssw-oe-main",
      "class": "eu.rssw.antlr.proparse.checks.ExpressionNoEffect",
      "parameters": [
        {
          "name": "reportComHandleAttributes",
          "value": false
        }
      ]
    },
    {
      "name": "NoUndo",
      "repository": "rssw-oe-main",
      "class": "eu.rssw.antlr.proparse.checks.NoUndo",
      "parameters": [
        {
          "name": "requireExplicitNoUndo",
          "value": false
        }
      ]
    }
  ]
}
```

Restart the language server, then save the procedure that you modified previously. You'll see that the unused variable problem is visible, but also that the variable doesn't have the no-undo keyword.

[[img/09-03.png]]

If you add the no-undo keyword and assign a value to the variable, then save the file, the issue list will be different: a value is assigned to the variable, but the variable is not used anywhere, so there's probably still a problem with the logic in the procedure.

[[img/09-04.png]]

Add a display statement with this variable to get rid of the previous issue.

Another example of potential bug in your code is the detection of expression that don't have any effect. There's a compiler warning for some expressions: add `1 = 0.` in your procedure then save. The usual compiler warning is displayed, as well as the issue raised by the CABL rule:

[[img/09-05.png]]

There are however many patterns that are not detected by the compiler; add `foo + foo + 1.` in your code. This kind of typo is very usual, the equals symbol (almost always) being on the same key as the plus symbol. CABL will highlight here that nothing will happen in this statement. There's no "Quick fix" available for now, but that will come in future versions !

[[img/09-06.png]]


---

[Next chapter](10-Debugger)
