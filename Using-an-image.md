# Running software in general
## Direct or indirect
Programs can be run in two ways: indirectly through `singularity shell` or directly through `singularity exec`. As their names imply, the `shell` command starts a shell in the container, from which you can then access its contents. Alternatively, one can directly execute a command in the containers environment, by running `singularity exec <command>`.

## Filesystem accessibility
Most likely you'll want to write back files after your work is done. By default, only a small set of folders are accessible from within the image, the rest of the filesystem is not. To access other folders on your computer or over the network, you will have to _bind_ them, so that the container can access them. Then you can modify existing files or write new ones to your heart's content. This is achieved with the `--bind` or `-B` flag after shell or exec.

For example, if your command needs to acces `/some/data/directory`, you would bind it with

    singularity exec --bind /some/data/directory,/some/other/directory <command>
or

    singularity exec -B /some/data/directory,/some/other/directory <command>

# Running LOFAR specific software
