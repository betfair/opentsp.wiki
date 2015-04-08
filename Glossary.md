> Key concepts are in **bold**.

### aggregator

**Central service acting as a publisher of a [feed](#feed) that carries [data points](#data-point) pertaining to all hosts.**
**In other words, it publishes a union of [forwarder](#forwarder) and [poller](#poller) feeds.**

### controller

Central service responsible for cluster management.

### data point

**Value of a [time series](#time-series) at the given time. In a line plot, it corresponds to every (X,Y) that contributes to line's shape.**

### feed

1. **TCP stream carrying [data points](#data-point) pertaining to all hosts (indirect feed).**
2. TCP stream carrying data points pertaining to the local host (direct feed).

### filter

Ruleset used to drop [data points](#data-point) received from [plugins](#plugin), or to rewrite them before publishing to [subscribers](#subscriber).

### forwarder

**Agent distributed to every host. Publisher of a [feed](#feed) that carries [data points](#data-point) pertaining to the local host.**

### plugin

**User program that extracts [data points](#data-point) from the local host (if executed by [forwarder](#forwarder)) or from remote hosts (if executed by [poller](#poller)). It submits these points to forwarder/poller for [filtering](#filter) and delivery to [subscribers](#subscriber).**

### poller

Central service acting as a publisher of the [feed](#feed) that carries [data points](#data-point) pertaining to remote hosts (e.g. SNMP devices).

### statse

[Plugin](#plugin) responsible for deriving [data points](#data-point) from event streams (e.g. web logs)
through continuous statistical aggregation.

### subscriber

**User program that consumes the [feed](#feed), for example in order to store them in a database, or to analyse them on the fly.**

**1) A direct subscriber receives points directly from [forwarders](#forwarder) and the [poller](#poller).**

**2) An indirect subscriber receives same data points as direct subscriber, but it gets them via [aggregator](#aggregator). This indirection simplifies subscriber code (only one connection to manage) and deployment (fewer firewall reconfigurations).**

### time series

**Sequence of [data points](#data-point) created based on periodic sampling of the same variable (e.g. cpu utilization of the local host). In a line plot, it corresponds to the line itself.**
**Produced by plugins.**

### time series identifier

Human-readable name of a [time series](#time-series). In a line plot, it corresponds to line's label in the legend (key) section.

The identifier consists of two sections:

Metric: A dot-delimited string that represents a broad category of time series (e.g. filesys.usage).

Tags: List of key=value pairs that subdivide metric along independent dimensions (e.g. host=localhost,mount=/var/log).
