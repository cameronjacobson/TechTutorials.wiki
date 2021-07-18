## VirtualBox (headless) - setup

Setting up VirtualBox is out-of-scope.  Once you have VirtualBox and the applicable Extension Pack installed on the VM's host machine you should have access to a CLI utility called VBoxManage.

Many of the parameters will be specific to the environment you're installing to.  I've filled those in with sane values so you can see how I've formatted these commands for myself.

Also note, your environment may not have some of the features I've turned "on" below.  For example, if your CPU doesn't have hardware virtualization instructions then your system will complain if you try to turn "hwvirtex" on.  Anything that doesn't work below shouldn't be necessary and you should be able to just skip them.  Also note, the allocated resources (ex. cpus, memory, and hard drive size).  Be sure to use sane values for your hardware when deciding what to allocate to your VM.

### Base VM Setup Instructions

```
// FROM THE HOST MACHINE
$ mkdir -p /home/username/VirtualBox/Ubuntu/UBUNTU_20.10/dvd
$ cd /home/username/VirtualBox/Ubuntu/UBUNTU_20.10/dvd
$ wget https://releases.ubuntu.com/20.10/ubuntu-20.10-live-server-amd64.iso
$ cd ..

  # DOWNLOAD EXTENSION PACK and place it in your current directory, then run:
$ VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-x.x.xx.vbox-extpack
  # This step only needs to be done once on the host, before you create your first VM

$ VBoxManage createvm --name UBUNTU_20.10 --basefolder \
  /home/username/VirtualBox/Ubuntu/UBUNTU_20.10 --ostype Ubuntu_64 --default --register
$ VBoxManage modifyvm UBUNTU_20.10 --memory 4096
$ VBoxManage modifyvm UBUNTU_20.10 --cpus 4
$ VBoxManage modifyvm UBUNTU_20.10 --vrde on
$ VBoxManage modifyvm UBUNTU_20.10 --hwvirtex on
$ VBoxManage modifyvm UBUNTU_20.10 --hpet on
$ VBoxManage modifyvm UBUNTU_20.10 --cpuexecutioncap 85
$ VBoxManage modifyvm UBUNTU_20.10 --cpuhotplug on
$ cd /home/username/VirtualBox/Ubuntu/UBUNTU_20.10
$ VBoxManage createhd --filename "UBUNTU_20.10.vdi" --size 10000
$ VBoxManage createmedium dvd --filename /home/username/VirtualBox/UBUNTU_20.10/dvd --size 1000
$ VBoxManage storageattach UBUNTU_20.10 --storagectl "IDE" --port 0 --device 1 \
   --type dvddrive --medium /home/username/VirtualBox/Ubuntu/UBUNTU_20.10/dvd/ubuntu-20.10-live-server-amd64.iso
$ VBoxManage storageattach UBUNTU_20.10 --storagectl "SATA" --port 0 --device 0 \
   --type hdd --medium UBUNTU_20.10.vdi
```

### Remote into your VM to install the operating system

Installing the Ubuntu operating system is out-of-scope, however I should mention that the entire tutorial will ONLY use command-line tools, so while installing your operating system there will be no need to install any XWindows systems.  You will only need to remote in using remote desktop tools once for this installation process.

If you're new to Headless VMs you may be wondering how you can get to the installation GUI in the first place in order to perform the installation.  The good news is it's pretty straightforward.  As was mentioned above, if you're installing VirtualBox for the first time you'll also need to ensure you're installing the appropriate version of the Extension Pack.  The extension pack is what contains the "vrde" functionality.  Since we turned this feature "on" in the above VBoxManage commands, by default when your VirtualBox virtual machine is started up it will open a socket on port 3389 in order to listen for an incoming connection from a "remote desktop" client.

If your desktop is Windows, there is an app called "Remote Desktop Connection".  When you open this app you'll see a simple interface like this:

