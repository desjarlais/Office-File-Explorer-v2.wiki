# Windows - Instructions for downloading:

There are two versions of the tool you can use:

## Standalone / Portable
This version is located in the "Office File Explorer - Standalone.zip" download.  You only need to extract the contents of the zip file and run the .exe.  This is not a digitally signed executable, so you will need to use the Run Anyway option in Windows to allow the tool to run.

## Installer
If you use the installer file (Office File Explorer Setup.msi), this will install the application to your Program Files 

NOTE: If you see the following error, you will need to download the runtime for .NET 8:

https://dotnet.microsoft.com/download/dotnet/8.0

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/net6runtime.jpg)

# MacOS/Linux Instructions

1. Download the file "Office.File.Explorerv2.0.1.xx.zip" and extract the contents to a folder on your hard drive
2. Download and install the .NET 8.0.x runtime for your particular OS from here https://dotnet.microsoft.com/download/dotnet/8.0

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/runtimeinstall.jpg)

3. Open a command prompt and change the path to the folder from Step 1
4. type the command "dotnet "Office.File.Explorer.dll"" without the outer quotation marks (example below)

![](https://github.com/desjarlais/desjarlais.github.io/blob/master/img/commandprompt.jpg)

