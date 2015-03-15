    NAME
           tsp-aggregator - aggregate time series


    DESCRIPTION
           tsp-aggregator  implements  site feed, a time series feed that includes
           all the site's data points.  It receives individual host feeds from the
           collect-site plugin, and relays them to the subscriber relays.

           From  the  implementation point of view, tsp-aggregator behaves exactly
           as tsp-forwarder(8) with the exceptions listed below.

           The -f flag defaults to ``/etc/tsp-aggregator/config''.

           CollectPath defaults to ``/etc/tsp-aggregator/collect.d''.

           LogPath defaults to ``/var/log/tsp/aggregator.log''.


    STREAM API
           To create a site feed subscriber, add a Relay the has all fields  unset
           except Host.

           The feed has the following qualities:

           Well-formed:  the  data  is  guaranteed  to  be  valid according to the
           opentsdb.net specification.

           Uncompressed: the data appears in plain text without drops due to dedu-
           plication.

           Canonical  format:  no  whitespace  beyond spaces (no tabs). All spaces
           squeezed (no repeats).

           Delivery guarantee: at-most-once.

           Delivery delay: the only deliberate algorithmic (by  design)  delay  is
           that due to Nagle's algorithm.

           Order  guarantee:  order  preserving;  data  points in each time series
           arrive in strictly monotonic time order (no duplicates).

           Reconnect strategy: on connection error, first reconnect is  immediate.
           Subsequent  reconnects  are  separated by pauses that increase exponen-
           tially starting at 1s, up to a limit of 600s.


    SEE ALSO
           tsp-forwarder(8)
