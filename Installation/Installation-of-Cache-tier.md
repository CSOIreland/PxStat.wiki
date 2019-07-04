Please read the [Requirements](Installation-Requirements) first.

### Download stable Windows Binaries for **MemCacheD**  (https://github.com/nono303/memcached)

### Click on `Clone or download` and select the `Download ZIP` option.

[[/images/Installation-MemCacheD/Download1.png]]

### Create  a new folder and name it to the latest stable version number (i.e. `1.5.15`) and extract the Zipped files to this folder.

[[/images/Installation-MemCacheD/memcachefolder.png]]

### Download NSSM (`Non-Sucking Service Manager`) - (https://nssm.cc/download)
No "installation" of **NSSM** is needed. Just place it somewhere on the system  and run it.

[[/images/Installation-MemCacheD/downloadnssm.png]]

### Extract the Zip files into a versioned folder.

[[/images/Installation-MemCacheD/runnssm1.png]]

### Open an Admin command prompt and Run **NSSM** to install **MemCacheD** as a service.
Change eventually the version numbe rot the one you downloaded (i.e. `1.5.15`)
` C:/nssm/2.24/win64/nssm install MemCacheD-1.5.15`

### Map to the folder you stored the **MemCacheD** files to and add the following arguments and click `Install service`..
 `-m 4096 -I 128M`

`-m` is the amount of RAM in MB, usually as much closer to the size of the DB (i.e. -m 4096)

`-I` (uppercase `i`) the max size of a single record to be cached with the post-fix M for MB, usually as much closer to the largest dataset in the DB (i.e. -I 128M)

[[/images/Installation-MemCacheD/runnssm2.png]]

### Start the MemCacheD-1.5.15 that should be available under your Local Services.
[[/images/Installation-MemCacheD/runnssm3.png]]

<hr>

<p align="right">
<a href="#Installation-of-Cache-tier">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>








