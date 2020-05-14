A very powerful feature of **i2-message**, is how messages are dispatched to their subscribers. 

The `ThreadPolicyManager` manages thread related policies on a per domain basis. Another words, every domain has its own `ThreadPolicyManager` which works independently of any other domain's thread policies.

**Table of Thread Policies**
|Policy|Default|To Enable|Description|
|:------:|-------|:---------:|-----------|
|`CURRENT`|**enabled**|*always enabled*|message will be dispatched using the same thread where the `MessageBus.post*()` is invoked|
|`DISPATCH`|disabled|`enableDispatchThreadPolicy()` `disableDispatchThreadPolicy()`|all messages by default are sent on a dedicated *dispatch* thread|
|`MAIN`|disabled|`attachMainThreadDispatcher()`|depending on the framework, the framework attaches the domain's `ThreadPolicyManager` to the main thread|
|`POOL`|disabled|`enableThreadPoolPolicy()` `disableThreadPoolPolicy()`|a pool `ExecutorService` is allocated and messages are dispatched over the services in different threads|
|`CUSTOM`|disabled|`enableCustomThreadPolicyUsing()` `disableCustomThreadPolicy()`|a policy that is reserved for user's own custom thread policy by supplying the implementation of `ThreadPolicyDispatcher` interface|

By default all policies are usable, even when not *enabled*, as all policies default to `ThreadPolicy.CURRENT`, including the *custom* policy. Once a policy is enabled, its behavior changes according to the general contract for that policy type. When a policy is disabled, it reverts back to the default `ThreadPolicy.CURRENT`. 

**Note:** the builtin policy `CURRENT` can not be disabled, also it is guaranteed that all other policies will also default to `CURRENT` if a particular policy is unavailable or disabled.
## How It Works!
In a typical application, all messages are simply sent from the current thread or the thread that the `MessageBus.post*()` call is made. By design, all messages are delivered to each subscriber using the *current* thread. This is because by default, all policies are disabled and everything defaults to `CURRENT` thread policy. 

This however can easily be altered. You can enable certain policies, see table above, and then have each *subscriber* select a policy that fits best for its needs.

As each message is prepared to be sent by the dispatcher, each `Subscriber` provides a `ThreadPolicy` to tell the dispatcher how it would like to receive messages. This by default is the `DISPATCH` policy which, just like everything else, unless enabled, defaults to `CURRENT` thread.

Simply enabling the `DISPATCH` policy will change the default dispatcher behavior, to dispatch all messages using the *dispatch* thread instead of the *current* thread. Subscribers wishing to continue to receive messages on the *current* thread, will need to explicitly declare the `ThreadPolicy.CURRENT` to use that policy.

Most messages can be handled on the currently executing thread that the message was posted on, however there are many circumstances where that is the best option. For example most *user interface* threads are single threaded. Meaning that all events, action and drawing of the UI, happen on that single thread. A `Subscriber` which might take a long time to finish or produce some kind of result, should not execute on these *sensitive* UI threads or other threads of similar sensibilities. Therefore a *subscriber* should select a more sensible dispatch policy.

## Display Current Thread Policies
Sometimes it is helpful to see or query the `ThreadPolicyManager` for a set of currently enabled policies. As stated above, we should expect that the `CURRENT` policy is enabled, as it can not be disabled, but also see which other policies are enabled.
```java
ThreadPolicyManager manager = MessageDomain.local().getThreadpolicyManager();
Set<ThreadPolicy> enabled = manager.getEnabledThreadPolicies();
System.out.println("Enabled policies " + enabled);
```
might display something like this:
```
Enabled policies [DISPATCH, CURRENT, POOL]
```
Here is some more output from one of the examples that enables the above policies and sends a few messages to three (3) different subscribers which utilize all 3 policies:
```
1:local-1-pool-1: Hello World
1:local-1-pool-2: Hello World
1:local-1-pool-3: Hello World
1:local-1-pool-3: Hello World
2:main: On The Moon
3:local-3-dispatch-1: On The Moon
```
Where the thread name is in the following format:  **\<domain\>-#-\<policy name\>-#**

The first 4 lines, indicate domain 'local', its the 1st pool and the thread policy is 'pool' with 1,2,3,3 threads in the pool.

The line *main:* is a different subscriber which received a message "On The Moon" but this time on the 'main' thread. We didn't assign the name to the 'main' thread that why it looks different.

Lastly, the last line *local-3* indicates again local message domain but this time its the 3rd pool allocation. The 'dispatch-1' breaks down this is a dispatch thread from the `ThreadPolicy.DISPATCH` and its the first 1st thread allocated. It should also be the only one allocated unless we disabled and re-enabled it.