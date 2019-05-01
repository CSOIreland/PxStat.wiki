# **Sequence for setting up MemCacheD**.
---------------------------
**1.** Download stable Windows Binaries for MemCacheD (https://github.com/nono303/memcached)

**2.** Copy into a new folder according to the latest version number

[[/images/Installation-MemCacheD/memcachefolder.png]]


**3.** Install NSSM - https://nssm.cc/usage

**4.** Copy into versioned folder

[[/images/Installation-MemCacheD/versionfolder.png]]
      

**5.** Run NSSM

[[/images/Installation-MemCacheD/runnssm.png]]

[[/images/Installation-MemCacheD/runnssm2.png]]

[[/images/Installation-MemCacheD/runnssm3.png]]


-m is the amount of RAM in MB, usually as much closer to the size of the DB (i.e. -m 4096)
-I (uppercase i) the max size of a single record to be cached with the post-fix M for MB (i.e. -I 128M)



[[/images/Installation-MemCacheD/runnssm4.png]]










