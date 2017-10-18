## Build a Singularity container image with Xcache built-in
xcache.singularity.def can be used to build a Singularity image with Xcache inside and preconfigured. For Singularity 2.4, the command is

    sudo singularity build -w xcache.img xcache.singularity.def

(for older versions of Singularity, the build commands maybe different but the recipe file will likely be the same). The -w tells Singularity to build an ext3 based image, as opposed to the default, smaller and read-only squashfs based images. An ext3 image can also be used with Singularity 2.3 and run on RHEL6 and CentOS 7 platform. The Singularity recipe file expects the following directories to be available

    /cvmfs/oasis.opensciencegrid.org/mis/osg-wn-client/current/el7-x86_64/etc/grid-security
    /cvmfs/oasis.opensciencegrid.org/mis/osg-wn-client/current/el7-x86_64/etc/vomsdir

They will be used to populate the `/etc/grid-security/certificates,vomsdir}` directories. If they are not available, then those directories will be left empty. 

## Run the container
At minimum, one need to provide a dedicated file system that is fully writable by the user who run the container. The filesystem will be bind mounted to `/data`. The command is

     singularity run -B /my_filesystem:/data xcache.img

For small sites, the dedicated file system can be a loop mounted file system image.

**In some cases (and most ATLAS use cases), the user will need to provide and continuously update a X509 user proxy.** The container will search the default location /tmp/x509up_u$(id -u) for x509 user proxy.

The above command will immediately return, leaving a xrootd process behind. Using `ps -ef` one can see the xrootd process (with `ppid=1`) but not the Singularity process. This is expected. To stop the xcache, type `pkill xrootd`.

## Bind mount options
The container can utilize the following bind mounts:

* `/var/run/x509up`: In case your x509 user proxy isn't in the standard location (above), you can bin mount it to /var/run/x509up.
* `/etc/grid-security/{certificates, vomsdir}`: can be overwritten by bind mounts.
* `/etc/xrootd/xcache.cfg`: the container will automatically generated (and save) a configuration file to /tmp/xcache.cfg. The container will give a best guess on how much memory should be used by the cache, and the low and high water mark for disk space cleaning. You can modify it and bind mount your manual configure file to /etc/xrootd/xcache.cfg.



