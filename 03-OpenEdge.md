ℹ️ OpenEdge is installed at `C:\Progress\OpenEdge-12.8`.

1. Open a command prompt, change the working directory to `C:\Workshop\Chapter3`, and execute `code .` (ensure you include the `.` after `code`).

   ![Command Prompt](img/03-01.png)

2. Open the Extensions tab in VS Code and search for "ABL extensions".

   ![Extensions Tab](img/03-02.png)

3. Select the extension from "Riverside Software" and install it.

   ![Riverside Software Extension](img/03-03.png)

4. After installation, you'll receive a notification to configure the OpenEdge runtime paths.

   ![Runtime Paths Notification](img/03-04.png)

5. Open the VS Code settings, navigate to the ABL configuration section, and click on the "Edit in settings.json" link for ABL runtimes.

   ![Edit in settings.json](img/03-05.png)

6. Add the following configuration to the `settings.json` file:

   ```json
   "abl.configuration.runtimes": [
     {
       "name": "12.8",
       "path": "C:\\Progress\\OpenEdge-12.8"
     }
   ]
   ```

Note: Although there is content assist for version numbers, you can specify any value here. This value can then be reused in any project configuration file.

---

[Next chapter](04-OpenEdgeProject)