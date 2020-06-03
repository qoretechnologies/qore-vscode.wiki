This extension requires a Qore Language interpreter (and some additional modules) to be installed in your system to be fully functional. The steps required for it are described below for each operating system.

The presence of Qore is not mandatory if you disable the `Qore: Use QLS` option in vscode Settings. In this case the functionality of this plugin will be limited.

## Installation of Qore Language

### MS Windows

1. You need to download a Qore Windows Build (64 bit). For now we have special builds of Qore for MS Windows/vscode editor located at:
   https://github.com/qorelanguage/qore-vscode/releases
2. Unpack the qore-0.9.0-git.zip file and copy all files and directories into location where you have an access. We will use `c:\qore` in this example
3. Open Settings in Visual Code editor (`ctrl + ,`) and find `Qore: Executable` (Path to the Qore language interpreter (inluding the binary). Keep it empty to use system PATH one). Then enter a Qore binary location into the input line. It will be `c:\qore\bin\qore.exe` in our example. If you write the settings directly into `settings.json` file, then do not forget escaping - the location should then look similar to this: `c:\\qore\\bin\\qore.exe`.
4. Restart Visual Code. Everything should work now.

### Linux

Some distributions contain Qore language already. In this case you need to install following packages:
* qore
* qore-json-module

For binary packages see:
https://github.com/qorelanguage/qore/wiki/openSUSE-Build-Service

Use build from source code if you are using a distribution with no packages available:
https://github.com/qorelanguage/qore/wiki/General-Source-and-Download-Info

### Mac OS X

TODO/FIXME