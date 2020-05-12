Here are all the steps to get started
## Installation
* Requires Java 9 or above
* Download the **I2 Messaging** package or jar file
* Add to modulepath or classpath if not a modular project

### When using Java reflection API
**I2 Messaging** relies on java reflection to scan for subscriber methods. Unless using the `Subscriber` interface based calls, you will need to open up your module and code to reflection inspection. This can be done in a couple of ways.

In your `module-info.java` file, add `open` statement to open all packages to reflection. Or you can open individual packages with the `opens` on each package individually.

For example:
```java
open module org.i2.messagebus.tutorials {
	requires org.i2.messagebus;
	requires org.junit.jupiter.api;
}
```
or for individual packages use statement `opens`
```java
module org.i2.messagebus.tutorials {
	requires org.i2.messagebus;
	requires org.junit.jupiter.api;

	opens org.i2.messaging.tutorials.tests;
}
```
**Note:** that when using *classpath* legacy mode vs *modulepath*, all packages are automatically open to inspection using reflection.

## Coding - Step 1 - `MessageBus`
The coding setup is quiet easy. The concept to understand is that you are sending a message to a receiver. The message is sent using a `MessageBus` and received by a method that is annotated with a `@Subscribe` annotation or to a call implementing the `Subscriber` interface.
### Getting `MessageBus` instance
The messaging buses follow similar naming principle as `java.logging.Logger`. The convention encouraged is to use the java package name or closest name by function delimited by a dot (.). 
```java
MessageBus bus = MessageBus.getMessageBus("org.i2.messaging.tutorials");
```

## Coding - Step 2 - subscribers
Next we need to setup the receivers of messages or `Subsribers`. The interface `Subscriber` is used to specify objects which subscribe to a single type of message. 
```java
bus.subscribe(String.class, new Subscriber() { 
  void onMessage(String message) {
    System.out.println(msg); 
  } 
});
```
Or more conveniently using **lambda expression**
```java
bus.subscribe(String.class, (msg) -> System.out.println(msg));
```
Or using **method reference**
```java
bus.subscribe(String.class, System.out::println);
```