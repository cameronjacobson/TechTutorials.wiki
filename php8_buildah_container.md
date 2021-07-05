## Create a PHP8 Container with Buildah

So far we have [[spun up a Virtual Box VM with Ubuntu 20.10|php8_buildah_env]], and we've [[installed all of the required tools|php8_buildah_install]].  Now we're ready to build our PHP8 container.  Some who are already familiar with Buildah may recognize some of the commands I'm using here.  To keep things simple I'm following the [[Buildah tutorial|https://github.com/containers/buildah/blob/main/docs/tutorials/01-intro.md#building-a-container-from-scratch]] partially in order to bootstrap the creation of my container.

Here is a basic outline of the steps we'll be taking:

1. [[Create a container|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#create-a-container]]
2. [[Mount the container|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#mount-the-container]]
3. [[Install PHP8|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#install-php8]]
4. [[Troubleshoot our container (there will be issues)|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#troubleshoot-issues-part-1]]
5. [[Add Strace to the container (for troubleshooting)|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#add-strace-to-the-container]]
6. [[Troubleshoot Strace (part 2)|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#troubleshoot-strace]]
7. [[Fix Strace issues|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#fix-strace-issues]]
8. [[Fix PHP8 issues|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#fix-php8-issues]]
9. [[Deploy a "Hello World" app into our container|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#deploy-a-hello-world-app-into-our-container]]
10. [[Run the "Hello World" app|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#run-the-hello-world-app]]

### Create a container
This step comes straight from the Buildah tutorial linked above:
```
$ sudo -s
# newcontainer=$(buildah from scratch)
```
### Mount the container
This step also comes straight from the Buildah tutorial:
```
# scratchmnt=$(buildah mount $newcontainer)
```
### Install PHP8
Here we're mostly going to be following the PHP installation instructions right on the php-src [[README.md|https://github.com/php/php-src/blob/master/README.md]] file from GitHub.  The one difference being that we're going to set a value for a `configure` option called "prefix".  This thread on [[askubuntu.com|https://askubuntu.com/questions/891835/what-does-prefix-do-exactly-when-used-in-configure]] does a great job explaining what this will do.  More precisely, if you were to run `# echo $scratchmnt` that we ran in the step previously you'll notice that the value of that variable is in fact a DIRECTORY PATH.  That is the value we're going to use when setting our `--prefix` value.

Also you'll note that all of the "Shell Prompts" (ie. $) have now turned to "#".  This is NOT essential for most of the installation of PHP, but in order to preserve the value of our shell environment `$newcontainer` and `$scratchmnt`, for convenience we're just going to build PHP from the 'superuser' prompt.
```
# cd /path/to/php-src
# ./buildconf
 << Output Suppressed >>
# ./configure --prefix=$scratchmnt
 << Output Suppressed >>
# make -j4
  // Use "-j{NUM CPUs}", mine has 4. This will speed up compilation
 << Output Suppressed >>
# make install
 << Output Suppressed >>
```
Now we can see our PHP installation all bundled into our container:
```
# echo $scratchmnt
# ls $scratchmnt
 << Output Suppressed >>
```
This step isn't absolutely essential, but if you run an `ls -lah` you'll see that there are many artifacts now in the php-src directory owned by root.  Being a bit OCD about things like that I'd prefer to update ownership.  The only reason this happened is because we ran `make` as root.
```
# chown -R username:username /path/to/php-src
```
We're almost ready to try running our "Hello, World" program.  Here is the contents of that file:
```
<?php echo "Hello, World!".PHP_EOL;
```
Let's make sure it works as expected:
```
# $scratchmnt/bin/php helloworld.php
Hello, World!
```
Next we'll copy that file into our container:
```
# buildah copy $newcontainer helloworld.php /
# ls $scratchmnt
bin  helloworld.php  include  lib  php  var
```
Now when we run our container, the container runtime needs to know what to run in order to initialize it:
```
# buildah config --cmd "/bin/php /helloworld.php" $newcontainer
```
Here we commit everything we've done so far, then look at the metadata buildah can provide to us to see that everything is where it's supposed to be:
```
# buildah commit $newcontainer new-php8-image
# buildah containers
CONTAINER ID  BUILDER  IMAGE ID     IMAGE NAME                       CONTAINER NAME
12a8c534eb87     *                  scratch                          working-container
# buildah images
REPOSITORY                 TAG      IMAGE ID       CREATED          SIZE
localhost/new-php8-image   latest   33ac7f456dc5   13 seconds ago   148 MB
```
Ok, let's run it:
```
# podman run new-php8-image
standard_init_linux.go:228: exec user process caused: no such file or directory
```
DOH!

### Troubleshoot issues (part 1)

### Add Strace to the container

### Troubleshoot Strace

### Fix Strace issues

### Fix PHP8 issues

### Deploy a "Hello World" app into our container

### Run the "Hello World" app.

