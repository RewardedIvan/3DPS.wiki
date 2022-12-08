# Using docker
![docker](https://machinelearningmedium.com/assets/images/docker.jpg)

1. [Using a binary](#bins)
2. [Windows](#winblows)
3. [Linux](#linux)
4. [MacOS](#macos)  
Most of the instructions are how to install docker lmao

## Binaries <a name="bins"></a>
1. Go to the [releases](https://github.com/RewardedIvan/3DPS/releases/latest)
2. Download your corresponding platform

## Windows <a name="winblows"></a>
Do you have docker installed?
[No](https://www.docker.com/products/docker-desktop/), [Yes](#continuew)  
While installing you should check `add to path`


#### Anyway <a name="continuew">

1. Clone this repo or download the [zip](https://github.com/RewardedIvan/3DPS/archive/refs/heads/sqlite3.zip)    
2. Unzip the zip lmao, if you haven't cloned it    
3. Go ahead and enter the docker directory    
4. Replace the address bar's content to `cmd`
![yes](https://i.imgur.com/3nohWDe.png)
5. `docker build . -f docker/Dockerfile --tag "3dps"`  
if anything fails with the building process, report it as a help issue, please look at the FAQ first, unless you know what your doing and absolutely sure it's a bug, then report it as a **bug**
6. `docker run --name 3dps --rm -d --volume "3dps:/db" -p 9991:9991 3dps` (also repeat this command if you want to start it again)
NOTE: to stop the container use `docker stop 3dps`
7. All should be fine :D

## Linux <a name="linux"></a>
Do you have docker installed?
[No](#idockerl), [Yes](#continuel)  

### Install Docker <a name="idockerl">
#### Arch based (eg. Manjaro, Endevour OS, Garuda, Arco....)
`pacman -Sy docker`
#### Debian based (eg. Ubuntu, Pop OS, Zorin OS, KDE Neon....)
`apt install docker.io`
#### Gentoo
`emerge app-containers/docker`
#### Red Hat based (eg. Fedora, OpenSUSE, RedHat Enterprise Linux)
`yum install docker-ce docker-ce-cli containerd.io` I recommend only for RHEL (RedHat Enterprise Linux)  
`zypper install docker` for OpenSUSE, Fedora and distros that derive from them
#### Any other distro
with a different package manager probably has the docker package,
I am assuming you know how to install packages if you are using it anyway,
also you should let me add it to this list (: (*make an issue*)
#### No?
install go and `go install github.com/docker/cli`
#### MacOS <a name="macosbrew"></a>
use `brew install docker`

#### Anyway <a name="continuel">

1. Clone this repo or download the [zip](https://github.com/RewardedIvan/3DPS/archive/refs/heads/sqlite3.zip)    
2. Unzip the zip lmao, if you haven't cloned it    
4. Open a terminal and `cd` to the repo directory
5. Create the "docker" group and add your self to it, if your package manager doesn't already do that `newgrp docker` or `groupadd docker`, `usermod -aG docker (username)` all of these commands as root, also you need to relogin, package manager or not.
6. `docker build . -f docker/Dockerfile --tag "3dps"`  
if anything fails with the building process, report it as a help issue, please look at the FAQ first, unless you know what your doing and absolutely sure it's a bug, then report it as a **bug**
7. `docker run --name 3dps --rm -d --volume "3dps:/db" -p 9991:9991 3dps` (also repeat this command if you want to start it again)
NOTE: to stop the container use `docker stop 3dps`
8. All should be fine :D

## MacOS <a name="macos"></a>

MacOS is similar to linux (both are unix-like)  
so you can install docker [with brew](#macosbrew) or using [docker desktop](https://www.docker.com/products/docker-desktop/)  
and use the same instructions or at least that's what I know  
