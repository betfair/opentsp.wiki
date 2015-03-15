    NAME
           statse - a protocol for exporting event-based metric data


    INTRODUCTION
           Statse  is  a  companion protocol to the TSDB protocol. It is a propri-
           etary protocol developed at Betfair to fulfill the  following  require-
           ments:

           1.  Introduce  cross-node  (cluster-wide)  calculation of the 99th per-
           centile of service operation times.

           2. Obsolete application-level event buffering,  reducing  memory  pres-
           sure.

           Statse  inherits  some  of  its structure and limitations from the TSDB
           protocol, for which it acts as a preprocessor. As an  example  of  such
           restriction, Statse can handle only a subset of Unicode.

           Statse  is  an event sampling protocol. Periodic sampling (e.g. regular
           collection of operation counters) is out of Statse's scope.  Use  tools
           like  StatsGatherer to collect these counters. However, the Statse lis-
           tener can derive some of these counters based on  the  incoming  Statse
           log.


    EVENT FLOW
           Statse  introduces the event flow abstraction. Application programs use
           Statse to append entries to topical performance event logs. Log entries
           have  specified  structure,  see MESSAGE STRUCTURE. Logging is network-
           based: entries are serialised over ZeroMQ socket, see MESSAGE  SERIALI-
           SATION.

           As of this writing, the event flow is written to in-memory store, allo-
           cated by a possibly remote aggregator service. The aggregator  performs
           on-the-fly  statistical analysis, deriving time series as a result. The
           details of this process are out of scope for this document because they
           are not a concern of Statse sender.


    MESSAGE STRUCTURE
           Each message has the following structure:

           type Message struct {
                Header struct {
                     Version   int8
                     Timestamp int64
                }
                Body struct {
                     Type string

                     // Log name
                     Metric string
                     Tags   string

                     // Metric values
                     Error  bool
                     Time   float32
                     TTFB   float32
                     Size   float32
                }
           }

           Each message has the following fields:

           Version
                  Protocol version. Always 2.

           Timestamp
                  Sample  time in the milliseconds-since-epoch-start format. Exam-
                  ple: 1398787844000.

           Type
                  Message type. Always ``EVENT''.

           The fields of an EVENT-typed message are:

           Metric
                  Name of the metric (topic), analogous to the metric part of TSDB
                  data point. Example: ``to.FooService''.

           Tags
                  List  of  categorical dimensions of the metric, analogous to the
                  tags part of TSDB data point. Example: ``op=GetBar''.

                  Some tag names are reserved for Statse's use  and  must  not  be
                  used by Statse sender. The only reserved tag name is error.

                  The minimum tag count is 0. The maximum tag count is 5.

           Error
                  Indicates the error status. Example: true.

                  The  aggregator  service may omit erroneous events from calcula-
                  tion of some statistics.

           Time
                  End-to-end duration, conventionally in milliseconds. Example: 3.

           TTFB
                  Time  to  first  byte,  conventionally in milliseconds. Example:
                  2.9.

           Size
                  Related space metric, e.g. HTTP response size, conventionally in
                  bytes.  Example: 2951.

           The  fields Error, Time, TTFB, Size are optional. If the Error field is
           absent, it defaults to false.


    MESSAGE SERIALISATION
           Statse sender is a ZeroMQ publisher that connects to a subscriber  lis-
           tening  at  tcp://127.0.0.1:14444.  Each Statse message is encoded in a
           multi-part ZeroMQ message consisting of exactly two  parts.  The  parts
           are ASCII strings serialised according to the following rules.

           Part  1 corresponds to Message.Header. It is serialised by applying the
           one-line template:

           "{{.Version}} {{.Timestamp}}"

           Part 2 corresponds to Message.Body. Its serialisation depends  on  Mes-
           sage.Body.Type.

           An EVENT-typed message is serialised by applying the one-line template:

           "EVENT|{{.Metric}}|{{.Tags}}|err={{.Error}} time={{.Time}}
           ttfb={{.TTFB}} size={{.Size}}"

           The  format  of  floating  point values is decimal without exponent nor
           sign, for example ``123.456''. To denote absence of value (Time,  TTFB,
           or Size), omit the relevant name=value.


    EXAMPLES
           Allocating the socket:

           socket, err := zmq.DefaultContext().Socket(zmq.Pub)
           if err != nil {
                statClientErrors.Add("type=ZMQSocket", 1)
                return err
           }
           if err := socket.Connect("127.0.0.1:14444"); err != nil {
                statClientErrors.Add("type=ZMQConnect", 1)
                return err
           }


           Sending a message:

           var (
                header = []byte("2 1234567890000")
                body   = []byte("EVENT|Foo.to.Bar|op=getBar|err=false time=12")
           )
           if err := socket.Send(header, body); err != nil {
                statClientErrors.Add("type=ZMQSend", 1)
           }


    SEE ALSO
           collect-statse(1)
