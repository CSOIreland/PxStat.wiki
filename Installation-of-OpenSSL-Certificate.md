# Creating your Certificate using OpenSSL.

### Download `OpenSSL 64 bit` version

### You can access the links to install OpenSSL binaries for windows from the following site:
(https://wiki.openssl.org/index.php/Binaries)

[[/images/Installation-OpenSSL/link1.png]]

### You can download a version for Windows 64 bit from the following link:
(https://slproweb.com/products/Win32OpenSSL.html)

[[/images/Installation-OpenSSL/link2.png]]

### Follow the onscreen instructions to install the `Win64OpenSSL_Light-1_1_0j.exe`.
(https://slproweb.com/download/Win64OpenSSL_Light-1_1_0j.exe)


### Open The OpenSSL command window.

[[/images/Installation-OpenSSL/OpenSSL0.png]]

### Run the following command:
`req -config C:\OpenSSL-Win64\bin\openssl.cfg -days 36525 -x509 -sha256 -nodes -newkey rsa:2048 -keyout AlwaysEncrypted.key -out AlwaysEncrypted.pem`

[[/images/Installation-OpenSSL/OpenSSL.png]]

### Enter the relevant information when prompted
* Country Name
* State of Province Name
* Locality Name
* Organization Name
* Common Name (append `AlwaysEncrypted `for a quick and visual reference)
* Email address

[[/images/Installation-OpenSSL/OpenSSL4.png]]

### The `AlwaysEncrypted.key` and `AlwaysEncrypted.pem` are created in the `OpenSSL-Win64\bin` directory.

[[/images/Installation-OpenSSL/OpenSSL5.png]]

### Run the following command:
`pkcs12 -export -out AlwaysEncrypted.pfx -inkey AlwaysEncrypted.key -in AlwaysEncrypted.pem`

[[/images/Installation-OpenSSL/OpenSSL6.png]]

### Enter and Verify the Export Password when prompted

[[/images/Installation-OpenSSL/OpenSSL8.png]]

### The `AlwaysEncrypted.pfx` file is created in your `OpenSSL-win64/bin` directory.

[[/images/Installation-OpenSSL/OpenSSL9.png]]

### Copy the `AlwaysEncrypted.pfx` to your server and double click on the  file on the server to install the certificate locally. 

### The `Certificate Import Wizard` will open. Select the option for `Local machine`.

[[/images/Installation-OpenSSL/InstallCert.png]]

### Select the previously generated `AlwaysEncrypted.pfx` file to import.

[[/images/Installation-OpenSSL/InstallCert2.png]]

### Enter the `Password` previously chosen during the generation process.

[[/images/Installation-OpenSSL/InstallCert3.png]]

### Select the `Automatically select the certificate store based on type of certificate` option.

[[/images/Installation-OpenSSL/InstallCert4.png]]

### Click `Finish` to complete the installation of the Certificate.

[[/images/Installation-OpenSSL/InstallCert5.png]]

      
      