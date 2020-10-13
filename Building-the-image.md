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

The Singularity container will be built in multiple stages. First the base container (here referred to as `lofar_base.simg`) is built, which has the OS and all general dependencies installed. The LOFAR container (here referred to as `lofar.simg`) is then built using this base container as a starting point.

To build the base Singularity image, run the following command:

    sudo singularity build lofar_sksp_base.sif Singularity.lofar_sksp_base

then build the LOFAR container using

    sudo singularity build lofar_sksp.sif Singularity.lofar_sksp

NOTE: by default `Singularity.lofar_sksp` pulls the base image from Singularity-hub. **Change the recipe accordingly if you want to build from a local base image!** To build from a local image, replace

    Bootstrap: shub
    From: tikk3r/lofar-grid-hpccloud:lofarbase

with

    Bootstrap: localimage
    From: /path/to/lofar_sksp_base.sif

## Downloading an existing image.
Both the LOFAR base image and the LOFAR image are also available on Singularity Hub. To download one of these, use singularity pull:

    singularity pull -name custom_name.sif shub://tikk3r/lofar-grid-hpccloud:lofar_sksp_base
    singularity pull -name custom_name.sif shub://tikk3r/lofar-grid-hpccloud:lofar_sksp

Please take note that Singularity Hub is rate limited to 100 pulls per week globally. Please use our publicly hosted collection of containers before pulling from Singularity Hub: https://lofar-webdav.grid.sara.nl/software/shub_mirror/tikk3r/lofar-grid-hpccloud/