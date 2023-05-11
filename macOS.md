## Installation
You can install Vagrant and QEMU however you wish. However, Homebrew is a convenient way to handle installations on macOS and is strongly recommended to make things simple.

Homebrew needs Xcode Command Line Tools to be installed first:

`% xcode-select --install`

***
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

***
That's it. Continue to [Set-up](https://github.com/NatLibFi/NDL-VuFind2-Vagrant#set-up).

## Configuration