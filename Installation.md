This guide takes you through
the steps required to set up a production instance of TSP
on a cluster of RedHat machines.

## Repository

The stable release comes in form of a yum repository.
Upload it to your yum server,
and reference it from every server:

    cat >/etc/yum.repos.d/opentsp.repo << EOF
    [opentsp]
    name = time series pipeline
    baseurl = http://yum.example.com/opentsp
    EOF

## Install controller

[tsp-controller(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-controller8)
is a service responsible for cluster management.
All TSP processes follow instructions served by the controller.

Start a few instances:

    yum install tsp-controller
    service tsp-controller start
    chkconfig tsp-controller on

It is best to run controller on
low-power but dedicated machines.

The instances are serving HTTP on port 8084.
Group them in a VIP or a DNS load balancing record.
Take note of the host:port that represents the group
as it will be needed in the following steps.

## Install forwarder

[tsp-forwarder(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-forwarder8)
is the agent that collects metrics
and forwards them to any subscribers.

Start an instance on every server in the data center,
replacing *host:port* with the previously noted controller address:

    yum install tsp
    echo CONTROL_HOST=host:port >/etc/sysconfig/tsp
    service tsp start
    chkconfig tsp on

## Install poller

[tsp-poller(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-poller8)
is a service that collects metrics from remote hosts.
It is only used in situations where
the forwarder agent cannot be installed,
for example in case of
proprietary SNMP-only appliances
or Internet APIs.

Start it in a single instance,
replacing *host:port* with the previously noted controller address:

    yum install tsp-poller
    echo CONTROL_HOST=host:port >/etc/sysconfig/tsp-poller
    service tsp-poller start
    chkconfig tsp-poller on

It is best to run poller on
a machine that has ample CPU and RAM.
A good rule of thumb is 1 core per 1 GB.

## Install aggregator

[tsp-aggregator(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-aggregator8)
is a service that receives feeds from individual servers,
and forwards it as a single stream to any subscribers.

Start it in a single instance,
replacing *host:port* with the previously noted controller address:

    yum install tsp-aggregator
    echo CONTROL_HOST=host:port >/etc/sysconfig/tsp-aggregator
    service tsp-aggregator start
    chkconfig tsp-aggregator on

It is best to run aggregator on
a machine that has ample CPU and RAM.
A good rule of thumb is 1 core per 2 GB.

The aggregator instance listens on port 4242
for time series connections incoming from the forwarders.

## Register aggregator and poller

On controller hosts, edit ```/etc/tsp-controller/network```,
replacing the dots with the actual host names:

    <network>
        <aggregator host="..."/>
        <poller host="..."/>
    </network>

Apply the new settings:

    service tsp-controller restart

The installation is complete. See [[HOWTO]] to learn about the common use cases.