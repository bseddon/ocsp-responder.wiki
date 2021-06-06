Using OpenSSL is a simple way to create a certificate authority on a wide range of platforms.  The example shown in this wiki uses commands available in all versions of OpenSSL 1.0.2 or later and provides a standard platform that can be used to verify the responder is working correctly.

## Install OpenSSL

The install packages can be retrieved from the [OpenSSL download page](https://www.openssl.org/source/).  Once installed, add the OpenSSL bin folder to the OS path or modify the commands here to reference the installed OpenSSL executable.

## Paths

This example assumes a directory called 'certification' within which OpenSSL will create a sub-folder called 'ca'.  The 'certification' folder will contain OpenSSL configuration files, certificate signing request (CSR) files and generated client certificates and private keys.  The 'ca' folder will contain the certificate database, last serial number file, the CA certificate and private key files and a sub-directory for generated client certificates.

## CA configuration file

OpenSSL uses configuration files to define parameters and values for various actions.  Many values can be supplied on the command line but this example uses configuration files.  The [main configuration file](ca.conf) is for the CA itself.