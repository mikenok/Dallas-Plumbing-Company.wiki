What is DNS?

DNS internal operation is extremely complex. Yet, as far as the end user is concerned, it is actually fairly simple.

DNS is like a telephone book. When you type a URL (domain name) into your internet browser or click a link, your online browser searches for the domain from a table on a DNS server, which finds it and hands your system an "IP address" which is similar to a telephone amount. An Internet protocol address looks something like 111. 22. 333. 44.

The DNS nameservers and IP addresses must match on the storage space and at the domain name registry for optimal website performance.

Common DNS Difficulties

If you run a "DNS Report" (you can find a great DNS record online at dnsstuff. com) Most of the problems you will probably find will not cause your website not to be found properly. The essential thing to keep in mind is that the nameserver records and IP addresses in the website name registration match the DNS zone on the server. This may not be usually a problem for brand-new websites, but if you move your website from one server to a different, it can be a problem.

Glue at parent nameservers, Mismatched glue error

This particular means that your registrar probably has your nameservers listed incorrectly. This species is most likely to take place if you have custom nameservers. Be sure the IP addresses at the domain registry match the IP address of the server. If you have shared hosting and do not have access to DNS on your server, please ask your server administrator for the correct designations. This may also be caused if your domain's TLD (". com" or ". net" or ". org" for instance) does not match the TLD of the nameserver. This will not cause your DNS to fall short. But it might cause a tiny bit of slowing. It is usually not worrying about.

Missing (stealth) nameservers and Stealth NATURSEKT record leakage

Your site will most likely run in this condition but may cause strange results from occasionally. This happens when there are nameservers listed in the DNS zone on the server, which is not listed on the domain. This is most likely to happen if the site has recently been moved from another server. The perfect solution is either:

When the nameservers are not needed, remove the extra nameservers from the DNS zone on the server.
In the event the nameservers belong, you will need to incorporate them to your domain registration.
Worthless nameservers or Missing nameservers
This is the fundamentally the opposite of the Missing (Stealth) nameservers, above.

You could have forgotten to add a nameserver when you created/ updated your domain registration. Be sure you have all of the required nameservers properly added to your domain registration.
Create sure that the nameservers answer authoritatively on the server for your domain name. If the nameservers and IP addresses on the server match at the registry and you still have a problem, you may have to ask your server administrator to help.
Missing "A" records
Make sure that each "NS" record on the server also has a corresponding "A" record. This is usually done on the server.

Nameserver Distribution

This is not an actual error. It will take a certain amount of time for nameserver changes to the registry to be noticed by DNS servers worldwide. Propagation will usually start within about two hours or even less, and may be completed within forty-eight hours. If your site continually behaves erratically after 48 hours, you may want to run a DNS Report. More information with image here: [DNS_PROBE_FINISHED_BAD_CONFIG](http://www.dprotricks.com/dns_probe_finished_bad_config-error-fix/)