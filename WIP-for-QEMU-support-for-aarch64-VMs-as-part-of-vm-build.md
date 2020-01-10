This page has details on how to try out the current WIP aarch64 support in vm-build.<BR>

We added aaarch64 VM support to the existing vm-build infrastructure.
This allows use of these VMs to build and test qemu.
We also added an optional config file, which allows for configuring the
VM in nonstandard ways.<BR>
Although we plan to work to get this into mainline QEMU, The current WIP for this project is here:
https://github.com/rf972/qemu/tree/aarch64vm_v0.1 <BR>

Note that this support is also being used by the lisa-qemu integration (https://github.com/rf972/lisa-qemu) in order to
enable easier testing and debug of varied hardware architectures.<BR>

To try this out you can see the available VMs via:<BR>

$ make vm-help

vm-build-ubuntu.aarch64         - Build QEMU in ubuntu aarch64 VM
vm-build-centos.aarch64         - Build QEMU in CentOS aarch64 VM
QEMU_CONFIG=/path/conf.yml      - Change path to VM configuration .yml file.
                                  See config_example.yml for file format details.

# To create the VM and build qemu inside it:<BR>
`$ make vm-build-ubuntu.aarch64`

# or to make the VM and ssh into it: <BR>
`$ make vm-boot-ssh-ubuntu.aarch64`

# Configuration yaml
We also support providing a configuration yaml file.  This allows passing specific arguments to qemu to configure the hardware.  For example, in our config_example.yaml, we configure a 4 NUMA node topology.
To use a specific configuration, just provide the configuration YAML like so:<br>
`$ QEMU_CONFIG=../tests/vm/config_default.yml make vm-boot-ssh-ubuntu.aarch64`
