1. CABL (Code Analyzer for ABL) is a tool developed by Riverside Software that reports bugs, vulnerabilities, and other bad practices in your source code. It requires a license to execute the full set of rules. Without a license, CABL will only execute sample rules from the commercial set, such as detecting unused variables.

   Install the extension from the marketplace:.

   [[img/08-01.png]]

2. Once installed, the SonarLint welcome screen will appear:

   [[img/08-02.png]]

3. To configure the connection to your SonarQube server, follow these steps:

   * Open the "SonarLint CABL" view.
   * Click on the "Add SonarQube Connection" button.

   Please note that SonarCloud connection is not supported for ABL and will not be supported in the future.

   [[img/08-03.png]]

4. We'll use a SonarQube instance hosted by Riverside Software. Enter `https://sonar3.riverside-software.fr` in the Server URL field, then click on the "Generate token" button. 
   Click "Open" on the window : 
   [[img/08-04.png]]

	This action will open a web browser pointing to the SonarQube server URL. Use `workshop` as username and `Workshop2025!` as password. If authentication is successful, you'll see an "Allow SonarLint connection" screen.

   [[img/08-05.png]]

5. Click on the "Allow connection" button. The token box in the VS Code window will be automatically filled. Finally, click on the "Save connection" button to complete the setup.

   [[img/08-06.png]]

6. Now that the SonarQube connection is set up, we'll attach the current project to the SonarQube project. This will automatically retrieve the quality profile (i.e., the rules executed on the ABL code), the settings, and all issues flagged as false positives or "won't fix" so they don't appear in VS Code. Click on the "+" icon next to the SonarQube server name to proceed.

   [[img/08-07.png]]

7. The SonarQube instance used for this workshop contains only a single project. Select this project, and a message will confirm that the current project is now bound to it.

   [[img/08-08.png]]

   [[img/08-09.png]]

8. Opening any ABL source file will now trigger CABL rules to execute on-the-fly. For example:

   [[img/08-10.png]]

---

[Next chapter](09-Debugger)
