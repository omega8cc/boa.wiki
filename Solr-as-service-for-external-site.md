To expose Solr service for external drupal sites (for example in shared hosting scenario) you have to do following:

1. Add ip of external server into /etc/csf/csf.allow
2. Restart the firewall with # service csf restart.

Now server should be ready to serve search. 
