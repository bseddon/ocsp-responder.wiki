```
# Mainly based on:
# http://swearingscience.com/2009/01/18/openssl-self-signed-ca/
# https://superuser.com/questions/738612/openssl-ca-keyusage-extension

ca						= ca				# CA name
base_url					= http://www.example.com	# CA base URL
emailAddress					= signing@example.com
orgName						= Example Co
aia_url						= $base_url/$ca.crt		# CA certificate URL
crl_url						= $base_url/$ca.crl		# CRL distribution point
ocsp_url					= http://example.com/ocsp/	# OCSP responder URL

[req]
default_bits					= 2048
distinguished_name				= req_distinguished_name
req_extensions					= common_extensions
prompt						= no
encrypt_key					= no

[ca]
default_ca					= myca

[crl_ext]
# issuerAltName=issuer:copy  #this would copy the issuer name to altname
authorityKeyIdentifier				= keyid:always

[myca]
dir						= ./ca
new_certs_dir					= $dir/newcerts
unique_subject					= no
certificate					= $dir/ca.crt
database					= $dir/database
private_key					= $dir/ca.key
serial						= $dir/certserial
default_days					= 730
default_md					= sha1
policy						= myca_policy
x509_extensions 				= common_extensions
crlnumber					= $dir/crlnumber
default_crl_days				= 730
distinguished_name				= req_distinguished_name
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
organizationalUnitName				= Certification

[myca_policy]
commonName					= supplied
stateOrProvinceName				= optional
countryName					= optional
emailAddress					= optional
organizationName				= supplied
organizationalUnitName				= optional

[common_extensions]
subjectKeyIdentifier				= hash
crlDistributionPoints				= URI:$crl_url
subjectAltName					= @alt_names
authorityInfoAccess				= @ocsp_info

[ca_extensions]
basicConstraints				= CA:true,pathlen:0
# authorityKeyIdentifier			= keyid:always
keyUsage					= critical, cRLSign, digitalSignature, keyCertSign
extendedKeyUsage				= serverAuth, clientAuth, codeSigning, emailProtection

[client_extensions]
# extendedKeyUsage				= codeSigning, emailProtection
basicConstraints				= CA:FALSE
keyUsage					= critical, nonRepudiation, digitalSignature, keyEncipherment
extendedKeyUsage				= critical, clientAuth
authorityInfoAccess				= @ocsp_info

[alt_names]
DNS.1						= example.com
DNS.2						= *.example.com

[ocsp_info]
caIssuers;URI.0					= $aia_url
OCSP;URI.0					= $ocsp_url
```