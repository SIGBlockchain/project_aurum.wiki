The purpose of this page is to instruct new developers on how to get started working on Project Aurum.

[Windows](#Windows)

[Mac OS](#Mac-OS)

[Linux](#Linux)

# Windows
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
## Git
### Installing Git
Go to the [Git Downloads page](https://git-scm.com/downloads) and download Git for Windows.
### Installing Github Desktop (recommended)
Visit the [Github Desktop page](https://desktop.github.com/) and download Github Desktop.
## Aurum
### Geting the repository
Open Git Bash and run `go get github.com/SIGBlockchain/project_aurum/...`

Go to your `GOPATH`, then confirm you have pulled down the project by navigating to the directory `GOPATH\src\github.com\SIGBlockchain\project_aurum`

## Installing VSCode

# Mac OS

# Linux
