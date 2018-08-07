# Required
To build Singularity images several software packages need to be installed.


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