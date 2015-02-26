<img src="http://opentsp.org/wiki/services.svg">

### Forwarder

Runs on every server.
Collects metrics for local host via plugins,
which are standalone programs that write metrics to standard output.
Delivers metrics in a single feed to external monitoring services
that benefit from receiving many partial feeds
(e.g. OpenTSDB).
Also delivers a copy of the feed to TSP aggregator,
which accomodates services
that don't benefit from receiving many partial feeds
(e.g. Riemann).

### Poller

Runs on one server.
Polls metrics from remote hosts,
e.g. SNMP-only devices
or Internet APIs.
Delivers metrics identically to forwarder.

### Aggregator

Runs on one server.
Receives many partial feeds
incoming from forwarder and poller.
Delivers metrics in a single, complete feed
to external monitoring services that DON'T benefit
from receiving many partial feeds
(e.g. Riemann).
This aggregation step
centralizes scalable concurrency handling
on behalf of all such services.

### Controller

Runs on a few servers.
Serves configuration to
all of the above services.
Helps reduce operational overhead
by following a pattern established by
programs like dhcpd or zookeeper.

# FEED

The metric feed format is a plain-text sequence of lines,
one data point per line.

A sample wire-level view of the data feed:

    put os.cpu.Percent 1423944435 0.2 host=www001.example.com
    put os.memory.Size 1423944435 129078112 host=www001.example.com type=Used
    put os.memory.Size 1423944435 5139616 host=www001.example.com type=Free
    put os.cpu.percent 1423944445 100.0 host=www001.example.com
    put os.memory.Size 1423944445 129078112 host=www001.example.com type=Used
    put os.memory.Size 1423944445 5139616 host=www001.example.com type=Free

The feed contains 3 time series named:

    os.cpu.Percent  host=www001.example.com
    os.memory.Size  host=www001.example.com type=Used
    os.memory.Size  host=www001.example.com type=Free

The name has two sections: a metric section and a tags section.
These sections help users navigate
the vast space of available time series.

The _metric_ section is dot-delimited,
and it serves to organize time series namespace into broad categories.

The _tags_ section is a list of key=value pairs,
and it serves to subdivide each metric along independent dimensions.

The feed contains 6 data points, which correspond to 2 samplings of the 3 time series:
* 1423944435 is the time of the first collection sample 
* 1423944445 is the time of the second sample, 10 seconds later

The values suggest that
host www001.example.com has had cpu spike,
although its memory usage remained constant.

Subscribers receive the feed over
a single, long-lived TCP connection
initiated by aggregator.

Alternatively, a subscriber may be configured
to receive the feed over many TCP connections
directly from forwarders and the poller.
This would be suitable for
a subscriber like OpenTSDB,
which does not require consolidated feed,
and in fact scales better with many partial feeds
because of its thread-per-connection design.

Thanks to regular sampling,
the feed does NOT suffer from
load-induced variability in data rate.
Data rate remains constant
even when the monitored systems are running hot.
This is in contrast
to any event-based monitoring feed (e.g. HTTP access_log).

# IMPLEMENTATION

All services are written in Go.
The program integrates easily in a Unix environment,
although the Windows version compiles,
and has been tested to work well.

Forwarding throughput has been a major goal.
Aggregator is the forwarding hot spot.
Betfair runs an aggregator instance
that ingests 100K point/s,
and duplicates it on behalf of 3 subscribers,
causing aggregate output of 300K point/s.
This workload fits in 2 cores and 1 GB of RAM.

Data points traverse the pipeline with minimum latency.
TSP forwarder, aggregator, and poller
write to sockets in a line-buffered way,
which lets feed subscriber observe a new data point
within milliseconds of its creation.
Nagle's algorithm in TCP/IP keeps packet length in check
(at a low latency penalty).

TSP forwarder, poller, and aggregator
forward data points to their subscribers
as fast as possible,
The only artificial source of latency 

The collection plugin subsystem is copied wholesale from tcollector
because it offers so many benefits:
* Plugins can be written in any language
* Plugins are hot upgradable
* Troubleshooting is a matter of re-running a script, maybe after an edit

There are two departures from tcollector's plugin model:
* There is no lib/ directory for storing configuration.
* Support for one-shot plugins has been omitted.

TSP encourages designing plugins
so that configuration step is unnecessary.
Plugins are expected to choose good defaults.

For the rare cases where plugin configuration is necessary,
TSP favors reading configuration over the network
by downloading it from the controller service.
In large-scale deployments,
local config files can be impossible to update
in a timely fashion,
which impacts reliability of the metric feed
because inconsistently configured pipeline cannot be trusted.

TSP forwarder, aggregator, and poller
do not depend on any external message queue.
Every one of them builds in a bounded message queue,
which breaks circular dependency that would arise
if an external queue such as RabbitMQ was used.
In such case,
RabbitMQ would be unmonitorable using TSP,
introducing an unacceptable blind spot in the monitoring solution.

TSP controller
does not depend on any external configuration store.
It reads configuration from a local file,
which holds static content similar to dhcpd.conf.
That file can be maintained by hand,
or generated offline based on some external store.
If an external store such as zookeeper was in the critical path,
a monitoring blind spot would be introduced:
zookeeper would be unmonitorable using TSP.

TSP allows the monitoring system to degrade gracefully.
For example,
OpenTSDB becoming unavailable is not a catastrophic event
because monitoring services that depend on the aggregator feed
(e.g. Riemann)
continue to operate unaffected.
