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
9. [[Run the "Hello World" app|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_container#run-the-hello-world-app]]

### Create a container
This step comes straight from the Buildah tutorial linked above:
```
$ sudo -s
# newcontainer=$(buildah from scratch)
```
Notice the "from scratch" reference.  This, by definition, means we are starting with an empty container.
### Mount the container
This step also comes straight from the Buildah tutorial:
```
# scratchmnt=$(buildah mount $newcontainer)
```
### Install PHP8
Here we're mostly going to be following the PHP installation instructions as provided on the php-src [[README.md|https://github.com/php/php-src/blob/master/README.md]] file from GitHub.  The one difference being that we're going to set a value for a `configure` option called "prefix".  This thread on [[askubuntu.com|https://askubuntu.com/questions/891835/what-does-prefix-do-exactly-when-used-in-configure]] does a great job explaining what this will do.  More precisely, if you were to run `# echo $scratchmnt` to view the value of the `$scratchmnt` variable that we set in the previous step you'll notice that the value of that variable is in fact a DIRECTORY PATH.  That is the value we're going to use when setting our `--prefix` value.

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
Now that we're about to run our container, the container runtime needs to be configured to know what to run inside the container in order to initialize it:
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
Time to install apt-file to help us troubleshoot this:
```
# apt-get install apt-file
 << Output Suppressed >>
# apt-file update
 << Output Suppressed >>
# apt-file search standard_init_linux.go
golang-github-opencontainers-runc-dev: /usr/share/gocode/src/github.com/opencontainers/runc/libcontainer/standard_init_linux.go
```
It's hard for me to believe that a file that's part of a package we installed from `apt` is missing.  Especially from a heavily used package like `runc`.  So it's far more likely that this error is because the runtime ran into an issue with our application.  But the only 2 files involved are `php` and `helloworld.php`.  We've already confirmed those are already committed to our image.  Though a search through the system won't show that this `.go` file exists on our system, the output indicates that it's part of the "dev" package, which means it's already compiled into the binary that we installed with `apt-get`.  Many of you may already know what the issue is, but for the sake of the readers who don't I'm going to try to step through this troubleshooting to make it clearer.
### Add Strace to the container
My favorite tool, for dealing with bugs that aren't easy for the tooling you use on a day-to-day basis, is `strace`.  This will essentially "hook into" your process between user space and the kernel and show on a far more granular level what a process is doing.  Obviously the error message we got when we ran `podman` wasn't very helpful so let's install it.  But we're going to be deploying this to our container.  Let's do that the same way we did with PHP.
```
# git clone https://github.com/strace/strace.git
 << Output Suppressed >>
# cd strace
# git checkout v5.12
# ./bootstrap
# ./configure --prefix=$scratchmnt --enable-mpers=no
 << Output Suppressed >>
# make
 << Output Suppressed >>
# make install
 << Output Suppressed >>
```
Now let's load the new "entrypoint" for runc and commit our changes:
```
# buildah config --cmd "/bin/strace /bin/php /helloworld.php" $newcontainer
# buildah commit $newcontainer new-php8-image
# podman run new-php8-image
standard_init_linux.go:228: exec user process caused: no such file or directory
```
Same error.
### Troubleshoot Strace
So this is going to require a little bit of a deeper dive.  But with an initial review of what files were added to the container from strace it gives us room for that insight.  You see, it appears that ONLY 2 binaries were installed into the `$scratchmnt` directory when I installed strace.  If strace was working it certainly would've shown some output.  At least an initial syscall generated by PHP I would think.  But it didn't.  Now it seems that the problem lies with `strace`.  And strace doesn't contain any supporting files inside the container, so the ONLY thing that could be missing here (as far as strace is concerned) would be "shared objects".  Shared objects are a technique of compilation where the compiler will set up the binary to dynamically link to external binaries.  There are benefits like reduced memory footprint and reduced disk usage, but the obvious issue here is that our binaries aren't as instantly compatible with containers as we may have hoped.  The good thing is that there are tools that should help us fix this (if it is the problem).
```
# ldd $scratchmnt/bin/strace
        linux-vdso.so.1 (0x00007fff6e6d6000)
        librt.so.1 => /lib/x86_64-linux-gnu/librt.so.1 (0x00007eff98906000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007eff9871c000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007eff986fa000)
        /lib64/ld-linux-x86-64.so.2 (0x00007eff98ac9000)
```
NICE.  There are only a few shared objects.  It should be easy for us to test the theory.
```
# mkdir -p $scratchmnt/lib/x86_64-linux-gnu
# cp /lib/x86_64-linux-gnu/librt.so.1 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libc.so.6 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libpthread.so.0 $scratchmnt/lib/x86_64-linux-gnu/
# mkdir $scratchmnt/lib64
# cp /lib64/ld-linux-x86-64.so.2 $scratchmnt/lib64/
# buildah commit $newcontainer new-php8-image
# podman run new-php8-image
/bin/strace: test_ptrace_get_syscall_info: PTRACE_TRACEME: Operation not permitted
/bin/strace: ptrace(PTRACE_TRACEME, ...): Operation not permitted
/bin/strace: PTRACE_SETOPTIONS: Operation not permitted
/bin/strace: detach: waitpid(9): No child processes
/bin/strace: Process 9 detached
```
Looks like we're getting somewhere.  Strace is telling us something now that it's running, but it immediately exits with an error.  The important part of the error is the part that reads `PTRACE_TRACEME: Operation not permitted`.  What it's telling us is that the `PTRACE_TRACEME` operation (sent via the ptrace syscall) is not permitted.  A quick search online will show that there are a large number of request types that the kernel handles via the ptrace syscall.  This could get time-consuming if we had to list in our container's configuration EVERY ptrace request type that we wanted to allow.  The nice thing is this isn't necessary.  Linux has an abstraction separate from syscalls, since not all syscalls require a process to have "privileged" authorization, called "capabilities".  It is the `CAP_SYS_PTRACE` "capability" that the container runtime will be checking for since it's one of those sets of capabilities a process can have if it is run inside of a privileged process, which should make it possible for us to enable strace in our container simply by whitelisting this capability inside our container's runtime.  Podman gives us the ability to specify (via configuration or via cli) which capabilities we want to allow our containerized processes to run.

A quick look at the `/etc/containers/containers.conf` configuration file shows us which capabilities Buildah would typically allow by default:
```
# List of default capabilities for containers. If it is empty or commented out,
# the default capabilities defined in the container engine will be added.
#
# default_capabilities = [
#    "AUDIT_WRITE",
#    "CHOWN",
#    "DAC_OVERRIDE",
#    "FOWNER",
#    "FSETID",
#    "KILL",
#    "MKNOD",
#    "NET_BIND_SERVICE",
#    "NET_RAW",
#    "SETGID",
#    "SETPCAP",
#    "SETUID",
#    "SYS_CHROOT",
# ]
```
According to the above config file, only if we uncommented those default capabilities would they be enabled.  Otherwise it defaults to our container runtime `runc`.  The `runc` [[container specification|https://github.com/opencontainers/runc/blob/master/libcontainer/SPEC.md#security]] lists which capabilities are enabled by default:
```
Capability		Enabled
CAP_NET_RAW		1
CAP_NET_BIND_SERVICE	1
CAP_AUDIT_READ		1
CAP_AUDIT_WRITE		1
CAP_DAC_OVERRIDE	1
CAP_SETFCAP		1
CAP_SETPCAP		1
CAP_SETGID		1
CAP_SETUID		1
CAP_MKNOD		1
CAP_CHOWN		1
CAP_FOWNER		1
CAP_FSETID		1
CAP_KILL		1
CAP_SYS_CHROOT		1
```
### Fix Strace issues
We've already fixed part of the `strace` issue by copying shared objects used by the binary into the container directory structure.  Now we just have to run `strace` while enabling the `CAP_SYS_PTRACE` capability: 
```
# podman run --cap-add=CAP_SYS_PTRACE new-php8-image
---------------- TRUNCATED OUTPUT --------------
writev(2, [{iov_base="/bin/php", iov_len=8}, {iov_base=": ", iov_len=2}, {iov_base="error while loading shared libra"..., iov_len=36}, {iov_base=": ", iov_len=2}, {iov_base="libresolv.so.2", iov_len=14}, {iov_base=": ", iov_len=2}, {iov_base="cannot open shared object file", iov_len=30}, {iov_base=": ", iov_len=2}, {iov_base="No such file or directory", iov_len=25}, {iov_base="\n", iov_len=1}], 10/bin/php: error while loading shared libraries: libresolv.so.2: cannot open shared object file: No such file or directory
) = 122
exit_group(127)                         = ?
+++ exited with 127 +++
```
Now it's really starting to look like progress.  Once we added the `CAP_SYS_PTRACE` capability it allowed `strace` to output error info from the `php` binary.  Note the part where it says `error while loading shared libraries: libresolv.so.2`.
### Fix PHP8 issues
The most recent output from the container told us that it can't open the shared object "libresolv.so.2".  Let's see if the `php` binary is linking to this shared object:
```
# ldd $scratchmnt/bin/php
        linux-vdso.so.1 (0x00007fff3f5c6000)
        libresolv.so.2 => /lib/x86_64-linux-gnu/libresolv.so.2 (0x00007fcc5f275000)
        libutil.so.1 => /lib/x86_64-linux-gnu/libutil.so.1 (0x00007fcc5f270000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fcc5f121000)
        libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007fcc5f11b000)
        libxml2.so.2 => /lib/x86_64-linux-gnu/libxml2.so.2 (0x00007fcc5ef6c000)
        libsqlite3.so.0 => /lib/x86_64-linux-gnu/libsqlite3.so.0 (0x00007fcc5ee2d000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fcc5ec41000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fcc604ba000)
        libicuuc.so.67 => /lib/x86_64-linux-gnu/libicuuc.so.67 (0x00007fcc5ea55000)
        libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007fcc5ea38000)
        liblzma.so.5 => /lib/x86_64-linux-gnu/liblzma.so.5 (0x00007fcc5ea0f000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fcc5e9ed000)
        libicudata.so.67 => /lib/x86_64-linux-gnu/libicudata.so.67 (0x00007fcc5ced4000)
        libstdc++.so.6 => /lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007fcc5ccf0000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fcc5ccd5000)
```
It is!  Let's copy all of those shared objects into our container now like we did with `strace`.  Keep in mind that we already copied some when we were troubleshooting `strace`:
```
# cp /lib/x86_64-linux-gnu/libresolv.so.2 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libutil.so.1 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libm.so.6 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libdl.so.2 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libxml2.so.2 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libsqlite3.so.0 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libicuuc.so.67 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libz.so.1 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/liblzma.so.5 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libicudata.so.67 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libstdc++.so.6 $scratchmnt/lib/x86_64-linux-gnu/
# cp /lib/x86_64-linux-gnu/libgcc_s.so.1 $scratchmnt/lib/x86_64-linux-gnu/
# buildah commit $newcontainer new-php8-image
# podman run --cap-add=CAP_SYS_PTRACE new-php8-image
 ** Truncated Output **
+++ exited with 0 +++
```
### Run the "Hello World" app.
Notice how I never really suggested that we try to add the `CAP_SYS_PTRACE` capability to the container's runtime configuration.  Since we can add capabilities on an ad-hoc basis, especially when troubleshooting it's probably going to almost always be better to dynamically add the capability when you run the container from the command line.  If you take these kinds of precautions, if your container were to become compromised and you ended up allowing the `strace` binary to be shipped in a production container by accident, the runtime won't be able to execute it.  That's a very nice benefit to having the encapsulation and isolation that container runtimes provide.

Looks like our container ran through completely in the last section.  Now let's fix our "entrypoint", commit the changes then re-run and see what we get!
```
# buildah config --cmd "/bin/php /helloworld.php" $newcontainer
# rm $scratchmnt/bin/strace*
# buildah commit $newcontainer new-php8-image
<< Output Suppressed >>
# podman run new-php8-image
Hello, World!
```

> Congratulations for getting this far!  Keep an eye out, I'm not sure how frequently I'll be doing it, but I hope to continue to write more as I think of interesting ways to talk about containers as well as other technology that I find interesting.