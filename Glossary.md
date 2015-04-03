Key concepts are in **bold**.

### aggregator

Helper service that simplifies job-like subscribers and helps avoid excessive firewall reconfigurations.

### controller

Service responsible for cluster management.

### data points in a time series

**Regularly sampled sequence of (id, time, value) triples.**

### feed

**1) TCP stream carrying all data points globally (aka indirect feed, site feed).**

2) TCP stream carrying data points pertaining to a single host (aka direct feed, host feed).

### filter

A ruleset that lets user edit or block time series.

### forwarder

**Agent that publishes time series pertaining to local programs.**

### metric

The first section of a time series identifier.
A dot-delimited string that represents a broad category of time series (e.g. filesys.usage).

### plugin

**A program that creates data points for one or more time series.**

### poller

A service that publishes time series pertaining to the remote hosts (e.g. SNMP devices).

### propagation delay

End-to-end delay between creation of data point by a plugin and its processing by a subscriber.

### statse

Plugin responsible for continuous statistical aggregation of events (e.g. web logs).

### subscriber

**A program making use of the feed.**

### tags

The second section of a time series identifier.
List of key=value pairs that subdivide metric along independent dimensions (e.g. host=localhost,mount=/var/log).

### time series identifier

**metric + tags**