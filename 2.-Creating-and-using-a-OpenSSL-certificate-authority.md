Using OpenSSL is a simple way to create a certificate authority on a wide range of platforms.  The example shown in this wiki uses commands available in all versions of OpenSSL 1.0.2 or later and provides a standard platform that can be used to verify the responder is working correctly.

## Install OpenSSL

The install packages can be retrieved from the [OpenSSL download page](https://www.openssl.org/source/).  Once installed, add the OpenSSL bin folder to the OS path or modify the commands here to reference the installed OpenSSL executable.

## Paths

This example assumes a directory called **certification** within which OpenSSL will create a sub-folder called **ca**.  The **certification** folder will contain OpenSSL configuration files, certificate signing request (CSR) files and generated client certificates and private keys.  The **ca** folder will contain the certificate database, last serial number file, the CA certificate and private key files and a sub-directory for generated client certificates.

The first step, then, is to create a folder somewhere called **certification**.  This folder should not be accessible from the internet.  Next, create a sub-directory called **ca**.  Within the sub-folder **ca** create a further sub-folder called **newcerts** and a simple text file called **database** (no extension).

Note that there is nothing magical about the folder or file names used in the example.  If other names suit a different naming convention then change them but make sure alternative names are used consistently on the command line and within configuration files.

## CA configuration file

OpenSSL uses configuration files to define parameters and values for various actions.  Many values can be supplied on the command line but this example uses configuration files.  The [main configuration file](ca.conf) is for the CA itself.  Save the configuration in the page [ca.conf](ca.conf) into a file called **ca.conf** within the **certification** directory.

The configuration file contains all the relevant information that will appear in the CA certificate.  In particular, it will contain information for the **distinguished name** and for the **Authorization Information Access** (AIA) which a client will use to find the end point able to verify a client certificate.

## Create a private key for the certificate authority

All certificates, even self-signed certificates, are signed using a private key so the first task is to create one.  At a command line, change to the **certification** folder and execute the command:

```
openssl req -new -newkey rsa:2048 -keyout ./ca/ca.key -out ./careq.csr -config ./ca.conf
```

This command will create a private key in a file called **ca.key**.  It will also create a CSR based on the values specified in the configuration file **ca.conf**.  All certificates need to be created from a CSR even the certificate for a CA.

After this command, the **certification** folder will contain a file called **careq.csr**.  The **ca** sub-folder will contain the new CA private key in **ca.key**.

## Create the certificate authority

One more command a functioning CA will have been created:

```
openssl ca -create_serial -out ./ca/ca.crt -days 365 -keyfile ./ca/ca.key -selfsign -config ./ca.conf -infiles ./careq.csr
```

This command will create the CA certificate called **ca.crt** using the private key and CSR created by the previous command. The certificate will be stored in the **ca** directory.  OpenSSL will also create other files in the **ca* directory that help it with the generation and signing of client certificates.

When its used, the command will seek confirmation the certificate is to be signed [y/n] and then request confirmation that the certificate should be committed [y/n].  Answer [y] in both cases.

Note that this command uses the **ca** (first parameter).  The **ca** parameter tells OpenSSL to use the [ca] section in the **ca.conf** configuration file.

The **database** file previously created in the **ca** directory will now have a record in it that records the time the CA certificate was created, it's serial number and its distinguished name.  The **database** file is just a text file so it can be reviewed using any text editor.

The CA certificate is also saved into the **newcerts** directory using the serial number of the certificate as a its filename.  This underlines how important serial numbers are to the task of uniquely identifying a certificate.

### Next up: [create and revoke client certificates](Create-and-revoke-client-certificates)