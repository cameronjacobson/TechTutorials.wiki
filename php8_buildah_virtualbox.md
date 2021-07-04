## VirtualBox (headless) - setup

Setting up VirtualBox is out-of-scope.  Once you have VirtualBox and the applicable Extension Pack installed on the VM's host machine you should have access to a CLI utility called VBoxManage.

Many of the parameters will be specific to the environment you're installing to.  I've filled those in with sane values so you can see how I've formatted these commands for myself.

Also note, your environment may not have some of the features I've turned "on" below.  For example, if your CPU doesn't have hardware virtualization instructions then your system will complain if you try to turn "hwvirtex" on.  Anything that doesn't work below shouldn't be necessary and you should be able to just skip them.  Also note, the allocated resources (ex. cpus and memory).  Be sure to use sane values for your hardware when deciding what to allocate to your VM.

### Base VM Setup Instructions

```
// FROM THE HOST MACHINE
$ mkdir -p /home/username/VirtualBox/Ubuntu/UBUNTU_20.10
$ cd /home/username/VirtualBox/Ubuntu/UBUNTU_20.10
$ wget https://releases.ubuntu.com/20.10/ubuntu-20.10-live-server-amd64.iso
$ VBoxManage createvm --name UBUNTU_20.10 --basefolder \
  /home/username/VirtualBox/Ubuntu/UBUNTU_20.10 --ostype Ubuntu_64 --default
$ VBoxManage registervm /home/someone/VirtualBox/Ubuntu/UBUNTU_20.10/UBUNTU_20.10.vbox
$ VBoxManage modifyvm UBUNTU_20.10 --memory 4096
$ VBoxManage modifyvm UBUNTU_20.10 --cpus 4
$ VBoxManage modifyvm UBUNTU_20.10 --vrde on
$ VBoxManage modifyvm UBUNTU_20.10 --hwvirtex on
$ VBoxManage modifyvm UBUNTU_20.10 --hpet on
$ VBoxManage modifyvm UBUNTU_20.10 --cpuexecutioncap 85
$ VBoxManage modifyvm UBUNTU_20.10 --cpuhotplug on
$ cd /home/username/VirtualBox/Ubuntu/UBUNTU_20.10
$ VBoxManage createhd --filename "UBUNTU_20.10.vdi" --size 40000
$ VBoxManage createmedium dvd --filename /home/someone/VirtualBox/UBUNTU_20.10/
$ VBoxManage storageattach UBUNTU_20.10 --storagectl "IDE" --port 0 --device 1 \
   --type dvddrive --medium /home/someone/VirtualBox/Ubuntu/UBUNTU_20.10/ubuntu-20.10-live-server-amd64.iso
$ VBoxManage storageattach UBUNTU_20.10 --storagectl "SATA" --port 0 --device 0 \
   --type hdd --medium /home/someone/VirtualBox/Ubuntu/UBUNTU_20.10/UBUNTU_20.10.vdi
```

### Remote into your VM