# Time Series Pipeline

## OVERVIEW

Every distributed monitoring solution requires a component
resposible for extraction and transportation of server metrics.
_TSP is a message queue that centralizes handling of this common concern_.
TSP provides a standard, shared data feed
usable as input to a variety of monitoring services:
time series databases,
alerting systems,
real-time dashboards,
and so on.

## STATUS

[Betfair](http://en.wikipedia.org/wiki/Betfair)
has been using TSP in production
as standard source of monitoring data
since August 2014.
TSP is used to duplicate the metric data stream,
feeding it to
[OpenTSDB](http://opentsdb.net/)
for retrospective analysis,
and to
[Riemann](http://riemann.io/)
for real-time graphing and alerting.
In addition, various monitoring experiments
are being tried thanks to the ease with which
a developer can obtain a private copy of the TSP feed.

The set of metrics that the TSP agent extracts
is defined by plugins,
which are regular programs -- typically short scripts --
that print metrics to standard output in a prescribed format.
The format is identical to one used by the
[tcollector agent](http://opentsdb.net/docs/build/html/user_guide/utilities/tcollector.html),
which makes TSP compatible with large set of existing
tcollector plugins.

TSP is considered stable and feature-complete.
Further development occurs externally:
new data sources are integrated via collection plugins,
new data sinks are integrated as network services
that receive a copy of the metric feed.

## ARCHITECTURE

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