# Obtain the operating system to virtualize
Before setting up the virtual machine, download the operating system of choice. Here we will use a minimal install of CentOS 7, which can be found [here](https://www.centos.org/download/). Save the ISO somewhere on the system where you can find it later. That's all.

# Install KVM
We will be using the Kernel-based Virtual Machine (KVM) for virtualization. This guide assumes a Fedora or CentOS host sytsem. A quick check if your CPU supports virtualization is to run 

    egrep -o '(vmx|svm)' /proc/cpuinfo

If there is output, you're good to go. Next we install KVM with

    sudo dnf install -y qemu-kvm virt-manager virt-install

and, optionally, enable nested VMs with

    echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/qemu-system-x86.conf

