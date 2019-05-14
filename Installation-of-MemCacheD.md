# **Installing MemCacheD**.
---------------------------
### Download stable Windows Binaries for MemCacheD  - (https://github.com/nono303/memcached)


### Click on `Clone or download` and select the `Download ZIP` option.

[[/images/Install-MemCacheD/download.png]]

### Create  a new folder according to the latest version number and extract the Zipped files to this folder.

[[/images/Install-MemCacheD/memcachefolder.png]]


### Install NSSM (`Non-Sucking Service Manager`) - (https://nssm.cc/usage)

### Copy into versioned folder

[[/images/Install-MemCacheD/versionfolder.png]]
      

### Install nssm from an Admin command prompt” as the .exe invites a double click.

[[/images/Install-MemCacheD/runnssm.png]]

[[/images/Install-MemCacheD/runnssm2.png]]

[[/images/Install-MemCacheD/runnssm3.png]]


-m is the amount of RAM in MB, usually as much closer to the size of the DB (i.e. -m 4096)
-I (uppercase i) the max size of a single record to be cached with the post-fix M for MB (i.e. -I 128M)



[[/images/Install-MemCacheD/runnssm4.png]]










