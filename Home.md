## Creating a certificate authority

To be able to test the OCSP responder its necessary to have a certificate authority (CA) with a number of client certificates created by the CA.

There are many ways to create a CA and this wiki provides an example of using [OpenSSL](https://www.openssl.org/) to create a private certificate authority (CA). The reason for using OpenSSL is that it is available on a wide range of systems and because just a few simple commands can be used.

Below are links to three pages that show how to create a CA and use to create client certificates:

[1. Creating and-using an OpenSSL Certificate Authority](1.-Create-and-use-an-OpenSSL-certificate-authority)

[2. Create and revoke client certificates](2.-Create-and-revoke-client-certificates)

[3. Create a revocation list](3.-Create-a-revocation-list)

## Testing the OCSP responder

With a CA available it become possible to verify the OCSP responder code is setup correctly

[4. Test the OCSP Responder](4.-Test-the-OCSP-responder)

## Extending the implementation or create a new CA store

[5. Test the OCSP server with debugging](5.-Test-the-OCSP-server-with-debugging)

## Create a CRL

[6. Create a CRL](6.-Create-a-CRL)