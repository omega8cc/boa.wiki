To expose Solr service for external drupal sites (for example in shared hosting scenario) you have to do following:

1. Add ip of external server into /etc/csf/csf.allow
2. Restart the firewall with # service csf restart.
3. Change the IP from localhost to public Ip of your barracuda server in the Tomcat config file: /opt/tomcat6/conf/server.xml - grep for address="127.0.0.1". 
4. Restart tomcat with # service tomcat restart.

Now server should be ready to serve search. Make sure port 8080 is not blocked on remote box: test from remote via # telnet public-ip-of-barracuda 8080
Proper reply is:

Trying public-ip-of-barracuda...

Connected to public-ip-of-barracuda.

Escape character is '^]'.
