# Welcome to the xrootd-N2N-rucio-pfn2glfn wiki!

xrootd-N2N-rucio-pfn2glfn is a xrootd plugin module that will identify the following files as the same file based on ATLAS RUCIO data management system. It allows xrootd cache to use one cache entry for all of them. For example, the following files are considered to be the same:

`/disney/rucio/scope/fa/6b/file`
`root://proxy.slac.stanford.edu//legoland/rucio/scope/fa/6b/file`
`/atlas/rucio/scope:file`

The plugin will return to the xrootd cache the following file name for cache:

`/atlas/rucio/scope/fa/6b/file` (`fa` and `6b` comes file command `echo -n scope:file | md5sum | cut -b1-4`)



