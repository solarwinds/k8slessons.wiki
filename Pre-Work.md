# Pre-Work

## Installation


** NOTE TO WINDOWS USERS**
Please install the [Chocolatey package manager](https://chocolatey.org) if you don't have it already.

### Basics
You should have the following installed on your laptop **prior** to the
workshop.

* Git
* Go
* Docker (be sure you have a version that contains Kubernetes and you've turned Kubernetes on in settings)
* kubectl (the Kubernetes CLI tool)

### Mage
[Mage](https://magefile.org) is a Make-like build tool that simplifies working with Go projects on multiple platforms.

```bash
go get -u -d github.com/magefile/mage
cd $GOPATH/src/github.com/magefile/mage
go run bootstrap.go
```


### Kubectl

#### macOS

`brew install kubectl`

#### Windows

`choco install kubernetes-cli`


### Helm
We will be using the [Kubernetes package manager Helm](https://helm.sh) during some of the hands-on portion of our workshop:

#### macOS

`brew install kubernetes-helm`

#### Windows

`choco install kubernetes-helm`

After installation, you must install Tiller, the server side component:

`helm init`

