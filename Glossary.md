Key concepts are in **bold**.

### aggregator

Service that publishes a feed that carries time series pertaining to all hosts.

### controller

Service responsible for cluster management.

### data points in a time series

**Regularly sampled sequence of (id, time, value) triples.**

### feed

1. **TCP stream carrying time series pertaining to all hosts (indirect feed).**
2. TCP stream carrying time series pertaining to local host (direct feed).

### filter

A ruleset that lets user rewrite or block time series.

### forwarder

**Agent that publishes a feed that carries time series pertaining to local host.**

### metric

The first section of a time series identifier.
A dot-delimited string that represents a broad category of time series (e.g. filesys.usage).

### plugin

**A program that creates data points for one or more time series.**

### poller

Service that publishes time series pertaining to the remote hosts (e.g. SNMP devices).

### statse

Plugin responsible for continuous statistical aggregation of events (e.g. web logs).

### subscriber

**A program making use of the feed.**

### tags

The second section of a time series identifier.
List of key=value pairs that subdivide metric along independent dimensions (e.g. host=localhost,mount=/var/log).

### time series identifier

**metric + tags**