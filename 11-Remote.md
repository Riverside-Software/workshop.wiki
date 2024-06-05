Visual Studio Code Remote Development allows you to use a container, remote machine, or the [Windows Subsystem for Linux](https://learn.microsoft.com/windows/wsl) (WSL) as a full-featured development environment. Full documentation can be read [here](https://code.visualstudio.com/docs/remote/ssh-tutorial).

In our workshop, we'll connect your own laptop to the EC2 instance over an SSH connection. The SSH server is already configured on the EC2 instance, you can start it from the Windows Services. Click on the start button of the "OpenSSH SSH Server":
[[img/11-01.png]]

Install VS Code on your own machine, and the "Remote - SSH" extension from Microsoft:
[[img/11-02.png]]

SSH connection is usually done with private / public key. Save the private key to a text file on your machine:
```
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAAAMwAAAAtzc2gtZW
QyNTUxOQAAACDQZTGNB/lO5YWgrMWcXqb3DyaLi4c0zHgZ2FxSlE1SYAAAAKCDhZzOg4Wc
zgAAAAtzc2gtZWQyNTUxOQAAACDQZTGNB/lO5YWgrMWcXqb3DyaLi4c0zHgZ2FxSlE1SYA
AAAEAn2ey3ReyxZGOx8V6caYGXZgGSZWBeGpn2sFAgMZ9jm9BlMY0H+U7lhaCsxZxepvcP
JouLhzTMeBnYXFKUTVJgAAAAHWFkbWluaXN0cmF0b3JARUMyQU1BWi1DVkdJTEJJ
-----END OPENSSH PRIVATE KEY-----
```
You can use any file name for this private key.

In VS Code, execute the command "Open SSH Configuration File...":
[[img/11-03.png]]

Select the config file in your user directory. As the location depends on your user name, you'll see something different on your machine:
[[img/11-04.png]]

The file can already be present ; in this case, append new lines at the end of the file:
[[img/11-05.png]]

Add those lines at the end of the file. You'll have to modify the HostName and IdentityFile values to match your environment.
```
Host EC2
  HostName ec2-52-50-108-156.eu-west-1.compute.amazonaws.com
  User administrator
  IdentityFile C:\Users\GillesQUERRET\Desktop\ec2.txt
```

When done, execute command "Connect to Host":
[[img/11-06.png]]

And select "EC2" entry.
[[img/11-07.png]]

That will open a new window, with a purple status bar (which means Remove Development VS Code). The bottom left corner also shows "SSH: EC2", so you know that you're connected to the EC2 instance through SSH.

[[img/11-08.png]]

 You can now click on the "Open Folder" link, and select "C:\workshop\Chapter3".

[[img/11-09.png]]

Select the "Trust authors" to confirm that the directory is safe, then open src/test1.p.

[[img/11-10.png]]

You'll see that the files are exactly where you saved them in the previous chapters. Just one detail: there's no syntax highlight, and nothing happens when you save the file. The reason is that extensions are handled differently by the local VS Code and the remote VS Code. Open the Extensions tab, search for "OpenEdge ABL" (by Riverside Software), and click on the "Install in SSH: EC2" button:

[[img/11-11.png]]


After the installation of the plugin, the language server will fail to start:
[[img/11-13.png]]

Configuration is also handled differently in Remote Development. Execute command "Open remote settings (JSON)" to configure the location of OpenEdge installs. 

[[img/11-12.png]]

The content of the file should be:
```json
{
  "abl.configuration.runtimes": [
    {
        "name": "12.8",
        "path": "C:\\Progress\\OpenEdge-12.8"
    }
  ]
}
```

Restart the language server.

---

[Next chapter](12-DotNet)

