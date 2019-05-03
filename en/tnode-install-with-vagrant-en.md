# T-Node installation using Vagrant

* First, you must have `Vagrant` installed.
* Create directory for your vagrant project. For example, `mkdir teuton-vagrant`.
* Move into that directory: `cd teuton-vagrant`.
* Download Vagrantfile

| Vagrantfile        | URL |
| ------------------ | ----|
| T-Node OpenSUSE VM | https://raw.githubusercontent.com/teuton-software/teuton/master/bin/vagrant.d/t-node-opensuse/Vagrantfile |
| S-Node OpenSUSE VM | https://raw.githubusercontent.com/teuton-software/teuton/master/bin/vagrant.d/s-node-opensuse/Vagrantfile |
* Run `vagrant up` to build your installed Virtual Machine.
* And that's all folk!

> Notice: If you plan to build T-node and S-node VMs, then you need to use separated directories for every Vagranfile.
