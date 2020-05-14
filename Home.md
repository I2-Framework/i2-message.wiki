Welcome to the secure **messaging** module designed as a replacement of legacy **event buses** of other frameworks. **i2-message** is a lot more flexible with same or better capabilities of traditional event based implementations. With **i2-message** you can send legacy events (including all their implemented interfaces and implementations) using **i2-message** module.

**i2-message** is standalone module with no other prerequisites. However, module extensions are available. The most interesting couple extensions are **i2-message-inject**, **i2-message-guice** and **i2-message-remote**. The **inject** and **guice** extensions allow injection of any type of reference by binding into subscriber methods along the builtin injections of the *message* and other builtin variables. The *remote* extensions and implementation of a `RemoteDomain` to allow local to remote domain communication. By default, all communication is done within the `LocalDomain`.

Declaring **subscribers** or message receivers (i.e. event handlers) is a breeze. Any class can subscribe to messages.

Simple example:
```java
public class Example {
  public static void main(String[] args) {
    MessageBus bus = MessageBus.getMessageBus("mypackage.example");

    bus.subscribe(new Example());
    bus.post("Hello World");
  }

  @Subscribe
  private void receiver(String message) {
    System.out.println(message);
  }
}
```
Key points are:
* You get `MessageBus` the same way you get a `java.logging.Logger` using a name.
* Any method that declares at least 1 *parameter* and is annotated with `@Subscribe` becomes a receiver
* `Message` type is determined by the formal parameter on the subscriber method and must match the message type
* The `bus.unsubscribe()` call is completely optional. The module uses *weak* java references to hold on to subscribers and they are automatically released when no longer needed.