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

# DOWNLOAD EXTENSION PACK and place it in this directory, then run:
$ VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-x.x.xx.vbox-extpack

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
$ VBoxManage createmedium dvd --filename /home/someone/VirtualBox/UBUNTU_20.10/dvd --size 1000
$ VBoxManage storageattach UBUNTU_20.10 --storagectl "IDE" --port 0 --device 1 \
   --type dvddrive --medium /home/username/VirtualBox/Ubuntu/UBUNTU_20.10/dvd/ubuntu-20.10-live-server-amd64.iso
$ VBoxManage storageattach UBUNTU_20.10 --storagectl "SATA" --port 0 --device 0 \
   --type hdd --medium /home/username/VirtualBox/Ubuntu/UBUNTU_20.10/UBUNTU_20.10.vdi
```

### Remote into your VM to install the operating system

Installing the Ubuntu operating system is out-of-scope, but if you're new to Headless VMs you may be wondering how you can get to the installation GUI in the first place in order to perform the installation.  The good news is it's pretty straightforward.  As was mentioned above, if you're installing VirtualBox for the first time you'll also need to ensure you're installing the appropriate version of the Extension Pack.  The extension pack is what contains the "vrde" functionality.  Since we turned this feature "on" in the above VBoxManage commands, by default when your VirtualBox virtual machine is started up it will open a socket on port 3389 in order to listen for an incoming connection from a "remote desktop" client.

If your desktop is Windows, there is an app called "Remote Desktop Connection".  When you open this app you'll see a simple interface like this:
![Remote Desktop Connection screenshot](https://github.com/cameronjacobson/TechTutorials/raw/main/screenshots/php8_buildah/remote_desktop_connection.png)
