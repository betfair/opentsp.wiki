# SERVICES

DIAGRAM_GOES_HERE

**forwarder** - runs on every server;
receives metrics from local host via collection plugins,
and delivers them to external monitoring services:
OpenTSDB,
Graphite,
etc.,
but also to TSP aggregator (see below).

**poller** - runs on one server;
polls metrics from remote hosts,
e.g. SNMP-capable devices
or Internet APIs.
Poller delivers metrics to
the same services as forwarder.

**aggregator** - runs on one server;
receives many metric feeds
incoming from forwarder and poller,
and delivers one, combined feed
to services like Riemann.
Aggregator helps Riemann and services like it
by saving them from having to demultiplex
hundreds of feeds on their own.

**controller** - runs on a few servers;
controller serves configuration to
all of the above services.
Controller helps reduce operational overhead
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

The feed contains 3 time series:

    os.cpu.Percent  host=www001.example.com
    os.memory.Size  host=www001.example.com type=Used
    os.memory.Size  host=www001.example.com type=Free

Each time series has a metric section and a tags section.
The two sections help users navigate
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
and in fact scales better with many smaller feeds
because of its thread-per-connection design.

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
in a timely fashion.
This impacts reliability of the metric feed
because inconsistently configured pipeline cannot be trusted.
The controller service eliminates this risk:
there are zero TSP config files
on the vast majority of servers.
Instead,
there is an environment variable CONTROL_HOST
that names a host (or vip)
where the controller service listens.

TSP feed's dependability is also increased
by not depending on any external message queue.
Every TSP service builds in a bounded message queue,
which breaks circular dependency that would arise
if an external queue was used.
In such case,
the external queue would be unmonitorable using TSP,
forming unacceptable blind spot in the monitoring solution.