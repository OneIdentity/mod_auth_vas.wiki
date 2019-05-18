mod_auth_vas is an authentication and authorization module for use with the [Apache web server](httpd.apache.org). Derivatives including [IBM HTTP Server](https://www.ibm.com/support/knowledgecenter/SSEQTJ_9.0.0/as_ditamaps/was900_welcome_ihs.html) and [Oracle HTTP Server](https://www.oracle.com/technetwork/articles/index-091236.html) are also supported.

The module uses [One Identity Authentication Services](https://www.oneidentity.com/products/authentication-services/) to implement the HTTP SPNEGO protocol which provides passwordless authentication on web servers with optional fallback to password authentication. In effect, mod_auth_vas allows the Apache web server to perform Windows Integrated Authentication (single sign-on).

All major Browsers can authenticate using [SPNEGO](https://en.wikipedia.org/wiki/SPNEGO) automatically

Documentation
The installation and how-to guides are good first-step and reference documents. The troubleshooting reference might also be handy. These documents should contain everything required to compile and install the module, as well as configuring client browsers and debugging if problems arise.

Download
Packages for Apache 2.0 have "ap20" in their names, packages for Apache 2.2 have "ap22" in their names. Packages for Red Hat's httpd 2.0 have "http20" in their names, packages for Red Hat's httpd 2.2 have "http22" in their names. The RPMs should work on any RPM-based system, and the debs should work on any deb-based system. See below for information about packages for other systems.