# Pre-Work

## Installation


**NOTE TO WINDOWS USERS**
* Please install the [Chocolatey package manager](https://chocolatey.org) if you don't have it already.
* Run your commands in a Powershell prompt as admin

### Basics
You should have the following installed on your laptop **prior** to the
workshop.

* Git
* Go
* Docker (be sure you have a version that contains Kubernetes and you've turned Kubernetes on in settings)

Other steps follow.

### This Repo!
We'll be working with branches in this repo, so clone it into the proper location in the $GOPATH.

#### macOS

```
mkdir $GOPATH/src/github.com/solarwinds
cd $GOPATH/src/github.com/solarwinds
git clone git@github.com:solarwinds/k8slessons
```

#### Windows

```
mkdir $env:GOPATH\src\github.com\solarwinds
cd $env:GOPATH\src\github.com\solarwinds
git clone git@github.com:solarwinds/k8slessons
```

### dep
We have a couple minor dependencies to install. Make sure you have [Dep](https://github.com/golang/dep) on your box and then run the `ensure` command to install:

#### macOS

```
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
cd $GOPATH/src/github.com/solarwinds/k8slessons
dep ensure
```

#### Windows

```
choco install dep
dep init
cd $env:GOPATH\src\github.com\solarwinds\k8slessons
dep ensure
```


### Mage
[Mage](https://magefile.org) is a Make-like build tool that simplifies working with Go projects on multiple platforms.

#### macOS
```
go get -u -d github.com/magefile/mage
cd $GOPATH/src/github.com/magefile/mage
go run bootstrap.go
```

#### Windows
```
go get -u -d github.com/magefile/mage
cd $env:GOPATH\src\github.com\magefile\mage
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


### Postman
Postman is a front-end to Curl. [Download and install](https://www.getpostman.com) the proper version for your platform.

