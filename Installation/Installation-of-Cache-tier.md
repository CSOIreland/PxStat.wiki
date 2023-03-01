[Home](Home) / [Installation](Installation) / [Cache Tier](Installation-of-Cache-tier)

### The PxStat Application Cache Tier Installation and set up.

Please read the [Requirements](Installation-Requirements) first.

### Download stable Windows Binaries for **MemCacheD**  (https://github.com/nono303/memcached).

### Click on `Clone or download` and select the `Download ZIP` option.

![download](https://user-images.githubusercontent.com/85613974/222177264-9dc542ba-cf2a-486a-b037-2d7734c82e22.png)

![Download1](https://user-images.githubusercontent.com/5030226/60880380-7c148300-a23b-11e9-9325-a4ab580cfa1a.png)

### Create  a new folder and name it to the latest stable version number (i.e. `1.5.15`) and extract the Zipped files to this folder.

![memcachefolder](https://user-images.githubusercontent.com/5030226/60880411-86368180-a23b-11e9-8563-43e82a776044.png)

### Download NSSM (`Non-Sucking Service Manager`) - (https://nssm.cc/download).

![downloadnssm](https://user-images.githubusercontent.com/5030226/60880431-90588000-a23b-11e9-9246-358ec4832155.png)

### Extract the Zip files into a versioned folder.

![runnssm1](https://user-images.githubusercontent.com/5030226/60880460-9ea69c00-a23b-11e9-8ecb-1324935b7a73.png)

### Open the Command Prompt as Administrator and run the following command to install **MemCacheD** as a service.
Change eventually the version number to the one you downloaded (i.e. `1.5.15`).
`C:/nssm/2.24/win64/nssm install MemCacheD-1.5.15`.

### Configure the MemCacheD service 
* Set the **Path **to the memcached.exe file you downloaded.stored 
* Set the **Startup directory** to the parent folder of the above executable.
* Set the **Arguments** (i.e. `-m 20480 -I 128m`) to configure the MemCacheD environment:

`-m` is the amount of RAM in MB, usually as much close as the total size of your disseminate Database (i.e. `-m 20480` for 20 GB). Remember not to set a value higher than your physical RAM and to leave enough RAM available for your OS and IIS to run. This setting is not capped.

`-I` (uppercase `i`) the max size of a single record to be cached with the post-fix M for MB, usually as much closer to the largest data-set in your disseminate Database (i.e. `-I 128m` for 128 MB). This setting is capped at 128 MB.

![runnssm2](https://user-images.githubusercontent.com/5030226/60880467-a1a18c80-a23b-11e9-8e29-1ca36f414625.png)

### Start the `MemCacheD-1.5.15` that should be available under your Local Services.
![runnssm3](https://user-images.githubusercontent.com/5030226/60880473-a36b5000-a23b-11e9-8639-d98ebcad6a62.png)








