The purpose of this page is to instruct new developers on how to get started working on Project Aurum on a Windows machine.

* [Go](#Go)
* [Git](#Git)
* [VSCode](#VSCode-Recommended)
* [Aurum](#Aurum)

![golang gopher](https://i.pinimg.com/originals/aa/0a/d0/aa0ad0954496b210a269e22a9acbd438.png)
## Go
### Installing Go
Visit the [Go Downloads page](https://golang.org/dl/) and download the Microsoft Windows featured download file.

To see your currently installed go version, open up a command-line shell and type `go version`

Confirm that you have go version 1.12+.
### Setting the GOPATH (optional)
To find your `GOPATH`, do windows key + R then type `%USERPROFILE%\go`

You can also run a command: 
- `go env | Select-String -Pattern "GOPATH"` (powershell)
- `go env | findstr "GOPATH"` (command prompt)


This is where your `GOPATH` is set by default. If you wish to change your `GOPATH`, follow [these instructions.](https://github.com/golang/go/wiki/SettingGOPATH)

![git](https://pbs.twimg.com/profile_images/603998639879524353/hsgXEiRX.png)
## Git
### Installing Git
Go to the [Git Downloads page](https://git-scm.com/downloads) and download Git for Windows.
### Installing Github Desktop (recommended)
Visit the [Github Desktop page](https://desktop.github.com/) and download Github Desktop.

![vscode](https://code.visualstudio.com/assets/favicon.ico)
## VSCode (Recommended)
### Installation
Most of the current developers use VSCode. While it isn't a requirement for development, it is recommended because it integrates nicely with Github Desktop and it has good support for Go.

To install VSCode, visit the [Visual Studio Code download page](https://code.visualstudio.com/download) and download VSCode for Windows.

Make sure you also get the Go extension from the VSCode marketplace. You can follow [these directions](https://code.visualstudio.com/docs/editor/extension-gallery) to see how to download extensions.

![aurum](https://raw.githubusercontent.com/SIGBlockchain/project_aurum/master/assets/aurumLogocropped.png)
## Aurum
### Getting the repository
Open Git Bash and run `go get -v github.com/SIGBlockchain/project_aurum/...`

Go to your `GOPATH`, then confirm you have pulled down the project by navigating to the directory `GOPATH\src\github.com\SIGBlockchain\project_aurum`

Note that you will need a `gcc` compiler installed in order to run `sqlite3`. In the likely case you are unable to run Aurum because you don't have one, simply follow [these instructions](https://github.com/mattn/go-sqlite3#windows) and you should be good to go. 

## Ubuntu for Windows
As of October 2019, everyone who codes on windows will require either Ubuntu for Windows or Windows Subsystem for Linux to be able to run linux commands/scripts on their windows machine.

### Ubuntu
- https://tutorials.ubuntu.com/tutorial/tutorial-ubuntu-on-windows#0