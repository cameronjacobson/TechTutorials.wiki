## Application Installation

Wow, that may already seem like we've covered a lot, but we're just getting started.  That was all that we needed to do in order to get Ubuntu20.10 installed as a VirtualBox VM on our machine.  I am looking forward to when that entire section of my documentation on this tutorial becomes obsolete because Ubuntu20.10 will (hopefully soon) become stable and will subsequently be hosted by cloud providers.  There may have been some third-party who has already created an Ubuntu20.10 AMI for us, but our mission here is to do things "from scratch".  I'm obviously not saying we could've done any of this without the tools we've been using to accomplish the tasks so far, but we're going straight to the source.  We're not depending on "middle-men" to create AMIs for us, we're simply using the tools as they've been provided to the public, direct from the website of the projects in question (ie. Ubuntu, VirtualBox, etc).

I promise we'll be getting to the "container stuff" soon, but for now we need to concentrate on downloading and installing the software we'll be using on the VM.

Applications we'll be installing:
1. [[Buildah|https://buildah.io/]]
2. [[Podman|https://podman.io/]]
3. [[Git|https://git-scm.com/]]
4. [[PHP8|https://www.php.net/]]
5. PHP Dependencies
6. Podman Dependencies

We'll also need to install any dependencies of the above projects as well.  Luckily Buildah, Podman, and Git are already integrated with Ubuntu20.10's version of their package manager `apt`.

All of the following are being executed from the console where we have SSH'd into the VM.

### Install Buildah
```
$ sudo apt-get install buildah
  << Output Suppressed >>
```
### Install Podman
```
$ sudo apt-get install podman
  << Output Suppressed >>
```
### Install Git
```
$ sudo apt-get install git
  << Output Suppressed >>
```
### Install PHP8
```
$ git clone https://github.com/php/php-src.git
  << Output Suppressed >>
$ cd php-src
$ git checkout PHP-8.0.8
  << Output Suppressed >>
```
### Install PHP Dependencies
```
$ sudo apt install -y pkg-config build-essential autoconf bison re2c \
                    libxml2-dev libsqlite3-dev
```

### Install Podman Dependencies
```
$ sudo apt-get install runc
```

You could of course combine the above `sudo apt-get` commands as follows `sudo apt-get -y install buildah podman git`.  I'm just trying to be more explicit in the instructions.

You may notice we didn't technically "install" PHP8.  That is because those instructions sort of merge with and become part of the instructions for working with the tools we just downloaded (namely buildah), so the next section we'll begin working on creating our PHP8 container "from scratch".
> Next: [[Create PHP Container|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container]]