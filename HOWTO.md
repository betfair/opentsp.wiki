## Write to OpenTSDB

OpenTSDB is just another subscriber
except it has some special requirements:
* Indirecting via aggregator offers no benefit.
* There is no need to send data points that don't contribute to line plots.

Therefore, register it by
adding the following entry to ```/etc/tsp-controller/network```:

    <subscriber id="tsd" host="tsd.example.com" direct="true" dedup="true"/>

Apply by restarting controller:

    service tsp-controller restart

Once the config propagates (about 1 minute),
tsd.example.com will start receiving feeds on
tcp port 4242 from all forwarders (and the poller).

## Set a cluster tag

Data points obtained from TSP lack explicit server group information.
The ```host``` tag provides identification of individual hosts,
and in some cases it can be sufficient to infer group membership.
For example, ```host=web01.us.example.com``` can be reasonably
expected to be a member of the ```web.us``` server group.

However,
this convention can be difficult to enforce.
For this reason,
TSP provides a mechanism for storing this
group information explicitly in the ```cluster``` tag.

Provide cluster information by
creating the file ```/etc/tsp-controller/config```:

    <config>
        <hostgroup id="web"/>
            <cluster id="web.us">
                <host id="web01.us.example.com"/>
                <host id="web02.us.example.com"/>
                <host id="web03.us.example.com"/>
            </cluster>
        </hostgroup>
    </config>

Apply by restarting controller:

    service tsp-controller restart

Once the config propagates (about 1 minute),
the real-time feed will start including the new cluster tag
for all metrics originating at these three hosts.