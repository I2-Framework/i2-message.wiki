## May 16, 2020 - Fixed `ThreadPolicy.MAIN`

Found that `MAIN` policy had a problem. After looking at the attach algorithm and dispatch data exchange between dispatch and user attached so call 'main' thread, found several weak areas. So fixed it.

Also updated the `TypeUtils` utilities for parsing generic argument types. This is only really needed with policies which appropriately change the name of their dispatch threads to for easy identification. When you look under a debugger or monitor you should be able to tell quiet easily what the purpose of each thread is and what its doing at any given moment. 

## May 15, 2020 - API Stabilizing

#### Update 2

More on editors. Editors allow full configuration of a subscriber before it is registered with the bus's registry. The API calls them editors because they are more editors than builders. The subscribers are built right away and the editor is very lightweight and allows for configuration of the subscriber before it is ready to receive messages.

Editors apply to both a single subscriber (i.e. interface based subscriber) or mass/many subscribers found in a container such as `Example2` object which may contain 1 or more subscriber methods.

Here is a significantly more complex example:
```java
public class Example2 extends AbstractExample {

	static MessageBus messageBus = MessageBus.getMessageBus("org.i2.messagebus.tutorials.tutorial1");

	static String threadName() {
		return Thread.currentThread().getName();
	}

	static void printMessage(CustomMessage msg) {
		System.out.println(threadName() + ": " + msg.message);
	}

	public static void main(String[] args) throws MessageEnvelopeException, InterruptedException {

		ThreadPolicyManager threadManager = MessageDomain.getLocal().getThreadPolicyManager();

		threadManager.enablePoolThreadPolicy();
		threadManager.enableDispatchThreadPolicy();

		System.out.println("EnabledThreadPolicies: " + threadManager.getEnabledThreadPolicies());

		Example2 example2 = new Example2();

		messageBus.subscribeAll(example2);

		messageBus.subscribe(CustomMessage.class, Example2::printMessage);

		messageBus.subscribeEditor(CustomMessage.class, Example2::printMessage)
				.usingPolicy(ThreadPolicy.POOL)
				.subscribe();

		ClosedEnvelope<CustomMessage> closed = PasswordEnvelope
				.createEnvelope(new CustomMessage("Hello World"))
				.closeEnvelope(new Password("abc"));

		messageBus.postAsType(new TypeLiteral<>() {}, closed);
		messageBus.post(new CustomMessage("On The Moon"));

	}

	@Subscribe(ThreadPolicy.POOL)
	public void myMessageHandler1(ClosedEnvelope<CustomMessage> envelope) throws MessageEnvelopeException {
		CustomMessage message = envelope
				.openEnvelope(new Password("abc"))
				.readMessage();

		Example2.printMessage(message);
	}

	@Subscribe(ThreadPolicy.POOL)
	public void myMessageHandler2(MessageInfo info, @Message CustomMessage message) throws MessageEnvelopeException {
		Example2.printMessage(message);
	}

}
```
Produces the following output:
```
EnabledThreadPolicies: [CURRENT, DISPATCH, POOL]
Dispatch-to[Example2::myMessageHandler1(<?>)]: Hello World
Dispatch-to[Example2::myMessageHandler2(CustomMessage)]: On The Moon
Dispatch-to[lambda/interface]: On The Moon
Dispatch-to[lambda/interface]: On The Moon
```
> **Note:** The dispatcher changes the names of each thread during dispatching of messages. Thread names are descriptive and useful. 

This of course works as well and shows the various thread-policies and as well as `MessageEnvelope` API which is used to encapsulate messages. The envelops allow data to be protected and as well address to specific receivers. This of course is mainly useful between domains, normally envelopes will not be needed for local domains.

#### Update 1 - Finished work on subscription editors
All of the API is complete, except a few last minor bugs I have to track down. The main API which the `MessageBus` is a major part of is complete.

`MessageBus` API outline:

![i2-message-MessageBus-Outline](https://user-images.githubusercontent.com/18365790/81990992-446e2880-960e-11ea-8eac-ffe45b84e547.png)

This works perfectly!
```java
public class Example1 {

	final static MessageBus messageBus = MessageBus.getMessageBus(Example1.class.getPackageName());

	public static void main(String[] args) {
		new Example1();
	}

	public Example1() {
		Subscription sub1 = messageBus.subscribeAll(this);

		Subscription sub2 = messageBus.subscribe(String.class, System.out::println);

		messageBus.post("Hello World");

		sub1.removeSubscriber();
		sub2.removeSubscriber();

	}

	@Subscribe
	public void handler(String message) {
		System.out.println("message=" + message);
	}

}
```
**With Output:***
```
message=Hello World
Hello World
```
### May 14, 2020 - Finished `ThreadPolicyManager` 
All of the policies for the `ThreadPolicyManager` are now working. Any subscriber can set its own thread policy and messages will dispatched to it, using that policy. All policies exception `ThreadPolicy.CURRENT` are disabled by default and they all default to the said `CURRENT` policy, but its pretty easy to these policies and get full multi-threading going:
```java
ThreadPolicyManager threadManager = MessageDomain.getLocal().getThreadPolicyManager();

threadManager.enablePoolThreadPolicy();
threadManager.enableDispatchThreadPolicy();
		
System.out.println(threadManager.getEnabledThreadPolicies());
```
which will print out:
```
[CURRENT, DISPATCH, POOL]
```
I'm happy with the way this works. Also extremely flexible implementation and extension points.

> **BTW:** `CURRENT` policy is always enabled and can not be turned off. I couldn't think of too many use cases for allowing users to disable it, so it stays on.

To change subscriber policy there a several different ways of doing it such as:

for interface based subscribers (or lambda method reference in this case)
```java
messageBus.subscribeEditor(CustomMessage.class, Example2::printMessage)
		.usingPolicy(ThreadPolicy.POOL)
		.subscribe();
```
or for annotated subscriber methods
```java
@Subscribe(ThreadPolicy.POOL)
public void myMessageHandler2(MessageInfo info, @Message CustomMessage message)  {
```

> **Note:** I know I've shown the message comes as first argument to an `@Subscribe` annotated method, but just to throw everyone off, that is only the case when the message parameter is not explicitly annotated with `@Message` annotation, then it can be anywhere within the signature/parameters.

Its very easy to apply thread policies to any subscriber.