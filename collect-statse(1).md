    NAME
           collect-statse - derive time series from a flow of Statse records

    SYNOPSIS
           collect-statse [-tv] -f file


    DESCRIPTION
           collect-statse  implements  a  Statse pipeline that adapts the incoming
           stream of Statse records into a time series format.  It  resolves  data
           format  mismatch  making  it  possible to store event-based metric data
           (e.g. from web logs) in a time series  database  like  OpenTSDB,  which
           normally would be incompatible with event-based data.

           -f file
                  Set path to the configuration file.

           -t
                  Test configuration file, signalling success via exit code.

           -v
                  Print debugging information.

           Statse's  main  use  is  in  application performance monitoring. Statse
           pipeline summarises performance of entire application cluster by  peri-
           odically  applying an aggregation function (mainly 99th percentile, aka
           p99) on response times submitted by servers that make up  the  cluster.
           Such  global, cluster-scoped p99 is convenient to reason about, and the
           pipeline outputs it as  a  time  series  refreshed  every  few  seconds
           (Aggregator.SnapshotInterval).

           Statse  forwarder  listener  binds  to 127.0.0.1:14444 accepting Statse
           record submissions from local applications. Every record  is  evaluated
           against  user-defined  filter  (Forwarder.Filter),  and on success for-
           warded to remote aggregator listener (Forwarder.AggregatorHost).

           Statse aggregator listener binds to *:14445  accepting  Statse  records
           relayed  by  remote  forwarder  instances, and writing these records to
           temporary memory store. Periodically, it calculates p99  based  on  the
           stored  records,  and writes it to standard output in the OpenTSDB for-
           mat.

           Aggregator depends on forwarder to modify the records  to  include  the
           tag  host, which must be set to fully-qualified domain name of the for-
           warding server.

           Aggregator reserves the tag error  for  internal  use.  A  record  that
           includes this tag will be ignored.


    CONFIGURATION FORMAT
           The configuration file holds a JSON object that configures the two main
           stages of Statse pipeline: forwarding and aggregation.

           The forwarding-stage settings are:

           Forwarder.AggregatorHost (string)
                  Name of the host running collect-statse that is marked  to  per-
                  form continuous statistical aggregation. Default: localhost

           Forwarder.Filter (array)
                  Filter  for  the  forwarded  records. The filter array format is
                  identical to Filter  from  tsp-forwarder(8),  except  the  rules
                  operate  on  Statse  records  rather  than data points of a time
                  series.

                  The filter must set the host tag. It may also  set  the  cluster
                  tag to enable computation of cluster-scoped p99.

           The aggregation-stage settings are:

           Aggregator.SnapshotInterval (string)
                  The  interval  between  runs  of the aggregation function on the
                  stored records.  Default: 10s.


    EXAMPLE
           The below example showcases all settings, including  a  message  filter
           that  adds  two standard tags, adds a metric prefix, and blocks records
           that include a tag that corresponds to HTTP path, which would otherwise
           lead to OpenTSDB namespace blowup.

           {
                "Aggregator": {
                     "SnapshotInterval": "5s"
                },
                "Forwarder": {
                     "AggregatorHost": "foo1.example.com",
                     "Filter": [
                          {
                               "Match": [
                                    "",
                                    "path",
                                    "^/"
                               ],
                               "Block": true
                          },
                          {
                               "Match": [
                                    "(.*)"
                               ],
                               "Set": [
                                    "foo.${1}",
                                    "host",
                                    "foo2.example.com",
                                    "cluster",
                                    "live.uswest"
                               ]
                          }
                     ]
                }
           }

    SEE ALSO
           statse(5)

    BUGS
           Independent  submitters  sharing a forwarder must arrange to use unique
           OpenTSDB namespaces. This is easily achieved by prepending unique iden-
           tifier  to  the  metric  name of every outgoing record, for example the
           application's name.  Failing that, the records will be merged.
