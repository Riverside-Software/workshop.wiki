At this stage, it's possible to compile code with references to .Net objects (as long as you have the right assemblies.xml file), but code completion is not available for .Net objects. In a first step, we'll create the assemblies.xml file, and reference it in the project.

Create `assemblies.xml`:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<references>
  <assembly name="System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
  <assembly name="System.Configuration, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.Core, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
  <assembly name="System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
  <assembly name="System.Deployment, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.Design, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.DirectoryServices, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.Drawing, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.Runtime.Serialization.Formatters.Soap, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.Security, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a"/>
  <assembly name="System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
  <assembly name="System.Xml, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
</references>
```

Then add this entry `openedge-project.json`:
```
"extraParameters": "-assemblies ."
```

Restart the language server, then declare a new variable of type `System.Object`. This should compile correctly in your environment.
However, no code completion will be available for this variable. First, we need to create the list of properties / methods / events for .Net.
Execute task `ABL: Generate assembly catalog`. A popup window will be displayed:
[[img/12-01.png]]

The expected generation time in our environment is around 1 minute, but it can be much higher in your environment (depending on the assemblies that you use). Once done, you'll see a new file `.builder/catalog.json`. Check that it contains at least a few entries (while the file will probably be thousands of lines long).
[[img/12-02.png]]

Restart the language server. You will see one line saying `Read catalog cache in 200 ms`:
[[img/12-03.png]]

This means that the JSON file has been loaded by the language server. You can now try code completion on .Net objects:
[[img/12-04.png]]

---

[Next chapter](13-VariousActions)

