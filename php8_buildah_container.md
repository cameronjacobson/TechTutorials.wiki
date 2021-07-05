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
Here we're mostly going to be following the PHP installation instructions right on the php-src README.md file from GitHub.  The one difference being that we're going to set a value for a `configure` option called "prefix".  This thread on [[askubuntu.com|https://askubuntu.com/questions/891835/what-does-prefix-do-exactly-when-used-in-configure]] does a great job explaining what this will do.  More precisely, if you were to run `# echo $scratchmnt` that we ran in the step previously you'll notice that the value of that variable is in fact a DIRECTORY PATH.  That is the value we're going to use when setting our `--prefix` value.
```
cd /path/to/php-src
```
### Troubleshoot issues (part 1)

### Add Strace to the container

### Troubleshoot Strace

### Fix Strace issues

### Fix PHP8 issues

### Deploy a "Hello World" app into our container

### Run the "Hello World" app.

