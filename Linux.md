## Installation

Installation has been tested on Ubuntu based Linux Mint so other Debian derivatives will most likely work. If using other type of Linux adjust the commands to your needs.

First check for kvm compatibility:

`$ sudo kvm-ok`

if _kvm-ok_ command is not available, you can also try (should return '1' or 'Y'):

`$ egrep -c '(vmx|svm)' /proc/cpuinfo`

<br>

If KVM is supported you can continue. If not, the KVM support issue needs to be solved first.
***

Install KVM:

`$ sudo apt -y install qemu-kvm`

Install libvirt:

`$ sudo apt -y install libvirt-dev bridge-utils libvirt-daemon-system libvirt-daemon virtinst bridge-utils libosinfo-bin libguestfs-tools virt-top`

Add user to libvirt group:

`$ sudo adduser $USER libvirt`

**Note**: if $USER was not a member of 'libvirt' and was only now added, please _logout_ + _login_ before continuing)

Start libvirt service and make it start automatically at boot:
```
$ sudo systemctl enable libvirtd
$ sudo systemctl start libvirtd
```

Give user permission to the libvirt socket:

`$ sudo setfacl -m user:$USER:rw /var/run/libvirt/libvirt-sock`

Install [virt-manager](https://virt-manager.org) (optional, but recommended GUI to manage virtual machines):

`$ sudo apt -y install virt-manager`

Install Vagrant and libvirt provider plugin
```
$ sudo apt -y install vagrant
$ vagrant plugin install vagrant-libvirt
```

Install git (if not already installed):

`$ sudo apt -y install git`

<br>

You should now be set. Continue to [Set-up](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/tree/qemu-combined#set-up).

<br>

**Note**: Vagrant plugins need to be kept manually updated, so when needed or suggested, do run:

`$ vagrant plugin update`

---

<br>

## libvirt Configuration
* Change [EnableNFS](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L31) to `true`
* Change [NFSVersion](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L39) to `4` (`3` might also work)
* Change [VMProvider](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L48) to `libvirt`

All done. Continue to [Use](https://github.com/NatLibFi/NDL-VuFind2-Vagrant#use).