The purpose of this page is to instruct new developers on how to get started working on Project Aurum on a Windows machine.

## Go
### Installing Go
Follow thiese instructions: [Installing go on linux.](https://tecadmin.net/install-go-on-linuxmint/)

Verify installation by running `go env` and `go version`.

## Git
### Installing Git

Run the following commands:

`sudo apt-get update`

`sudo apt-get install git`

That's all for git.

## VSCode
### Installing VSCode

Follow [these instructions.](https://computingforgeeks.com/install-visual-studio-code-on-ubuntu-18-04-linux-mint-19/)

## Aurum
### Getting the repository

In your terminal run:

`go get github.com/SIGBlockchain/project_aurum/...`

If you're encountering libc problems, run the following:

`sudo apt-get update`
`sudo apt-get install build-essential`

Then try again.

Run `go env`. This should show your `GOPATH`. Navigate to `GOPATH/src/github.com` and verify you have the `SIGBlockchain` repository.

You're all done!
