# Overview

This guide describes how to install mod_auth_vas Apache authentication module. Step-by-step instructions are given for an example web server setup on various platforms.

The mod_auth_vas module is intended to be compiled from source form for your particular version of Apache HTTPD. This is because the Apache web server's module API changes substantially between different releases and modules compiled for one version of the Apache web server are not guaranteed to function correctly with another. However, One Identity does provide a few pre-compiled mod_auth_vas packages for some of the more popular and stable operating system distributions.

# Installing from RPM
## SuSE with Apache 2.2.x
This section applies to SuSE, OpenSuSE, and other modern derivations of SuSE with apache2 installed.

1. Use the following command to install the RPMs:
   
   `# yast2 -i mod_auth_vas-ap22-3.6.8.4.i386.rpm`

2. Run the setup script to create a HTTP service and check file permissions:

   `# /opt/quest/sbin/setup-mod_auth_vas`

3. Either:

   * edit _/etc/httpd/conf.d/auth_vas.conf_ and specify the protected directories (details),
   * or create .htaccess files in the directories to protect (details.)

4. Finally, activate _mod_auth_vas_ by restarting the web server:

   `# /etc/init.d/apache2 restart`

5. Check _/var/log/apache2/error_log_ for error messages.

## Red Hat with Apache 2.x
This section applies to more recent Red Hat systems, such as Red Hat Enterprise Linux 3.0 or 4.0 with httpd-2.0 installed.

1. Use the following command to install the RPMs:

# rpm -Uvh mod_auth_vas-http20-3.6.8.4.i386.rpm
2. If you have not created a HTTP service account, do so now:

# /opt/quest/sbin/setup-mod_auth_vas
3. Either:

edit /etc/httpd/conf.d/auth_vas.conf and specify the protected directories (details),
or create .htaccess files in the directories to protect (details.)
4. Finally, activate the module by starting or restarting the web server.

# /etc/init.d/httpd restart
5. Check /var/log/httpd/error_log for error messages.