### Installation

You will need `openssl` to perform the following instructions.

> Git for Windows comes with a binary version of `openssl.exe` located at `%PROGRAMFILES(x86)%\Git\bin\openssl.exe`.

In the instructions below, substitute the domain name for ALIAS (e.g., ALIAS=mydomain.com)

> Alternatively, use [this script](https://gist.github.com/endeavor85/1bb5b90b9f781314e9a3) to generate the keypair and CSR.

##### Generate public and private RSA key pair and Certificate Signing Request (CSR) (produces ALIAS.keypair.pem and ALIAS.csr.pem):
```
openssl req -new -newkey rsa:2048 -nodes -out ALIAS.csr.pem -keyout ALIAS.keypair.pem
```
> When prompted, enter the details similar to below (and leave challenge passcode blank):
  `CN=ALIAS, OU=Web Service, O="Aquila Technical Systems, LLC.", L=Manor, ST=Texas, C=US`

> (don't use a passphrase for the private key - can't upload to amazon that way)

##### Extract public key (produces ALIAS.public.pem)
```
openssl rsa -in ALIAS.keypair.pem -out ALIAS.public.pem -outform PEM
```

##### Copy CSR to GoDaddy, wait for certificate to be signed and returned.
Submit the text contents of `ALIAS.csr.pem` to the CA.  CA will sign the certificate and return the signed certificates (CRT).

##### Choose to download the certificate from GoDaddy for a Tomcat server.
The download will contain three files:
* `#########.crt` (some alphanumeric disaster)
* `gd_bundle-g2-g1.crt`
* `gdig2.crt`

##### Upload SSL Certificate to AWS for use by EC2 Load Balancers
1. In the AWS Console, navigate to EC2 -> Network & Security -> Load Balancers.
1. Select any of the target load balancers from the list and open its 'Listeners' tab.
1. On the HTTPS entry in the SSL Certificate column, choose 'Select' (or 'Change' if there is an existing certificate).
1. Select "Upload a new SSL Certificate" and complete the form as follows:
   * Certificate Name: `ALIAS-[CA][DATE]` (how the certificate will appear in EC2 dropdown menus)
   * Private Key: (copy text from `ALIAS.keypair.pem`)
   * Public Key Certificate: (copy text from `#########.crt`)
     * for Namecheap EssentialSSL Wildcard certificate - use `STAR_ALIAS.crt`
   * Certificate Chain:
     * for **GoDaddy** - copy text from `gd_bundle-g2-g1.crt`
     * for **Namecheap** EssentialSSL Wildcard certificate - concatenate crts in this order: `COMODORSADomainValidationSecureServerCA.crt`, `COMODORSAAddTrustCA.crt`, `AddTrustExternalCARoot.crt`
1. Repeat for additional load balancers where appropriate.

##### Securing Subdomains
Subdomains are managed in GoDaddy using "Subject Alternative Names"

***

### Self-Signed Certificate

The following command produces `ALIAS.private.pem` (private key) and `ALIAS.crt` (self-signed public key certificate):
```
openssl req -x509 -nodes -days 1095 -newkey rsa:2048 -keyout ALIAS.private.pem -out ALIAS.crt
```

Now use the following for the AWS EC2 Load Balancer SSL Certificate:
 * Certificate Name: `ALIAS-self[DATE]` (how the certificate will appear in EC2 dropdown menus)
 * Private Key: (copy text from `ALIAS.private.pem`)
 * Public Key Certificate: (copy text from `ALIAS.crt`)
 * Certificate Chain: (leave blank)