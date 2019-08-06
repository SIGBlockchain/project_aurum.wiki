The purpose of this page is to instruct new developers on how to get started working on Project Aurum on a MAC OS X machine (10.14.5).

# Homebrew Note
if you wish to install and manage Go, VSCODE, and all other software via homebrew package manager, please click the table of contents link below and skip the Go, Git, and VSCode instructions

# 
* [Go](#Go)
* [Git](#Git)
* [VSCode](#VSCode-Recommended)
* [Aurum](#Aurum)
* [Homebrew installation of all software](#Homebrew-tutorial)

![golang gopher](https://i.pinimg.com/originals/aa/0a/d0/aa0ad0954496b210a269e22a9acbd438.png)
## Go
### Installing Go
Visit the [Go Downloads page](https://golang.org/dl/) and download the MAC OX X featured download file.

To see your currently installed go version, open up a command-line shell and type `go version`

Confirm that you have go version 1.12+.
### Setting the GOPATH (optional)
Type go env to and locate gopath. Your path should look something like /Users/YOUR_MAC_OS_USER_ACCOUNT_NAME/.go/
To set your path, type: export GOPATH=”$HOME/THE_DIRECTORY_YOU_WANT (for me is is /Users/admin/.go)


This is where your `GOPATH` is set by default. If you wish to change your `GOPATH`, follow [these instructions.](https://github.com/golang/go/wiki/SettingGOPATH)

![git](https://pbs.twimg.com/profile_images/603998639879524353/hsgXEiRX.png)
## Git
### Installing Git
Git is already available on MAC OS X
### Installing Github Desktop (recommended)
Visit the [Github Desktop page](https://desktop.github.com/) and download Github Desktop.

![vscode](https://code.visualstudio.com/assets/favicon.ico)
## VSCode (Recommended)
### Installation
Most of the current developers use VSCode. While it isn't a requirement for development, it is recommended because it integrates nicely with Github Desktop and it has good support for Go.

To install VSCode, visit the [Visual Studio Code download page](https://code.visualstudio.com/download) and download VSCode for MAC OS X.

Make sure you also get the Go extension from the VSCode marketplace. You can follow [these directions](https://code.visualstudio.com/docs/editor/extension-gallery) to see how to download extensions.

![aurum](https://raw.githubusercontent.com/SIGBlockchain/project_aurum/master/assets/aurumLogocropped.png)
## Aurum
### Getting the repository
Open Git Bash and run `go get github.com/SIGBlockchain/project_aurum/...`

Go to your `GOPATH`, then confirm you have pulled down the project by navigating to the directory `GOPATH\src\github.com\SIGBlockchain\project_aurum`

## Homebrew-tutorial
### Further reading
The following link is a great tutorial for installing Go via homebrew. Homebrew is a package manager that you can manage your go installation, vscode, and any other software you are likely to use for this project. Please visit the following link if you are interested (NOTE, please uninstall go and vscode before following this tutorial as there could be potential conflicts)

[Tutorial for installing go and vscode via brew](https://medium.com/@AkyunaAkish/setting-up-a-golang-development-environment-mac-os-x-d58e5a7ea24f)