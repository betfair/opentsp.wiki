Key concepts are in **bold**.

### aggregator

**Service that publishes a feed that carries time series pertaining to all hosts.**

### controller

Service responsible for cluster management.

### data point

**An (id, time, value) triple representing a sample of a variable's value at the specific time.**

### feed

1. **TCP stream carrying time series pertaining to all hosts (indirect feed).**
2. TCP stream carrying time series pertaining to local host (direct feed).

### filter

A ruleset that lets user rewrite or block time series.

### forwarder

**Agent that publishes a feed that carries time series pertaining to local host.**

### plugin

**A program that creates data points for one or more time series.**

### poller

Service that publishes time series pertaining to the remote hosts (e.g. SNMP devices).

### statse

Plugin responsible for continuous statistical aggregation of events (e.g. web logs).

### subscriber

**A program consuming the feed (e.g. time series database).**

### time series

**Regularly sampled sequence of data points identified using a (id, time, value) triple.**

### time series identifier

The id part of the (id, time, value) data point triple.

Metric: the first section of a time series identifier.
A dot-delimited string that represents a broad category of time series (e.g. filesys.usage).

Tags: the second section of a time series identifier.
List of key=value pairs that subdivide metric along independent dimensions (e.g. host=localhost,mount=/var/log).
