This extension requires a Qore Language interpret (and some of additional modules) installed in your system to be fully functional. The steps required for it are described below for each operating system.

The presence of Qore is not mandatory if you disable the `Qore: Use QLS` option in vscode Settings. In this case the functionality of this plugin will be limited.

## Installation of Qore Language

### MS Windows

1. You need to download a Qore Windows Build from. For now we have special builds of Qore for MS Windows/vscode editor located at:
   https://github.com/qorelanguage/qore-vscode/releases
1. Unpack the zip file and copy all files and directories into location where do you have an access. We will use `c:\qore` in this example
1. Open Settings in Visual Code editor and find `Qore: Executable` (Path to the Qore language interpreter (inluding the binary). Keep it empty to use system PATH one). Then enter a Qore binary location into the input line. It will be `c:\qore\bin\qore.exe` in our example.
1. Restart Visual Code. All should work now.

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