Installation instructions:
- [macOS](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/wiki/macOS)
- [Linux](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/wiki/Linux)

---
Windows use is untested and mentioned only as a small courtesy. If you still want to go ahead you can first download and install [Vagrant](https://www.vagrantup.com) and after that either download and install [VirtualBox](https://www.virtualbox.org) or enable [Hyper-V](https://developer.hashicorp.com/vagrant/docs/providers/hyperv). If latter, do not forget to also change the [VMProvider](https://github.com/NatLibFi/NDL-VuFind2-Vagrant/blob/master/VagrantConf.rb.sample#L48) after [Set-up](https://github.com/NatLibFi/NDL-VuFind2-Vagrant#set-up).

---
Top Tip:  
Add the files *composer.lock* and *package-lock.json* to the _.git/info/exlude_ file as they will/might change during the VM provision scripts running after `vagrant up`.

Alternatively, you can use 
> git update-index --skip-worktree composer.lock package-lock.json

(undo with _--no-skip-worktree_ option)

or
>git update-index --assume-unchanged composer.lock package-lock.json

should either suit your needs better.

See e.g. [here](https://stackoverflow.com/questions/13630849/git-difference-between-assume-unchanged-and-skip-worktree/13631525#13631525) for more info.