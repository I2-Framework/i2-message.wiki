Welcome to **messaging** module designed as a replacement of legacy *event buses* of other frameworks. Messaging is a lot more flexible with same and better capabilities of traditional event based implementations. With *messaging* you can send legacy events (including all their implemented interfaces and implementations) using *I2 Messages* module.

**Messaging** is standalone module with no other prerequisites. 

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