This section of the example assumes the process described in [Creating and using a OpenSSL certificate authority](Creating-and-using-a-OpenSSL-certificate-authority)

With the OpenSSL CA initialized its possible to begin signing client certificates using the public key in ./ca/ca.key.

## Configuration file for a client

Three sample configuration files have been provided: foo.config, bar.config and xxx.config.  Just like **ca.conf** for the CA certificate, the client configuration files describe the certificates to be generated. The differences between these three configuration files are down to the different distinguished name components which use 'foo', 'bar' and 'xxx' respectively.  Repeat the commands below for each of these files.

Note that the configs specify no password for the key (encrypt_key=no).  Not good in the real world but good for testing.

## Create a private key for the client

What the client will receive is a pair of files: a certificate that documents the features and a private key so the client is able to use the document for example to be able to sign an email or data such as in an Xml file.  When the CA certificate was created the first command used created a private key and a CSR.  That command is repeated when generating a new client certificate:

```
openssl req -new -newkey rsa:2048 -keyout ./foo.key -sha256 -nodes -out ./foo-cert.csr -config ./foo.config
```

After this command is run, the **certification** directory will contain **foo.key**, a file that contains the client's own private key.  This key will be used when the client wants to sign something.  The **certification** directory will now also contain **foo-cert.csr** that will be used in the next step to create the certificate.

## Create a client certificate

The client certificate is created using the CA configuration file and the client CSR.  The CA configuration file makes sure OpenSSL knows where the CA files can be found and that the certificate is generated with the correct AIA information.

```
openssl ca -config ./ca.conf -infiles ./foo-cert.csr
```

The command will request confirmation that the certificate should be signed and that the certificate should be committed.  Answer [y] top both questions.

The command will list the certificate details.  The certificate can be found in the **./ca/newcerts** sub-directory.  It can be identified by its serial number.  The serial number of the certificate generated is included in the information provided in the command output.

Only the portion of the output that starts

```
----- BEGIN CERTIFICATE
```

needs to be sent to the client.