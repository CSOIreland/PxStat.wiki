# **Sequence for setting up MemCacheD**.
---------------------------
**1.** Download stable Windows Binaries for MemCacheD (https://github.com/nono303/memcached)

**2.** Copy into a new folder according to the latest version number

[[/images/Install-MemCacheD/memcachefolder.png]]


**3.** Install NSSM (`Non-Sucking Service Manager`) - https://nssm.cc/usage

**4.** Copy into versioned folder

[[/images/Install-MemCacheD/versionfolder.png]]
      

**5.** Run NSSM

[[/images/Install-MemCacheD/runnssm.png]]

[[/images/Install-MemCacheD/runnssm2.png]]

[[/images/Install-MemCacheD/runnssm3.png]]


-m is the amount of RAM in MB, usually as much closer to the size of the DB (i.e. -m 4096)
-I (uppercase i) the max size of a single record to be cached with the post-fix M for MB (i.e. -I 128M)



[[/images/Install-MemCacheD/runnssm4.png]]










