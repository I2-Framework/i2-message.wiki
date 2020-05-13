**Envelopes** allow you to send messages that are encapsulated using the **envelope** interfaces. Encapsulation allows remote transmission facilities to transmit messages between domains. Also, **envelopes** allow strong security of the messages being transmitted.
## The **Envelope** API
The API mainly consists of two interfaces which depict the state of the envelope.
* `OpenEvelope` for envelopes which are open and allow the message to be read
* `ClosedEnvelope` for envelopes which are closed and its contents are not readable

**Note:** only `ClosedEnvelope` messages can be sent. The `MessageBus.post` method will reject any envelopes that
are not of type `ClosedEvenlope`.

## The provided envelopes
The **messaging* module currently provides two standard envelope types
* `PlainEnvelope` very basic implementation with no security
* `PasswordEnvelope` provides basic password protected envelope

**Note:** additional extension modules provide security envelopes which implement strong security.

### Creating an envelope
First you have to create an envelope using one of the provided implementations. 
```java
OpenEnvelope<String> openEnvelope = PlainEnvelope("Hello World");
ClosedEnvelope<String> closedEnvelope = openEnvelope.close();
```
next we send the message using `MessageBus.postType` method. This specialized method, allows us to provide generic `Type` parameter. This `Type` is matched against current subscribers.
```java
bus.post(new TypeLiteral<>(){}, closedEnvelope);
```
which will send the message, envelope and all, to subscribers.
### Receiving envelope encapsulated messages
There are several ways to receive the **envelope** encapsulated messages. In the first case, we receive the closed messages, which do not allow us to read the message until we reopen it.
```java
public void messageHandler(ClosedEnvelope<String> envelope) {
  String message = evenlope.open()
                  .readMessage();
  System.out.println(message);
}
```
#### Sending a password protected message
To use a simple text password to lightly protect our message, we can use the provided **envelope** implementation `PasswordEnvelope`. Unlike `PlainEnvelope`, this type requires a *password* to be set when we close the envelope and we will need to provide the same password when we try to re-open the envelope. 

Here is an example that creates an envelope, sets a password and closes it for transmission
```java
ClosedEnvelope<String> envelope = PasswordEnvelope.create("Hello World")
                                  .close(new Password("abc"));
bus.postType(new TypeLiteral<>(){}, envelope);
```
Our receiver looks very similar to our previous example, with the exception this time, that we have to provide a password to open the envelope:
```java
public void messageHandler(ClosedEnvelope<String> envelope) {
  String message = evenlope.open(new Password("abc")
                   .readMessage();
  System.out.println(message);
}
```
If the password is not provided or invalid, an exception of type `MessageEnvelopeException` will be thrown with an appropriate error message.
