# Trolling users
![why](http://clipart-library.com/images_k/troll-face-transparent-png/troll-face-transparent-png-1.png)

1. [Windows](#winblows)
2. [Linux](#linux)
3. [MacOS](#macos)

## Windows <a name="winblows"></a>
1. Download sqlite3-tools :trollface: 
2. unzip the zip :trollface: 
3. move it to the levels.db directory :trollface:
4. replace address bar with cmd :trollface: 
5. `sqlite3 levels.db` :trollface: 
6. [funny moment :trollface:](#howtosqlite)

## Linux <a name="linux"></a>
### Install sqlite3
#### Arch based (eg. Manjaro, Endevour OS, Garuda, Arco....)
`pacman -Sy sqlite`
#### Debian based (eg. Ubuntu, Pop OS, Zorin OS, KDE Neon....)
`apt install sqlite3`
#### Gentoo
`emerge dev-db/sqlite`
#### Red Hat based (eg. Fedora, OpenSUSE, RedHat Enterprise Linux)
For RHEL or any other distro that uses `yum` as it's package manager [diy](#otherdistro)
`zypper install sqlite3` for OpenSUSE, Fedora and distros that derive from them
#### Any other distro <a name="otherdistro"></a>
1. `wget https://www.sqlite.org/2022/sqlite-autoconf-3390200.tar.gz`
2. `tar xvfz sqlite-autoconf-3390200.tar.gz`
3. `cd sqlite-autoconf-3390200`
4. `./configure`
5. `make`
6. `make install`
7. Give an upvote this [answer](https://serverfault.com/a/747592)
Also if your not here from `yum`, then please make a new issue for a new distro, if it has a package manager
#### MacOS <a name="macosbrew"></a>
use `brew install sqlite`

#### Anyway <a name="anywayl"></a>
1. Open terminal :trollface: 
2. cd to the `private_server` directory
3. `sqlite3 levels.db` :trollface: 
4. [funny moment :trollface:](#howtosqlite)

## MacOS <a name="macos"></a>
MacOS is similar to linux (both derive of unix)
so you can install go [with brew](#macosbrew) or `Precompiled Binaries for Mac OS X (x86)` on the [sqlite download page](https://www.sqlite.org/download.html), 
use the [linux instructions](#anywayl) :trollface: 

## How to SQLite3 <a name="howtosqlite"></a>
to delete level :trollface: use `delete where id = *insertid* from levels;`  
rip levels :trollface: :skull: `delete where id = * from levels;`  
override levels :trollface: `update levels set data = "*ctrl+v impossible data*" where id = *insertid*;`