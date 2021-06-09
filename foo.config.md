```
# An amalgam taken from:
#	https://www.aemcorp.com/managedservices/blog/creating-digital-certificates-using-openssl
#	https://knowledge.digicert.com/quovadis/ssl-certificates/csr-generation/inserting-custom-oids-into-openssl.html
#	https://stackoverflow.com/questions/10175812/how-to-create-a-self-signed-certificate-with-openssl
#	https://tools.ietf.org/html/rfc4519
#	https://www.openssl.org/docs/man1.0.2/man1/openssl-req.html

emailAddress					= foo@example.com
orgName						= Foo client

[req]
default_bits					= 2048
distinguished_name				= req_distinguished_name
req_extensions					= v3_req
# x509_extensions					= x509_ext
prompt						= no
encrypt_key					= no

#About the user for the request
[req_distinguished_name]
countryName					= UK
stateOrProvinceName				= London
localityName					= South West
organizationName				= $orgName
commonName					= $orgName
emailAddress					= $emailAddress
givenName					= Foo-client
surname						= FooLastname
title						= Client Title
organizationalUnitName				= Head office

# Extensions to add to a certificate request for how it will be used
[v3_req]
subjectAltName					= @alt_names

# The other names your server may be connected to as
[alt_names]
email						= $emailAddress

# [x509_ext]
# basicConstraints                		= CA:FALSE
# keyUsage                       		= critical, nonRepudiation, digitalSignature, keyEncipherment
# extendedKeyUsage                		= critical, clientAuth
```