# Troubleshooting mod_auth_vas

## Specific Problems

### Internet Explorer keeps prompting

You've logged into your workstation, you've set up *mod_auth_vas*, and a Authentication Services-protected directory under Apache, but Internet Explorer still keeps asking you for a password.

1. If Internet Explorer is prompting you for a password, or telling you that authorization failed, it is likely that it hasn't been configured properly to use SPNEGO for the web site you're trying to browse. By default, Internet Explorer restricts the use of SPNEGO ("Automatic logon") to sites in your Local intranet zone.

   When visiting the protected page, the *Local intranet* icon should be displayed at the bottom right of the browser window. Note that it should read *Local intranet*, and not *Internet* or even *Unknown Zone*.

   If it doesn't read Local intranet, please refer to the [illustrated, step-by-step guide to configuring Internet Explorer](https://github.com/OneIdentity/mod_auth_vas/wiki/mod_auth_vas-How-To#internet-explorer) on how to remedy this.

2. The problem may be caused by a web proxy. You may also need to disable/tune your web proxy settings.

### Segmentation fault with Red Hat Apache

The Apache package distributed by Red Hat is linked against the system's Kerberos library. This can causes problems as *mod_auth_vas* tries to use the Authentication Services Kerberos implementation in the same process.

The *mod_auth_vas* packages for Red Hat patches the apache init script and provides a sysconfig file that overcomes this problem. The rest of this section explains the problem and how it can be addressed.

Your apache executable is incompatible with modules that use Authentication Services if it is already linked against MIT Kerberos libraries. You can check for this on Red Hat systems by running the command

`$ ldd /usr/sbin/httpd`

and looking for references to */usr/kerberos*.

One effective workaround is to have the dynamic loader look at Authentication Services earlier than the system Kerberos library. This is done by setting the *LD_PRELOAD* environment variable to point to the Authentication Services shared library. Making the Apache web server set this variable up only for server startup requires the following steps:

1. Create/edit the file /etc/sysconfig/httpd, and insert the line

   `HTTPD="env LD_PRELOAD=/opt/vas/lib/libvas.so /usr/sbin/httpd"`

2. Edit */etc/init.d/httpd* and change the two occurrences of `killproc $httpd` to `killproc "$httpd"`.

3. Restart the server with the command

`# /etc/init.d/httpd restart`

This change can be reversed by commenting out the `HTTPD=` line and restarting the server.

Note: It is possible that overriding the krb5 library with *LD_PRELOAD* means that some of the built-in modules of Apache may no longer work. In particular, this means *mod_auth_krb5*, and (theoretically) *mod_ssl*. Only *mod_ssl* has been tested at the time of writing, and works (because OpenSSL's kssl code is not exercised by the module).

### "establish_cred_keytab failed, err = VAS_ERR_NOT_FOUND"

If you see the message

**[error] establish_cred_keytab failed, err = VAS_ERR_NOT_FOUND: Could not find keytab file: /etc/opt/quest/vas/HTTP.keytab**

then it means the file /*etc/opt/quest/vas/HTTP.keytab* was not created, nor readable by the web server. Permissions on the file should be set so that only the web server can read it (not change it). Be aware that if users are allowed to run scripts from the web server then there is the possibility the keytab can be read by those users, reconstructed and used with DNS spoofing to masquerade as your web server.

Run this command to check the file ownership and permissions:

`# /opt/quest/sbin/setup-mod_auth_vas`

### Cannot create HTTP service account: Entry already exists

If you lost your HTTP.keytab file, and you try to create a new one, you should remove the old account entry from Active Directory, manually, with this command:

`# /opt/quest/bin/vastool -u Administrator service delete HTTP/`

### Size of a request header field exceeds server limit

GSSAPI tokens exchanged between the client and server may exceed Apache's default request field limits. By default this limit is 8190 bytes. If the tokens sent by the browser to the server exceed the limit, you will see this error:

**Size of a request header field exceeds server limit**

If you have Apache 2.0.53 or higher, you can increase the field limit with the [LimitRequestFieldSize directive](http://httpd.apache.org/docs/2.0/mod/core.html#limitrequestfieldsize) in *httpd.conf*:

`LimitRequestFieldSize 16382`

When this option is not available, you can instead try reducing the size of the tokens the client is sending. Configure Active Directory not to include extraneous data in the tickets it gives to the client with one or both of the following:

1. Disable delegation trust for the web server. When a service account is trusted for delegation, Active Directory will include a copy of the user's TGT in the service ticket (token). [Disabling the delegation trust](https://support.microsoft.com/en-us/help/4490425/updates-to-tgt-delegation-across-incoming-trusts-in-windows-server) should stop that, making the service tickets smaller.

2. Disable PAC inclusion for the HTTP service account. The PAC contains pre-computed authorization information and can also be large under certain circumstances.