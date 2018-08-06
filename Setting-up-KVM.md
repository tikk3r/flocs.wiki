# Obtain the operating system to virtualize
Before setting up the virtual machine, download the operating system of choice. Here we will use a minimal install of CentOS 7, which can be found [here](https://www.centos.org/download/). Save the ISO somewhere on the system where you can find it later. That's all.

# Install KVM
We will be using the Kernel-based Virtual Machine (KVM) for virtualization. This guide assumes a CentOS host system on the HPC Cloud. A quick check if your virtualization is possible is

    egrep -o '(vmx|svm)' /proc/cpuinfo

If there is output, you're good to go. If not, inquire if nested VMs can be enabled. Next we can install KVM with

    sudo yum -y groupinstall "Virtualization"
    sudo yum -y install qemu-img  libvirt libvirt-python libvirt-client

If everything succeeded, you should be able to run `virt-manager` to see a graphical interface to create virtual machines. If text looks like gibberish, it is likely due to some X11 packages missing. Install these with

    sudo yum -y install "@X Window System" xorg-x11-xauth xorg-x11-fonts-* xorg-x11-utils -y

