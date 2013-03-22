Some web servers are unable to process Client Hello messages longer than 255 bytes, even though such messages are allowed by the protocol. Although most Client Hello messages are shorter than this limit, with the use of Server Name Indications (SNI), Elliptic Curve extensions, and the increase in the number of supported suites, the size can easily go over.

Browsers are thought not to be affected, but some other tools may be. In particular, OpenSSL 1.0.1+ is known to be affected. If you are using the s_client tool, disabling TLS 1.2 or specific cipher suites may reduce the size of the handshake.

* [OpenSSL Bug #2771: Openssl 1.0.1 times out when connecting to Outlook Exchange 2007](http://rt.openssl.org/Ticket/Display.html?id=2771); sign in with guest/guest.
* F5 tracks this problem under bug #376483. The problem is thought to have been fixed in BIG-IP LTM 10.2.4.

Michael Tschannen says:

* The issue is fixed according to F5 in 10.2.4, they are however not mentioned in any release notes (I have just checked until 11.x) for whatever reasons
* To debug the issue on an F5, the log level of "SSH" needs to be at least "Informational" - according log entries look as follows:

    Mar 22 09:44:21 local/tmm info tmm[4696]: 01260013:6: SSL Handshake failed for TCP from x.x.x.x:443 to x.x.x.x:49549
    Mar 22 09:44:21 local/tmm info tmm[4696]: 01260013:6: SSL Handshake failed for TCP from x.x.x.x:443 to x.x.x.x:49551