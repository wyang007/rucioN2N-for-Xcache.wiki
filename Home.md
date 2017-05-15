# xrootd-N2N-rucio-pfn2glfn!

## What is this plugin

xrootd-N2N-rucio-pfn2glfn is a xrootd plugin module that will identify the following files as the same file based on ATLAS RUCIO data management system. It allows xrootd cache to use one cache entry for all of them. For example, the following files are considered to be the same:

`/disney/rucio/scope/fa/6b/file`
`root://proxy.slac.stanford.edu//legoland/rucio/scope/fa/6b/file`
`/atlas/rucio/scope:file`

The plugin will return to the xrootd cache the following file name for cache:

`/atlas/rucio/scope/fa/6b/file` (`fa` and `6b` come from command `echo -n scope:file | md5sum | cut -b1-4`)

## Compiling from the source

The source code has been tested to compile with Xrootd 4.6.0 and above. It is only supported on RHEL6 and RHEL7 x86_64 platform or equivalent. 

* Make sure xrootd-devel rpm (4.6.0 and above) is installed (refers to the [xrootd.org](http://www.xrootd.org/dload.html) web page).
* Download the the source tar ball from github and expand it.
* Type `make`. This will create XrdOucName2NamePfn2RucioLfn.so. 

## Simple example with xrootd proxy cache

This plugin depends on feature available in Xrootd release 4.7 and above. To run a Xrootd proxy cache, choose a decent machine with adequate CPU, memory, network, and local disks for your need (network and local disks are the main things to consider). Make the above plugin .so available on the machine, and install the following rpms:

`xrootd`
`xrootd-libs`
`xrootd-server`
`xrootd-cient-libs`

The proxy cache will likely work much better with TCMalloc. One RHEL6 x86_64 platform, after installing TCMalloc, one can enable xrootd to use it by setting the following in `/etc/sysconfig/xrootd`

`export LD_PRELOAD=/path/to/libtcmalloc.so`
`export TCMALLOC_RELEASE_RATE=10`




