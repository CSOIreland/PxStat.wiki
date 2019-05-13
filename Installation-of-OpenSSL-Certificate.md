# Creating your Certificate using OpenSSL.

### Download OpenSSL 64 bit version.

### You can access the links to install OpenSSL binaries for windows from the following site:
(https://wiki.openssl.org/index.php/Binaries)

[[/images/Installation-OpenSSL/link1.png]]

### You can download a version for Windows 64 bit from the following link:
(https://slproweb.com/products/Win32OpenSSL.html)

[[/images/Installation-OpenSSL/link2.png]]

### Follow the onscreen instructions to install the Win64OpenSSL_Light-1_1_0j.exe.
(https://slproweb.com/download/Win64OpenSSL_Light-1_1_0j.exe)


### Open The OpenSSL command window.

[[/images/Installation-OpenSSL/OpenSSL0.png]]

### Run the following command `req -days 36500-x509 - sha256 -nodes -newkey rsa:2048 -keyout AlwaysEncrypted.key -out AlwaysEncrypted.pem`

[[/images/Installation-OpenSSL/OpenSSL.png]]

### Enter the Country name at the command line Prompt.

[[/images/Installation-OpenSSL/OpenSSL2.png]]

### Enter the State or Province name at the command line prompt.

### Enter the Locality name at the command line prompt.

### Enter the Organisation name at the command line prompt.

[[/images/Installation-OpenSSL/OpenSSL3.png]]

### Enter the Common name at the command line prompt.

### Enter the Email address at the command line prompt.

[[/images/Installation-OpenSSL/OpenSSL4.png]]

### The AlwaysEncrypted.key and AlwaysEncrypted.pem are created in the OpenSSL-Win64\bin directory.

[[/images/Installation-OpenSSL/OpenSSL5.png]]

### Run the following command `pkcs12 -export -out AlwaysEncrypted.pfx -inkey AlwaysEncrypted.key -in AlwaysEncrypted.pem`

[[/images/Installation-OpenSSL/OpenSSL6.png]]

### Enter the Export Password at the command line prompt.

[[/images/Installation-OpenSSL/OpenSSL7.png]]

### Verify the Export Password at the command line prompt.

[[/images/Installation-OpenSSL/OpenSSL8.png]]

### The AlwaysEncrypted.pfx file is created in your OpenSSL-win64/bin directory.

[[/images/Installation-OpenSSL/OpenSSL9.png]]


### Copy the AlwaysEncrypted.pfx to your server and doubleclick on the  file on the server to install the certificate locally. 

### The Import Wizard will open. Select the option for Local machine and click `Next` to proceed..

[[/images/Installation-OpenSSL/InstallCert.png]]

### Select the file you wish to Import using the Browse button and click `Next` to proceed..

[[/images/Installation-OpenSSL/InstallCert2.png]]

### Enter your Encryption Key Password and click `Next` to proceed..

[[/images/Installation-OpenSSL/InstallCert3.png]]

### Select the `Automatically select the certificate store based on type of certificate` option  and click `Next` to proceed..

[[/images/Installation-OpenSSL/InstallCert4.png]]

### Click `Finish` to install your Certificate.

[[/images/Installation-OpenSSL/InstallCert5.png]]

      
      