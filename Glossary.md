> Key concepts are in **bold**.

### aggregator

**Central service acting as a publisher of a feed that carries data points pertaining to all hosts.**

### controller

Service responsible for cluster management.

### data point

**(id, time, value) triple representing a sample of variable's value at a specific time.**

### feed

1. **TCP stream carrying data points pertaining to all hosts (indirect feed).**
2. TCP stream carrying data points pertaining to the local host (direct feed).

### filter

Ruleset used to rewrite data points on the fly.

### forwarder

**Agent distributed to every host. Publisher of a feed that carries data points pertaining to the local host.**

### plugin

**User program that extracts data points from the local host (if executed by forwarder) or from remote hosts (if executed by poller). It submits these points to forwarder/poller for filtering and delivery to subscribers.**

### poller

Service that publishes a feed that carries data points pertaining to remote hosts (e.g. SNMP devices).

### statse

Plugin responsible for deriving data points from event streams (e.g. web logs)
through continuous statistical aggregation.

### subscriber

**User program that consumes data points from the pipeline (e.g. time series database).**

### time series

**Data points representing regular sampling of a variable (e.g. of %cpu used)**
**Produced by plugins.**

### time series identifier

The id part in the (id, time, value) data point triple.

Metric: the first section of a time series identifier.
A dot-delimited string that represents a broad category of time series (e.g. filesys.usage).

Tags: the second section of a time series identifier.
List of key=value pairs that subdivide metric along independent dimensions (e.g. host=localhost,mount=/var/log).
