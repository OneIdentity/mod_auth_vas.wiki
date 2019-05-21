# Setting up web site Single Sign-On with Authentication Services

This guide will show you how to set up Internet Explorer, Firefox and the Apache HTTP server so that users in Active Directory are authenticated to resources without passwords. This guide covers the steps needed to install the Authentication Services module, how to configure the module to protect a URL and how to configure web browsers to authenticate properly.

## Apache web server setup

It is assumed that the Apache web server is installed on your system.  If it is not, you can use these resources to download and configure Apache on your Unix system.

For AIX platforms, you can download

* *httpd* and *httpd-devel* RPMs from the [AIX Toolbox for Linux Applications](https://www.ibm.com/developerworks/aix/library/aix-toolbox/)
* [IBM HTTP Server](https://www.ibm.com/support/knowledgecenter/en/SSEQTJ_8.5.5/as_ditamaps/was855_welcome_ihs.html)

For HP-UX, you can download and install Apache

* [HP-UX Web Server Suite](https://h20392.www2.hpe.com/portal/swdepot/displayProductInfo.do?productNumber=HPUXWSSUITE), or
* [porting and archiving centre for HP-UX](http://hpux.connect.org.uk/)

For Oracle Solaris systems, please refer to

* [FOSS on Oracle Solaris](https://www.oracle.com/technetwork/server-storage/solaris11/technologies/foss-2584558.html)
* [IBM HTTP Server](https://www.ibm.com/support/knowledgecenter/en/SSEQTJ_8.5.5/as_ditamaps/was855_welcome_ihs.html)

## Installing the Quest Authentication Services module for Apache

The *mod_auth_vas* module allows Apache to perform the server side of web user authentication. This module should be installed after the web server. These instructions assume you have Quest Authentication Services installed on the same server as the Apache web server runs.

### From a package

SuSE linux RPM packages of *mod_auth_vas* can be downloaded from the [mod_auth_vas release page](../releases), and installed with YaST at a command prompt:

`#yast2 -i mod_auth_vas-ap2x-3.6.8.4.i386.rpm`

Red Hat Linux packages of *mod_auth_vas* can be downloaded from the [mod_auth_vas release page](../releases), and installed with RPM using the command:

`# rpm -i mod_auth_vas-http2x-3.6.8.4.i386.rpm`

Please note that packages of *mod_auth_vas* are not available for all platforms/apache combinations. For these platforms, please see the next section on compiling the module from source form.

### From source

For platforms where a binary package is unavailable or fails to install, you must compile the module from source.

The mod_auth_vas module can be compiled from source for most platforms. Start by downloading the source archive from the mod_auth_vas website.

You will need

* The Authentication Services developer kit, vasdev, found in the SDK directory 
* Apache developer tools (often installed with the Apache web server)
* A C compiler and other basic Unix development tools

For SuSE Linux, the Apache developer tools are installed by running

`# yast2 -i apache2-devel`

For Red Hat Linux systems, the Apache developer tools are named *httpd-devel* and can be installed through the **yum** tool

Instructions for building the *mod_auth_vas* module:
