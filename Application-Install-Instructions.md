# Windows - Instructions for downloading:

### .NET Runtime Installed
If you already have the .net runtime installed or you don't mind installing the runtime on your machine, use the following instructions.

NOTE: If you don't want to install the .NET runtime, use the download link that says "standalone", this is a regular .exe with all the files needed from .NET in the folder already, so there is no installing needed, just run the executable.

If you don't mind installing the .NET Runtime or you have it installed already, you can use these instructions:

1. Download the file "Office.File.Explorer-v2.0.1.xx.zip" to your local hard drive
2. Right-click on the .zip file once it has finished downloading and click on Properties
3. In the General tab, click on the "Unblock" check box
4. Click Ok
5. Create a new folder called "Office File Explorer"
6. Open the .zip file and extract the contents into the folder created from step 5
7. Double-click on the .exe
   7a. It is possible you get a warning about running executables
   7b. if you do click More Info and click Run Anyway 
   7c. (keep in mind, you are saying you trust this .exe)

NOTE: If you see the following error, you will want to download the runtime for .NET 6:

https://dotnet.microsoft.com/download/dotnet/6.0

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/net6runtime.jpg)

### Portable / Standalone
If you would like to use a fully portable version of the application, download the file "Office File Explorer - Standalone.zip". This has everything needed for the application as well as all of the .net runtime included in the .exe.  There are two extra dependencies which is why there is a "runtimes" folder and "schemas" folder included in the zip, so you will need to extract that folder and leave it in the same location as the .exe.

### ClickOnce / Automatic Updates
If you would like to have a setup/install type experience, you can use the following instructions to get the installer which should allow updates to be pushed automatically to the application.

[Click Here](https://desjarlais.github.io/PublishedApps/OFE/Publish.html) for ClickOnce AutoUpdate Version

* To install ClickOnce AutoUpdate, click on the Install link and then click the Install button
* This will download a file called "setup.exe" and you will likely get prompted, correctly about this potentially being a dangerous download
* Depending on your browser, you will need to decide whether to keep / download the file
* Once the file is downloaded, you can run "setup.exe" and it will install the .Net Runtime if it does not exist
* Then it will install the application
* With this version, once updates are made to the application, the app should notice the changes and prompt you to download and install the new changes.

# MacOS/Linux Instructions

1. Download the file "Office.File.Explorerv2.0.1.xx.zip" and extract the contents to a folder on your hard drive
2. Download and install the .NET 6.0.x runtime for your particular OS from here https://dotnet.microsoft.com/download/dotnet/6.0

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/runtimeinstall.jpg)

3. Open a command prompt and change the path to the folder from Step 1
4. type the command "dotnet "Office.File.Explorer.dll"" without the outer quotation marks (example below)

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/commandprompt.jpg)