![Remote Desktop Connection screenshot](https://github.com/cameronjacobson/TechTutorials/raw/main/screenshots/php8_buildah/remote_desktop_connection.png)

If your desktop is Linux, you could use something like [[Rdesktop|https://wiki.debian.org/Rdesktop]] or [[Remmina|https://ubuntu.com/tutorials/access-remote-desktop#1-overview]]

The important thing for configuring these tools will be the IP address of your host machine, which will be specific to your environment, and the port#, which by default for everyone should be 3389.  Plug this data into the remote desktop application of your choice and you will be remoted into the virtual machine that we just finished setting up.

The last step to this process, before you can remote in, is to start your VM.  You can do that with the following command:

```
$ VBoxManage startvm UBUNTU_20.10 --type headless
```

### Port-forwarding SSH for inbound SSH connections to your VM

One thing that I find convenient is being able to SSH into my Virtual Machines from other machines.  .  In order to avoid any complex networking configuration, I find the easiest way to get SSH up-and-running on my VMs is via Port-Forwarding.  This is a feature built into the VBoxManage command provided by VirtualBox.

This command should get port-forwarding up and running for you.  In order to run the following command you will need to know the IP address of your VM.  You can get that by running `$ ip addr` from the command prompt of your VM while you're remoted in.

```
 # First stop your VM from the HOST machine:
$ VBoxManage controlvm "UBUNTU_20.10" poweroff
 # This is run on your HOST
$ VBoxManage modifyvm "UBUNTU_20.10" --natpf1 "guestssh,tcp,{HOSTIP},{HOSTPORT},{GUESTIP},{GUESTPORT}"

  EX:
$ VBoxManage modifyvm "UBUNTU_20.10" --natpf1 "guestssh,tcp,192.168.5.10,2222,10.0.15.20,22"
 # Then start it back up again
$ VBoxManage startvm UBUNTU_20.10 --type headless
```

### Set-up key-based SSH authentication on your VM

While you're remoted into your VM you will need to take several steps in order to get your VM's sshd service configured appropriately.  I'm going to take time to go over this because I have worked on more projects than I'd like to admit where they weren't set up for using key-based authentication on their Linux machines.  It's so easy to setup, and so much more secure than password-based authentication, that we're going to go through all the steps here so hopefully many more organizations will begin doing this.  That, of course, depends on how many people end up reading this far :)

VirtualBox DOES have a capability to allow clipboard pasting from a remote session into a VM window, but I have at times not been able to figure out why it's not working for me.  It probably can have a lot of different reasons, such as which VirtualBox extension pack you're running, which remote desktop software you're running, and perhaps even which OS you're installing, etc.  So I'm going to go through the more tedious process here.  Otherwise, if your clipboard can paste into your VM, you'll be able to skip the section titled "SSH Password Authentication" below.

### SSH Password Authentication

At this point your Ubuntu OS should be installed, and you should be remoted in at the command prompt.  If you did install an XWindows server on your VM, go ahead and open a console window.  Here, depending on the options you selected while installing your OS, you may find that the SSH daemon isn't installed yet.  Let's do that now.

```
 # The daemon in question is "sshd", so let's see which package contains this binary
$ dpkg -S sshd
<< Output Suppressed>>

 # The console output indicates we need to install the "openssh-server" package
$ sudo apt-get install openssh-server
<< Output Suppressed >>
```

Now that we have `sshd` we can go ahead and make sure the daemon is started `$ sudo service sshd start`.

Next we need to turn on Password authentication:
1. `$ sudo vi /etc/ssh/sshd_config`
2. Uncomment the line `#PasswordAuthentication yes`
3. Save the file with the new changes
3. restart sshd `$ sudo service sshd restart`
4. From your host (or other remote desktop) you should now be able to ssh into your VM `$ ssh vm_username@{HOST IP ADDRESS} -p 2222`.
5. You will be prompted for the password of the user you're logging in as.

### SSH Key-based Authentication

Once you have enabled Password Authentication, and have ssh'd into the VM, now it's time to do a few things to enable key-based authentication.  I'm going to concentrate here on a Linux configuration.  If you're using Windows you could install [[cygwin|https://www.cygwin.com/]] and the instructions will be the same.  For now I'm leaving [[Putty|https://www.putty.org/]] as out-of-scope.

1. Confirm whether your user account already has an ssh key
2. If not, create the SSH key
3. Copy the public Key of that public/private key pair from the HOST
4. Paste the public key into the `authorized_keys` file on the VM.
5. Open `/etc/ssh/sshd_config` in your text editor
 `a) DISABLE password-based authentication`
 `b) ENABLE key-based authentication`
6. Save the file and restart your `sshd` service

The following instructions require you to have a console open in both the VM (ssh session) and
the remote machine you are ssh'ing FROM (here referred to as REMOTE):
```
# 1 - REMOTE CONSOLE
$ cat ~/.ssh/id_rsa.pub
 << Output Suppressed>>
 # If there is output, then you can skip step #2.  '~' expands to '/home/username'

# 2 - REMOTE CONSOLE
$ ssh-keygen -t rsa
 << Output Suppressed >>
 # For the sake of simplicity for this tutorial it's fine to just select
 #  defaults when prompted by just pressing <Enter>
 #  This will create 2 files /home/username/.ssh/id_rsa and /home/username/.ssh/id_rsa.pub

# 3 - REMOTE CONSOLE
$ cat ~/.ssh/id_rsa.pub
 << Output Suppressed >>
 # Copy the above output into your Clipboard

# 4 - VM CONSOLE
$ vi /home/username/.ssh/authorized_keys
 # copy the contents of /home/username/.ssh/id_rsa.pub from the REMOTE console into the above file in the VM console

# 5 - VM CONSOLE
$ sudo vi /etc/ssh/sshd_config
 #a) Change "PasswordAuthentication yes" to "PasswordAuthentication no"
 #b) Uncomment "#PubkeyAuthentication yes"

# 6 - VM CONSOLE
$ sudo service sshd restart
 # You should notice now, when you try to `ssh` into the VM from the host where
 # your public key was copied from, that you will not be prompted and will be
 # taken immediately to a command prompt

```

### Other Considerations - SSH key-based authentication

- I've included instructions for a more verbose set of instructions.  There is also a cli utility called `ssh-copy-id` which, now that you're familiar with what underlies this technology, will should make the above steps more concise.
- If you're in an environment where you don't want to use your `id_rsa.pub` key, you can always name the file differently when prompted during the prompts from the `ssh-keygen` command.
- If you decide to rename the file, when you `ssh` into the VM, you will need to explicitly name the file you're using as your key:
```
$ ssh -i ~/.ssh/other_key {HOST IP ADDRESS} -p 2222
```
- OR you could always setup the remote host / ssh key mapping in the `~/.ssh/config` file.  In the below file, "Host" is referring to the address of the Host that you're logging INTO (ie. the machine that is "hosting" the VM, which will subsequently "port-forward" your connection to the VM because you're trying to ssh into port 2222).
```
Host {HOST IP ADDRESS}
 IdentityFile ~/.ssh/other_key
```
> Next: [[Application Installation|https://github.com/cameronjacobson/TechTutorials/wiki/php8_buildah_install]]