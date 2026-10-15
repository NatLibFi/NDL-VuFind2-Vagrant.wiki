## Installation
You can install Vagrant and QEMU however you wish. However, [Homebrew](https://brew.sh) is a convenient way to handle installations on macOS and is strongly recommended to make things simple.

Homebrew needs [Xcode Command Line Tools](https://mac.install.guide/commandlinetools/index.html) to be installed first. Current Homebrew installations should take this into consideration automatically so you may also try skipping this step:

`% xcode-select --install`

---

After that, install Homebrew:

`% /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Turn off analytics (optional):

`% brew analytics off`

Install Vagrant:

`% brew install vagrant`

Install QEMU:

`% brew install qemu`

Install Vagrant QEMU provider plugin:

`% vagrant plugin install vagrant-qemu`

<br>

Due to macOS updates breaking open port check on macOS 15.8+/26.7+/27.0+ it is necessary to copy the workaround script for the time being:
`% cp Vagrantfile.macos-fix ~/.vagrant.d/Vagrantfile`

<br>

That's it. Continue to [Set-up](https://github.com/NatLibFi/NDL-VuFind2-Vagrant#set-up).

<br>

**Note**: When using Homebrew it is strongly advised to keep the installations upgraded, so from time to time, do run:
  
`% brew upgrade`  
`% brew cleanup` (optional, removes unneeded packages)

Also, remember to keep the Vagrant plugins updated by running:

`% vagrant plugin update`

***

<br>

## QEMU Configuration

### Intel CPU Mac
* Change [VMProvider](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L48) to `qemu`
* Use the account password in [NT compatible format](https://github.com/ppggff/vagrant-qemu#3-vagrant-smb-synced-folders-require-the-account-password-to-be-stored-in-an-nt-compatible-format)

If the account password cannot be set to NT compatible format (not enough permissions when using e.g. a centrally managed computer) you can use RSync instead of SMB-sharing:
* Change [QemuSharing](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L88) to `rsync`
* Change [RSYNC](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/dev.conf.sample#L32) to `true`

(Optionally you can also try using the gatling-rsync plugin instead of the build-in rsync, but the usefulness may vary so this is not really recommended:
* Install the vagrant-gatling-rsync plugin  
`% vagrant plugin install vagrant-gatling-rsync`
)

<br>

You are set. Continue to [Use](https://github.com/NatLibFi/NDL-VuFind2-Vagrant#use).

---

### Apple Silicon CPU Mac
* Change [VMProvider](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L48) to `qemu`
* Change [QemuHostCPU](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L82) to `arm`
* Use the account password in [NT compatible format](https://github.com/ppggff/vagrant-qemu#3-vagrant-smb-synced-folders-require-the-account-password-to-be-stored-in-an-nt-compatible-format)

If the account password cannot be set to NT compatible format (not enough permissions when using e.g. a centrally managed computer) you can use RSync instead of SMB-sharing:
* Change [QemuSharing](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L88) to `rsync`
* Change [RSYNC](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/dev.conf.sample#L32) to `true`

(Optionally you can also try using the gatling-rsync plugin instead of the build-in rsync, but the usefulness may vary so this is not really recommended:
* Install the vagrant-gatling-rsync plugin  
`% vagrant plugin install vagrant-gatling-rsync`
)

<br>

You are set. Continue to [Use](https://github.com/NatLibFi/NDL-VuFind2-Vagrant#use).