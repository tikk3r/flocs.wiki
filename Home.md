Welcome to the lofar-grid-hpccloud wiki!

Here we will collect information about building singularity images for LOFAR data reduction. The build and setup process is mainly focussed on using the HPC Cloud provided by SurfSARA to create our images, but aside from some specific quirks it should hold in general.

The provided Singularity recipes are universal and images that are built using them, should be usable anywhere and are not limited to the GRID infrastructure in any way.

To ensure the best compatability, we compile the software on a virtual machine (VM) emulating Intel's Sandy Bridge architecture, running CentOS 7.5. The host system can, in practice, run any OS, but we are using CentOS 7.5 as well.