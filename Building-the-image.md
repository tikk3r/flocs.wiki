# Requirements
To build Singularity images several software packages need to be installed inside the VM where the image will be built. All of these will be installed when running [vm_essentials.sh](https://github.com/tikk3r/lofar-grid-hpccloud/blob/master/vm_essentials.sh), but are listed here as well for clarity.

**Singularity dependencies**

    sudo yum install -y build-essential libtool autotools-devel automake autoconf libarchive-devel

**SquashFS tools**

    Needed if you want to create images using the SquashFS file system, e.g. the qcow2 format that Singularity uses by default.

    sudo yum install -y squashfs-tools

**Singularity**

Kind of why we are here...

    git clone https://github.com/singularityware/singularity.git
    cd singularity
    ./autogen.sh
    ./configure --prefix=/usr/local
    make
    sudo make install

By default singularity installs in `/usr/local/bin`, which is not in the path for sudo commands. Edit the relevant file with

    sudo visudo

and add `/usr/local/bin` to the `secure_path` entry.

# Optional
The software in this section is optional.

## Docker
The OS-included Docker may not be the newest version (at least not on CentOS). To install the current latest release, do the following:

    sudo yum -y remove docker \
                      docker-client \
                      docker-client-latest \
                      docker-common \
                      docker-latest \
                      docker-latest-logrotate \
                      docker-logrotate \
                      docker-selinux \
                      docker-engine-selinux \
                      docker-engine
    sudo yum install -y yum-utils \
      device-mapper-persistent-data \
      lvm2
    sudo yum-config-manager \
        --add-repo \
       https://download.docker.com/linux/centos/docker-ce.repo
    sudo yum -y install docker-ce

## Building

For detailed information about Singularity, please visit their documentation: https://www.sylabs.io/docs/

To build the Singularity image, simply run the following command:

    sudo singularity build <image>.simg <recipe>

where `<image>` is the name the image will have and `<recipe>` is the Singularity recipe file.

**Important:** For some reason, the software does _not_ compile with the latest casarest _release_. Pulling from master works, so just leave the version at `latest` in the recipe.