CABL stands for Code Analyzer for ABL, and can report bugs, vulnerabilities and other bad practices on your source code. CABL is written and maintained by Riverside Software, and requires a license to execute the entire set of rules. When no license is available, CABL will execute sample rules from the commercial set, such as unused variables. Open any procedure, and add a new variable, then save the file. The `define variable` line will be highlighted in blue, meaning that an information message is available on this line. You can use the problems view or put the cursor over the line to display the message:

[[img/09-01.png]]

Enabling the commercial set of rules requires two steps:
* license key configuration
* rules configuration

## License key configuration

Open VS Code settings, then go to the Extensions -> ABL configuration, and copy & paste this value to the CABL License entry.
```
AAECAQAAAYrGrN2sAAAAAABMS0BQVUcgQ2hhbGxlbmdlIFdvcmtzaG9wAExhbmd1YWdlU2VydmVyAFJTU1cAcnNzdy1vZS1tYWluAFTDmP0wfEd2QSXjABvqE1J0aewtk9IZ4bV+wR4m1Kc3JwUbAzdv1EelycbIuUbqnvy2SQP8L+1lwHG8X6XXrxPYNvfIWBvhMbUIjx7dkN9O/q6co2k1nMx+/ZRgdfpGCMIkGZacwtKYYQjR3JblpLgsg9hwP1ZjLFuAxfcgz+SZaqtQ5a7CmN6hI1Mnr498bUV9nf0Mc3aN2sxBlZczkas/aCvHHEffoZrSEszvR9m4YgkQswxAHUZzov53aTU6zNhwpWI+mUeguIyDR7LANy2lE75IMQYPbiW/77jle3TU72LxHWK4+GDE9ipvXwV/0Zcp7QTqpuv6Rch1EWDjHus=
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
