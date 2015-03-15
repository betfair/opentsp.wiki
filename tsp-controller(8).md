    NAME
           tsp-controller - control the time series pipeline

    SYNOPSIS
           tsp-controller [-t] [-f file] [-l addr]


    DESCRIPTION
           tsp-controller  is  a service that receives control requests from pipe-
           line components, and handles them according to the  policy  defined  in
           file.

           -f file
                  Set  path  to  the  configuration  file.  Default: /etc/tsp-con-
                  troller/config

           -l addr
                  Set listen addr. Default: :8084

           -t
                  Test configuration file, signalling success via exit code.


    CONFIGURATION FORMAT
           The configuration file holds an XML document that  configures  tsp-con-
           troller.  The global <config> element includes the elements:

           <filter path=file/>
                  Path  to  a  program  that  generates  custom filtering ruleset.
                  Default: /etc/tsp-controller/filter

                  The extra rules are prepended to the filter array. If file  does
                  not  exit,  no extra rules are added. However, tsp-controller(8)
                  always appends the usual rules  setting  the  host  and  cluster
                  tags.

                  The  program must output a filter array as specified in tsp-for-
                  warder(8) under the Filter section. The full program  invocation
                  is:

                         file program host [cluster]

                  program  is  the  name of requesting program, for example ``tsp-
                  forwarder''.  host is the name of the requesting host.   cluster
                  is the name of the enclosing cluster, and may be unset.

           <hostgroup id=id>
                  Declare  a  host  group identified by id.  Host groups may nest.
                  For example, one might define a hostgroup ``web'' that nests the
                  groups ``web.api'' and ``web.cache''.

                  An innermost hostgroup includes cluster elements:

                  <cluster id=id>
                         Declare  a  cluster  identified by id.  A cluster is like
                         hostgroup, except (1) it is an innermost  group,  (2)  it
                         acts as a directive to the pipeline to assign value id to
                         the cluster tag of all points originated in the  cluster.

                         A cluster element includes host elements:

                         <host id=id>
                                Declare a host identified by id, which is a fully-
                                qualified domain name.

                                A host element may include the elements:

                                <statse aggregator=enabled interval=interval>
                                       If enabled is true, the host is  marked  as
                                       statse  aggregator  for  its  cluster.  All
                                       instances of collect-statse(8) in the clus-
                                       ter  will  forward records to this host for
                                       cluster-wide analysis.  At most one host in
                                       a  cluster  may be marked as aggregator. In
                                       case no host is marked, each host will ana-
                                       lyse  its  own data, i.e. cluster-wide sum-
                                       maries will be unavailable.

                                       The interval controls aggregation  snapshot
                                       interval. Default: 10s

           <network path=file/>
                  Path  to a file declaring the traffic routing topology. Default:
                  /etc/tsp-controller/network

                  If file does not exist, tsp-controller(8)  assumes  it  runs  on
                  OpenTSDB  server,  and  routes  all  time  series traffic to the
                  server.

                  The file may include the following elements:

                  <aggregator host=host/>
                         Address of the host running tsp-aggregator(8)

                  <poller host=host/>
                         Address of the host running tsp-poller(8)

                  <restrict host=host/>
                         Limit controller's scope. Handle requests only for  hosts
                         matching  the  host  regex.  Multiple  elements are OR-ed
                         together. If no  element  is  specified,  controller  has
                         unlimited scope (handles all requests).

                  <subscriber id=id host=host direct=direct dedup=dedup/>
                         Register  traffic  subscriber identified by id.  The host
                         setting is the address of subscriber host. If  direct  is
                         true,  the  subscriber will receive multiple connections,
                         one per tsp-forwarder(8) instance.  If  false,  the  sub-
                         scriber will receive single combined connection from tsp-
                         aggregator(8).  If dedup is true, the received feed  will
                         be deduplicated. By default, subscribers receive combined
                         connection without deduplication.


    EXAMPLE
           The following pair of files defines a web site:

           <config>
                <hostgroup id="web">
                     <cluster id="web.live">
                          <host id="web001.example.com"/>
                          <host id="web002.example.com"/>
                     </cluster>
                </hostgroup>
           </config>

           <network>
                <subscriber
                 id="tsd"
                 host="tsd.example.com"
                 direct="true"
                 dedup="true"/>
           </network>
