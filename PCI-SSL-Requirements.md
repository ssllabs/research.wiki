SSL Labs requires the following in order to consider an SSL site PCI compliant:

* Trusted certificate
* SSL 2.0 not supported
* Strong private key
  * 1024+ bits if RSA (will change to 2048+ in the near future)
  * 1024+ bits if DSA (will change to 2048+ in the near future)
  * 160+ bits if EC
* All cipher suites strong
  * Cipher of 128 bits or stronger
  * DH parameters 1024+ bits
  * Export sites are not allowed
  * Anonymoys key exchange suites are not allowed

We are also looking into requireing the following:
* BEAST mitigated
* Secure renegotiation supported