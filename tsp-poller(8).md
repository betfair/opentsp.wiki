    NAME
           tsp-poller - extract time series from remote hosts


    DESCRIPTION
           tsp-poller  is a service that collects data points from plugin programs
           that produce time series based on remote data: SNMP,  non-SNMP  propri-
           atary  APIs,  Internet  services,  and  so  on. It complements tsp-for-
           warder(8), which uses only local data.

           From the implementation point of view, tsp-poller  behaves  exactly  as
           tsp-forwarder(8) with the exceptions listed below.

           The -f flag defaults to ``/etc/tsp-poller/config''.

           CollectPath defaults to ``/etc/tsp-poller/collect.d''.

           LogPath defaults to ``/var/log/tsp/poller.log''.


    SEE ALSO
           tsp-forwarder(8)
