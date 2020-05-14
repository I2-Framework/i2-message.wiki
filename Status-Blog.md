### May 15, 2020 - API Stabilizing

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