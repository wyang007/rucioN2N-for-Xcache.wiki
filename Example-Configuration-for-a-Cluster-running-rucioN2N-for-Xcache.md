The following is an example configuration file for a Xcache cluster running rucioN2N-for-Xcache plugin:

set redirector = griddev04.slac.stanford.edu
set xrootdpkg = /u/sf/yangw/xrd/xcaches

all.manager $(redirector):1213
all.adminpath /var/spool/xrootd
all.pidpath /var/run/xrootd

oss.localroot  /opt/data/namespace

all.export /atlas/rucio stage r/o
all.export /root:/      stage r/o
all.export /xroot:/     stage r/o
`
if $(redirector)
    all.role manager
    cms.delay startup 10
else if exec cmsd
    all.role server
    oss.statlib /u/sf/yangw/xrd/git/proxy-cache-inverse-N2N/XrdName2NameDCP4RUCIO.so 
else
    oss.space meta /opt/data/xrdcinfos
    oss.space data /opt/data/datafiles

    all.role server
    oss.path /atlas/rucio r/w
    oss.path /root:/      r/w
    oss.path /xroot:/     r/w
    ofs.osslib   $(xrootdpkg)/build/src/libXrdPss.so
    pss.cachelib $(xrootdpkg)/build/src/libXrdFileCache.so
    pss.origin localfile:1094
    pss.config streams 16 
    pss.namelib -lfncache -lfn2pfn /u/sf/yangw/xrd/git/proxy-cache-inverse-N2N/XrdName2NameDCP4RUCIO.so 
    
    pfc.ram 1g
    pfc.spaces data meta
    pfc.diskusage 20g 25g
    pfc.blocksize 1M
    pfc.prefetch 0
`