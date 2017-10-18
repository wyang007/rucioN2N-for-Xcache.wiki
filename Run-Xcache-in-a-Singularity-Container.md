# Build a Singularity container image with Xcache built-in
xcache.singularity.def can be used to build a singularity image with Xcache inside and preconfigured. For Singularity 2.4, the command is

    sudo singularity build -w xcache.img xcache.singularity.def

The -w will tell Singularity to build an ext3 based image, as opposed to the default, smaller and read-only squashfs based images. An ext3 image can also be used with Singularity 2.3 and run on RHEL6 platform. 
The Singularity def file expects the following directories to be available

    /cvmfs/oasis.opensciencegrid.org/mis/osg-wn-client/current/el7-x86_64/etc/grid-security
    /cvmfs/oasis.opensciencegrid.org/mis/osg-wn-client/current/el7-x86_64/etc/vomsdir

They will be used to populate the `/etc/grid-security/certificates,vomsdir}` directories. If they are not available, then those directories will be left empty. 