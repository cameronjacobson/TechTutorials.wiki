## Application Installation

Wow, that may already seem like we've covered a lot, but we're just getting started.  That was all that we needed to do in order to get Ubuntu20.10 installed as a VirtualBox VM on our machine.  I am looking forward to when that entire section of my documentation on this tutorial becomes obsolete because Ubuntu20.10 will (hopefully soon) become stable and will subsequently be hosted by cloud providers.  There may have been some third-party to create the AMI for us already, but our mission here is to do things "from scratch".  I'm obviously not saying we could've done any of this without the tools we've been using to accomplish the tasks so far, but we're going straight to the source.  We're not depending on "middle-men" to create AMIs for us, we're simply using the tools as they've been provided to the public, direct from the website of the projects in question (ie. Ubuntu, VirtualBox, etc).

I promise we'll be getting to the "container stuff" soon, but for now we need to concentrate on downloading and installing the software we'll be using on the VM.

Applications we'll be installing:
1. [[Buildah|https://buildah.io/]]
2. [[Podman|https://podman.io/]]
3. [[Git|https://git-scm.com/]]
3. [[PHP8|https://www.php.net/]]

We'll also need to install any dependencies of the above projects as well.  Luckily Buildah and Podman are already integrated with Ubuntu20.10's version of their package manager `apt`.

### Install Buildah
```
$ sudo apt-get install buildah
```
### Install Podman
```
$ sudo apt-get install podman
```
### Install Git
```
$ sudo apt-get install git
```
### Install PHP8
```
$ git clone https://github.com/php/php-src.git
$ git checkout PHP-8.0.8
```
