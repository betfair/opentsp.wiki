    NAME
           tsp-forwarder - forward time series

    SYNOPSIS
           tsp-forwarder [-tv] [-f file]


    DESCRIPTION
           tsp-forwarder  is  an  agent that collects data points from plugin pro-
           grams, and writes them to a time series relay.

           tsp-forwarder rereads the configuration file when it receives a  hangup
           signal,  SIGHUP,  by  executing itself with the name and options it was
           started with.

           -f file
                  Set path to the configuration file. Default: /etc/tsp/config

           -t
                  Test configuration file, signalling success via exit code.

           -v
                  Print debugging information.


    CONFIGURATION FORMAT
           The configuration file holds a JSON  object  that  configures  tsp-for-
           warder.  The settings are:

           CollectPath (string)
                  Path   to  directory  containing  collection  plugins.  Default:
                  /etc/tsp/collect.d

                  Collection plugin is an executable  program  that  creates  data
                  points  by  writing OpenTSDB-formatted lines to standard output.
                  tsp-forwarder monitors the directory  for  file  additions/dele-
                  tions,  and  starts/kills processes in response. If crashed, the
                  process is restarted; if exit code 13 was returned, the  restart
                  is  delayed  by 1 hour. The process must exit after encountering
                  an error writing to standard output.

           Filter (array)
                  Ruleset evaluated for every data point prior to a  send  to  the
                  relay.

                  The rule settings are:

                  Match (array)
                         Match is a list of conditions that must hold for the rule
                         actions to be executed. If a condition is false, the rule
                         is  ignored and the evaluation proceeds to the next rule.
                         If Match is unset, the rule actions are executed uncondi-
                         tionally.

                         The  head array element (index 0) is a regex matching the
                         dot-delimited metric name. The  remainder  of  the  array
                         (indicies  1+) is an optional tags match list in the form
                         of key, regex pairs. If a  tag  with  the  given  key  is
                         absent, the regex is passed an empty string.

                         At  most  one  regex  may  include  submatch  syntax (the
                         unescaped parentheses).

                  Set (array)
                         An action that mutates the forwarded data  point.  Struc-
                         turally, Set is like Match except it (1) reassigns metric
                         name or tags, or assigns new tags, (2) expands regex sub-
                         matches  by substituting the ${N} symbol with N'th match.

                         Assigning an empty value is a no-op.

                  Block (boolean)
                         An action that causes  the  data  point  to  be  ignored.
                         Default: false

                  All regular expressions support the extended features, for exam-
                  ple the + operation.

                  The default filter is:

                  [
                       {
                            "Block": true
                       }
                  ]

           LogPath (string)
                  Path to the log file. Default: /var/log/tsp/forwarder.log

           Relay (object)
                  Relay definitions. The object key gives the  relay  an  internal
                  name for use in log entries. The object value holds the settings
                  object specified below.

                  Each defined relay is a mirror: it is sent every data point.  If
                  it  cannot keep up with the throughput, its points are queued in
                  memory up to a limit (100K points). Once the  queue  fills,  new
                  points are dropped until the throughput problem is resolved.

                  The settings are:

                  DropRepeats (bool)
                         Enable  deduplication,  a  space-conserving optimisation.
                         Drops data points that don't contribute  to  line  plots,
                         i.e. those contained by existing line segments.  Default:
                         false

                  Host (string)
                         Server address in host:port format. If port is  not  pro-
                         vided,  it  defaults  to  4242.  The protocol used is the
                         OpenTSDB line-based telnet protocol. For load  balancing,
                         multiple  servers  may be defined using comma to separate
                         server addresses. The traffic will be sent to all  listed
                         servers,  partitioned using a hash of time series identi-
                         fier.

                  MaxConnsPerHost (string)
                         Limit number of client connections  established  to  each
                         host address in the Host list.  Default: 1

                  OnQueueFull (string)
                         Error  handling  for  the  queue  full condition. One of:
                         Drop, DropAndLog.  Drop causes irrecoverable  data  loss.
                         DropAndLog  is  like  Drop  except it will attempt to log
                         lost points to LogPath.  Default: Drop


    EXAMPLE
           Forward data points to a single relay:

           {
                "Filter": [
                     {
                          "Match": [
                               "",
                               "host",
                               "^$"
                          ],
                          "Set": [
                               "",
                               "host",
                               "server101.example.com"
                          ]
                     }
                ],
                "Relay": {
                     "tsd": {
                          "Host": "tsd.example.com",
                          "DropRepeats": true
                     }
                }
           }
