### aggregator

Central service acting as a publisher of a [feed](#feed) that carries [data points](#data-point) pertaining to all hosts. This feed is effectively a union of [forwarder](#forwarder) and [poller](#poller) feeds.

### controller

Central service responsible for cluster management.

### data point

Numeric value obtained by reading of a statistic at a specific time. Element of a [time series](#time-series). Every line output by a [plugin](#plugin) is a data point.

In a line plot, it corresponds to every (x,y) that contributes to line's shape.

### feed

TCP connection carrying real-time stream of recently extracted [data points](#data-point). Produced by [forwarder](#forwarder), [poller](#poller), and [aggregator](#aggregator).

### filter

Ruleset used to drop [data points](#data-point) received from [plugins](#plugin), or to rewrite them before publishing to [subscribers](#subscriber).

### forwarder

Lightweight agent distributed to every host.
Reads [data points](#data-point) from [plugins](#plugin)
and publishes them in a single [feed](#feed)
to any [subscribers](#subscriber).

### plugin

User program running a loop that extracts [data points](#data-point)
from the local host (if executed by [forwarder](#forwarder))
or from remote hosts (if executed by [poller](#poller)).
It writes these points to standard output,
one line per data point.
Standard output is typically a pipe to forwarder or poller,
which pass the points through a [filter](#filter)
and publish the final points to any [subscribers](#subscriber).

### poller

Central service polling remote hosts,
for example SNMP-only devices.
Reads [data points](#data-point) from [plugins](#plugin)
and publishes them in a single [feed](#feed)
to any [subscribers](#subscriber).

### statse

[Plugin](#plugin) responsible for deriving [data points](#data-point) from event streams (e.g. web logs)
through continuous statistical aggregation.

### subscriber

User program that consumes the [feed](#feed).

1. Indirect: receives data points from [aggregator](#aggregator).
2. Direct receives data points from [forwarders](#forwarder) and the [poller](#poller).

### time series

Historical record of [data points](#data-point) created by periodically reading the value of a statistic (e.g. cpu utilization of the local host).

In a line plot, it corresponds to the line itself.

### time series identifier

Human-readable name of a [time series](#time-series).

The identifier consists of two sections:

Metric: A dot-delimited string that represents a broad category of time series (e.g. os.filesystem.usage).

Tags: List of key=value pairs that subdivide metric along independent dimensions (e.g. host=localhost,mount=/var/log).

In a line plot,
time series identifier corresponds to a label in the legend (key) section.

Return to [[Documentation]].