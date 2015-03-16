How to ...
* [Write to OpenTSDB](#write-to-opentsdb)

## Write to OpenTSDB

Add the following entry to ```/etc/tsp-controller/network```:

    <subscriber id="tsd" host="tsd.example.com" direct="true" dedup="true"/>

Apply by restarting controller:

    service tsp-controller restart
