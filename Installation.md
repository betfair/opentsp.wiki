This guide takes you through
the steps required to install TSP
on a cluster of RedHat machines.
TSP is a fundamental service
like crond or sshd,
so you should expect all the usual niceties to be available:
rpm-based deployment,
man pages,
canonical placement of configs and logs,
automatic log rotation,
and so on.

## Prerequsites

To make it easy to set up a local mirror,
TSP is released in the form of a yum repository
(i.e. a set of rpms and the related yum metadata).
Upload the repo to your local yum server,
and add it to the repo list:

    cat >/etc/yum.repos.d/opentsp.repo <<EOF
    [opentsp]
    name = Time Series Pipeline
    baseurl = http://yum.example.com/opentsp
    EOF

Prepare the following machines:
* controller - two or more lightweight machines.
* aggregator - one high-power machine (rule of thumb: 2 cores for every 2G of RAM).
* poller - one medium-power machine (rule of thumb: 1 core for every 1G of RAM).

It is okay to use one powerful machine to run both aggregator and poller.
It is best to avoid reusing any machines running OpenTSDB.

Ensure that the following network configuration is in place:
* tcp vip for the controller service:
controller-vip:80 maps to port 8084 on controller machines.
* tcp connectivity from 0.0.0.0/0 to controller-vip:80
* tcp connectivity from 0.0.0.0/0 to aggregator-ip:4242

Installation of packages will consume a few megabytes of disk space.
The only other use of disk is logging of diagnostic messages.

## Deploy services

### controller

[tsp-controller(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-controller8)
is a service responsible for cluster management.
All TSP processes follow instructions served by the controller.

Start a few instances:

    yum install tsp-controller
    service tsp-controller start
    chkconfig tsp-controller on

The instances are serving HTTP on port 8084.
Group them in a VIP or a DNS load balancing record.
Take note of the host:port that represents the group
as it will be needed in the following steps.

### forwarder

[tsp-forwarder(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-forwarder8)
is a lightweight agent that collects metrics
and forwards them to any subscribers.

Start an instance on every server in the data center,
replacing *host:port* with the previously noted controller address:

    yum install tsp
    echo CONTROL_HOST=host:port >/etc/sysconfig/tsp
    service tsp start
    chkconfig tsp on

Don't forget to start an instance on controller, aggregator, and poller machines.

### poller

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

### aggregator

[tsp-aggregator(8)](https://github.com/betfair/opentsp/wiki/Manual-Pages#tsp-aggregator8)
is a service that receives feeds from individual servers,
and forwards it as a single stream to any subscribers.

Start it in a single instance,
replacing *host:port* with the previously noted controller address:

    yum install tsp-aggregator
    echo CONTROL_HOST=host:port >/etc/sysconfig/tsp-aggregator
    service tsp-aggregator start
    chkconfig tsp-aggregator on

The aggregator instance listens on port 4242
for data feeds incoming from the forwarders.

## Register aggregator and poller hosts

Forwarders need to learn the address of the aggregator host
before they can forward their feed to it.

The poller's host name needs to be registered with controller so that
it can prevent overpolling by ensuring at most one poller instance
is allowed to poll.

Both steps are done by editing ```/etc/tsp-controller/network```.
Replace the dots with the actual host names:

    <network>
        <aggregator host="..."/>
        <poller host="..."/>
    </network>

Apply the new settings:

    service tsp-controller restart

Controller will propagate updated configuration to the forwarders
(and the poller).
The propagation delay is about 1 minute.

## Test

Check health of the pipeline
by running the following command on the aggregator host:

    tcpdump -Alnp -i any "dst net localnet and dst port 4242" | grep "put "

On average, it prints one line per each incoming data point.
Expect to see mentions of every host that had forwarder installed.
Look for a substring that looks like ```host=foo.example.com```.

The installation is now complete. See [[HOWTO]] to learn about common use cases.