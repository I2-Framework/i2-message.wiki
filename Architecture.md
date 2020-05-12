# Architecture
The *I2 messages* module architecture is designed around an opaque *message* as a simple POJO (Plain Old Java Object). Messages do not need to implement any type of message and can be of any type including generic. The module relies on java compiler and runtime `Class` type matching implementations to send and deliver these messages.

## Subscribers (sources and sinks)
Messages are send from a source and are received by receivers which are sinks. Messages can be both *multicast* or *broadcast* by the sender to its receivers.

A receiver which is called a `Subscriber` can be declared staticly or dynamically. Static declarations allow rapid declaration of one or more receivers of messages at any place in your code where they are needed. Also *in place* or dynamic declarations are declared using the `Subscriber` interface.

## Domains
The architecture allows for *multidomain* messaging. By default a `LocalDomain` is used to pass messages around. A `LocalDomain` is limited to the local runtime (ie. the local host or VM). 

A more advanced application can setup `RemoteDomains` which allow great flexibility in defining how the messages are passed between different domains.

## Performance

