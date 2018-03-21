The following is a method to provide a continuously provide a valid X509 user proxy certificate with VOMS attributes. Please review the procedure and see if it conflictd with your site's security policy.

### Long lasting base X509 user proxy without VOMS attribute

    baseproxy=$HOME/.globus/base.proxy
    grid-proxy-init -cert usercert.pem -key userkey.pem -out $baseproxy -valid 10000:00

You will likely need to type in the password for userkey.pem. This will create a long lasting user proxy at $baseproxy. The life time is 10000 hours (or shorted to maximum allowed by teh usercert.pem / userkey.pem. Make sure file $baseproxy is protected and nobody other than yourself have access.

### Create a X509 user proxy with VOMS attribute:

For example, to create one with ATLAS voms attribute:

    voms-proxy-init -voms atlas:/atlas -cert $baseproxy -key $baseproxy -valid 96:00 -out /tmp/x509up_u`id -u`

This will create X509 user proxy with VOMS attributes at the default location. No password is needed (that is why you need to protect $baseproxy). Most VOs limits the lifetime of this certificate to just a few days. One can use a cron job to continuously update the x509 proxy.