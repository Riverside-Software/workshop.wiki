## Propath entry on external directory

Open the project configuration file, and add a new propath entry (buildPath attribute). Note that backslashes have to be escaped in JSON files.
```json
    {
      "path": "c:\\workshop\\dependency",
      "type": "propath"
    }
```

Restart the language server ; an error will be thrown.
[[img/06-01.png]]

The language server complains because the propath does not exist on disk. Create the directory and restart the language server to get rid of the error. Create `c:\workshop\dependency\myInclude.i`, and define a temp-table in it:
```
define temp-table myTT no-undo
  field fld1 as int
  field fld2 as int
  field fld3 as char
  index myTT-PK is primary unique fld1.
```

Code completion will now be available for the temp-table as well if you add the reference in src/test1.p:

[[img/06-02.png]]

Due to a bug in the language server, you won't have code completion for file names in propath entries, but that works for file names in source directories. Typing F12 (or right click + Go to definition) while the caret is within the curly braces will open the include file.

## Propath entry on OpenEdge.Net.pl

OpenEdge.Net.pl is not present by default in the propath ; you can add it with this line:
```json
    {
      "path": "${DLC}/tty/netlib/openedge.net.pl",
      "type": "propath"
    }
```

Restart the language server. Code completion will be available for class names:
[[img/06-03.png]]

Note that accepting a class name will automatically add the `USING` statement (if required). There are multiple enhancement requests regarding the style of using statements ; this is considered and high on the priority list.

Documentation (javadoc style) can be added to propath entries. Add the `documentation` attribute to the propath entry:
```json
    {
      "path": "${DLC}/tty/openedge.core.pl",
      "type": "propath",
      "documentation": "C:\\workshop\\corelib.json"
    },
    {
      "path": "${DLC}/tty/netlib/openedge.net.pl",
      "type": "propath",
      "documentation": "C:\\workshop\\netlib.json"
    }
```

Restart the language server, and open src/test2.p, and copy & paste this code:

```abl
using OpenEdge.Core.Collections.* from propath.
using OpenEdge.Net.HTTP.*.
using OpenEdge.Net.URI.
using Progress.Json.ObjectModel.*.

define variable oClient as IHttpClient no-undo.
define variable oURI as URI no-undo.
define variable oRequest as IHttpRequest no-undo. 
define variable OResponse as IHttpResponse no-undo.
define variable oList as IList no-undo.

oURI = URI:Parse("http://example.com").
oRequest = RequestBuilder:GET(oURI):request.

oClient = ClientBuilder:Build():Client.
oResponse = oClient:Execute(oRequest).

if oResponse:StatusCode <> 200 then
    return error "Request Error: " + string(oResponse:StatusCode).
else do:
    message string(oResponse:StatusCode) + " -- " + oResponse:StatusReason.
    output to "target/output.html".
    put unformatted oResponse:entity.
    output close.
    message "target/output.html written".
end.

// OpenEdge.Core
oList = new List().
oList:Add(1, oClient).

quit.
```

[[img/06-04.png]]

---

[Next chapter](07-Execute-code)
