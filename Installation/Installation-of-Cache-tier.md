[Home](Home) / [Installation](Installation) / [Cache Tier](Installation-of-Cache-tier)

### The PxStat Application Cache Tier Installation and set up.

Please read the [Requirements](Installation-Requirements) first.

### Download stable Windows Binaries for **MemCacheD**  (https://github.com/nono303/memcached)

### Click on `Clone or download` and select the `Download ZIP` option.

![Download1](https://user-images.githubusercontent.com/5030226/60880380-7c148300-a23b-11e9-9325-a4ab580cfa1a.png)

### Create  a new folder and name it to the latest stable version number (i.e. `1.5.15`) and extract the Zipped files to this folder.

![memcachefolder](https://user-images.githubusercontent.com/5030226/60880411-86368180-a23b-11e9-8563-43e82a776044.png)

### Download NSSM (`Non-Sucking Service Manager`) - (https://nssm.cc/download)
No "installation" of **NSSM** is needed. Just place it somewhere on the system  and run it.

![downloadnssm](https://user-images.githubusercontent.com/5030226/60880431-90588000-a23b-11e9-9246-358ec4832155.png)

### Extract the Zip files into a versioned folder.

![runnssm1](https://user-images.githubusercontent.com/5030226/60880460-9ea69c00-a23b-11e9-8ecb-1324935b7a73.png)

### Open an Admin command prompt and Run **NSSM** to install **MemCacheD** as a service.
Change eventually the version numbe rot the one you downloaded (i.e. `1.5.15`)
` C:/nssm/2.24/win64/nssm install MemCacheD-1.5.15`

### Map to the folder you stored the **MemCacheD** files to and add the following arguments and click `Install service`..
 `-m 4096 -I 128M`

`-m` is the amount of RAM in MB, usually as much closer to the size of the DB (i.e. -m 4096)

`-I` (uppercase `i`) the max size of a single record to be cached with the post-fix M for MB, usually as much closer to the largest dataset in the DB (i.e. -I 128M)

![runnssm2](https://user-images.githubusercontent.com/5030226/60880467-a1a18c80-a23b-11e9-8e29-1ca36f414625.png)

### Start the MemCacheD-1.5.15 that should be available under your Local Services.
![runnssm3](https://user-images.githubusercontent.com/5030226/60880473-a36b5000-a23b-11e9-8639-d98ebcad6a62.png)

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>








