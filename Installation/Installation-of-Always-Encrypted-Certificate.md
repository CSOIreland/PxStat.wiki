### Install the `Visual C++ Redistributable Package` as a prerequisite.
You can download the latest version from the official Microsoft site: 
(https://support.microsoft.com/en-ie/help/2977003/the-latest-supported-visual-c-downloads)

[[/images/Installation-OpenSSL/PreRequisite1.png]]

### Install `OpenSSL` for Windows
Access the links to install OpenSSL binaries for Windows from the following site:
(https://wiki.openssl.org/index.php/Binaries)

[[/images/Installation-OpenSSL/Install1.png]]

Download a version for Windows from the following link: 
(https://slproweb.com/products/Win32OpenSSL.html)

[[/images/Installation-OpenSSL/Install2.png]]

Follow the onscreen instructions to install the `Win64OpenSSL_Light-1_1_0j.exe` and select the option to copy the OpenSSL DLLs to `The OpenSSL binaries (/bin) directory`
(https://slproweb.com/download/Win64OpenSSL_Light-1_1_0j.exe)

[[/images/Installation-OpenSSL/Install3.png]]

### Open the openSSL.exe file.

[[/images/Installation-OpenSSL/OpenSSL0.png]]

### Run the following command:
`req -config C:\OpenSSL-Win64\bin\openssl.cfg -days 36525 -x509 -sha256 -nodes -newkey rsa:2048 -keyout AlwaysEncrypted.key -out AlwaysEncrypted.pem`

### Enter the relevant information when prompted
* Country Name
* State of Province Name
* Locality Name
* Organization Name
* Common Name (append `AlwaysEncrypted `for a quick and visual reference)
* Email address

[[/images/Installation-OpenSSL/OpenSSL1.png]]

### The `AlwaysEncrypted.key` and `AlwaysEncrypted.pem` are created in the `OpenSSL-Win64\bin` directory.

[[/images/Installation-OpenSSL/OpenSSL2.png]]

### Run the following command to export the certificate to the PFX format for Windows:
`pkcs12 -export -out AlwaysEncrypted.pfx -inkey AlwaysEncrypted.key -in AlwaysEncrypted.pem`

[[/images/Installation-OpenSSL/OpenSSL3.png]]

### Enter and Verify the Export Password when prompted
**N.B.** Store this Password in a safe place. You will need this Password to import the Certificate later on.

### The `AlwaysEncrypted.pfx` file is created in your `OpenSSL-win64/bin` directory.

[[/images/Installation-OpenSSL/OpenSSL4.png]]

### Copy the `AlwaysEncrypted.pfx` to your database server having the SQL Server instance and double click on the file install the certificate. 

### The `Certificate Import Wizard` will open. Select the option for `Local machine`.

[[/images/Installation-OpenSSL/InstallCert1.png]]

### Select the previously generated `AlwaysEncrypted.pfx` file to import.

[[/images/Installation-OpenSSL/InstallCert2.png]]

### Enter the `Password` previously chosen during the export process.

[[/images/Installation-OpenSSL/InstallCert3.png]]

### Select the `Automatically select the certificate store based on type of certificate` option.

[[/images/Installation-OpenSSL/InstallCert4.png]]

### Click `Finish` to complete the installation of the Certificate.

[[/images/Installation-OpenSSL/InstallCert5.png]]

<hr>

<p align="right">
<a href="#Installation-of-Always-Encrypted-Certificate">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>
      