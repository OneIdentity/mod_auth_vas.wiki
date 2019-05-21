# Setting up web site Single Sign-On with Authentication Services

This guide will show you how to set up Internet Explorer, Firefox and the Apache HTTP server so that users in Active Directory are authenticated to resources without passwords. This guide covers the steps needed to install the Authentication Services module, how to configure the module to protect a URL and how to configure web browsers to authenticate properly.

## Apache web server setup

It is assumed that the Apache web server is installed on your system.  If it is not, you can use these resources to download and configure Apache on your system.

For AIX platforms, you can download

* *apache* and *apache-devel* RPMs from the [AIX Toolbox for Linux Applications] (https://www.ibm.com/developerworks/aix/library/aix-toolbox/), or
* IBM HTTP Server.