[Home](Home) / [Installation](Installation) / [Always Encrypted Certificate](Installation-of-Always-Encrypted-Certificate)

### The PxStat Application Always Encrypted Certificate Installation and set up.

### Install the `Visual C++ Redistributable Package` as a prerequisite.
You can download the latest version from the official Microsoft site: 
(https://support.microsoft.com/en-ie/help/2977003/the-latest-supported-visual-c-downloads).

![PreRequisite1](https://user-images.githubusercontent.com/5030226/60882412-bbdd6980-a23f-11e9-9fbe-53eeb7fc0d2b.png)

### Install `OpenSSL` for Windows.
Access the links to install OpenSSL binaries for Windows from the following site:
(https://wiki.openssl.org/index.php/Binaries).

![Install1](https://user-images.githubusercontent.com/5030226/60882428-c39d0e00-a23f-11e9-8b4a-bc3b9b9ec454.png)

Download a version for Windows from the following link: 
(https://slproweb.com/products/Win32OpenSSL.html).

![Install2](https://user-images.githubusercontent.com/5030226/60882438-ca2b8580-a23f-11e9-8028-fd874936a761.png)

Follow the onscreen instructions to install the `Win64OpenSSL_Light-1_1_0j.exe` and select the option to copy the OpenSSL DLLs to `The OpenSSL binaries (/bin) directory`
(https://slproweb.com/download/Win64OpenSSL_Light-1_1_0j.exe).

![Install3](https://user-images.githubusercontent.com/5030226/60882441-cc8ddf80-a23f-11e9-8bfc-71d5f1e90fa4.png)

### Open the openSSL.exe file.

![OpenSSL0](https://user-images.githubusercontent.com/5030226/60882482-eaf3db00-a23f-11e9-9ffb-daf1bfe55624.png)

### Run the following command:
`req -config C:\OpenSSL-Win64\bin\openssl.cfg -days 36525 -x509 -sha256 -nodes -newkey rsa:2048 -keyout AlwaysEncrypted.key -out AlwaysEncrypted.pem`.

### Enter the relevant information when prompted.
* Country Name.
* State of Province Name.
* Locality Name.
* Organization Name.
* Common Name (append `AlwaysEncrypted `for a quick and visual reference).
* Email address.

![OpenSSL1](https://user-images.githubusercontent.com/5030226/60882503-f34c1600-a23f-11e9-91ab-798759a8ae50.png)

* The `AlwaysEncrypted.key` and `AlwaysEncrypted.pem` are created in the `OpenSSL-Win64\bin` directory.

![OpenSSL2](https://user-images.githubusercontent.com/5030226/60882515-fb0bba80-a23f-11e9-8f65-2881c3b594df.png)

### Run the following command to export the certificate to the PFX format for Windows:
`pkcs12 -export -out AlwaysEncrypted.pfx -inkey AlwaysEncrypted.key -in AlwaysEncrypted.pem`.

![OpenSSL3](https://user-images.githubusercontent.com/5030226/60882527-019a3200-a240-11e9-9025-638472959950.png)

### Enter and Verify the Export Password when prompted.
**N.B.** Store this Password in a safe place. You will need this Password to import the Certificate later on.

* The `AlwaysEncrypted.pfx` file is created in your `OpenSSL-win64/bin` directory.

![OpenSSL4](https://user-images.githubusercontent.com/5030226/60882548-0ced5d80-a240-11e9-82ca-c0dc52626114.png)

### Copy the `AlwaysEncrypted.pfx` to your Servers and double-click to install.
**N.B.** The Always Encrypted Certificate must be installed in both your **Database Tier** server and **Server Tier** servers. 

* The `Certificate Import Wizard` will open. Select the option for `Local machine`.

![InstallCert1](https://user-images.githubusercontent.com/5030226/60882678-4756fa80-a240-11e9-8bb3-0e638870f0ae.png)

* Select the previously generated `AlwaysEncrypted.pfx` file to import.

![InstallCert2](https://user-images.githubusercontent.com/5030226/60882707-5342bc80-a240-11e9-87ee-3045dbc8df19.png)

* Enter the `Password` previously chosen during the export process.

![InstallCert3](https://user-images.githubusercontent.com/5030226/60882716-59389d80-a240-11e9-91bd-37d8d6491cfd.png)

* Select the `Automatically select the certificate store based on type of certificate option.

![InstallCert4](https://user-images.githubusercontent.com/5030226/60882789-84bb8800-a240-11e9-87dd-71348353ff1e.png)

* Click `Finish` to complete the installation of the Certificate.

![InstallCert5](https://user-images.githubusercontent.com/5030226/60882807-8be29600-a240-11e9-9ccf-f33d8c02faca.png)
      
### Grant IIS access to the private key.
* Log on the **Server Tier** server (only).
* Go to the folder `%ALLUSERSPROFILE%\Microsoft\Crypto\RSA\MachineKeys` OR `C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys`.
* Grant the `read `privilege to the `IUSR `user and `IIS_IUSRS` group.

![image](https://user-images.githubusercontent.com/53212047/62858374-14e26680-bcf2-11e9-9aed-4a32c0a5c7b3.png)