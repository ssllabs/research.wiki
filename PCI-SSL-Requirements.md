SSL Labs requires the following in order to consider an SSL site PCI compliant:

* Trusted certificate
* SSL 2.0 not supported
* Strong private key
  * 1024+ bits if RSA (will change to 2048+ in the near future)
  * 1024+ bits if DSA (will change to 2048+ in the near future)
  * 160+ bits if EC
* All cipher suites strong (128 bits or better)